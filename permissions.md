# Permissions policy

This document describes the permissions that members of the collective have
across several services.

Whether to grant permissions is determined by optimizing for the following
conflicting requirements:

* Limiting access to reduce risk
* Increasing access to improve the bus factor
* Enabling persons to move forward without undue delay

This document is developed by the unified collective core team.

## Table of contents

* [GitHub](#github)
  * [GitHub organization](#github-organization)
  * [GitHub teams](#github-teams)
* [npm](#npm)
  * [npm organization](#npm-organization)
  * [npm teams](#npm-teams)
* [OpenCollective](#opencollective)
* [Twitter](#twitter)
* [Domains](#domains)
* [Email](#email)
* [License](#license)

## GitHub

[GitHub][] permissions are automated in [`github-tools`][gh-tools].

Members are required to have a GitHub account.

### GitHub organization

Maintainers of the collective core team are [**owners**][gh-org-perms] of all
GitHub organizations.

Maintainers of the collective moderation team are [**members**][gh-org-perms] of
all GitHub organizations.

Members of an organization team are [**members**][gh-org-perms] of their
respective GitHub organization.

### GitHub teams

The GitHub organization consists of GitHub teams:

* `members`
  — includes members; maintained by the lead; [**triage**][gh-repo-perms]
  permissions
* `contributors`
  — includes contributors; maintained by the lead; [**triage**][gh-repo-perms]
  permissions
* `maintainers`
  — includes maintainers; maintained by the lead; [**write**][gh-repo-perms]
  permissions
* `mergers`
  — includes mergers; maintained by the lead; [**write**][gh-repo-perms]
  permissions
* `releasers`
  — includes releasers; maintained by the lead; [**maintain**][gh-repo-perms]
  permissions
* `core`
  — includes collective core team maintainers; maintained by the lead;
  [**admin**][gh-repo-perms] permissions
* `moderators`
  — includes collective moderation team maintainers; maintained by the lead;
  [**admin**][gh-repo-perms] permissions

Maintainers of collective teams may not use their administrative permissions,
except when explicitly allowed by collective governance documentation, or when
edge-cases occur that are not yet covered by collective governance
documentation.

## npm

[npm][] permissions are automated in [`npm-tools`][npm-tools].

Releasers are required to have an npm account.
Members without a known npm account are disregarded in this section.

### npm organization

The lead of an organization team is an [**owner**][npm-org-perms] of their
respective npm organization.

Maintainers of the collective core team are [**admins**][npm-org-perms] of all
npm organizations.

Maintainers of an organization team are [**members**][npm-org-perms] of their
respective npm organization.

### npm teams

The npm organization consists of npm teams:

* `mergers`
  — includes mergers; [**read-only**][npm-repo-perms] permissions
* `releasers`
  — includes releasers; [**read-write**][npm-repo-perms] permissions

## OpenCollective

The `unified` collective on [OpenCollective][] is governed by the collective.

Maintainers of the collective core team are **admins** of the Collective.
Maintainers of the collective moderation team are **core contributors** of the
Collective.

Maintainers of collective teams are required to be listed on OpenCollective.

## Twitter

The [`unifiedjs`](https://twitter.com/unifiedjs) account on [Twitter][] is
governed by the collective.
It is owned by [**@wooorm**][wooorm] and [**@johno**][johno].

## Domains

The [`unifiedjs.com`](https://unifiedjs.com),
[`mdxjs.com`](https://mdxjs.com), and
[`mdxjs.org`](https://mdxjs.org)
domains are governed by the collective.
They are registered by [**@wooorm**][wooorm].

## Email

Email is provided by [Mailgun][] and [**@wooorm**][wooorm] has access to it.
The reason for this is financial in nature: it is free of charge.

This provides us with collective email addresses that forward to actual email
addresses, and functionality to send from an actual email client (such as Gmail)
as a collective email address.

Maintainers of collective teams have personal addresses:

* `titus@unifiedjs.com` — [**@wooorm**][wooorm]
* `john@unifiedjs.com` — [**@johno**][johno]
* `christian@unifiedjs.com` — [**@ChristianMurphy**][christianmurphy]
* `merlijn@unifiedjs.com` — [**@Murderlon**][murderlon]
* `remco@unifiedjs.com` — [**@remcohaszing**][remcohaszing]
* `richard@unifiedjs.com` — [**@RichardLitt**][richardlitt]
* `olivia@unifiedjs.com` — [**@komaeda**][komaeda]

The following collective email addresses are in use:

* `contact@unifiedjs.com`
  — forwards to maintainers of the collective core team
* `security@unifiedjs.com`
  — forwards to maintainers of the collective core team
* `moderation@unifiedjs.com`
  — forwards to maintainers of the collective moderation team

Maintainers of collective teams are required to read emails sent to them and,
when needed, to respond.

For reference, the steps to set up an email address:

* on [Mailgun][], switch to the EU region
* under **Receiving**, forward the new address to the person’s actual address,
  if needed, also add that to the relevant collective addresses (`contact`,
  `moderation`, `security`)
* under **Domain settings** → **SMTP credentials**, add a user for the new
  address, privately share the password

The person then adds the address in Gmail, under **Accounts and import** →
**Send mail as**, with server `smtp.eu.mailgun.org`, port `587` (TLS), and the
whole new address as username.

To remove an address, undo the steps in Mailgun.

## License

This work is licensed under a
[Creative Commons Attribution 4.0 International License][license].

<!-- definitions -->

[christianmurphy]: https://github.com/ChristianMurphy

[gh-org-perms]: https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/roles-in-an-organization

[gh-repo-perms]: https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization#permissions-for-each-role

[gh-tools]: https://github.com/unifiedjs/github-tools

[github]: https://github.com

[johno]: https://github.com/johno

[komaeda]: https://github.com/komaeda

[license]: https://creativecommons.org/licenses/by/4.0/

[mailgun]: https://www.mailgun.com

[murderlon]: https://github.com/Murderlon

[npm]: https://www.npmjs.com

[npm-org-perms]: https://docs.npmjs.com/org-roles-and-permissions

[npm-repo-perms]: https://docs.npmjs.com/cli/access

[npm-tools]: https://github.com/unifiedjs/npm-tools

[opencollective]: https://opencollective.com

[remcohaszing]: https://github.com/remcohaszing

[richardlitt]: https://github.com/RichardLitt

[twitter]: https://twitter.com

[wooorm]: https://github.com/wooorm
