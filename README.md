![I just love breaking shit](assets/hero.svg)

# CYRIL

> I build tools to answer questions I can't answer by reading code - then I try to break the answers.

`zk proofs` · `formal verification` · `post-quantum` · `agent authority` · `cross-chain`

## `now`

- **Reading:** Lean, agent autonomy and authority - [`ari`](https://github.com/0xCyrildev/Ari) is heavy on it - ZK proofs and math.
- **Curious about:** post-quantum cryptography and formal verification. What a proof actually guarantees, and what happens when the assumption under it stops holding.
- **Shipped:** `chase` and `dot`, both listed in Pashov's AI web3 security tooling.

## `arsenal`

| tool | why it exists |
|---|---|
| [`audit-kit`](https://github.com/0xCyrildev/audit-kit) | The front door for every audit: one toolchain, one pipeline from routing to the packaged report. |
| `streatham` | Adversarial multi-agent bug-bounty harness. One claim store, rotated challenge, and a triager that reruns every PoC before a finding exists. |
| [`dot`](https://github.com/0xCyrildev/dot) | Agentic blast-radius analyzer for Solana program upgrades - CPI dependency graphs reconstructed from execution traces, not source trees. |
| [`chase`](https://github.com/0xCyrildev/Chase) | Dynamic analysis for executed Sui Move transactions - invariants over the execution trace, deterministic triage, a budgeted scout, and an MCP server. |

## `selected work`

| work | what it was |
|---|---|
| [Ostium - $23.75M for a fake $5,000 Bitcoin](https://github.com/0xCyrildev/research-log/blob/master/web3/exploit-postmortems/ostium-oracle-exploit.md) | A compromised oracle signer, fake but perfectly valid price reports, twenty batched calls, $23.75M out of the OLP vault on Arbitrum. The contracts were not broken - "authenticated" was mistaken for "correct". |
| [Twitch switched](https://github.com/0xCyrildev/research-log/blob/master/web2/twitch-switched.md) | The production feature-flag config ships inside the Android APK. The app is a website wearing a phone case - 93.5% of the bundle is JavaScript - and the client holds decision authority. No exploit claimed; the writeup says what it could not show. |
| [Sentra / SuiSafe audit](https://github.com/0xCyrildev/Audit-Reports/blob/main/sentra_audit_report-3.docx) | Move on Sui, April 2026: 4 Critical, 5 High, 6 Medium, 8 Low / 3 Info across `sentra.move`, `fee_router.move`, `analytics.move`. |

## `writing`

- [How I read a codebase](https://github.com/0xCyrildev/research-log/blob/master/methodology/how-i-read-a-codebase.md) - the process behind the audits: model first, composition over checklists, adversarial pass last.
- [`research-log`](https://github.com/0xCyrildev/research-log) - the full index: postmortems, design flaws, tooling notes. One layer past the public writeup or it does not ship.

## `receipts`

- Security Researcher at **Harpe Labs**
- Security Engineer at **Root Wallet**
- **Open to audits** - hard bugs and interesting systems questions welcome

## `stack`

Rust · Move · Solidity · TypeScript · Go · Python · C · Java - Foundry, Sui CLI

## `off clock`

Anime, basketball, soccer. Recommendations for the first and tips for the others are welcome.

## `find me`

[X](https://x.com/zeroxcyril_) · [Telegram](https://t.me/zeroxCyril)

---

*What does this system assume is always true - and what happens the one time it isn't?*
