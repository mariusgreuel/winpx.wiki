I had Claude Code do a security review of WinPX. Unfortunately, my prompt was flagged by Claudes safeguards, and the session got downgraded to `Opus 4.8`. Nevertheless, here are the findings:

# WinPX Security Review

**Scope:** Full source review of the WinPX forwarding HTTP proxy (`src/`), at commit `e36f23a` (v1.5.74).
**Reviewer focus (as requested):** remotely-triggerable bugs in request/response handling that process *upstream* / network-controlled data, with special attention to anything that could lead to remote code execution (RCE).
**Method:** manual read of the entire HTTP engine, proxy request handler, SSPI auth, URI/header parsers, connection pool, resolver, Win32 helpers, service installer, and build hardening. The project was built locally (x64 Release) to confirm it compiles; findings below are from code analysis.

---

## 1. Executive summary

**No memory-corruption or RCE vulnerability was found.** The codebase is written in modern C++20 and consistently uses `std::string`, `std::string_view`, `std::vector`, `std::optional`, and asio dynamic buffers rather than raw pointers and manual length math. The few raw-buffer call sites (Base64, Unicode conversion, WinHTTP) validate sizes and use checked casts. Input validation on the HTTP wire format is unusually careful and actively defends against the classic proxy attacks (request smuggling via `Content-Length`/`Transfer-Encoding`, header injection via bare CR/LF, obs-fold). Build hardening (CFG, DEP, ASLR, process mitigation policies) is enabled.

The real issues are **logic / robustness / local-exposure**, not binary exploitation:

| # | Severity | Title | Trigger |
|---|----------|-------|---------|
| F1 | **Medium** | Client-connection desync when an early final response arrives before an unconsumed request body | Malicious/compromised **upstream proxy** against a benign client |
| F2 | **Medium** | Gateway password and local-auth secret written in cleartext into the Windows service `ImagePath` (world-readable) | Local, any standard user on the machine |
| F3 | **Low/Med** | Unbounded buffering of an upstream `407` response body (memory-exhaustion DoS) | Malicious/compromised **upstream proxy** |
| F4 | **Low** | Non-constant-time comparison of the local-authentication secret | Local attacker (timing), mainly RDS threat model |
| F5 | **Low** | `SplitAuthenticationHeader` can throw `std::out_of_range` on a malformed `Proxy-Authenticate` value | Malicious **upstream proxy** (handled → 502, per-request only) |
| F6 | **Low** | Malformed `Host`/authority yields `502 Bad Gateway` instead of `400`, via thrown URI-parse exceptions | Client |
| F7 | **Info** | `IsLocalhost()` recognizes only three spellings of loopback | — |
| F8 | **Info** | Loop detection keys only on listening port | Client |

Positive security properties worth keeping are listed in §4.

---

## 2. Attack surface / threat model

WinPX sits between a local client application and an enterprise upstream proxy (or the origin directly). Three parties can feed it data:

1. **The local client** that connects to the listener (default `127.0.0.1:3128`, loopback-only unless `NetworkMode=Any` / a custom address / WSL exemption is configured). On a shared RDS host, "client" includes *other users'* processes — this is the headline threat the README itself calls out, mitigated by `RequireLocalAuthentication`.
2. **The upstream proxy** selected by system/PAC/WPAD/manual config. Its responses (`407` challenges, SPNEGO tokens, status lines, headers, bodies) are parsed by WinPX. **This is the most interesting surface for "RCE from upstream data."**
3. **The origin server** on direct connections — its response head/body are parsed and streamed.

The PAC/WPAD URL, manual proxy URLs, credentials and secret come from the **local registry / Group Policy**, not from the network, so they are configuration inputs, not remote attacker inputs (except insofar as a machine's proxy config can be influenced by WPAD DHCP/DNS — out of scope here and handled inside WinHTTP, which runs the PAC script out-of-process).

Entry points reviewed in depth:
- `ProxyRequestHandler::Handle` → `HandleRequest` → `HandleWebServerRequest` / `HandleProxyRequest` → `HandleConnectRequest` / `HandleStandardRequest` (`src/common/ProxyRequestHandler.cpp`).
- `HttpMessage` / `HttpRequestMessage` / `HttpResponseMessage` parsing (`src/common/HttpMessage*.cpp`).
- `HttpTransport` chunked/length streaming (`src/common/HttpTransport.cpp`).
- `ProxyAuthenticationSession` SSPI handshake + `Base64` (`src/common/ProxyAuthenticationSession.cpp`, `src/win32/Base64.cpp`).
- `Uri::Parse` (`src/common/Uri.cpp`).

---

## 3. Findings (detail)

### F1 — Medium — Client-connection desync on early final response with an unconsumed request body

**Where:** `ProxyRequestHandler::SendRequest` (`RequestStrategy::ClientExpect` / `InsertExpect`), `WaitForContinue`, and `ForwardResponse` in `src/common/ProxyRequestHandler.cpp`.

**What happens.** For a request that carries a body and either carries a client `Expect: 100-continue` (`ClientExpect`) or had one inserted by WinPX for large bodies via an upstream proxy (`InsertExpect`), WinPX first sends only the request *head* and waits for the upstream to answer. If the upstream returns a **final** response (e.g. `403 Forbidden`) instead of `100 Continue`, `WaitForContinue` returns that response and `SendRequest` returns it immediately — **the request body is never read from the client** (`requestBodySent` stays `false`). This "early rejection" is intended (see test `DeliversEarlyRejectionWithoutResettingClient`).

The problem is what happens to the connection afterward. `ForwardResponse` computes:

```cpp
context.keepClientAlive = !IsConnectionClose(context.request) && isBodySizeKnown; // isBodySizeKnown is about the RESPONSE
```

`keepClientAlive` is derived from the **request's** `Connection` header and the **response's** body framing — it does **not** account for the fact that an entire request body is still sitting unread on the client connection. If `keepClientAlive` is true, `Handle`'s loop performs the next `async_read_until(..., "\r\n\r\n")` on the same client socket (`context.clientBuffer` + socket). The leftover, never-consumed request-body bytes are then parsed **as the next HTTP request**.

**Why it matters / who controls it.** The condition is induced by the **upstream proxy** (it chooses to answer early), while the **client may be benign** (a browser that pipelines, or any app that sends `Expect: 100-continue`). The consequences are a classic desync:
- The client's in-flight request body is dropped and/or reinterpreted as a request line, so responses and requests get mismatched on a connection the client believes is healthy.
- At best this is a reliability bug; at worst a malicious upstream can deterministically desynchronize a victim client's keep-alive connection and cause the victim's subsequent request to be paired with the wrong response, or cause body bytes intended for origin A to be re-parsed and dispatched to origin B.

**Recommendation.** When a final response is delivered while a request body remains unconsumed, force the client connection closed (set `keepClientAlive = false`) unless the body has been fully drained from the client. Equivalently: after an early final response, if `!context.requestBodySent` and the request framing indicated a body, do not keep the client connection alive. Add a regression test that pipelines a second request after an early-rejected `Expect` request and asserts the connection is closed (or the body is drained) rather than the body being parsed as a new request.

---

### F2 — Medium — Gateway password and local-auth secret stored in cleartext in the service `ImagePath`

**Where:** `WinPxApplication::CollectServiceArguments` (`src/console/WinPxApplication.cpp`) + `ServiceInstaller::Install` (`src/win32/ServiceInstaller.cpp`), invoked by `winpxc.exe --install-service`.

**What happens.** When installing the Windows service, WinPX serializes the current configuration into the service command line, including:

```cpp
if (!proxyConfiguration.gatewayPassword.empty())
    AddArgument("--password=" + proxyConfiguration.gatewayPassword);   // cleartext
if (!proxyConfiguration.winpxSecret.empty())
    AddArgument("--secret=" + proxyConfiguration.winpxSecret);         // cleartext
```

That command line becomes the service's `lpBinaryPathName`, stored by SCM at `HKLM\SYSTEM\CurrentControlSet\Services\<name>\ImagePath`. On default Windows ACLs this key is **readable by any authenticated/standard user**, and the full command line is also visible to any process that can enumerate service configuration. The service additionally runs as `NT AUTHORITY\NetworkService`.

This **defeats** the DPAPI protection the code otherwise applies: `ProxyConfiguration::SaveToRegistry` stores `GatewayPassword` as `ProtectData(...)` ("protected:"+DPAPI blob) in the user hive, precisely so it isn't cleartext — but the service install path writes the same password in the clear into a world-readable location. Likewise the whole point of `WinPxSecret` (local auth in shared RDS) is undermined if any local user can read it from `ImagePath`.

**Recommendation.**
- Do not pass the gateway password or the local-auth secret on the service command line. Have the service read them from the protected per-user/per-machine registry (DPAPI, or `HKLM` protected with a restrictive ACL / machine-DPAPI) at startup.
- If a credential must be stored for a service account, use the LSA secret store / `CredWrite` under the service identity, or at minimum a DPAPI-machine blob in an ACL-restricted key — never `ImagePath`.
- Note for the maintainer: because the service runs as `NetworkService` by default, per-user DPAPI blobs written by the installing interactive user won't be decryptable by the service; this needs a deliberate design (machine DPAPI + tight ACL, or LSA secrets).

---

### F3 — Low/Medium — Unbounded buffering of an upstream `407` response body (DoS)

**Where:** `ProxyRequestHandler::ConnectToUpstreamProxy` → `ReadBody` → `HttpTransport::ReadChunkedData` / `ReadData` (`src/common/HttpTransport.cpp`).

**What happens.** Normal response bodies are **streamed** (constant memory). The exception is the upstream-proxy `407 Proxy Authentication Required` path, where WinPX reads the challenge body fully into memory so it can continue the handshake on the same connection:

```cpp
response.SetBody(co_await ReadBody(server, context.serverBuffer, GetFraming(response)));
```

- For a **chunked** `407` body, `ReadChunkedData` accumulates `result += ...` across chunks with **no overall size cap** (only each individual chunk is capped at `maxChunkSize`, default 64 MB). A malicious/compromised upstream proxy can stream unbounded chunked data and grow this buffer without limit.
- For a **Content-Length** `407` body, `ReadData` does `result.reserve(length)` where `length` is the upstream-supplied `Content-Length`, **uncapped**. A large advertised length causes a large `reserve` (potential OOM) or, for implausible values, a thrown `length_error` (→ 502).

Impact is memory-exhaustion DoS driven by upstream data. It is bounded by per-connection concurrency but still lets one upstream pin arbitrary memory per in-flight `407`.

**Recommendation.** Apply a configurable maximum (e.g. reuse `maxBodySizeBeforeProbing` or add `maxAuthChallengeBodySize`) when buffering the `407` body, and treat overflow as a `502`/connection reset. For `ReadData`, clamp the initial `reserve` to a sane cap regardless of advertised `Content-Length`.

---

### F4 — Low — Non-constant-time comparison of the local-auth secret

**Where:** `ProxyRequestHandler::IsAuthenticated` (`src/common/ProxyRequestHandler.cpp`).

```cpp
return credentials == Base64::Encode(m_proxyConfiguration.winpxSecret + ":");
```

The `std::string` `operator==` is not constant-time, so the match leaks timing proportional to the shared-prefix length. Over loopback in the RDS threat model (a co-resident attacker trying to guess another user's secret) this is a weak but real side channel against a 16-character secret. 

**Recommendation.** Compare with a constant-time routine (fixed-length compare that always scans the full expected length). Severity is low because the secret has ~95 bits of entropy from `BCryptGenRandom`, but constant-time comparison is cheap insurance.

---

### F5 — Low — `SplitAuthenticationHeader` can throw `std::out_of_range` on a crafted `Proxy-Authenticate`

**Where:** `ProxyRequestHandler::SplitAuthenticationHeader` (`src/common/ProxyRequestHandler.cpp`).

```cpp
auto parameter = value.substr(value.find_first_not_of(' ', pos + 1));
```

If the value is a scheme token followed only by trailing spaces (e.g. `"Negotiate "`), `find_first_not_of` returns `npos` and `std::string_view::substr(npos)` throws `std::out_of_range`. This is reachable from a malicious upstream proxy's `407` headers via `ParseAuthenticationOffer`/`ParseAuthenticationToken`. It is **caught** by the top-level handler and turned into a `502` (per-request failure, no crash), so impact is limited to that request.

**Recommendation.** Guard the `npos` case and return an empty parameter instead of calling `substr(npos)`.

---

### F6 — Low — Malformed `Host`/authority produces `502` instead of `400`

**Where:** `HttpHelper::GetAbsoluteUrl` and `Uri::Parse` (`src/common/HttpHelper.cpp`, `src/common/Uri.cpp`).

`GetAbsoluteUrl` builds `Uri("http://" + Host + pathAndQuery)`. `Uri::Parse` throws (`std::out_of_range` from `ParseDec<uint16_t>` on an out-of-range port, or `std::invalid_argument` on a malformed IPv6 authority) for a malformed `Host`. In `HandleStandardRequest` this is not wrapped locally, so it surfaces as a generic exception → `502 Bad Gateway`, whereas a client-side malformation should be `400 Bad Request`. Functional/robustness only; no memory safety impact (exceptions are well-defined and caught).

**Recommendation.** Validate the `Host`/request-target and raise `HttpError(BadRequest)` for malformed authorities; keep `502` for genuine upstream failures.

---

### F7 — Info — `IsLocalhost()` recognizes only `localhost`, `127.0.0.1`, `::1`

**Where:** `HttpHelper::IsLocalhost` (`src/common/HttpHelper.cpp`). Other loopback spellings (`127.0.0.2`, `127.1`, `0.0.0.0`, `[::1]`, IPv4-mapped IPv6, trailing dot, etc.) are not matched. This is **not** an auth bypass: both the built-in web server and the proxy path require authentication when `RequireLocalAuthentication` is set, and a non-matching spelling simply routes the request through the proxy path (still authenticated) rather than the status page. Noted for completeness and to avoid future reliance on this function as a security boundary.

### F8 — Info — Proxy-loop detection keys only on `winpx:<port>`

**Where:** `IsSentViaThisProxy` / `CreateViaThisProxy`. Loop detection matches the `Via` header against `winpx:<port>`. A client can forge a `Via` to force a false `502` (self-DoS only), and two WinPX instances on the same port across hosts could false-positive. No trust-boundary impact.

---

## 4. Positive security properties (keep these)

These are things the review specifically checked and found done correctly — worth preserving under future refactors:

- **Request-smuggling defenses in `HttpMessage::GetFraming`:** rejects simultaneous `Content-Length` + `Transfer-Encoding`; rejects conflicting duplicate `Content-Length`; rejects any `Transfer-Encoding` other than a single `chunked`; rejects `Transfer-Encoding` on HTTP/1.0. This closes the main CL.TE / TE.CL smuggling classes at parse time.
- **Header-injection defenses in `HttpMessage::GetHeaderLine`/`ParseHeader`:** explicit rejection of bare CR and bare LF, strict RFC token validation for field-names, control-char rejection in field-values, and rejection of obs-fold / whitespace-before-colon. This prevents CRLF/header injection into forwarded requests and responses.
- **Hop-by-hop header stripping** (`GetSanitizedHeaders`/`IsHopByHopHeader`) and re-derivation of framing headers before forwarding.
- **Bodies are streamed, not buffered,** in the normal direct/proxy paths (constant memory); buffering is limited to the small replay buffer (capped by `maxReplayBufferSize`) and the `407` path (see F3).
- **Chunk-size cap** (`maxChunkSize`) and head-size cap (`maxHeadSize`) with proper `RequestHeaderFieldsTooLarge` handling.
- **Secret generation** via `BCryptGenRandom` with modulo-bias noted but negligible for the given charset; stored gateway password uses **DPAPI** (`Cryptography::ProtectData`) in the user hive (but see F2 for the service-install hole).
- **SSPI handshake** uses `ISC_REQ_*` appropriately and explicitly **blocks NTLM fallback** when only Negotiate is allowed (`QueryContextAttributes` → `ERROR_NTLM_BLOCKED`); SSPI handles the untrusted upstream token, and the decoded token size is bounded by checked Base64.
- **Checked size casts** at every raw-API boundary: `Base64::CastToUInt32`, `Unicode::CastToInt` (both throw rather than truncate), and WinHTTP size handling.
- **Default loopback-only binding**; `NetworkMode=Any` and WSL/firewall exposure are opt-in and gated behind explicit config / Group Policy.
- **Build hardening:** `ControlFlowGuard`, `DataExecutionPrevention`, `RandomizedBaseAddress`, `SDLCheck`, `/std:c++20`, `ConformanceMode`; runtime `MitigationPolicy::ApplyToProcess` sets ProhibitDynamicCode, image-load (NoRemoteImages / PreferSystem32), signature (MicrosoftSignedOnly) and font-disable policies.
- **Credentials/secrets redacted from logs** (`RedactHead`) for `Cookie`, `Authorization`, `*-Authenticate`, `Api-Key` in non-debug builds.

---

## 5. RCE assessment (the specific ask)

I looked hard for an upstream-data path to memory corruption. The candidates and why each is safe:

- **Chunked parsing** (`ParseChunkSize`, `ReadChunkedData`, `StreamChunkedData`): sizes parsed with `ParseHex<size_t>` and capped; line indexing is guarded (`lineSize < 2` checked before `buffer[lineSize-2]`); all buffers are `std::string`/asio `dynamic_buffer` with bounds-checked growth. No pointer arithmetic on attacker lengths.
- **Status/response line parsing**: `ParseDec` is `std::from_chars`-based and range-checked; `statusCode.size() != 3` enforced.
- **Base64 decode of upstream SPNEGO tokens**: `CryptStringToBinaryA` with a first sizing call, exact allocation, checked casts; output handed to SSPI which is designed for hostile tokens.
- **`QueryRawHeaders`** (diagnostics only, not on the proxy data path) over-allocates and is not reachable from upstream request/response flow.
- **Unicode conversions**: two-call sizing with checked `int` casts; throw on failure.

Everything that could throw on malformed upstream data is funneled into `HttpError`/`std::exception` handlers that emit `4xx`/`5xx` and close the connection. The failure mode is "dropped request / 502," not undefined behavior. **Conclusion: no RCE identified; the residual risk from upstream data is desync (F1) and memory-exhaustion DoS (F3), not code execution.**

---

## 6. Prioritized remediation

1. **F2** — stop writing gateway password / local-auth secret into the service `ImagePath`; store under the service identity (LSA secret / machine-DPAPI + restrictive ACL).
2. **F1** — close/drain the client connection when a final response pre-empts an unconsumed request body; add a pipelining regression test.
3. **F3** — cap the buffered `407` challenge body (chunked total + `Content-Length` reserve).
4. **F4/F5/F6** — constant-time secret compare; guard `substr(npos)`; map malformed `Host`/target to `400`.

---

*Review limited to static analysis plus a confirming local build; no dynamic fuzzing or live upstream/MITM testing was performed. F1 and F3 in particular would benefit from a dynamic repro against a scripted hostile upstream before/after the fix.*