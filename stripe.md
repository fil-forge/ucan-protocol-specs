# Erasure Coding Protocol

![draft](https://img.shields.io/badge/status-draft-yellow.svg?style=flat-square)

## Authors

- [Alan Shaw](https://github.com/alanshaw)

## Abstract

The erasure coding protocol allows authorized agents to store a chunk of data as a stripe: several pieces on different storage nodes, so that the data survives the loss of some of them.

## Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC2119](https://datatracker.ietf.org/doc/html/rfc2119).

# Introduction

A blob stored with the [blob protocol] is held by one storage node, and is lost with it unless it is replicated. A stripe stores a chunk of data as n pieces on n storage nodes in different failure domains. The pieces are either erasure coded, so that any k of them rebuild the data, or whole copies of it.

A client adds a stripe with one invocation, sends each piece to its node, and learns what became of the stripe from one receipt. Each piece is stored as a blob [added without its digest][adding a blob without its digest], so a client can code and send data as it arrives. The stripe is accepted as a whole: no storage node is asked to accept a piece until every piece has been sent.

## Concepts

### Roles

| Name           | Description                                                                                          |
| -------------- | ---------------------------------------------------------------------------------------------------- |
| Agent          | A [principal] that stores and removes stripes in a [space], such as an S3 gateway.                    |
| Upload Service | A service [principal] that places a stripe's pieces, coordinates their storage and keeps its record. |
| Storage Node   | A [principal] that stores one piece of a stripe. See [Storage Node][storage node].                   |

### Stripe

A stripe is a chunk of data stored as n pieces. A stripe has n _slots_, numbered from 0, and each slot holds one piece on one storage node. No two slots of a stripe are on the same storage node.

A stripe is _pending_ from its [Add Stripe] until its [Accept Stripe] task has run. A stripe whose task succeeded is _complete_: it has a [stripe record], and is identified by the link of that record, written S in this document. A stripe whose task failed is not stored and has no S.

A piece is a blob on its storage node, but it is not one of the space's blobs. The upload service MUST NOT list a piece in the space, and a [Remove Blob] invocation that names a piece's digest MUST NOT remove the piece. A piece is removed only by removing its stripe.

### Scheme

A scheme says how the pieces of a stripe are made from its data. A scheme is identified by a key that names it and its version.

| Key                | Scheme                                                                       | Slots |
| ------------------ | ---------------------------------------------------------------------------- | ----- |
| `/stripe/rs/0`     | [Reed-Solomon][Reed-Solomon scheme]: k data pieces and m parity pieces.      | k + m |
| `/stripe/copies/0` | Copies: the whole of the data, stored c times.                               | c     |

A version of a scheme fixes everything needed to reproduce every piece byte for byte, so that a lost piece can be rebuilt identical to the original. A change to any of it is a new key.

### Stripe Record

The stripe record holds everything needed to read a stripe and to rebuild a lost piece of it, apart from where the pieces are stored. It holds nothing that changes after the stripe is complete.

```ipldsch
type StripeRecord union {
  | ReedSolomonStripe "/stripe/rs/0"
  | CopiesStripe      "/stripe/copies/0"
} representation keyed

type ReedSolomonStripe struct {
  size     Int     # length of the data in bytes
  k        Int     # number of data pieces
  cellSize Int     # bytes dealt to a data piece at a time
  pieces   [Bytes] # multihash of each piece in slot order, data then parity
}

type CopiesStripe struct {
  size   Int   # length of the data in bytes
  digest Bytes # multihash of the data, which every copy shares
  copies Int   # number of copies
}
```

<details>
<summary>Go syntax</summary>

```go
// Record encodes on the wire as a map with one entry.
type Record struct {
	ReedSolomon *ReedSolomonStripe `cborgen:"/stripe/rs/0,omitempty"`
	Copies      *CopiesStripe      `cborgen:"/stripe/copies/0,omitempty"`
}

type ReedSolomonStripe struct {
	Size     uint64   `cborgen:"size"`
	K        uint64   `cborgen:"k"`
	CellSize uint64   `cborgen:"cellSize"`
	Pieces   [][]byte `cborgen:"pieces"`
}

type CopiesStripe struct {
	Size   uint64              `cborgen:"size"`
	Digest multihash.Multihash `cborgen:"digest"`
	Copies uint64              `cborgen:"copies"`
}
```

</details>

The number of parity pieces of a Reed-Solomon stripe is the length of `pieces` less `k`.

The record MUST be encoded as DAG-CBOR. S is the CID of the encoded record, with the DAG-CBOR codec and a SHA2-256 multihash. Two parties that encode the same record get the same S.

A reader MUST accept only a map with exactly one entry, whose key is a scheme it knows and whose value holds each field of that scheme once and nothing else. A record in a format the reader does not know then fails to decode, and a record that decodes has the link of the bytes it was decoded from.

### Common Types

Schemas in this document are described using [IPLD Schema] notation, accompanied by equivalent Go types whose `cborgen` tags define the wire keys. DIDs are encoded as strings and multihashes as raw bytes. `AwaitOK` and `Error` are the [common types of the blob protocol][blob common types].

```ipldsch
# The scheme of a stripe and its parameters.
type Scheme union {
  | ReedSolomonScheme "/stripe/rs/0"
  | CopiesScheme      "/stripe/copies/0"
} representation keyed

type ReedSolomonScheme struct {
  k        Int # number of data pieces
  m        Int # number of parity pieces
  cellSize Int # bytes dealt to a data piece at a time
}

type CopiesScheme struct {
  copies Int # number of copies
}
```

<details>
<summary>Go syntax</summary>

```go
// Scheme encodes on the wire as a map with one entry.
type Scheme struct {
	ReedSolomon *ReedSolomonScheme `cborgen:"/stripe/rs/0,omitempty"`
	Copies      *CopiesScheme      `cborgen:"/stripe/copies/0,omitempty"`
}

type ReedSolomonScheme struct {
	K        uint64 `cborgen:"k"`
	M        uint64 `cborgen:"m"`
	CellSize uint64 `cborgen:"cellSize"`
}

type CopiesScheme struct {
	Copies uint64 `cborgen:"copies"`
}
```

</details>

A scheme MUST be a map with exactly one entry.

## Stripe Flow

```mermaid
sequenceDiagram
    participant A as Agent
    participant U as Upload Service
    participant N as Storage Nodes
    A->>U: /stripe/add
    U->>N: /blob/allocate, one for each slot
    N-->>U: addresses
    U-->>A: receipt, with the tasks of each slot and /stripe/accept
    A->>N: HTTP PUT, one piece to each address
    A->>U: /ucan/conclude, the /http/put receipt of each slot
    Note over U: every put is concluded
    U->>N: /blob/accept, one for each slot
    N-->>U: location commitments
    U-->>A: /stripe/accept receipt
```

# Capabilities

## Add Stripe

An authorized agent MAY invoke the `/stripe/add` capability on the [space] subject to store a chunk of data as a stripe.

### Add Stripe Invocation

#### Add Stripe Arguments Schema

```ipldsch
type AddArguments struct {
  scheme     Scheme # the scheme and its parameters
  size       Int    # length of the data in bytes
  digestCode Int    # multicodec code of the multihash function
}
```

<details>
<summary>Go syntax</summary>

```go
type AddArguments struct {
	Scheme     Scheme `cborgen:"scheme"`
	Size       uint64 `cborgen:"size"`
	DigestCode uint64 `cborgen:"digestCode"`
}
```

</details>

The `args.scheme` field MUST be set to the scheme the client makes the pieces with. The client chooses the parameters, including the cell size of a Reed-Solomon scheme.

The `args.size` field MUST be set to the number of bytes of data the stripe stores. The upload service works out the length of each piece from it and the scheme, as [Piece Lengths] describes for a Reed-Solomon scheme. Every piece of a copies stripe is `size` bytes.

The only minimum this protocol requires of `size` is that every piece is at least one byte. Which scheme stores data of a given size is the client's choice. A Reed-Solomon stripe costs an allocation on each of k + m storage nodes however small the data, so a client MAY store data below a size it chooses as copies.

An upload service MAY set a higher minimum of its own for a Reed-Solomon stripe, and fail an invocation below it _(error name `InvalidSize`)_. A client that receives this failure can store the data as copies instead.

The `args.digestCode` field MUST be set to the [multicodec] code of the [multihash] function the digest of every piece is computed with.

The invocation MUST carry a non-empty `nonce`. Every [Put Blob] task of the stripe is signed with one key derived from the [task][UCAN task] link of the invocation, and two stripes of the same size and scheme would otherwise share it.

The invocation MUST expire, at most an hour after the upload service receives it. The upload service MAY allow a minute more for an issuer whose clock runs ahead.

#### Add Stripe Invocation Example

Shown invocation example illustrates Alice adding 3MiB of data to her space as a stripe of two data pieces and one parity piece.

> ℹ️ Note: examples show the invocation payload; the enclosing signed envelope is elided. We use `// "/": "bafy.."` comments to denote the [task][UCAN task] link of the invocation.

```jsonc
{ // "/": "bafy..stripeAdd"
  "iss": "did:key:zAlice",
  "aud": "did:web:upload.example.com",
  "sub": "did:key:zAliceSpace",
  "cmd": "/stripe/add",
  "args": {
    // Reed-Solomon, 2 data pieces and 1 parity piece, 1MiB cells
    "scheme": {
      "/stripe/rs/0": { "k": 2, "m": 1, "cellSize": 1048576 }
    },
    // length of the data in bytes
    "size": 3145728,
    // SHA2-256
    "digestCode": 18
  },
  "prf": [{ "/": "bafy..dlgAliceSpace" }],
  "nonce": { "/": { "bytes": "c3RyaXBlIDE" } },
  "exp": 1735689600
}
```

### Add Stripe Receipt

Invocation MUST fail if any of the following is true:

1. Provided subject space is not [provisioned with a provider] _(error name `InsufficientStorage`)_.
1. The invocation has an empty `nonce` _(error name `MissingNonce`)_.
1. The invocation has no expiry, or expires later than it may _(error name `InvalidExpiration`)_.
1. The key of `args.scheme` is not one the upload service supports _(error name `UnsupportedScheme`)_.
1. A parameter of the scheme is out of range: `k`, `m`, `cellSize` or `copies` is less than 1, `k + m` is greater than 256, or `copies` is greater than 256 _(error name `InvalidScheme`)_.
1. `args.size` is 0, a Reed-Solomon scheme would leave a data piece empty, or `args.size` is below a minimum the upload service sets for a Reed-Solomon stripe _(error name `InvalidSize`)_.
1. The largest piece would be larger than the largest blob the storage nodes accept _(error name `PieceTooLarge`)_.
1. The upload service, or a storage node chosen for a slot, does not support `args.digestCode` _(error name `UnsupportedDigestCode`)_.
1. The space has no [routing policy], or refers to one that no longer exists _(error name `NoRoutingPolicy`)_.
1. The space's routing policy sets no `level`, or its candidates cannot hold the stripe by the [placement] rule _(error name `InsufficientFailureDomains`)_.
1. The policy's candidates can hold the stripe by the [placement] rule, but too few of them are taking data _(error name `CandidateUnavailable`)_.

An upload service that supports this protocol MUST support SHA2-256 (`0x12`).

Invocation MUST succeed otherwise. Success value MUST be an object with a `site` field set to an [await][promise] on the result of the [Accept Stripe] task.

Executing the invocation, the upload service MUST choose a storage node for each slot by the [placement] rule and invoke [Allocate Blob] on each, with a `blob` that sets `digestCode` to `args.digestCode` and `size` to the length of the slot's piece, and no `digest`. The `cause` of every allocation MUST be the [task][UCAN task] link of the `/stripe/add` invocation.

When a storage node refuses its allocation, or does not answer, the upload service MUST keep the allocations that succeeded and choose another node for the failed slot by the [placement] rule, counting the nodes that hold slots. When no node is left that the rule allows, the invocation fails with `CandidateUnavailable`, and the upload service SHOULD invoke [Reject Blob] for each allocation it made.

An executor MUST answer a repeated `/stripe/add` task with the tasks it first issued, and MUST NOT allocate again, while the stripe is pending. Once the [Accept Stripe] task has run, it MUST also answer with the receipt of that task, until the invocation expires. A task that failed is executed again when it is sent again.

#### Add Stripe Receipt Schema

```ipldsch
type AddResult union {
  | AddOK "ok"
  | Error "error"
} representation keyed

type AddOK struct {
  site AwaitOK # promise of the /stripe/accept task result
}
```

<details>
<summary>Go syntax</summary>

```go
type AddOK struct {
	Site AwaitOK `cborgen:"site"`
}
```

</details>

#### Add Stripe Receipt Example

```jsonc
{
  "iss": "did:web:upload.example.com",
  "sub": "did:web:upload.example.com",
  "cmd": "/ucan/assert/receipt",
  "args": {
    // the /stripe/add task this receipt is for
    "ran": { "/": "bafy..stripeAdd" },
    "out": {
      "ok": {
        // resolves to the stripe's link and the location commitment of
        // each piece, when the "bafy..stripeAccept" task succeeds
        "site": {
          "await/ok": { "/": "bafy..stripeAccept" }
        }
      }
    }
  },
  "iat": 1735689500
}
```

#### Add Stripe Promised Tasks

A successful invocation MUST return a response [container][UCAN container] carrying, in addition to the `/stripe/add` receipt:

1. For each slot, the [Allocate Blob] invocation and its receipt.
1. For each slot, the [Put Blob] invocation.
1. For each slot, the [Accept Blob] invocation.
1. The [Accept Stripe] invocation.

Each [Put Blob] task names no digest in its `body`, and its `destination` awaits the slot's allocation. The subject of every [Put Blob] task of a stripe is the same: the [`did:key`] of the [Ed25519] key whose seed is the last 32 bytes of the multihash of the `/stripe/add` task link. The tasks differ by their `destination`.

Each [Accept Blob] task awaits the slot's [Put Blob] task in `_put`. The upload service fixes the task when it answers the `/stripe/add`, and sends it to the slot's storage node only when it runs the [Accept Stripe] task.

## Accept Stripe

The `/stripe/accept` task completes a stripe. The upload service issues the invocation to itself when it answers an [Add Stripe] invocation, and runs it once the client has concluded the [Put Blob] task of every slot. Its receipt tells the client what became of the stripe, whatever the outcome.

### Accept Stripe Invocation

The upload service is the issuer, audience and subject of the invocation. The task MUST be issued without a `nonce` _(zero length byte array)_: the accepts it names make it unique to its [Add Stripe].

#### Accept Stripe Arguments Schema

```ipldsch
type AcceptArguments struct {
  space   String    # DID of the space the stripe is stored in
  _accept [AwaitOK] # promise of each slot's /blob/accept task result
}
```

<details>
<summary>Go syntax</summary>

```go
type AcceptArguments struct {
	Space  did.DID   `cborgen:"space"`
	Accept []AwaitOK `cborgen:"_accept"`
}
```

</details>

The `args.space` field MUST be set to the [DID] of the space the stripe was added to.

The `args._accept` field MUST hold an [await][promise] on the result of each slot's [Accept Blob] task, in slot order.

#### Accept Stripe Invocation Example

```jsonc
{ // "/": "bafy..stripeAccept"
  "iss": "did:web:upload.example.com",
  "aud": "did:web:upload.example.com",
  "sub": "did:web:upload.example.com",
  "cmd": "/stripe/accept",
  "args": {
    // space the stripe is stored in
    "space": "did:key:zAliceSpace",
    // the /blob/accept task of each slot, in slot order
    "_accept": [
      { "await/ok": { "/": "bafy..accept0" } },
      { "await/ok": { "/": "bafy..accept1" } },
      { "await/ok": { "/": "bafy..accept2" } }
    ]
  },
  "nonce": { "/": { "bytes": "" } },
  "exp": 1735689600
}
```

### Accept Stripe Receipt

The client sends each piece to the address of its slot's allocation, computing the digest of the piece as it sends, and delivers the receipt of each [Put Blob] task with the [UCAN conclusion] capability. It MAY conclude the puts one at a time or several in one invocation. The upload service MUST record each concluded put and the digest its receipt reports against the stripe, and MUST NOT invoke [Accept Blob] for a piece until the put of every slot is concluded.

When the put of every slot is concluded, the upload service encodes the [stripe record] from the digests the receipts report, and computes S. If the space does not hold S, it invokes each slot's [Accept Blob] on its storage node, with the slot's [Put Blob] invocation and receipt. Each storage node checks the digest it computed against the one the receipt reports, so every digest in a stored record is one a storage node verified.

Invocation MUST fail if any of the following is true:

1. The client concluded the [Put Blob] task of a slot with a failure _(error name `PutFailed`)_.
1. The copies of a copies stripe were put with different digests _(error name `DigestMismatch`)_.
1. A storage node failed the [Accept Blob] of its piece, as it does when the bytes it received do not hash to the digest the put receipt reports, or did not answer it _(error name `PieceNotAccepted`)_.
1. The stripe's deadline passed before the stripe was complete _(error name `StripeExpired`)_.
1. The space came to hold S, from another add of the same data, after storage nodes had begun to accept the pieces of this one _(error name `StripeExists`)_.

The upload service runs the task once the put of every slot is concluded, with a success or a failure, or at the stripe's deadline. A stripe with a failed put whose other puts are never concluded fails at its deadline.

The deadline of a pending stripe is the latest expiry of its allocations, plus a grace period the upload service chooses for accepts in flight.

A failure a storage node returns for an [Accept Blob] MUST fail the invocation at once. When a storage node cannot be reached, the upload service MAY send the [Accept Blob] again for a short time before it fails the invocation.

Invocation MUST succeed otherwise, in one of two ways:

- Every piece is accepted on its storage node. The upload service stores the stripe record and the storage node of each slot.
- The space already holds S. The upload service accepts none of the new pieces, and keeps the record and the storage nodes it has. The space holds a stripe once, however many times it was added.

Success value MUST be an object with a `stripe` field set to S and a `site` field set to the link of the [location commitment] of each piece the space holds, in slot order. The response [container][UCAN container] MUST carry the location commitments.

A client computes S from the digests it computed, and SHOULD check it against the receipt.

When the invocation fails, the stripe is not stored. The upload service MUST invoke [Reject Blob] for every allocation that was not accepted. When the invocation fails after storage nodes accepted pieces, the upload service MUST invoke [Release Blob] for each accepted piece, as [Releasing a Piece] describes. A client that receives a failure stores the data again with a new [Add Stripe] invocation.

The receipt of the task is returned in the response to the [UCAN conclusion] that delivers the last put, when that conclusion completes the stripe. Otherwise it is fetched from the upload service by the task link, as [any receipt is][receipt endpoint].

#### Accept Stripe Receipt Schema

```ipldsch
type AcceptResult union {
  | AcceptOK "ok"
  | Error    "error"
} representation keyed

type AcceptOK struct {
  stripe Link   # S, the link of the stripe record
  site   [Link] # location commitment of each slot's piece, in slot order
}
```

<details>
<summary>Go syntax</summary>

```go
type AcceptOK struct {
	Stripe cid.Cid   `cborgen:"stripe"`
	Site   []cid.Cid `cborgen:"site"`
}
```

</details>

#### Accept Stripe Receipt Example

```jsonc
{
  "iss": "did:web:upload.example.com",
  "sub": "did:web:upload.example.com",
  "cmd": "/ucan/assert/receipt",
  "args": {
    // the /stripe/accept task this receipt is for
    "ran": { "/": "bafy..stripeAccept" },
    "out": {
      "ok": {
        // S, the link of the stripe record
        "stripe": { "/": "bafy..stripe" },
        // location commitment of each piece, in slot order
        "site": [
          { "/": "bafy..site0" },
          { "/": "bafy..site1" },
          { "/": "bafy..site2" }
        ]
      }
    }
  },
  "iat": 1735689560
}
```

## Remove Stripe

An authorized agent MAY invoke the `/stripe/remove` capability on the [space] subject to remove a complete stripe from the space.

A pending stripe has no S, so it cannot be removed with this capability. Its [Accept Stripe] task ends it.

### Remove Stripe Invocation

#### Remove Stripe Arguments Schema

```ipldsch
type RemoveArguments struct {
  stripe Link # S, the link of the stripe record
}
```

<details>
<summary>Go syntax</summary>

```go
type RemoveArguments struct {
	Stripe cid.Cid `cborgen:"stripe"`
}
```

</details>

#### Remove Stripe Invocation Example

```jsonc
{ // "/": "bafy..stripeRemove"
  "iss": "did:key:zAlice",
  "aud": "did:web:upload.example.com",
  "sub": "did:key:zAliceSpace",
  "cmd": "/stripe/remove",
  "args": {
    // S, the link of the stripe record
    "stripe": { "/": "bafy..stripe" }
  },
  "prf": [{ "/": "bafy..dlgAliceSpace" }],
  "nonce": { "/": { "bytes": "cmVtb3Zl" } },
  "exp": 1735689600
}
```

### Remove Stripe Receipt

Executing the invocation, the upload service MUST delete the stripe record from the space and invoke [Release Blob] for each piece, as [Releasing a Piece] describes.

Removal MUST be idempotent: removing a stripe the space does not hold MUST succeed. A successful receipt is final: afterwards the space holds no stripe S. The success value is an empty map.

The releases MAY finish after the receipt is issued. The upload service MUST keep what each release needs: the stripe record, the storage node of the slot, and the `/stripe/remove` invocation with its proofs. A release whose storage node cannot be reached SHOULD be sent again as it was, a bounded number of times. A storage node checks that the `/stripe/remove` invocation it is shown is still valid, so a release cannot succeed after that invocation expires. A release a storage node refuses is not sent again. A storage node that stays out of reach keeps its piece, as it does for a [Remove Blob] it missed.

#### Remove Stripe Receipt Schema

```ipldsch
type RemoveResult union {
  | RemoveOK "ok"
  | Error    "error"
} representation keyed

type RemoveOK struct {}
```

<details>
<summary>Go syntax</summary>

```go
type RemoveOK struct{}
```

</details>

# Reed-Solomon Scheme

The `/stripe/rs/0` scheme is systematic Reed-Solomon over GF(2^8), in an interleaved layout. The k data pieces hold the data unchanged, and any k of the k + m pieces rebuild it.

## Layout

The data is dealt out to the k data pieces one cell of `cellSize` bytes at a time: the first cell to data piece 0, the next to data piece 1, and so on, returning to data piece 0 after data piece k − 1. Each row of k data cells produces m parity cells, one for each parity piece.

With c for `cellSize`, the byte at offset o of the data is in:

- row o ÷ (k × c)
- data piece (o mod (k × c)) ÷ c
- at offset row × c + (o mod c) of that piece

## Piece Lengths

The last row MAY be short. Its data cells keep their real lengths, and bytes past the end of the data count as zeros when parity is computed. Each parity cell of the last row is as long as the row's longest data cell. No padding is stored.

With L for `size`, R = L ÷ (k × c) full rows and r = L mod (k × c) bytes in the last row:

- data piece i is R × c + min(c, max(0, r − i × c)) bytes
- every parity piece is R × c + min(c, r) bytes

Every piece of a stripe MUST be at least one byte, which is the case when (k − 1) × c is less than L.

## Code

- The field is GF(2^8) with the reducing polynomial x^8 + x^4 + x^3 + x^2 + 1 (`0x11D`). Addition is XOR.
- V is the n × k Vandermonde matrix with `V[r][c] = r^c`, where the row number r is taken as a field element and 0^0 = 1.
- The encoding matrix is E = V × T^-1, where T is the top k rows of V. The top k rows of E are the identity, and its last m rows give the parity.
- Byte j of parity piece p is the sum over i of `E[k + p][i] × D[i][j]`, where `D[i]` is data piece i.

For k = 8 and m = 4 the parity rows of the encoding matrix are, in hex:

```
1a 84 ba 33 e7 10 c6 27
84 1a 33 ba 10 e7 27 c6
ba 33 1a 84 c6 27 e7 10
33 ba 84 1a 27 c6 10 e7
```

As a test vector, eight data pieces of four bytes each, holding the bytes `01` to `20` in order (`01020304`, `05060708` and so on to `1d1e1f20`), give the parity pieces `21222399`, `2526272a`, `292a2bd7` and `2d2e2f8e`. An implementation of `/stripe/rs/0` MUST reproduce them.

# Placement

The upload service places a stripe on the candidates of the space's [routing policy], by the failure domain each candidate's `path` names at the policy's `level`. It MUST place a stripe so that:

- no two pieces are on the same storage node
- no failure domain holds more than m pieces of a Reed-Solomon stripe, or more than one copy of a copies stripe

Every placement keeps both limits. Within them, the upload service SHOULD spread the pieces across the failure domains as evenly as the storage nodes taking data allow.

The upload service MUST check that the policy can hold the stripe within the limits against every candidate of the policy, whether or not the node is taking data. A policy that cannot fails the [Add Stripe] with `InsufficientFailureDomains`, so that failure always means the policy needs changing. When the policy can hold the stripe but the candidates taking data cannot hold it within the limits, the [Add Stripe] fails with `CandidateUnavailable`: the upload service MUST NOT exceed a limit to work around a node that is out of service. With nodes out of service a stripe MAY be placed less evenly than the whole policy would allow.

Among the placements the rule allows, the upload service MAY use any of its normal routing considerations to choose.

# Releasing a Piece

A storage node keeps one claim for each digest and space. Several things in a space can rely on the same claim on the same storage node: a blob with the same bytes as a piece, or two stripes that share a piece. The upload service MUST invoke [Release Blob] for a piece only when nothing else in the space refers to the same digest on that storage node.

The [Release Blob] of a piece names one of two causes, which the storage node checks as the [blob protocol][Release Blob] specifies:

- A piece of a removed stripe names the [Remove Stripe] task. A stripe is removed by S, which names no digest, so the release carries the stripe record.
- A piece accepted for a stripe that then failed names the failed [Accept Stripe] task. The release carries that invocation, its receipt, and the space's [Add Stripe] invocation with its proofs. The upload service MUST keep the [Add Stripe] invocation and its proofs while the stripe is pending.

# Security Considerations

Every digest in a stripe record is one a storage node computed from the bytes it received, so a client cannot obtain a record for data it did not send.

The upload service decides that the space already holds a stripe from digests the client reports. A client that reports the digests of a stripe its space holds, having sent other bytes, gets back the stripe the space holds, and its new bytes are dropped.

A storage node does not take the upload service's word that a space removed a stripe. The space signs S, and only the stripe's own record hashes to S, so a release shows the node that the space removed a stripe holding the piece. For a failed stripe, the allocation the node made shows that the space asked for the stripe; that the stripe failed is the upload service's to say.

[blob protocol]:./blob.md
[space]:./blob.md#space
[storage node]:./blob.md#storage-node
[blob common types]:./blob.md#common-types
[location commitment]:./blob.md#location-commitment
[Allocate Blob]:./blob.md#allocate-blob
[Put Blob]:./blob.md#put-blob
[Accept Blob]:./blob.md#accept-blob
[Remove Blob]:./blob.md#remove-blob
[Release Blob]:./blob.md#release-blob
[Reject Blob]:./blob.md#reject-blob
[adding a blob without its digest]:./blob.md#adding-a-blob-without-its-digest
[receipt endpoint]:./blob.md#add-blob-promised-tasks
[routing policy]:./routing.md#routing-policy
[provisioned with a provider]:./provider.md
[UCAN conclusion]:./ucan.md#conclusion
[Add Stripe]:#add-stripe
[Accept Stripe]:#accept-stripe
[Remove Stripe]:#remove-stripe
[stripe record]:#stripe-record
[Reed-Solomon scheme]:#reed-solomon-scheme
[Piece Lengths]:#piece-lengths
[placement]:#placement
[Releasing a Piece]:#releasing-a-piece
[multihash]:https://github.com/multiformats/multihash
[multicodec]:https://github.com/multiformats/multicodec
[IPLD Schema]:https://ipld.io/docs/schemas/
[DID]:https://www.w3.org/TR/did-core/
[`did:key`]:https://w3c-ccg.github.io/did-key-spec/
[Ed25519]:https://en.wikipedia.org/wiki/EdDSA#Ed25519
[principal]:https://github.com/ucan-wg/spec#principals
[UCAN task]:https://github.com/ucan-wg/invocation#task
[UCAN container]:https://github.com/ucan-wg/container
[promise]:https://github.com/ucan-wg/promise
