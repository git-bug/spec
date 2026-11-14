# Specification: DAG entity format

This document is the formal specification for the generic data format used by all entities in
`git-bug` (bugs, pull-requests, etc.). It is intended for contributors and for authors of
third-party clients that read or write `git-bug` data.


## 1. Overview

An *entity* is a mutable, distributed data structure stored entirely inside a git repository
with no external database. Changes are represented as an ordered sequence of *operations*
grouped in *operation packs*. Each operation pack is embedded in a git commit; the commits form a
directed acyclic graph (DAG). Merging two diverged histories produces a merge commit with
an empty operation pack.

The final state of an entity (its *snapshot*) is derived by replaying all operations in a
deterministic order defined by Lamport logical clocks.


## 2. Git references

| Reference pattern                               | Meaning                |
|-------------------------------------------------|------------------------|
| `refs/<namespace>/<entity-id>`                  | Local entity           |
| `refs/remotes/<remote>/<namespace>/<entity-id>` | Remote-tracking entity |

`<namespace>` is a short plural noun chosen by each entity type (e.g. `bugs`).

`<entity-id>` is the 64-character lowercase hex SHA-256 ID of the entity (see [§7](#7-id-derivation)).

### 2.1 Singleton entities

An entity type may be a **singleton**: a repository holds at most one entity of that type.
A singleton is stored in a reference named after a fixed key chosen by the entity type,
instead of its ID:

| Reference pattern                         | Meaning                          |
|-------------------------------------------|----------------------------------|
| `refs/<namespace>/<key>`                  | Local singleton entity           |
| `refs/remotes/<remote>/<namespace>/<key>` | Remote-tracking singleton entity |

Its ID is still the ID of its first operation ([§7](#7-id-derivation)), but is not checked
against the reference name: the reference may hold any entity of that type. Any other
reference in the namespace is not an entity, and a reader ignores it.

Two singletons created independently have different root commits: they are different
entities under the same reference, and are never merged (see scenario 5 of
[§10](#10-merge-algorithm)).


## 3. Commit structure

Each commit in the entity's history points to a git tree with the following entries. All
entries whose value is a metadata label (clocks, version) point to the **empty blob**
(`e69de29bb2d1d6434b8b29ae775ad8c2e48c5391`); the information is encoded in the entry
name, not in the blob content. `git-bug` writes this blob with `git hash-object` on every
commit (equivalent to storing an empty byte sequence); git deduplicates it automatically so
only one copy ever exists in the repository. Because all metadata entries share the same
object, no additional data is transferred when pushing or fetching — any repository that
has ever stored a `git-bug` entity already has it.

| Tree entry name    | Object type  | Required                              | Meaning                                                                             |
|--------------------|--------------|---------------------------------------|-------------------------------------------------------------------------------------|
| `version-<N>`      | blob (empty) | always                                | Format version                                                                      |
| `ops`              | blob         | always                                | JSON-serialized operation pack (see [§5](#5-operation-pack-blob))                   |
| `edit-clock-<N>`   | blob (empty) | always                                | Lamport edit time                                                                   |
| `create-clock-<N>` | blob (empty) | first commit only                     | Lamport creation time                                                               |
| `extra/`           | tree         | when operations have file attachments | File blobs referenced by operations in this pack (see [§6.3](#63-file-attachments)) |

In these names, `<N>` is a positive integer written `[1-9][0-9]*`. An entry belongs to a row
by its name: `ops` and `extra/` as a whole, the others by the part before `<N>`. A reader
ignores an entry that belongs to no row.

The `version-<N>` entry encodes the format version number for this entity type. A reader
**must** check the version before attempting to decode the `ops` blob, and **must** return
a clear error if the version is unrecognized rather than attempting partial decoding.


## 4. DAG topology constraints

A reader **must** reject an entity that violates any of the following:

- The DAG has exactly one root commit (a commit with no parents).
- Non-root commits have at least one parent.
- Merge commits (more than one parent) carry zero operations in their `ops` blob.
- Every commit has exactly one `ops`, one `version-<N>` and one `edit-clock-<N>` entry
  ([§3](#3-commit-structure)).
- The first (root) commit has exactly one `create-clock-<N>` entry, and the other commits
  have none.
- Every version and clock entry is a regular file (mode `100644`) pointing to the empty
  blob, and its `<N>` is written as [§3](#3-commit-structure) defines.
- Every clock entry has an N of at most 2⁵³ − 1, the largest integer of
  [values.md §4](values.md#4-integers): a client records the clocks it witnesses in JSON,
  as in the `times` of an identity version.
- Every commit's edit-clock is strictly greater than every one of its parents' edit-clocks.
- For non-merge commits, the edit-clock **must not** exceed the parent's edit-clock by more
  than 1,000,000 (guard against clock-spam attacks). Merge commits are exempt from this
  limit to allow merging two diverged histories with a large clock gap between them.
  [§10](#10-merge-algorithm) bounds them, and the root, when a merge takes them in.


## 5. Operation pack blob

The `ops` blob is a JSON object with the following top-level fields:

```json
{
  "author": { "id": "<identity-id>" },
  "ops": [ <operation>, ... ]
}
```

| Field    | Type   | Required | Description                                                        |
|----------|--------|----------|--------------------------------------------------------------------|
| `author` | object | yes      | Identity stub: an object whose `id` is an identity ID              |
| `ops`    | array  | no       | Operations, in order; none if absent, as in a merge commit         |

The author's full data lives in the identity store (see the identity spec). The `id` here
is a reference into that store, in the format of [ids.md §1](ids.md#1-format).

A reader **must** reject a pack:

- whose blob breaks the rules of JSON documents ([values.md §2](values.md#2-json-documents));
- without an `author` object whose `id` is an ID ([ids.md §1](ids.md#1-format));
- whose author `id` doesn't resolve to an identity the client holds: signature
  verification ([§11](#11-signing)) needs its keys;
- whose `ops` holds an element other than an object whose `type` is an integer
  ([values.md §4](values.md#4-integers)), such as `null`.

Rejecting a pack rejects its entity, as [§4](#4-dag-topology-constraints) does. When
merging, the client keeps its own version of the entity ([§6](#6-operations)).

**All operations in a single pack share the same author.** A reader **must** reject a pack
where any operation's author differs from the pack-level author.

### 5.1 Pack ID

The pack's ID is the SHA-256 of the exact bytes written to the `ops` blob (see [§7](#7-id-derivation)).

### 5.2 Entity ID

The entity's ID is the operation ID (see [§6.2](#62-operation-id)) of the **first operation**
in its root commit's operation pack (see [§7](#7-id-derivation)).


## 6. Operations

Every operation is a JSON object. Its maps
([values.md §3](values.md#3-members-maps-and-null)) are `metadata`
([§6.1](#61-common-fields-present-in-every-operation)), `new_metadata`
([§6.6](#66-setmetadataoperation-generic-pattern)) and `times`, in the entities that have it.

An operation of a known type that doesn't follow the specification of its entity is
*invalid*: for example one without a required member, or with a value of the wrong type or
outside what its member allows. An operation of an unknown type follows
[§6.4](#64-unknown-operation-types), and a reader ignores the members it doesn't know
([§6.5](#65-unknown-members)).

A client judges an operation when it takes it in, not each time it reads it:

- **Merging** ([§10](#10-merge-algorithm)): a client **must** reject a remote entity when
  an operation it takes in, one in a commit it doesn't hold yet, is invalid. It rejects the
  remote entity as a whole: it keeps its own version of the entity and reports the remote
  one as invalid.
- **Writing**: a writer **must not** write an invalid operation. The operations already in
  the entity were judged when it took them in.
- **Reading** an entity it holds: a reader **must** skip an invalid operation, which then
  has no effect on the snapshot and is kept verbatim, and **must** reject the entity if its
  first operation is invalid, as the entity then has no state to start from.

An entity can hold an invalid operation that no merge rejected: one judged valid by earlier
rules, or one pushed to a repository directly. Rejecting the entity there would make it
unreadable for good, as its history only grows ([§10](#10-merge-algorithm)).

### 6.1 Common fields (present in every operation)

Every operation is a JSON object with the following fields:

| Field     | JSON key    | Type                   | Required | Description                                           |
|-----------|-------------|------------------------|----------|-------------------------------------------------------|
| Type      | `type`      | integer                | yes      | Operation type identifier; values are entity-specific |
| Timestamp | `timestamp` | integer                | yes      | Seconds since epoch, for display only; not 0          |
| Nonce     | `nonce`     | base64 string          | yes      | Random bytes (20–64 bytes) to ensure ID uniqueness    |
| Metadata  | `metadata`  | object (string→string) | no       | Arbitrary key/value pairs (bridge metadata, etc.)     |

The author of an operation is the one of its pack, and its ID is derived from its
serialized bytes (see [§7](#7-id-derivation)).

In `metadata`, each key is text and each value multi-line text (see
[values.md](values.md#5-text)). `nonce` is base64 ([values.md §10](values.md#10-base64)).

A reader **must** treat the `timestamp` value as informational only — it is not verified and
may be inaccurate.

### 6.2 Operation ID

The ID of an operation is the SHA-256 of the exact raw JSON bytes of that operation as they
appear in the `ops` array (see [§7](#7-id-derivation)).

### 6.3 File attachments

Operations that reference binary files (e.g. images in comments) store the git blob hashes
of those files directly in their own JSON fields (e.g. a `files` array). The operation's
content — such as a comment message — may reference a file by its blob hash or by the name
of its entry in the `extra/` subtree (e.g. a filename). All referenced blobs for a given
pack are collected in the `extra/` subtree so that a standard `git fetch` transfers them
automatically alongside the pack. The current implementation uses arbitrary names
(`file0`, `file1`, …) and references files by hash only.

A git hash is written in lowercase hex: 40 characters for SHA-1, 64 for SHA-256.

### 6.4 Unknown operation types

A conforming reader **must** accept and preserve operation objects whose `type` value is not
recognized. Unknown operations **must not** affect the snapshot state; they **must** be
retained verbatim if the entity is subsequently written back.

### 6.5 Unknown members

A member that a reader does not recognize never makes an operation of a known type invalid
by itself: the reader ignores it, and judges and applies the operation from the members it
knows. Such members stay part of the operation: its ID covers them
([§6.2](#62-operation-id)), and they are retained verbatim with the rest of the pack.

An operation type can therefore be given an optional member without a new format version.
For a reader that ignores the member, the operation **must** keep its meaning without it: a
reader that does not know why a bug was closed still reads that it was closed (see
[bug.md §5.4](bug.md#54-setstatusoperation-type-4)). A member without which the operation
cannot be understood belongs to a new operation type
([§6.4](#64-unknown-operation-types)).

A writer **must not** write, in an operation it creates, a member that the specification
does not define: data of its own goes in `metadata`
([§6.1](#61-common-fields-present-in-every-operation)). A member defined later then holds
only values written for it.

A client that knows the member judges it like any other: a value that breaks its
specification makes the operation invalid ([§6](#6-operations)). A client that predates the
member cannot judge it, and takes such an operation in. Only a writer that breaks the
specification writes one.

### 6.6 SetMetadataOperation (generic pattern)

`SetMetadataOperation` is a generic operation type defined in the DAG layer and usable by
any entity. Its concrete `type` integer is assigned by each entity (see the entity-specific
spec for the value).

It targets another operation by ID and annotates it with additional key/value metadata.
Metadata values set by this operation are immutable: a key set once cannot be overridden by
a later `SetMetadataOperation`.

| Field               | JSON key       | Type                   | Required |
|---------------------|----------------|------------------------|----------|
| (common fields)     | —              | —                      | yes      |
| Target operation ID | `target`       | operation ID           | yes      |
| Metadata to add     | `new_metadata` | object (string→string) | no       |

Without `new_metadata`, the operation adds no metadata. Its keys and values follow the
rules of `metadata` ([§6.1](#61-common-fields-present-in-every-operation)).

### 6.7 References to other entities

An operation may refer to another entity: a board item to a bug, a bug to the bug it is part
of. The reference is the full ID of the entity, in the format of
[ids.md §1](ids.md#1-format), together with its namespace when the operation may refer to
entities of several types.

The entity referred to may be absent from the repository: not fetched yet, never pushed by
its author, held by another repository, or of a type the client does not implement. A
reference is therefore **soft**:

- A reader **must** accept an operation whose reference does not resolve, and keeps the
  reference in the snapshot.
- A client shows such a reference as a placeholder, and resolves it once the entity is
  present.

The same holds for a reference to an identity, other than the author of a pack
([§5](#5-operation-pack-blob)).

The snapshot of an entity never depends on the entities it refers to: they are not read to
build it. What follows from several entities, such as the children of a bug or a cycle of
parents, is derived when reading, from the entities present, as each entity spec defines.
It is never stored, and no operation is written for it.


## 7. ID derivation

IDs are specified in [ids.md](ids.md). In summary, for this layer:

| What         | Input data                                                          |
|--------------|---------------------------------------------------------------------|
| Operation ID | Raw JSON bytes of the operation object as stored in the `ops` array |
| Pack ID      | Raw JSON bytes of the full `ops` blob                               |
| Entity ID    | Operation ID of the first operation in the root pack                |

A reader **must** reject an entity whose reference ID does not match the ID of the first
operation in its root pack (except for a singleton, see [§2.1](#21-singleton-entities)), or
in which two operations share the same ID.


## 8. Lamport clocks

`git-bug` uses [Lamport logical clocks](https://en.wikipedia.org/wiki/Lamport_timestamps) to
impose a causal order on entities across repositories.

Each entity type maintains two clocks:

| Clock          | Name pattern         | Meaning                                       |
|----------------|----------------------|-----------------------------------------------|
| Creation clock | `<namespace>-create` | Set once, on the entity's first commit        |
| Edit clock     | `<namespace>-edit`   | Incremented on every new commit to the entity |

Clock values are encoded as decimal integers in git tree entry names (e.g.
`create-clock-14`, `edit-clock-137`). The entries point to the empty blob; no data is
stored in blob content.

A client **must witness** the clock values of an entity it holds when it reads it, and of a
remote entity when a merge takes it in ([§10](#10-merge-algorithm)): a rejected entity
leaves the clocks unchanged. Witnessing means: if an observed value is greater than the
local clock, advance the local clock to that value. This ensures that new events created
after reading are causally ordered after the read events.


## 9. Operation ordering

The snapshot is built by replaying operations in the following deterministic order:

1. Collect all operation packs across the DAG.
2. Sort packs by `edit-clock` value, **ascending**.
3. For packs with equal edit-clock values (concurrent edits from different machines),
   break ties by **lexicographic order of the pack ID** (SHA-256 hex string, ascending).
   This ordering is arbitrary but stable and hard to manipulate.
4. Within each pack, operations retain their original array order.

The resulting total order uses clock values only — no DAG traversal is required to compute
it. This is safe because clock values are validated against the DAG topology on read
([§4](#4-dag-topology-constraints)): a child commit's clock is always strictly greater than
all its parents' clocks, so the clock ordering is guaranteed to be causally consistent with
the DAG. Concurrent packs (same clock value, different machines) have no causal relationship
by definition, so their relative order is arbitrary but must be stable.


## 10. Merge algorithm

When fetching entity updates from a remote, a client applies one of six scenarios. Before
scenarios 1, 4 and 6, it judges the operations it takes in ([§6](#6-operations)).

| Scenario             | Condition                                                  | Action                                |
|----------------------|------------------------------------------------------------|---------------------------------------|
| 1. New               | Entity does not exist locally                              | Copy the remote reference as-is       |
| 2. Identical         | Local and remote tips are the same commit                  | No action                             |
| 3. Local ahead       | Remote tip is an ancestor of local tip                     | No action                             |
| 4. Fast-forward      | Local tip is an ancestor of remote tip                     | Advance local reference to remote tip |
| 5. No common history | Local and remote have different root commits               | No action, report a conflict          |
| 6. Diverged          | Neither tip is an ancestor of the other (concurrent edits) | Create a merge commit                 |

**Clocks taken in**: a client **must** reject a remote entity whose merge takes in a root or
a merge commit with a creation or edit clock more than 1,000,000 above the client's clock
of the same kind.
[§4](#4-dag-topology-constraints) bounds the other commits by their parents, but not those:
without this rule, a single commit could push the clocks to their limit (2⁵³ − 1), and stop
every write that needs a later time. An entity rejected because the client's clock is far
behind the remote's is taken in by a later merge, once other entities raised the clock.

**Scenario 5 in detail**: joining two histories with different roots would give a DAG with
two roots, which [§4](#4-dag-topology-constraints) rejects. Both histories descend from
their single root, so they share a commit if and only if they share the root. For a regular
entity, different roots under the same reference only come from corrupted or forged data,
as the root determines the ID and so the reference. For a singleton
([§2.1](#21-singleton-entities)), they are expected: two singletons created independently.
The client changes nothing and reports the conflict; its resolution is left to the user.
Pushing fails as well, as the remote only accepts fast-forward updates.

Remote entities fetched via git land at `refs/remotes/<remote>/<namespace>/<id>` (or
`<key>` for a singleton). After merging, the result is stored at `refs/<namespace>/<id>`
(or `<key>`).

A client **must** merge the remote's identities ([identity.md](identity.md)) before the
entities that reference them, so that the authors of the remote's packs resolve.

**Scenario 6 in detail**: a new commit M is created with two parents (local tip and remote
tip). Its `ops` blob contains an empty operation array. The commit is attributed to the
local user performing the merge and is signed if the user has a signing key. Its
`edit-clock` is the next value from the local edit clock.

**Convergence**: the merge commit has both diverged tips as direct parents, so both become its ancestors.
When any other repo syncs later, the fast-forward check (scenario 4) finds that its tip is
already an ancestor of the merge commit and advances to it without creating another merge commit. In a ring
of repos syncing in a cycle, each round of pulls can only reduce the number of unresolved
divergences; eventually all repos fast-forward to the same tip. The DAG grows monotonically
(`git-bug` only accepts fast-forward pushes), so a merged state can never be overwritten.

## 11. Signing

If the author of an operation pack has one or more signing keys registered in their
identity at the pack's edit-clock time, the git commit for that pack **must** be signed
with one of those keys using an OpenPGP detached signature.

When reading: if the author has valid keys at the observed edit-clock time, the commit
signature **must** be present and valid. If the author has no keys, unsigned commits are
accepted.

Keys are stored as armored OpenPGP public keys in the identity version that was current at
the time of signing. See the identity spec for key storage details.

**Note**: key management tooling (generating, enrolling, and revoking keys) is under active
development.


## 12. Conformance

A conforming **reader**:

- Validates the git tree structure and rejects entities that violate [§4](#4-dag-topology-constraints).
- Reads each `ops` blob by the rules of [values.md](values.md).
- Skips an invalid operation of an entity it holds, and rejects the entity if its first
  operation is invalid ([§6](#6-operations)).
- Rejects a remote entity when an operation it takes in by merging is invalid
  ([§6](#6-operations)).
- Rejects a remote entity when a root or a merge commit it takes in by merging has a clock
  more than 1,000,000 above its own ([§10](#10-merge-algorithm)).
- Checks the format version before decoding and returns a clear error on mismatch.
- Verifies commit signatures when the author has registered keys ([§11](#11-signing)).
- Accepts and silently skips operation types it does not recognize ([§6.4](#64-unknown-operation-types)).
- Ignores the members it does not recognize, which never make an operation invalid by
  themselves ([§6.5](#65-unknown-members)).
- Accepts references to entities that are absent ([§6.7](#67-references-to-other-entities)).
- Witnesses Lamport clock values, those of a remote entity once a merge takes it in
  ([§8](#8-lamport-clocks)).
- Uses the clock-based operation ordering ([§9](#9-operation-ordering)).
- Ignores entity namespaces it does not implement.
- Never merges histories with different root commits ([§10](#10-merge-algorithm), scenario 5).

A conforming **writer**:

- Never writes an invalid operation ([§6](#6-operations)).
- Writes, in the operations it creates, only the members that the specification defines,
  and data of its own in `metadata` ([§6.5](#65-unknown-members)).
- Sets a nonce of 20–64 random bytes in every operation.
- Writes each `ops` blob by the rules of [values.md](values.md): without `null`, with integers
  within range.
- Encodes clock values, at most 2⁵³ − 1, in tree entry names pointing to the empty blob.
- Signs commits when the author has a registered key.
- Does not modify or discard operation packs it does not understand.
- Assigns edit-clock values that are strictly greater than any parent pack's edit-clock,
  and does not jump by more than 1,000,000 from the parent value.

## 13. Test vectors

Test vectors for this layer are in [`testdata/dag-entity.json`](testdata/dag-entity.json).
