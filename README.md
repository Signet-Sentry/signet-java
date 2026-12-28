# com.signetsentry:signet

The Signet server SDK for Java 17+: a method for every call in the API reference, and webhook verification. No dependencies (it uses
`java.net.http`). Keep your secret key (`sk_live_...`) on the server.

```xml
<dependency>
  <groupId>com.signetsentry</groupId>
  <artifactId>signet</artifactId>
  <version>2.6.0</version>
</dependency>
```

```java
import com.signetsentry.Signet;

Signet signet = new Signet(System.getenv("SIGNET_SECRET_KEY"));

// A decision, for the request you are handling (an HttpServletRequest here; new in 2.2.0). It never throws: see below.
Map<String, Object> v = signet.check(request::getHeader, request::getParameter, request.getRemoteAddr(), Map.of("event", "checkout"));
if ("deny".equals(v.get("decision"))) return ResponseEntity.status(403).body("We could not complete this request.");

// The last assessment again, without scoring it: no allowance used.
Map<String, Object> s = signet.session(sessionId);

// Your sessions, newest first. While has_more is true, send the last session_id as startingAfter for the next page.
Map<String, Object> page = signet.searchSessions(Map.of("userId", userId, "decision", "deny", "vpn", true));

// Add what you learned, or set an iPhone's two flags.
signet.updateSession(sessionId, Map.of("tags", Map.of("plan", "pro")));
signet.setDeviceFlags(sessionId, true, null);

// Two devices under one visitor ID; signet.undoSplit(sessionId) takes it back.
signet.splitSessions(sessionId, otherSessionId);

// A workflow (new in 2.2.0): start a run and send the customer to its url.
Map<String, Object> run = signet.startWorkflow("wf_...", Map.of("reference", "order-1001", "returnUrl", "https://shop.example/done"));
// Keep run.get("id") with the order. When they are back, or on the workflow.completed webhook:
Map<String, Object> result = signet.workflowRun("wf_...", (String) run.get("id"));   // result.get("decision"): "allow", "review" or "deny"

// ID verification and Photo Proof (new in 2.2.0): send the customer to the answer's url, then read it by its id.
Map<String, Object> idCheck = signet.createVerification(Map.of("assuranceLevel", 2));   // signet.verification(id)
Map<String, Object> proof = signet.createPhotoProof(Map.of("reference", "order-1001"));   // signet.photoProof(id)

// Every other call has its method too (new in 2.5.0): filters and inputs are maps, a file is byte[].
Map<String, Object> customers = signet.customers(Map.of("dueForReview", true, "limit", 50));
Map<String, Object> bank = signet.checkBank(Map.of("routingNumber", "021000021", "accountNumber", "1234567890"));
byte[] pdf = signet.verificationRecord((String) idCheck.get("id"));
Map<String, Object> password = signet.checkPassword(newPassword);   // password.get("leaked"); only the first 5 characters of its SHA-1 hash are sent

// A webhook: check the X-Signet-Signature header against the raw body before you parse it.
if (!Signet.verifyWebhook(rawBody, signatureHeader, System.getenv("SIGNET_WEBHOOK_SECRET"))) return ResponseEntity.badRequest().build();
```

`check` takes the session ID from the `X-Signet-Session` header or the form's `signet_session_id` and waits 5 seconds at most. A request without a session
ID, or with one Signet does not know, is judged by what is left of it ([No session ID?](https://signetsentry.com/guide/integration#no-session)).
With no answer, `decision` is `"allow"` or the `fallback` in the map, `checked` is false, `error` says why and the `com.signetsentry` logger gets a
warning. A session ID from a JSON body goes in the map as `sessionId`. `assess(Map.of("sessionId", ...))` asks the same and throws when there is
no answer.

Options and filters take the names the Node SDK uses (`sessionId`, `userAgent`, `minRiskScore`) or the API's own (`session_id`). Answers are
the API's JSON as `Map<String, Object>` (objects as maps, arrays as lists, whole numbers as `Long`), with the names the
[API reference](https://signetsentry.com/docs) lists. `Signet.builder(key)` sets `baseUrl`, `profile`, `timeout`, `maxRetries`,
`retryDelay` and your own `httpClient`.

Errors are `SignetException` with `status()`, `code()`, `getMessage()`, `requestId()`, `param()` and `retryable()` (status 0 and code
`timeout` or `network_error` when the API was not reached). A call is tried again, twice by default, when that is safe: no answer, a
5xx, or a 429 with `Retry-After`. Never another 4xx. Every POST carries an `Idempotency-Key`, the same on each try.

In the update and set methods a `null` value clears the field; elsewhere it is left out.

`request` makes a call by its path: `signet.request("GET", "/v1/usage")`. It takes the method, a path that begins with `/v1/` and, if the
call has one, a body as a `Map` under the API's names, with the same retries, time limit, `Idempotency-Key` and errors, and reads JSON answers.

What `Signet.getResult()` returns on the page opens with `Signet.openResult(sealed, System.getenv("SIGNET_RESULT_KEY"), sessionId)`:
the same answer as `assess` (a `Map`), or `null` when the key, the session or its age (two minutes at most) does not match. Pass a
`List` of keys while a rotation waits, and accept each session id once.

[License](https://github.com/Signet-Sentry/signet-java/blob/main/LICENSE)
