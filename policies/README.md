<div align="center">

<img src="../assets/icons/scroll-text.svg" width="48" height="48" alt="">

# policies/

*The policies ORG holds itself to: skeletons first, adopted by the officers.*

![Skeletons](https://img.shields.io/badge/Skeletons-4-059669?style=flat-square) ![Adopted](https://img.shields.io/badge/Adopted-none_yet-064e3b?style=flat-square) ![For](https://img.shields.io/badge/For-Officers-64748b?style=flat-square)

</div>

| | Policy | What it settles | State |
|---|---|---|---|
| <img src="../assets/icons/scroll-text.svg" width="16" height="16" alt=""> | [Conflict of interest](conflict-of-interest.md) | How an officer or member says they have an interest in a decision, steps back from it, and how that is recorded. | skeleton |
| <img src="../assets/icons/scroll-text.svg" width="16" height="16" alt=""> | [Gift acceptance](gift-acceptance.md) | Which gifts ORG accepts, which it declines, and who decides when it is not obvious. | skeleton |
| <img src="../assets/icons/scroll-text.svg" width="16" height="16" alt=""> | [Treasury and digital assets](treasury-and-digital-assets.md) | How ORG holds money and digital assets so that no single person is a point of failure. | skeleton |
| <img src="../assets/icons/scroll-text.svg" width="16" height="16" alt=""> | [Document retention](document-retention.md) | How long ORG keeps each kind of record, where, and how a record is retired. | skeleton |

> [!IMPORTANT]
> **Sanitise before a policy is filled in, and again before it is published.** <img src="../assets/icons/shield-alert.svg" width="16" height="16" alt="">
> - Name people by **role** (Treasurer, Secretary), never by home details; no account, wallet or routing numbers (the last four digits at most, and only in a private copy); no amounts that belong to a particular person; no member's personal data.
> - A policy's **skeleton** (headings and the *not legal advice* line) may travel to `legal-public` on an officer's yes, through `PUBLIC-ALLOWLIST.txt` and the tripwire that reads every file. A **filled-in** policy stays private unless the officers decide, by pull request, that its text is for everyone.
> - Every policy carries **"Not legal advice"** until counsel has read it.

## <img src="../assets/icons/route.svg" width="24" height="24" alt=""> From skeleton to adopted

```mermaid
flowchart LR
  K["skeleton<br/>(headings only)"] --> W["officers write it,<br/>a helper drafts on request"]
  W --> C["counsel reads it<br/>(questions in counsel/)"]
  C --> V["ORG decides<br/>(ORG (Voting) / officers)"]
  V --> A["adopted: date and<br/>decisions log recorded"]
  A --> R["re-read each year"]
```
