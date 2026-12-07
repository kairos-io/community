
## Project Governance

This document highlights the roles and responsibilities for the Kairos community members. It also outlines the requirements for anyone who is looking to take on leadership roles in the Kairos project. This document is loosely based on the [Kyverno Governance](https://main.kyverno.io/community/#project-governance).

Kairos adopts the [CNCF Code of Conduct](/CODE_OF_CONDUCT.md). It applies to every Kairos space listed under [Communication Channels](#communication-channels).

### Vendor Neutrality

Kairos is a vendor-neutral project of the Cloud Native Computing Foundation (CNCF). No company, including the companies that employ its maintainers, owns or directs the project.

- **Direction is set in public.** The [roadmap](https://github.com/orgs/kairos-io/projects/2), design discussions and decisions happen in public GitHub issues, pull requests, discussions and community meetings, so that anyone can take part and see why a decision was made.
- **Maintainers act for the project.** A maintainer votes and reviews in the interest of the project and its users, not of their employer. A maintainer with a conflict of interest on a decision says so, and may abstain.
- **Roles belong to people.** A role is held by a person, not by the company they work for. A role does not move to a colleague when a person changes jobs, and a company cannot appoint a maintainer.
- **Contributions are judged on their merit.** The same review rules apply to every contributor, whoever employs them.
- **No company gets a privileged position.** Commercial products and support built on Kairos are welcome. They do not give a company special rights over the roadmap, the name, the release process or the project infrastructure.
- **More than one organization.** The project works to have maintainers from more than one organization. [CONTRIBUTING_ORGANIZATIONS.md](/CONTRIBUTING_ORGANIZATIONS.md) lists the organizations that provide maintainers today.

### Project Roles

**Contributors**:

These are active contributors who have made multiple contributions to the project; by authoring PRs, commenting on issues and pull requests, or participating in community discussions on Slack, Matrix or GitHub Discussions.

**Approver**:

These are active contributors who have good experience and knowledge of the project. They are expected to proactively manage issues and pull requests without write access.

**Maintainer**:

They are approvers who have shown good technical judgement in feature design/development in the past. Maintainers have overall knowledge of the project and features in the project. They can read, clone, and push to the repository. They can also manage issues, pull requests, and some repository settings.

**Admin**:

These are persons who have full access to the project, including sensitive and destructive actions like managing security or deleting a repository. Admins can read, clone, and push to this repository. They can also manage issues, pull requests, and repository settings, including adding collaborators.

| Role         | Responsibilities                                                      | Requirements                                                                                  | Defined by                                                                                                                   |
| ------------ | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Contributors | Active contributor in the community. Reviewer of PRs                  | Made at least five contributions to the project and appointed by 2 approvers or maintainers.    | [CODEOWNERS](https://help.github.com/en/articles/about-code-owners), GitHub Org members.                                     |
| Approver     | Assist maintainers. Review and approve contributions.                     | Highly experienced and active reviewer + contributor to a subproject.                         | Maintainers & [CODEOWNERS](https://help.github.com/en/articles/about-code-owners).                                           |
| Maintainer   | Monitor project growth, set direction and priorities for a subproject. | Highly experienced and active reviewer + Voted in by Kairos maintainers. | Voted in by the Kairos maintainers, [CODEOWNERS](https://help.github.com/en/articles/about-code-owners) and repository owner. |

#### Contributors

Contributors are project members who are continuously active in the community. They can have issues and PRs assigned to them and remain active contributors to the community.

**Checklist before becoming a Project Member**

- Create pull requests for code changes
- Respond to reviews from maintainers on pull requests
- Attend community and project meetups
- Join the community channels listed under [Communication Channels](#communication-channels)
- Always tries to find ways to help
- Actively contributing to 1 or more subprojects

**Responsibilities & Privileges**

- Have an issue assigned to them
- Authoring PRs
- Open issues
- Close issues they opened themselves
- Submit reviews on pull requests

#### Approvers

Approvers are contributors who provide active review and feedback on the issues and PRs. While code review is focused on code quality and correctness, approval is focused on holistic acceptance of a contribution including backwards and forwards compatibility, adhering to API and flag conventions, subtle performance and correctness issues, and interactions with other parts of the system. Approvers are encouraged to be active participants in project meetings, chat rooms, and other discussion forums.

**Checklist before becoming an Approver**

- Consistently monitors project activities such as issues created and new PRs
- Has been active on the project for over two months
- Successfully reviewed project codebase for at least one month
- Has an in-depth understanding of the project's codebase
- Sponsored by at least two maintainers

**Responsibilities & Privileges**

- Understands the project goals and workflows defined by maintainers
- Creates new issues according to the project requirements
- Assigns issues to contributors
- Responds to new PRs and issues by asking clarifying questions
- Organizes the backlog by applying labels, milestones, assignees, and projects
- Is readily available to review and approve PRs by making meaningful suggestions
- Applies code of conduct to edit and delete any inappropriate comments on commits, pull requests, and issues

#### Maintainers

[Maintainers](https://docs.github.com/en/organizations/managing-access-to-your-organizations-repositories/repository-roles-for-an-organization#repository-access-for-each-permission-level) are the technical authority for a subproject. They must have demonstrated both good judgement and responsibility towards the health of the subproject. Maintainers must set technical direction and make or approve design decisions for their subproject, either directly or through delegation of these responsibilities.

**Checklist before becoming a Maintainer:**

- Proficient in GitHub, YAML, Markdown, and Git
- Exhibits strong attention to detail when reviewing commits and provides generous guidance and feedback
- Helps others achieve their goals with open-source and community contributions
- Understands the workflow of the Issues and Pull Requests
- Makes consistent contributions to the Kairos project
- Consistently initiates and participates in [Kairos discussions](https://matrix.to/#/#kairos-io:matrix.org)
- Has knowledge and interest that aligns with the overall project goals, specifications, and design principles of the Kairos project
- Makes contributions that are considered notable
- Demonstrates ability to help troubleshoot and resolve user issues
- Demonstrated an equivalent mastery of Kairos

**Responsibilities & Privileges**

The following responsibilities apply to the subproject for which one would be an owner.

- Tracks and ensures adequate health of the modules and subprojects they are in charge of
- Ensures adequate test coverage to confidently release new features and fixes
- Ensures that tests are passing reliably (i.e. not flaky) and are fixed when they fail
- Mentors and guides approvers, reviewers, and contributors
- Actively participates in the processes for discussion and decision-making in the project
- Merges Pull Requests and helps prepare releases
- Makes and approves technical design decisions for the subproject
- Helps define milestones and releases
- Decides on when PRs are merged to control the release scope
- Works with other maintainers to maintain the project's overall health and success holistically

#### Mapping Project Roles to GitHub Roles

The roles used in this document are custom roles mapped according to the [GitHub roles and responsibilities](https://docs.github.com/en/organizations/managing-access-to-your-organizations-repositories/repository-roles-for-an-organization).

| Project Role   | GitHub Role    |
| -------------- | -------------- |
| Contributor    | Triage         |
| Approver       | Write          |
| Maintainer     | Maintain       |
| Administrator  | Admin          |

### Onboarding Guidance

A new Approver, Maintainer, or Administrator joins through nomination and a vote. Nobody self-applies for a role.

1. **Nomination.** An existing Maintainer or Administrator nominates the candidate, against the checklist for the role in the table above.
2. **Vote.** The current Maintainers vote on the nomination. This is the same vote the role table above already requires for a new Maintainer ("Voted in by the Kairos maintainers").
3. **Access grant.** Once voted in, an Administrator grants the GitHub role from the [role mapping table](#mapping-project-roles-to-github-roles) above.
4. **Mentoring.** An existing Maintainer mentors the new member for their first weeks. The mentor answers questions on process and on project conventions.

### Off-boarding Guidance

If any of the above roles hasn't contributed in any phase (including, but not limited to: code changes, doc updates, issue discussions) in 3 months, the administrator needs to inform the member, remove their roles and GitHub permissions, and move them to emeritus status (see Emeritus Status below).

### Emeritus Status

A Maintainer or Approver who steps back, or who is off-boarded under the rule above, moves to emeritus status. Emeritus status is not removal from the project record.

- **What it means.** GitHub access is removed. The person stays listed as a past Maintainer, in the "Previous maintainers" table of [MAINTAINERS.md](/MAINTAINERS.md).
- **How the transition happens.** The administrator who applies the Off-boarding Guidance above adds the outgoing Maintainer to the "Previous maintainers" table, with their role and affiliation at the time they stepped back.
- **Path back.** An emeritus Maintainer returns to active status through the same nomination and vote as a new Maintainer, informed by their prior history with the project.

Kairos already has emeritus examples: Jacob Payne and Oz Tiram, both listed under [Previous maintainers](https://github.com/kairos-io/community/blob/main/MAINTAINERS.md#previous-maintainers) in MAINTAINERS.md. The current Maintainer list also shows a cross-company addition: William Rizzo, from Mirantis, joining a team otherwise from Spectro Cloud.

### Maintainer Affiliations

Each maintainer's affiliation is listed in [MAINTAINERS.md](/MAINTAINERS.md), and in [CONTRIBUTING_ORGANIZATIONS.md](/CONTRIBUTING_ORGANIZATIONS.md) for the organization.

- **Update within 30 days.** A maintainer whose employer changes, or who becomes independent, opens a pull request that updates their affiliation within 30 days of the change.
- **The role stays with the person.** A change of employer does not end a maintainer role. If the maintainer can no longer give the project time, they step back to emeritus status as described in [Emeritus Status](#emeritus-status).
- **Yearly check.** Once a year, and before any CNCF maturity application, an Administrator asks every maintainer to confirm their affiliation, and fixes any entry that is out of date. A correction is recorded in the pull request that makes it.

### Decision Making

Kairos makes decisions in public, by consensus where possible and by a vote of the maintainers where needed. A decision that involves a security report, a Code of Conduct report or another person's private information is made in a private channel, and the outcome is made public when it is safe to do so.

#### Lazy consensus

Most decisions are made by lazy consensus. A proposal is made in a public issue, pull request or discussion. If no maintainer objects within a reasonable time, the proposal is accepted.

- **Code and documentation.** A pull request is accepted when a maintainer or approver of the affected subproject approves it and its required checks pass. The author does not approve their own pull request.
- **Design.** A change that affects users, interfaces or more than one subproject starts as a GitHub issue or discussion, so that others can give their view before the work starts.
- **Disagreement.** If maintainers cannot agree, any maintainer can call a vote.

#### Votes

Maintainers vote with [GitVote](https://github.com/cncf/gitvote), the CNCF voting bot. Its configuration is [.gitvote.yml on kairos-io/kairos](https://github.com/kairos-io/kairos/blob/master/.gitvote.yml). A maintainer starts a vote with a command in a comment on an issue or pull request in kairos-io/kairos, and the members of the `maintainers` team vote by reacting to the bot's comment. GitVote is set up only on kairos-io/kairos. When the proposal is an issue or pull request on another repository, such as a governance change on kairos-io/community, the maintainer opens a companion issue on kairos-io/kairos that links the proposal, and the vote runs there.

| Decision | Command | Votes needed |
|---|---|---|
| Add a Maintainer or Administrator | `/vote-maintainer` | Every maintainer (100 percent) |
| Accept a new Contributor | `/vote-contributor` | A third of the maintainers and administrators (two people today) |
| Move a Maintainer to emeritus status for a reason other than the 3-month rule in [Off-boarding Guidance](#off-boarding-guidance) | `/vote` | Every maintainer |
| Add or remove a member of the Security Response Team or the Code of Conduct contacts (see [Function Teams](#function-teams)) | `/vote` | Every maintainer |
| Change this governance, the project goals or the project scope | `/vote` | Every maintainer |
| Request something from the CNCF that speaks for the whole project, such as a move to a new maturity level, a change to project assets, or funding | `/vote` | Every maintainer |
| Add or archive a subproject (see [Subprojects](#subprojects)) | `/vote` | Every maintainer |
| A disagreement that lazy consensus did not resolve | `/vote` | Every maintainer |

Rules for every vote:

- **How long.** A vote stays open for 4 weeks, and closes as soon as it passes.
- **Quorum.** The threshold counts all members of the `maintainers` team, not only those who vote. A vote that does not reach the threshold in 4 weeks fails.
- **A vote about a person.** With a threshold of every maintainer, a vote to remove a person against their wish cannot pass, because that person also counts. <!-- TODO(maintainers): add a GitVote profile for removals that does not need the vote of the person concerned. -->
- **One vote per person.** Each maintainer has one vote. An Administrator who is also a maintainer has one vote, not two.
- **Private matters.** A vote about a person (for example, a removal) or about a security matter is held on the private maintainers mailing list, with the same threshold, and only the outcome is published.
- **Record.** GitVote posts the result on the issue or pull request. For a private vote, the person who called it posts the outcome on kairos-io/community.

#### Changes to this governance

A change to this document, to [MAINTAINERS.md](/MAINTAINERS.md) or to [CONTRIBUTING_ORGANIZATIONS.md](/CONTRIBUTING_ORGANIZATIONS.md) is made by a pull request to [kairos-io/community](https://github.com/kairos-io/community). A change that only corrects facts (for example, an affiliation update or a broken link) needs one maintainer approval. A change to the rules themselves needs the vote in the table above. The pull request history of this repository is the record of how the governance has changed.

#### Requests to the CNCF

A request to the CNCF on behalf of the project, such as an application for a new maturity level, is prepared in public on [kairos-io/community](https://github.com/kairos-io/community), voted on as described above, and filed by a maintainer.

### Function Teams

A function team is a small group of maintainers, or other trusted contributors, who own one responsibility for the whole project. Kairos has these function teams:

| Team | Responsibility | Members |
|---|---|---|
| Administrators | GitHub organization settings, access grants and removals, project accounts | The maintainers marked Administrator in [MAINTAINERS.md](/MAINTAINERS.md). They are added by `/vote-maintainer`, as in [Votes](#votes) |
| Security Response Team | Receive, triage and fix vulnerability reports, and publish advisories. See [SECURITY.md](/SECURITY.md) | <!-- TODO(maintainers): name the members of the Security Response Team. --> _To be named by the maintainers._ |
| Code of Conduct contacts | Receive and handle Code of Conduct reports sent to conduct@kairos.io or to an Administrator on Matrix | <!-- TODO(maintainers): name the Code of Conduct contacts. --> The Administrators, until other contacts are named |

How a team member is assigned, onboarded and removed:

1. **Nomination.** A maintainer nominates a person in an issue on [kairos-io/community](https://github.com/kairos-io/community). A nomination for the Security Response Team or the Code of Conduct contacts can be made on the private maintainers mailing list, because it can involve private reports.
2. **Vote.** The maintainers vote as described in [Votes](#votes). Administrators are added as the Votes table says, and the steps below apply to the other teams.
3. **Onboarding.** An Administrator gives the new member the access the team needs (for example, the private security advisories or the team mailing alias). An existing team member walks them through open cases and the team's process.
4. **Record.** The team list in this section is updated by pull request.
5. **Removal.** A team member leaves the team when they ask to, when they are inactive for 3 months, or by a vote of the maintainers. An Administrator removes the access the same week, and the team list is updated by pull request.

Each team keeps at least two members, so that one absence does not stop the team's work. Where possible, the members come from more than one organization.

### Subprojects

A subproject is a repository in the [kairos-io](https://github.com/kairos-io) GitHub organization. The Kairos maintainers lead every subproject. A subproject follows this governance, the [Code of Conduct](/CODE_OF_CONDUCT.md) and the [contribution guide](/CONTRIBUTING.md), and its issues are tracked on [kairos-io/kairos](https://github.com/kairos-io/kairos/issues).

**Core**

| Subproject | Purpose |
|---|---|
| [kairos](https://github.com/kairos-io/kairos) | The OS: the shared SDK, the agent (install, upgrade and reset), immucore, kairos-init, AuroraBoot, the installer, the p2p provider, kcrypt and kcrypt-challenger, and the tests. Also the issue tracker for the whole organization |
| [hadron](https://github.com/kairos-io/hadron) | Hadron, the minimal base OS built from source with vanilla components |
| [hadron-layers](https://github.com/kairos-io/hadron-layers) | Extra software for Hadron, built from source and published as OCI images |
| [hadron-firmware](https://github.com/kairos-io/hadron-firmware) | Firmware releases for Hadron |
| [kairos-docs](https://github.com/kairos-io/kairos-docs) | The documentation published at [kairos.io](https://kairos.io) |

**Kubernetes and fleet management**

| Subproject | Purpose |
|---|---|
| [kairos-operator](https://github.com/kairos-io/kairos-operator) | Kubernetes operator for day-2 operations, upgrades and artifact builds on Kairos nodes |
| [provider-kubernetes](https://github.com/kairos-io/provider-kubernetes) | Kubernetes (kubeadm) provider for Kairos |
| [cluster-api-provider-kairos](https://github.com/kairos-io/cluster-api-provider-kairos) | Cluster API provider for Kairos |
| [cluster-api-provider-kairos-fleet](https://github.com/kairos-io/cluster-api-provider-kairos-fleet) | Cluster API infrastructure provider backed by Kairos Fleet (AuroraBoot) |
| [entangle](https://github.com/kairos-io/entangle) | Connects Kubernetes services across remote clusters, also behind NAT |
| [entangle-proxy](https://github.com/kairos-io/entangle-proxy) | Controls decentralized clusters remotely |
| [go-nodepair](https://github.com/kairos-io/go-nodepair) | Go library for remote node pairing |

**Boot, security and packaging**

| Subproject | Purpose |
|---|---|
| [go-ukify](https://github.com/kairos-io/go-ukify) | Go implementation of ukify, to build Unified Kernel Images |
| [tpm-helpers](https://github.com/kairos-io/tpm-helpers) | Go helpers for the TPM |
| [efi-key-enroller](https://github.com/kairos-io/efi-key-enroller) | UEFI application that enrolls Secure Boot keys |
| [netboot](https://github.com/kairos-io/netboot) | Packages and utilities for network booting |
| [ipxe-dhcp](https://github.com/kairos-io/ipxe-dhcp) | Generic iPXE ISO that boots from DHCP |
| [packages](https://github.com/kairos-io/packages) | Cross-distribution packages published as OCI images |
| [packages.kairos.io](https://github.com/kairos-io/packages.kairos.io) | Website to browse the packages |

**Tools, distributions and community**

| Subproject | Purpose |
|---|---|
| [kairos-lab](https://github.com/kairos-io/kairos-lab) | CLI for a first local Kairos experience |
| [homebrew-kairos](https://github.com/kairos-io/homebrew-kairos) | Homebrew tap for the Kairos CLI tools |
| [sengu](https://github.com/kairos-io/sengu) | Immutable distribution based on Kairos and Hadron, also for desktops and workstations |
| [github-runner](https://github.com/kairos-io/github-runner) | Image to run GitHub Actions runners locally |
| [skills](https://github.com/kairos-io/skills) | Tested procedures for contributors and coding agents |
| [security](https://github.com/kairos-io/security) | Dashboard of the security state of the Kairos repositories |
| [community](https://github.com/kairos-io/community) | This governance, the community files and the artwork |
| [devrel](https://github.com/kairos-io/devrel) | Developer relations, events and content planning |
| [design](https://github.com/kairos-io/design) | Design system for the Kairos websites and tools |
| [workshop-kubernetes-intro](https://github.com/kairos-io/workshop-kubernetes-intro) | Workshop: an immutable, image-based Kubernetes cluster with Kairos |
| [kairos-codex-pet](https://github.com/kairos-io/kairos-codex-pet) | The Kairos armadillo mascot as a Codex pet |

Archived repositories, and repositories that only hold organization settings or project metadata (`.github`, `.project`), are not subprojects. Neither is `actions`, which holds only a stub, nor are forks of upstream projects (`linuxkit`, `osutil`).

<!-- TODO(maintainers): confirm the subproject list, and decide whether to add a maturity status (for example stable, beta or experimental) to each subproject. -->

**Adding a subproject.** A maintainer proposes the new repository in an issue on [kairos-io/community](https://github.com/kairos-io/community), with its purpose and who will maintain it. The maintainers vote as described in [Votes](#votes). After the vote, an Administrator creates the repository, and the subproject is added to this list by pull request. A repository given to Kairos by another person or organization must use a license the CNCF accepts, and its contributors must have signed off their commits under the DCO.

**Archiving a subproject.** A subproject that is no longer maintained, or whose code moved into another subproject, is archived after a vote. Its README says where the work went, and it is removed from this list by pull request.

### Communication Channels

**Public channels**

| Channel | Purpose |
|---|---|
| [GitHub issues on kairos-io/kairos](https://github.com/kairos-io/kairos/issues) | Bug reports and feature requests for every subproject |
| [GitHub Discussions](https://github.com/kairos-io/kairos/discussions) | Questions, ideas and design discussions |
| [#kairos on the CNCF Slack](https://cloud-native.slack.com/archives/C0707M8UEU8) ([join](https://slack.cncf.io/)) | Chat with users and maintainers |
| [#kairos-io on Matrix](https://matrix.to/#/#kairos-io:matrix.org) | Chat with users and maintainers |
| [#kairos on Libera.Chat IRC](https://web.libera.chat/#kairos) | Chat with users and maintainers |
| [Community meetings calendar](https://zoom-lfx.platform.linuxfoundation.org/meetings/kairos?view=week) | Planning meetings, office hours and other community meetings, open to everyone |
| [Project Office Hours calendar](https://calendar.google.com/calendar/embed?src=c_6d65f26502a5a67c9570bb4c16b622e38d609430bce6ce7fc1d8064f2df09c11%40group.calendar.google.com&ctz=Europe%2FRome) | Google Calendar for the office hours, linked from the kairos-io/kairos README |
| [kairos.io blog](https://kairos.io/blog/) | Release notes, announcements and articles |

**Non-public channels**

These channels are private because they carry security reports, Code of Conduct reports or other people's private information. A decision made in one of them is published when it is safe to do so.

| Channel | Purpose | Who reads it |
|---|---|---|
| [GitHub private security advisories](https://github.com/kairos-io/kairos/security/advisories/new) | Vulnerability reports and the coordinated fix | Security Response Team |
| members@kairos.io | Vulnerability reports from reporters without a GitHub account, and other private contact with the maintainers | Maintainers |
| conduct@kairos.io | Code of Conduct reports | Code of Conduct contacts |
| Direct messages to an Administrator on Matrix | Code of Conduct reports, as the [Code of Conduct](/CODE_OF_CONDUCT.md) allows | The Administrator who receives it |
| cncf-kairos-maintainers@lists.cncf.io | Anyone can write to it, and only the maintainers read it. Private maintainer discussion, private votes, and contact with the CNCF | Maintainers |

<!-- TODO(maintainers): add any other non-public channel (for example a private chat channel for maintainers) with its purpose. -->
