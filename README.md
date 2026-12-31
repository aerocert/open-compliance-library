# AeroCert Open Compliance Library

Free, high-level compliance checklists for teams building **airborne software** under
[RTCA DO-178B/DO-178C](https://en.wikipedia.org/wiki/DO-178C) and the associated FAA
guidance. Written in plain language for small businesses and startups that don't yet have
an in-house Designated Engineering Representative (DER).

Advancing aviation safety for the public good.

Follow [AeroCert Institute on LinkedIn](https://www.linkedin.com/company/133357306/) for new checklists and plain-language articles, or visit [aerocert.org](https://www.aerocert.org/).

### ➔ [Browse the checklist library →](checklists/)

All seven checklists live in [`checklists/`](checklists/) — free to use and share, no signup required.

## What's here

Seven plain-language checklists (88 checkpoints total), one per major certification topic:

| Checklist | Checkpoints | Watch |
|---|---|---|
| PSAC / SAS (plans & summary of compliance) | 18 | [What goes in a PSAC, and when to submit it](https://www.youtube.com/watch?v=Vu9VyrzMmM8) (7:06) · [the eight parts, in 48 seconds](https://www.youtube.com/watch?v=rja4vYd2N64) |
| Tool Qualification | 14 | — |
| Software Plans | 15 | [What decides your software level, A to E](https://www.youtube.com/watch?v=NCDMlb8TXrI) (5:43) |
| Requirements, Design & Code | 10 | — |
| Software Verification | 11 | [A test passed — what does that actually prove?](https://www.youtube.com/watch?v=1Ym40uBFD0M) (13:11) |
| Configuration Management & Delivery | 10 | — |
| Reviews, Data & Schedules | 10 | — |

Two more videos cover decisions that cut across several of these checklists: [does a change
to DO-178B software force DO-178C?](https://www.youtube.com/watch?v=vh4yNkS8FYA) (5:50) and
[reusing DO-178B software unchanged, against AC 20-115D](https://www.youtube.com/watch?v=ET8650dXtHw)
(4:47). Most of the videos on this page are also in one playlist — [**Airborne Software: Getting
Started**](https://www.youtube.com/playlist?list=PLFzqY4Z-8cko) — on the
[AeroCert YouTube channel](https://www.youtube.com/@AeroCertOrg).

Each checklist ships in three formats in [`checklists/`](checklists/):

- **`.md`** — human-readable, renders on GitHub.
- **`.json`** — machine-readable (one record per checkpoint) for tooling and retrieval.
- **`.xlsx`** — a working copy to fill in: a self-check dropdown on every checkpoint,
  a live count of your “Not yet” and “Unsure” answers, and a sample of what the
  comprehensive review checklists look like.

## How to use

Work through each checkpoint and answer **Yes / Not yet / Unsure**. A "Not yet" or
"Unsure" is a signal of where to focus your certification effort. Each section states its
regulatory anchor (e.g. *"Based on DO-178B/C §11.1"*) so you can trace it back to the
standard.

## Get them by email

Everything here is free to use as-is, right from this repo. If you'd also like the
library delivered to your inbox — with a link back here plus occasional plain-language
guides on navigating the FAA certification process — sign up via the
[AeroCert Programs page](https://aerocert.org/programs).

## Two tiers

This library is the **free / public tier**: high-level sanity checks, free to use and
share. Regulatory anchors are given at the section level, not per item — that's
intentional. It tells you *whether* you're broadly on track, not the item-level actions
needed to fully close each objective.

The **comprehensive tier** — the detailed, item-level review checklists with the specific
compliance actions and per-item citations, kept current as the standards change — is
available from AeroCert: contact [support@aerocert.org](mailto:support@aerocert.org).

> Use these checklists, share them, and tell us how they worked for you — open an issue
> right here, or write to [support@aerocert.org](mailto:support@aerocert.org).

## Contributing & inquiries

Corrections, clarifications, and suggestions are welcome — open an issue or a pull
request. For certification questions, the comprehensive review checklists, or engagement
inquiries, contact **support@aerocert.org** — and follow us on [LinkedIn](https://www.linkedin.com/company/133357306/) to hear when new material lands.

Nothing in this library is applicant-confidential or company-specific, and it does not
reproduce copyrighted RTCA text — regulatory anchors are cited at the section level only.
These checklists are guidance, not a substitute for a qualified DER or an FAA finding of
compliance.

## Support this work

AeroCert Institute is a federally recognized 501(c)(3) nonprofit organization. This
library is free, and it stays free — no gate, no signup, CC BY 4.0.

If it saved you time and you'd like to help AeroCert write and maintain more free guides
like this, you can [donate to AeroCert](https://www.aerocert.org/donate/). Donations fund
the mission: plain-language aviation safety education, published in the open. They are
voluntary gifts — they don't buy, unlock, or entitle anyone to anything.

## License

Content is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
You may share and adapt it, including commercially, with attribution to AeroCert.
