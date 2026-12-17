# Contributing

Follow the [ANS contribution guide](https://github.com/agentnameservice/.github/blob/main/CONTRIBUTING.md)
and [governance](https://github.com/agentnameservice/governance/blob/main/GOVERNANCE.md).
They define DCO sign-off, pull request review, issue references, and disclosure
of AI assistance.

The [Code of Conduct](CODE_OF_CONDUCT.md) applies to all participation.
Report vulnerabilities privately using [SECURITY.md](SECURITY.md).
The repository's [Maintainers](MAINTAINERS.md) handle reviews and releases.

## Licensing

Contributions to this repository are licensed under the
[Apache License, Version 2.0](LICENSE). Preserve existing copyright and
third-party license notices.

## Specification changes

When changing normative requirements, update the affected JSON Schemas in
Appendix A or Appendix B of [TRUST_INDEX_SPEC.md](TRUST_INDEX_SPEC.md) and any
examples that depend on them in the same pull request.

## Spec and Schema Versions

`TRUST_INDEX_SPEC.md` carries two independent version numbers, stated in its
header: the spec version and the Trust Manifest schema version it defines.
The header and [README.md](README.md) state the current numbers.

The schema version tracks the format of the documents that Appendix A and
Appendix B define. It changes only when a change makes a document valid or
invalid, judged by the document alone. A change to how a Trust Index
evaluates, scores, caches, or reports on valid documents does not change the
schema version, even when that change adds or changes a MUST.

When proposing a change, say in the pull request description which class you
believe it belongs to:

- **Editorial** (wording, examples, clarification that does not change a
  conformance requirement): neither version changes.
- **Spec revision** (a new SHOULD/MAY, a new signal, added prose, or a new or
  changed MUST on Trust Index behavior that leaves the set of valid documents
  unchanged): the spec version changes. The schema version does not.
- **Schema change** (a field added, renamed, or removed in Appendix A or
  Appendix B, or a new or changed MUST that makes a document valid or
  invalid): both versions change. Note the migration path for existing
  manifests in the pull request. Section 3.4 defines the
  current/deprecated/rejected lifecycle that governs how signal schema
  versions retire.

Do not change the version numbers in a feature pull request. This includes
the spec header, [README.md](README.md), and the `$id` and `manifestVersion`
values in Appendix A. Maintainers set the numbers in a release pull request
that collects the merged changes and their classes. This keeps parallel pull
requests from claiming the same version.
