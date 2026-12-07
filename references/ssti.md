# Server-side template injection

Determine who controls template source and what the executing engine exposes. Inspect context objects, callable helpers, loaders, class/method access and resource limits. HTML escaping addresses browser output, not server-side template execution.

| Scenario | Problem to check |
| --- | --- |
| SSTI-01 | Tenant email templates run in an ordinary Jinja environment with application configuration or privileged helpers. |
| SSTI-02 | FreeMarker reports expose Java services, entities with capabilities, methods or class resolution to template authors. |
| SSTI-03 | Uploaded Word/docxtpl templates gain server capabilities through the renderer or worker context. |
| SSTI-04 | Customer page layouts are compiled as trusted EJS or equivalent executable server templates. |
| SSTI-05 | User values become template source during a second render, including values loaded from storage. |
| SSTI-06 | Localized titles or footers use ERB/general template execution for what should be limited placeholder data. |
| SSTI-07 | User-controlled includes/inheritance can load internal, cross-tenant or arbitrary file templates. |
| SSTI-08 | Custom pricing helpers expose broad service, network or customer-data capabilities despite a template sandbox. |
| SSTI-09 | Preview uses a more privileged renderer or context than the restricted export path. |
| SSTI-10 | Saved templates gain additional capabilities when a privileged scheduled worker renders them. |

Distinguish ordinary values passed to trusted templates from user-authored source. For intentionally editable templates, inspect the actual restricted capabilities rather than treating all template expressions as defects. Report the reachable server data or operation; a browser alert alone is not SSTI evidence.

References: [OWASP SSTI](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Template_Injection_Prevention_Cheat_Sheet.html), [Jinja sandbox](https://jinja.palletsprojects.com/en/stable/sandbox/).
