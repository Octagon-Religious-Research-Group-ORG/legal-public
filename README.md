<img src="banner.svg" width="100%" alt="ORG's emerald banner: an octagon drawing itself, eight corners arriving in turn">

<div align="center">

# ORG legal, public

*The narrow public lane of the Octagon Religious Research Group's private `legal` repository: how it is laid out, and the policy skeletons ORG's officers have chosen to share.*

![Lane](https://img.shields.io/badge/lane-narrow-059669?style=flat-square)
![Carries](https://img.shields.io/badge/carries-policy_skeletons-064e3b?style=flat-square)
![For](https://img.shields.io/badge/For-Visitors-64748b?style=flat-square)

</div>

## What this is

ORG keeps its paperwork in one private repository, `legal`: who it is on paper, what it files, what it asks counsel,
and the policies it holds itself to. **Proposals ask; `legal` keeps.** This public repository is a witness, not a
copy: it carries only the **policy skeletons** (headings and the line *not legal advice*), copied by a machine after
two checks, and this page. Nothing filed, nothing private, ever.

## The folder map

| Folder in the private `legal` | What it holds | Here? |
|---|---|---|
| `entity/` | formation papers, bylaws, registrations, the officer roster | **never**: refused by path |
| `tax/` | returns and working papers, one folder per year | **never**: refused by path |
| `filings/` | what is sent to or received from a government, other than tax returns | **never**: refused by path |
| `counsel/` | questions prepared for a CPA or an attorney, and their answers | **never**: refused by path |
| `policies/` | ORG's own written policies | the **skeletons** only, on an officer's yes |

```mermaid
flowchart LR
  L["legal (private)<br/>entity · tax · filings · counsel · policies"] --> A["PUBLIC-ALLOWLIST.txt<br/>policy skeletons only"]
  A --> T1{"tripwire 1<br/>names, keys,<br/>private notes"}
  T1 -->|pass| T2{"tripwire 2<br/>every file read;<br/>entity/ tax/ filings/ counsel/<br/>refused by path"}
  T2 -->|pass| H["this repository<br/>(public)"]
  T1 -->|fail| X["nothing is published"]
  T2 -->|fail| X
```

## The policy skeletons

When the sync is switched on, these arrive in `policies/` here, each marked *skeleton* and *not adopted* until ORG's
officers adopt it:

- Conflict of interest
- Gift acceptance
- Treasury and digital assets
- Document retention

**Not legal advice.** A skeleton is a list of headings for ORG's officers to fill, ideally with counsel.

## How things get here

- An officer adds a line to the private repository's `PUBLIC-ALLOWLIST.txt`, by pull request.
- A workflow there copies only the listed paths here, after the two checks, with a deploy key that opens this one
  repository and nothing else. Removing the line removes the path here on the next run.
- **Nobody edits this repository by hand.** `main` carries a deletion-only ruleset; this README is its own and is
  never overwritten by the sync.

## Elsewhere

[ORG Reading Room, public](https://octagon-religious-research-group-org.github.io/reading-room-public/) ·
[ORG procedures, public](https://github.com/Octagon-Religious-Research-Group-ORG/ops-standard-operating-procedures-public) ·
[orgspirituality.org](https://orgspirituality.org) ·
[Contacts](https://github.com/Octagon-Religious-Research-Group-ORG/.github/blob/main/CONTACTS.md)

<sub>Written content: CC BY-SA 4.0 (see ORG's <a href="https://github.com/Octagon-Religious-Research-Group-ORG/.github/blob/main/LICENSE-CONTENT">LICENSE-CONTENT</a>). ORG's names and marks are reserved. Prepared 2026-11-01; created by an owner.</sub>
