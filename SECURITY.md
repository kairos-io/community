# Security Policy

## Reporting a Vulnerability

Kairos supports responsible disclosure and endeavors to resolve security issues in a reasonable timeframe.

Kairos is a community-driven project and does not run a bug bounty. We credit reporters, and we fix issues as fast as we can. A patch is welcome once a fix has been coordinated with the Security Response Team.

Do not open a public issue or pull request for a security problem. Report it privately, for any Kairos subproject:

- Open a [GitHub Security Draft Advisory on kairos-io/kairos](https://github.com/kairos-io/kairos/security/advisories/new), and name the affected subproject.
- If you do not have a GitHub account, email members@kairos.io.

The supported versions and release cadence are in the [Kairos security policy](https://github.com/kairos-io/kairos/blob/master/SECURITY.md).

<!-- TODO(maintainers): this file and kairos-io/kairos SECURITY.md named different email contacts (security@kairos.io here, members@kairos.io there). This draft uses members@kairos.io, the contact in kairos-io/kairos SECURITY.md and security-insights.yml. Confirm the address, and align provider-kubernetes SECURITY.md, which also names security@kairos.io. -->

## Security Response Team

The Security Response Team is a [function team](/GOVERNANCE.md#function-teams). Its members are assigned, onboarded and removed as described there. For now the team is the Administrators.

Mauro Morales is in charge of the team: he makes sure that every report is acknowledged and has an owner. The person in charge does not have to be the one who fixes the problem or makes the decisions.

| Name | GitHub ID | Affiliation |
|---|---|---|
| Ettore Di Giacinto | [@mudler](https://github.com/mudler) | Spectro Cloud |
| Dimitris Karakasilis | [@jimmykarily](https://github.com/jimmykarily) | Spectro Cloud |
| Itxaka Serrano Garcia | [@itxaka](https://github.com/itxaka) | Spectro Cloud |
| Mauro Morales | [@mauromorales](https://github.com/mauromorales) | Spectro Cloud |

The team:

- reads the private security advisories of kairos-io/kairos and the members@kairos.io mailbox,
- triages each report and decides its severity,
- coordinates the fix with the maintainers of the affected subproject,
- publishes the advisory and requests a CVE when one is needed,
- keeps the reporter informed from the first reply to the disclosure.

## How a Report Is Handled

1. **Acknowledge.** A team member replies to the reporter within 3 working days. The person in charge makes sure that this happens and that the report has an owner.
2. **Triage.** The owner confirms the problem, finds the affected subprojects and versions, and rates the severity with [CVSS](https://www.first.org/cvss/). A report that is not a vulnerability is closed with an explanation to the reporter.
3. **Fix.** The owner works with the maintainers of the affected subproject on a fix in a private fork of the advisory, so that the fix is not public before the release.
4. **Release and disclose.** The fix ships in a release. The team then publishes the GitHub security advisory, with a CVE where one applies, and credits the reporter unless they ask not to be named. The target is to disclose within 90 days of the report, or earlier if the problem is already public or being exploited.

## Escalation

- If a reporter has no reply within 3 working days, they can write to the maintainers at cncf-kairos-maintainers@lists.cncf.io.
- If the owner of a report cannot continue, another team member takes it over and tells the reporter.
- If the team cannot agree on the severity or on the fix, the maintainers decide as described in [Decision Making](/GOVERNANCE.md#decision-making), in a private channel.
- If a vulnerability is already exploited in the wild, the owner tells all maintainers at once, and the team can release and disclose without waiting for the usual schedule.
