# Changelog

All notable changes to this repository are documented here. The format is based
on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and
[Common Changelog](https://common-changelog.org/), and this repository adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Every release names the open-GUPZ version it was written against. See
[decisions.md D-29][d29].

## Unreleased

### Changed

- The loaded DocumentReference fixtures carry the document types, disciplines
  and readable titles that `pdfa.md` prescribes, and the two documents of
  XXX_Schulte that pointed at the Nictiz website now point at a Binary. AUTH-11
  and scenarios 1.1, 1.4, 2.1 and 2.5 identify the documents by the new codes.
  open-GUPZ [#105][i105].
- The token and query parameter asserts of DVA-01, SELF-DVA-01, SELF-DVA-02
  and SELF-DVA-04 use the extensions of the Conformancelab implementation guide
  0.4.0-beta: `Interoplab-CL-ext-mapper` with
  `Interoplab-CL-ext-mapper-argument` for the regex and `base64Decode`
  mappers, and `Interoplab-CL-ext-assert-type` `queryParameter` with
  `Interoplab-CL-ext-assert-type-argument` for a query parameter. An
  input-variable assert no longer carries a `direction`.
- `operation.accept` and `operation.contentType` name the FHIR MIME types
  `application/fhir+json` and `application/fhir+xml` instead of `json` and
  `xml`.
- The load set calls `$purge` as the FHIR type `operation`, without a
  `Content-Type`.
- The two Binary reads of scenario 1.4 no longer name a resource type, because
  they are made by url.

### Added

- Scenarios 1.1, 1.4 and 2.1 assert the document type, the discipline and the
  readable title.

### Fixed

- The description of AUTH-05 no longer contains `<token>`, which a markdown
  viewer drops as an HTML tag.

## [0.1.0-connectathon.1] - 2026-09-17

### Changed

- A refused token is now asserted on the status, the `WWW-Authenticate`
  challenge and the `OperationOutcome`, instead of only on the request having
  failed. open-GUPZ [#70][i70] closed and `security.md` settles all three.

### Added

- Five Test Sets with 39 TestScripts: the MHD document interface and the token
  and authentication behaviour, each from both sides of the interface, plus the
  script that provisions the fixtures.
- Documentation in `docs/`: test sets, requirement coverage, decisions, open
  points and authoring.
- `UPSTREAM.md` names what the PDF/A sets test against: the MedMij PDF/A
  information standard 3.0, its functional and technical design, and the FHIR
  package `nictiz.fhir.nl.stu3.zib2017` 2.3.2.
- Three hidden self test sets that check this repository's own asserts: whether
  the refusal asserts fire and react, whether the DocumentManifest asserts can
  be satisfied at all, and whether the token asserts of the Auth DVA set do
  both, including the pair that states a token was presented at all.
  The first two answer from stubs and need a caller; the third prescribes a
  token and runs as an Automated run on its own.

Tested against: open-GUPZ `0a273ae`.

[d29]: docs/decisions.md#d-29-semantic-versioning
[i70]: https://github.com/Gegevensuitwisseling-Paramedische-Zorg/open-GUPZ/issues/70
[i105]: https://github.com/Gegevensuitwisseling-Paramedische-Zorg/open-GUPZ/issues/105
