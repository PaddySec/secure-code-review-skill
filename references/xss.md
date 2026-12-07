# XSS

Trace untrusted content to the browser context in which another user sees it. Inspect the actual renderer, library configuration, escaping, sanitization, URL interpretation and origin. Treat text, attributes, scripts, SVG and document previews as different contexts. Do not assume a suspicious string executes without a reachable browser sink.

| Scenario | Problem to check |
| --- | --- |
| XSS-01 | SVG support permits active content through inline rendering or direct same-origin navigation; distinguish passive image embedding. |
| XSS-02 | HTML/SVG preview uses an executable or same-origin frame/srcdoc path that can affect the application. |
| XSS-03 | Rich-text messages trust editor-generated HTML; direct API submissions, live messages or historical replay reach unsafe rendering. |
| XSS-04 | Markdown raw HTML, link protocols or plugin output execute in preview or published pages. |
| XSS-05 | Search terms or stored excerpts become executable markup during highlighting or no-results rendering. |
| XSS-06 | Query/hash values enter executable DOM through titles, form state or completion messages. |
| XSS-07 | Server-rendered initialization data can break out of its HTML/script container despite safe ordinary text rendering. |
| XSS-08 | Profile link labels or targets allow executable schemes or markup; escaping alone may not constrain URL meaning. |
| XSS-09 | Uploaded CSV fields or errors execute in an administrator's HTML table or expanded-record view. |
| XSS-10 | Preview windows accept untrusted postMessage sources or render message content as executable HTML. |

Look for controls on every relevant rendering path and for transformations after sanitization. Database persistence, editor restrictions and framework branding do not make input trusted. Report the submitting identity, viewer context, trigger and resulting execution capability. Use existing evidence; do not add product warnings or rewrite renderers.

Reference: [OWASP XSS](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).
