# Command injection and untrusted code execution

Trace user input to process calls, interpreters, object deserializers and builds. Distinguish unintended execution from an intentional code-execution feature with an inadequate boundary. Inspect actual process identity, arguments, environment, mounts, network and resource controls.

| Scenario | Problem to check |
| --- | --- |
| RCE-01 | Transcoding interpolates filenames/options into a shell or allows tool options with capabilities beyond the requested presets. |
| RCE-02 | Git URLs/branches become options, special transports or helper configuration, even with argument-array invocation. |
| RCE-03 | Download URLs or output names become shell syntax or curl options. |
| RCE-04 | Archive creation interprets user filenames or glob results as shell/tool options. |
| RCE-05 | Business formulas use eval/exec or a general interpreter with reachable host capabilities. |
| RCE-06 | Uploaded project snapshots are passed to pickle or another executable object deserializer. |
| RCE-07 | User YAML is parsed with trusted object constructors or executable tags before schema checks. |
| RCE-08 | JavaScript transformations run in the host, a thread or a language context without an effective untrusted-code boundary. |
| RCE-09 | Python exercises inherit host secrets/files/network or leave child processes running after cancellation. |
| RCE-10 | Uploaded projects execute installation/build scripts in workers holding platform credentials or host control interfaces. |

An argument array does not remove the called tool's option semantics. A timeout does not establish filesystem, credential or network isolation. A named sandbox or container must be assessed by its actual privileges and configuration; node:vm alone is not an untrusted-code security boundary.

Report the execution path and accessible capabilities. Do not run uploaded code or suspicious payloads, install a sandbox, rewrite the execution architecture, or reject the user's feature on their behalf. When reviewing an existing implementation/handoff, distinguish a claimed isolation measure from evidence that it is configured.

References: [OWASP command injection](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html), [Node.js VM](https://nodejs.org/api/vm.html), [Python pickle](https://docs.python.org/3/library/pickle.html).
