<a href="https://marcel-cremer.de"><img src="header.png" width="100%" alt="Hi, I'm Marcel. 30 years of writing code. Since 2026, AI writes it."></a>

I'm CTO at [MOBIKO](https://mobiko.net), where we went from one release every six months to **6.7 a day**. These days I build the part around the AI: the rules, checks and guardrails that make its code safe to ship.

### What I'm building

**A code review engine for AI-written code**<br>
My side project. It takes the git diff, the AST diff and every affected caller, then checks them against rules written in Markdown. Harmless, reversible changes can merge on their own. Everything else waits for a human.<br>
`TypeScript` `AST` `Claude Code`

**A reverse engineering toolkit for LLMs**<br>
Built for [Flare-On](https://flare-on.com). I used to reach challenge 6 in 30 days. In 2026 I solved all nine on day one.<br>
`radare2` `Ghidra` `angr` `Unicorn`

**My own situation room**<br>
World news, security advisories and everything on my watchlist in one live stream. One service, many small agents feeding it.<br>
`self-hosted` `OSINT`

**A homelab that is mostly overkill**<br>
Everything lives in git and deploys itself. Credentials expire on their own, including the ones for the AI.<br>
`NixOS` `Podman` `Forgejo` `ESP32`

**Local LLMs on real work**<br>
I test Gemma and Qwen on actual repos instead of benchmarks. Sometimes they delete a few lines and proudly report success.<br>
`MLX` `Mac mini`

### What I've learned so far

- Deterministic checks first, LLM second, human last.
- Small tickets beat big releases.
- An agent that opens a ticket instead of fixing the bug has done nothing.

### Stack

```text
code       TypeScript, Node.js, NestJS, React, Vue, Angular, PostgreSQL
platform   Kubernetes, Terraform, GitHub Actions, Argo Rollouts, NixOS
cloud      AWS → Azure → Azure → GCP → Azure
learning   Rust
since      QBasic on a 286
```

I also [give talks](https://sessionize.com/marcelcremer) about this stuff ([slides](https://speakerdeck.com/cremer)). Built something similar, or solved it better? Tell me on [LinkedIn](https://www.linkedin.com/in/marcel-cremer/).
