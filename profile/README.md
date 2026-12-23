# IT Custom Solution LLC

We help agencies and businesses buy IT equipment, support their teams and build software. Based in New York, we publish small tools for government contractors and IT delivery teams.

[IT services](https://itcustomsolution.com/services) · [Work with us](https://itcustomsolution.com/contact) · [Winrove™](https://winrove.com/) · [OpsTicket™](https://tryopsticket.com/)

## Choose a starting point

- **Deciding whether to bid?** Use the [bid review checklist](https://github.com/itcustomsolution/govcon-smallbiz-toolkit/blob/master/bid-no-bid-checklist/SKILL.md) to record what would rule out an opportunity.
- **Reviewing a solicitation?** [Find deadlines and required documents](https://github.com/itcustomsolution/bid-deadline-check) and check each one against the notice and its amendments.
- **Taking over a task?** Try the [handoff and file check](https://github.com/itcustomsolution/.github/blob/main/docs/public-tools-walkthrough.md) with sample data. It runs locally without an account or API key.

## Public tools

| Task | Project | What it does | What to check |
| --- | --- | --- | --- |
| Find opportunities | [sam-gov-mcp](https://github.com/itcustomsolution/sam-gov-mcp) | Search SAM.gov notices and look up individual records. | Requires your own SAM.gov API key. Searches cover notices only. |
| Read a solicitation | [bid-deadline-check](https://github.com/itcustomsolution/bid-deadline-check) | Extract dates, limits, forms and requirements from local text and PDFs. | Confirm every requirement against the original documents before submitting. |
| Review an automated action | [approval-gate-mcp](https://github.com/itcustomsolution/approval-gate-mcp) | Bind an expiring, single-use approval to a specific action. | The executing system must enforce the decision. |
| Hand work to a colleague | [task-handoff-check](https://github.com/itcustomsolution/task-handoff-check) | Check the owner, next step, blockers and references to completion evidence in a JSON record. | Confirm the evidence is available and the owner can act. |
| Verify a delivery | [delivery-evidence-check](https://github.com/itcustomsolution/delivery-evidence-check) | Compare local files against a SHA-256 manifest. | Keep the manifest in a trusted location and separately verify who provided the files. |
| Prepare for a bid or registration | [govcon-smallbiz-toolkit](https://github.com/itcustomsolution/govcon-smallbiz-toolkit) | Use three checklists as written guides or agent skills. | A qualified reviewer should check legal and compliance questions. |

## Release references

These versions were checked on **23 December 2026**. Check the repository and registry for current versions, setup instructions and limitations.

| Project | Published evidence | Runtime / license |
| --- | --- | --- |
| approval-gate-mcp | [GitHub v0.4.1](https://github.com/itcustomsolution/approval-gate-mcp/releases/tag/v0.4.1) · [npm 0.4.1](https://www.npmjs.com/package/@itcustomsolution/approval-gate-mcp/v/0.4.1) | Node.js 22+ · [MIT](https://github.com/itcustomsolution/approval-gate-mcp/blob/master/LICENSE) |
| sam-gov-mcp | [GitHub v0.2.1](https://github.com/itcustomsolution/sam-gov-mcp/releases/tag/v0.2.1) · [npm 0.2.1](https://www.npmjs.com/package/@itcustomsolution/sam-gov-mcp/v/0.2.1) | Node.js 22+ · [MIT](https://github.com/itcustomsolution/sam-gov-mcp/blob/main/LICENSE) |
| task-handoff-check | [GitHub v0.1.3](https://github.com/itcustomsolution/task-handoff-check/releases/tag/v0.1.3) · [PyPI 0.1.3](https://pypi.org/project/task-handoff-check/0.1.3/) | Python 3.10+ · [MIT](https://github.com/itcustomsolution/task-handoff-check/blob/main/LICENSE) |
| delivery-evidence-check | [GitHub v0.2.2](https://github.com/itcustomsolution/delivery-evidence-check/releases/tag/v0.2.2) · [PyPI 0.2.2](https://pypi.org/project/delivery-evidence-check/0.2.2/) | Python 3.10+ · [MIT](https://github.com/itcustomsolution/delivery-evidence-check/blob/main/LICENSE) |
| bid-deadline-check | [GitHub v0.2.2](https://github.com/itcustomsolution/bid-deadline-check/releases/tag/v0.2.2) · [PyPI 0.2.2](https://pypi.org/project/bid-deadline-check/0.2.2/) | Python 3.10+ · [MIT](https://github.com/itcustomsolution/bid-deadline-check/blob/main/LICENSE) |
| govcon-smallbiz-toolkit | [Source checklists and packaging checks](https://github.com/itcustomsolution/govcon-smallbiz-toolkit). No tagged release at this date | Markdown and Python for packaging checks · [MIT](https://github.com/itcustomsolution/govcon-smallbiz-toolkit/blob/master/LICENSE) |

## Services and products

[Winrove™](https://winrove.com/) helps government contractors organize opportunities, proposal requirements and delivery records. [OpsTicket™](https://tryopsticket.com/) gives IT candidates a place to practice support tasks and hiring teams a way to review their work.

For a slow handoff, start with an [IT workflow review](https://itcustomsolution.com/practices/consulting). For a government opportunity, explore [pursuit and teaming](https://itcustomsolution.com/practices/bid-pursuit-teaming).

[Contact IT Custom Solution LLC](https://itcustomsolution.com/contact) with the task, who uses the system and when you need it. Keep confidential documents out of the initial message.

## Contribute

Start with the relevant repository's setup, tests and contribution guidance. Use small, reproducible examples with synthetic data. See our [contribution guide](https://github.com/itcustomsolution/.github/blob/main/CONTRIBUTING.md) and [security reporting policy](https://github.com/itcustomsolution/.github/blob/main/SECURITY.md). Keep credentials, customer information and private bid material out of public issues and pull requests.
