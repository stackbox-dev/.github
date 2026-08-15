# Security Policy

**Please do not open a public issue for security problems.**

If you find a vulnerability in any `stackbox-dev` repository, report it privately:

- Email **security@stackbox.xyz**, or
- If you're unsure, message a **dev-lead** directly.

Include what you found, how to reproduce it, and the affected repo/branch. We'll
acknowledge the report and follow up with next steps.

Do not disclose the issue publicly until we've confirmed it's resolved.

## Internal reports

Nearly every repo here is private, so in practice the reporter is one of us. The
rule is the same: no public issue, no drive-by channel post — email
**security@stackbox.xyz** first, then follow up in the repo's own channel once
somebody has picked it up.

## Dependabot alerts

Dependabot alerts are the channel that actually produces findings on private
repos, so they are the ones worth having a process for. They're triaged by the
repo's **CODEOWNERS**, escalating to a **dev-lead** when the fix needs a decision
rather than a version bump.

An alert is not a public issue either — discuss it on the Dependabot PR or in the
alert thread, not in a tracker issue that quotes the advisory.

Two things routinely block a straight bump:

- **No fix in the major line you're on.** Common for transitive dependencies.
  Bump the parent that pulls it in, or record the exposure and move on — but
  don't dismiss the alert silently, a dismissed alert is invisible to the next
  person.
- **A deliberate pin.** Some repos hold a version back on purpose and say why in
  their `CLAUDE.md` or in the `ignore` list of `.github/dependabot.yml`. Read
  that before overriding it.

## Committed secrets

Secret scanning and push protection aren't available on our GitHub plan, so
nothing stops a credential at the push. If one lands: **rotate it first** —
assume it's burned the moment it reaches the remote — then scrub the history and
tell security@stackbox.xyz. Rewriting history without rotating is the common
mistake; it leaves the live credential valid and merely harder to find.
