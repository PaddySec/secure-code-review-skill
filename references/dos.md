# Denial of service

Inspect user-controlled work that can exhaust memory, CPU, disk, inodes, descriptors, connections, output capacity or workers. Determine whether limits apply to actual cumulative consumption and whether cancellation stops the underlying work. Use configured deployment capacity and available evidence, not invented universal thresholds.

| Scenario | Problem to check |
| --- | --- |
| DOS-01 | ZIP import buffers the archive or all extracted files without an effective expanded-byte budget. |
| DOS-02 | Nested archives reset limits at each level or allow unbounded recursion and cumulative expansion. |
| DOS-03 | Byte limits overlook huge counts of tiny files, directory depth, duplicate entries or descriptor/inode consumption. |
| DOS-04 | Image/animation decoding has unbounded dimensions, frames or accumulated buffers, or disables existing protections. |
| DOS-05 | Compressed HTTP request limits apply before expansion but not to decoded bytes or event counts. |
| DOS-06 | Valid but pathological regex/input combinations block the event loop or continue after response timeout. |
| DOS-07 | XML entities, depth, node count or text expansion remain unbounded even if external networking is disabled. |
| DOS-08 | GraphQL depth, aliases and nested page sizes multiply work beyond per-list limits. |
| DOS-09 | Exports buffer entire result sets or permit unlimited concurrent jobs that consume shared database and memory capacity. |
| DOS-10 | Batch previews create unlimited children, retries or browsers; cancelling a parent leaves actual work running. |

Check streaming totals, queues, retry budgets and resource cleanup. Streaming alone does not cap total work; queueing alone does not cap concurrency or backlog. Report the amplification path, affected shared resource and observed or reachable availability impact. Do not generate load or run exhaustion workloads as part of this read-only check.

Reference: [OWASP DoS](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html).
