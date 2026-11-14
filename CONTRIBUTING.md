# Contributing

This specification is developed under the [Community Specification License 1.0](https://github.com/CommunitySpecification/1.0/blob/main/01-community-specification-license-v1.md).
Contributions follow the [Contribution Policy](https://github.com/CommunitySpecification/1.0/blob/main/06-contributing.md) and the
[Governance Policy](https://github.com/CommunitySpecification/1.0/blob/main/05-governance.md).

Maintainer and Editor: Michael Muré ([@MichaelMure](https://github.com/MichaelMure)).

## Signing the Contributor License Agreement

Before your first contribution, open a separate pull request adding your GitHub ID to
[`.clabot`](.clabot). By doing so, you agree to the
[Contributor License Agreement](https://github.com/CommunitySpecification/1.0/blob/main/00-contributor-license-agreement.md). If you contribute on behalf of
your employer, make sure you are authorized to bind it.

A bot checks every pull request and blocks it until all its authors are listed in `.clabot`.

## Design rules

This section guides those who write or change the specification. **It is not part of the
specification**: clients follow the specification documents, and nothing here adds a
requirement to them.

These rules were set with the shared rules of [values.md](values.md), in
[#10](https://github.com/git-bug/spec/pull/10). Every part of the specification follows them,
and a change to it is checked against them.

| #      | Rule                                                                                                                                  | In practice                                                                                                                 |
|--------|---------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **R1** | **Every client reaches the same verdict.** A client that accepts what another rejects ends up with a different history.               | Exact rules, checked on raw bytes rather than left to a library; frozen Unicode-dependent lists.                            |
| **R2** | **One spelling, one meaning.** No JSON library's quirks, Go's included, become part of the format.                                    | `null` carries no meaning of its own; case-sensitive names; limits every language handles (2⁵³, depth 64).                  |
| **R3** | **Required unless the data shows otherwise.** A member is optional only when released `git-bug` data omits it or writes it as `null`. | A missing payload is an error, never a silent zero.                                                                         |
| **R4** | **Released data stays readable.**                                                                                                     | Optional legacy members, `null` read as absent, tolerance for entities already held.                                        |
| **R5** | **Strict at intake, tolerant on what you hold.** History only grows, so rejecting something already held is permanent.                | Merge rejects; reading skips an invalid operation.                                                                          |
| **R6** | **Unknown is not invalid.**                                                                                                           | Unknown types, members, `clear` names and `times` keys are kept or ignored, never rejected.                                 |
| **R7** | **Displayed text can't break or hide the UI around it.**                                                                              | No control characters, no line breaks in single-line text, no overrides, no unclosed isolates, no blank titles or labels.   |
| **R8** | **Anything a client fetches by itself is safe to fetch.**                                                                             | The HTTPS URL grammar and the fetching rules.                                                                               |

R3 and R4 constrain what `git-bug` has released: the bug and identity formats as `git-bug`
v0.12.0 writes them. R4 covers what well-behaved clients and users produce: the text and URL
rules may reject data that v0.12.0 accepted, such as an unpaired isolate in a title or a
non-HTTPS avatar URL. The config, the board, and the operation types and members added to
the bug since v0.12.0 are not released, and can still change.

### Conventions for new operations

- Members are required (R3), with one exception: in an operation that edits or moves
  something, a member may be optional, its absence leaving its value unchanged. A member
  added later to an existing operation type is optional, as R3 requires: the data released
  before it omits it.
- A value that can be empty, such as a reference that can be cleared, is written `""`, never
  `null` (R2).
- An operation names what it acts on by the ID of the operation that created it, as for a
  comment, a column or an item.
- Text has a maximum length ([values.md §8](values.md#8-length)).
- An edit without any member is invalid. One whose members are all unknown to the reader is
  valid, and does nothing for it (R6).
- A member added to an existing operation type is optional, and the operation keeps its
  meaning without it ([dag-entity.md §6.5](dag-entity.md#65-unknown-members)). A client that
  knows the member judges it like any other. A writer writes only the members that the
  specification defines, so that one defined later holds only values written for it: data
  of its own goes in `metadata`.
