# ECC core (from affaan-m/ECC, MIT)

Source: https://github.com/affaan-m/ECC at commit 4adeee6732a12d1540f49a4d50a38ce8c97f9a53 (v2.2.3), MIT License, (c) Affaan Mustafa.

Installed on 2026-12-02 at Arut's request (Instagram reel DgaKUVCMmn4). Only the core is copied, as plain Markdown:

| Ask | Agent / skill |
|---|---|
| «спланируй эту фичу» | `planner` agent |
| «почини это» (build / type errors) | `build-error-resolver` agent |
| «защити мой проект» | `security-reviewer` agent + `ecc-security-review` skill |
| «протестируй» | `tdd-guide` agent + `ecc-tdd-workflow` skill |

Changes from upstream: "Use PROACTIVELY" in agent descriptions changed to "use only when the user asks", so scheduled agents in this repo don't spawn them on their own; skills renamed with an `ecc-` prefix to avoid clashing with the built-in `/security-review`.

Not installed: the full plugin (328 skills, 72 agents) and its 28 hooks, which run Node scripts on every tool call and Stop (formatters, typecheck, edit gates). They would slow and could block this repo's automated agents and add context cost. The npm-based `security-scan` (AgentShield) was also left out: running third-party code needs Arut's OK.

## License

```
MIT License

Copyright (c) 2026 Affaan Mustafa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
