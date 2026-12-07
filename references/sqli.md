# SQL injection

Inspect how untrusted inputs reach the final SQL execution. Distinguish bound data values from structural choices such as identifiers, directions and operators. Raw SQL itself is not a finding; identify a value or choice that can alter query syntax or scope.

| Scenario | Problem to check |
| --- | --- |
| SQLI-01 | All-column sorting inserts user-controlled fields, aliases or directions as unrestricted SQL expressions. |
| SQLI-02 | ID lists use manual quoting/concatenation, leave individual elements unbound, or accidentally broaden an empty-list query. |
| SQLI-03 | Nested filters bind values but trust user-supplied field names, operators or grouping structure. |
| SQLI-04 | JSONB field definitions, paths, casts or sorting become trusted SQL merely because they were stored earlier. |
| SQLI-05 | Analytic dimensions, grouping or date granularity are inserted as arbitrary expressions. |
| SQLI-06 | One advanced-search mode interpolates phrases or prefix terms while other modes bind them. |
| SQLI-07 | Saved report settings become SQL syntax during preview or scheduled execution. |
| SQLI-08 | Batch CASE/VALUES updates concatenate IDs, prices or free-text notes. |
| SQLI-09 | Archive-table names or partition suffixes come directly from requests instead of an application-controlled selection. |
| SQLI-10 | A parameterized stored-procedure call feeds unsafe string concatenation inside the procedure. |

Inspect every execution stage, including jobs and stored procedures, using the actual database dialect. Identifier quoting alone does not establish which structures are allowed; parameterized values do not protect independently concatenated structure. Report the specific controllable fragment and resulting database behavior without providing replacement SQL.

Reference: [OWASP SQL injection](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).
