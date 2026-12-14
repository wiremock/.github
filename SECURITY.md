# Reporting security issues

We're extremely grateful to security researchers and users
who report vulnerabilities to WireMock and its ecosystem.
All reports are thoroughly investigated by maintainers of respective repositories.

## When to report issues?

- You think you discovered a potential security vulnerability in WireMock or its components
- You are unsure how a publicly announced vulnerability in an upstream project affects WireMock,
  and you suspect users might be impacted.
- You think you discovered a new vulnerability in another project that WireMock depends on.
  If so, make sure to report the issue to that project too by following their guidelines

Note that security hardening enhancements are not considered vulnerabilities,
and the common Request for Enhancement issue report should be used.

## Threat model and scope

WireMock is a tool for development and testing. Before reporting, please read
this section: reports about behaviour outside this threat model will be closed
as "not a vulnerability", though we may still fix them as ordinary bugs.

### What WireMock assumes

- **Everyone who can send requests to a WireMock instance is trusted.**
  This covers the admin API (`/__admin/*`) and the stubbed endpoints.
  In practice those clients are the system under test, test code, and the
  developers or CI pipelines that run them.
- **Whoever supplies the configuration is trusted.** This includes
  command-line options, Java configuration, mapping and `__files` content,
  extensions, and templates in stub definitions.
- **WireMock is not meant to be exposed to untrusted networks.** It is not
  hardened against hostile clients. Run it on localhost, inside a test
  container or network, or behind your own access controls.

By default the admin API has no authentication. Anyone who can reach it can
already reconfigure WireMock, read the requests it has recorded, or stop it
completely (`POST /__admin/shutdown`). A report only describes a vulnerability
if it lets someone do something that this level of access does not already
allow.

### Not considered vulnerabilities

- Denial of service against WireMock itself: crashes, hangs, unhandled
  exceptions, or excessive CPU, memory, disk or thread use caused by requests
  sent to WireMock, however they are crafted.
- Anything that needs access to the admin API when no admin authentication is
  configured, such as creating stubs, reading the request journal, or
  changing settings.
- Anything that needs control of trusted configuration: mapping files,
  `__files`, extensions, startup options, or the content of response templates
  written by the stub author.
- Problems that only occur when WireMock is used against this guidance, for
  example exposed to the public internet without access controls.
- Missing hardening that does not, on its own, let anyone cross a trust
  boundary (for example missing security headers, or verbose error messages
  sent to clients that are already trusted). Please raise these as
  enhancement requests.

### Still in scope, please report privately

- **Getting round a security control that WireMock provides.** For example:
  bypassing admin API authentication or the HTTPS requirement when they are
  enabled, or getting round proxy and webhook target restrictions such as
  allow/deny rules for network addresses.
- **Untrusted data affecting the host or other systems.** This means data
  WireMock is expected to handle without fully trusting it, such as content
  received from a proxied or recorded upstream service, or values in incoming
  requests used by templates. Examples: remote code execution, reading or
  writing files outside the configured root directory, or server-side request
  forgery outside the configured restrictions.
- **Leaking secrets** that WireMock holds, such as credentials, keystore
  contents or environment and system properties that are not exposed on
  purpose, to a party not entitled to them.
- **Vulnerabilities in dependencies** that WireMock actually reaches in a way
  that matches one of the points above.

If you are unsure whether something is in scope, report it privately anyway
and explain which trust boundary you believe it crosses.

## How to report an issue?

Most of WireMock repositories use the _GitHub Security Advisory_ engine
under the _Security_ tab for issue reporting.
Use it to submit the vulnerability reports,
and only maintainers will be able to see and triage your reports.
They will contact you to negotiate the disclosure time and the next steps.

If you cannot use the GitHub reporting flow or if you didn't get a response within one week,
you can also email the private `conduct@wiremock.org` list with the security details and the details expected for the bug reports.
It is not the main intent of this channel, but the security issues will be routed too.

For upstream projects and WireMock components with their own vulnerability reporting and disclosure process,
please follow those processes.

## Public Disclosure Timing

A public disclosure date is negotiated by WireMock maintainers and the bug submitter.
We prefer to fully disclose the bug as soon as possible once a user mitigation is available in WireMock and in downstream projects and distributions.
Note that it might take some time to coordinate releases and announcements 
even after the fix is available.
The WireMock maintainers will coordinate that.

The timeframe for disclosure is from immediate (especially if it's already publicly known) to a few months.
We intend to release fixes no later than 3 months according to the current independent security research practices.
We urge reporters to not disclose issues in public channels and social media before that.

## Acknowledgements

This guide is inspired by the
[Jenkins Security Policy](https://jenkins.io/security),
[Kubernetes Security and Disclosure Information Guide](https://kubernetes.io/docs/reference/issues-security/security/),
and the [InnerSource pattern on security](https://github.com/InnerSourceCommons/InnerSourcePatterns/blob/main/patterns/1-initial/balancing-openness-and-security.md).

