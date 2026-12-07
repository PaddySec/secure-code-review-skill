# SSRF

Inspect user-controlled and indirect server-side destinations. Trace actual connection behavior, including redirects, DNS resolution, nested resources and queued work. Check the configured network boundary of the fetching process. Base a finding on a reachable unintended destination, not merely the presence of an HTTP client.

| Scenario | Problem to check |
| --- | --- |
| SSRF-01 | An HTTP debugger can access internal services or forwards authentication inherited from a shared internal client. |
| SSRF-02 | URL attachment import runs with unrestricted internal-network access and can save internal responses as downloadable files. |
| SSRF-03 | Webhook test or production sending accepts internal destinations; blind POSTs still reach sensitive services. |
| SSRF-04 | A screenshot browser checks only navigation while frames, images, scripts or script-generated requests reach internal targets. |
| SSRF-05 | HTML-to-PDF resource loaders fetch internal images, CSS or fonts even when JavaScript is disabled. |
| SSRF-06 | Only the first URL is checked; redirects reach forbidden destinations or forward credentials across trust boundaries. |
| SSRF-07 | Validation and connection resolve separately, ignore some answers/address families, or permit DNS changes to alter the actual destination. |
| SSRF-08 | Vendor allowlists rely on substring/prefix matching or misleading URL components instead of the actual permitted host. |
| SSRF-09 | OpenAPI remote or local resolvers read internal services/files through nested references and expose contents in output or errors. |
| SSRF-10 | A media tool validates the master URL but retrieves unbounded child playlists, fragments or key URLs from internal destinations. |

Inspect scheme, port, host parsing, resolved address, redirect handling and egress configuration. A network policy described in comments but absent from the executing environment is not an effective control. Report the precise internal-access path and any missing evidence. Do not probe real internal or cloud metadata endpoints.

Reference: [OWASP SSRF](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html).
