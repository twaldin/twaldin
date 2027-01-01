I build evals for AI agents, and tools for running coding agents. Evals at [Lindy](https://lindy.ai) in San Francisco.

- **[Which coding agent fixes real bugs?](https://tim.waldin.net/blog/2026-04-20-agentelo-155-combos)** I ran 155 pairs of model and coding tool on up to 42 real open-source bugs each. Same model, same 41 bugs, by my recount: GPT-5.4 fixed 90% of the broken tests in OpenCode, 80% in Codex CLI and 71% in SWE-agent. One agent wrote tests that passed whether or not the bug was fixed, so I changed the scorer. ([code](https://github.com/twaldin/agentelo))
- **[easl](https://easl.sh)** is a desktop app for running coding agents side by side in real terminals, next to the code, a browser and notes. Click a box in a diagram and it goes into the agent's next prompt. macOS, Windows, Linux, MIT.
- **[hone](https://github.com/twaldin/hone)** improves prompts and code with a model that never grades its own work. First result: on 9 bugs it had never seen, Claude Haiku 4.5 went from fixing 65% of the broken tests to 85%. ([write-up](https://tim.waldin.net/blog/2026-04-19-hone-haiku-20pp), including the first try that made it worse)
- **[TradeUpBot](https://tradeupbot.app)** is a paid web app I built and run alone.

[tim.waldin.net/gui](https://tim.waldin.net/gui) is the 30-second version. [tim.waldin.net](https://tim.waldin.net) is the fun one: a real shell in your own Docker container. Try `sudo rm -rf / --no-preserve-root`.

[resume](https://tim.waldin.net/resume.pdf) · [timothy@waldin.net](mailto:timothy@waldin.net) · [@twaldin](https://x.com/twaldin)
