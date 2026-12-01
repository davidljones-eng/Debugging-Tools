# Network Inspection Tools

> **Question it answers:** What actually crossed the wire, and does it match the contract both sides assume?

Many bugs that look like application-logic failures are actually contract failures at the network boundary.

The client sends a different payload from the one the developer expected. A proxy removes or rewrites a header. A request is repeated automatically. A redirect changes the method. The backend returns the correct JSON, but an old client interprets it differently.

<p align="center"><img width="891" height="469" alt="A frontend's intended payload compared with what actually crossed the wire: the amount field missing, a stale bearer token, and a 302 redirect from /v1/orders to /v2/orders" src="https://github.com/user-attachments/assets/60c79ee8-a09f-4db9-8d77-e8932129c6b2" /></p>

Browser network panels, command-line tools such as curl, API clients, and controlled HTTP proxies make the actual communication visible. They show methods, URLs, headers, cookies, request bodies, status codes, redirects, response sizes, and timing phases.

I use these tools to compare what the application claims it sent with what traveled across the network. Frontend state may look correct while the serialized request omits a field, converts a date unexpectedly, or sends a stale token. Backend logs may show a timeout while the network view reveals that the server completed, but the response body was too large to arrive within the client's deadline.

Saved requests are also valuable for [reproduction](<../1. A Minimal Reproduction or Failing Test>). A failing production request can often be reduced into a safe test case that runs independently of the frontend. This helps distinguish an API problem from an interface-state problem.

Network tools reveal the contract as it exists on the wire. That contract is often more trustworthy than the types and assumptions surrounding it.

## Example

Copy a failing request from the browser's network panel ("Copy as cURL"), then replay and reduce it outside the frontend:

```bash
curl -v https://api.example.com/v1/orders \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"userId":123,"action":"save","amount":250}'
# -v prints request and response headers.
# Adding -L follows redirects, but like browsers it turns a POST into a GET
# after a 301, 302 or 303. Use --post302 to see whether that is your bug.
```

## Watch For

- **HAR files and copied cURL commands contain secrets.** They include cookies, bearer tokens and request bodies. Remove them before attaching a capture to a ticket.
- **HTTPS interception needs a trusted certificate.** Proxies such as mitmproxy, Charles or Fiddler only work after their certificate is installed. Install it only on test devices, and remove it afterward.
- **Read the timing breakdown.** DNS, connection, TLS, waiting for the first byte, and download each point to a different culprit.

---

[← Previous: Centralized Error Tracking](<../4. Centralized Error Tracking>) · [Contents](../README.md#contents) · [Next: Database Query Plans and Slow-Query Evidence →](<../6. Database Query Plans and Slow-Query Evidence>)
