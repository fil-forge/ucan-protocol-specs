# Blob Protocol

![reliable](https://img.shields.io/badge/status-reliable-green.svg?style=flat-square)

## Authors

- [Irakli Gozalishvili](https://github.com/gozala)
- [Vasco Santos](https://github.com/vasco-santos)

## Editors

- [Alan Shaw](https://github.com/alanshaw)

## Abstract

The blob protocol allows authorized agents to store arbitrary content blobs with a storage node.

## Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC2119](https://datatracker.ietf.org/doc/html/rfc2119).

# Introduction

The blob protocol provides the core building block for storing content and sharing access to it through the [UCAN] authorization system

## Concepts

### Roles

There are several distinct roles that [principal]s may assume in this specification:

| Name         | Description                                                                                                                              |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Principal    | The general class of entities that interact with a UCAN. Identified by a DID that can be used in the `iss`, `aud` or `sub` field of a UCAN. |
| Agent        | A [Principal] identified by [`did:key`] identifier, representing a user in an application.                                               |
| Issuer       | A [principal] issuing a UCAN. It is the signer of the [UCAN]. Specified in the `iss` field.                                              |
| Audience     | Principal a UCAN is addressed to. Specified in the `aud` field.                                                                          |
| Subject      | Principal whose authority a UCAN concerns. Every proof chain is rooted in a delegation issued by the subject. Specified in the `sub` field. |
| Executor     | Principal that carries out an invocation and issues a [receipt] for it.                                                                  |
| Upload Service | A service [principal] that coordinates the blob storage protocol between agents and storage nodes.                                     |
| Storage Node | A [principal] that stores blob content and issues [location commitment]s for it. See [Storage Node][storage node].                      |

### Space

A namespace, often referred as a "space", is an owned resource that can be shared. It corresponds to a unique asymmetric cryptographic keypair and is identified by a [`did:key`] URI. A space is the [subject] of every capability a user exercises in this protocol.

### Storage Node

A storage node is identified by a [`did:web`] DID derived from the public URL it serves requests at. The DID names the host of that URL, and the port when it is not the default for HTTPS. It has no path: a storage node served at `https://storage-node.example.com` is identified by `did:web:storage-node.example.com`.

A storage node MUST serve its DID document at `/.well-known/did.json` on that host. The document lists the public key the storage node signs with. A UCAN issued by a storage node is verified by resolving the DID document of its issuer and checking the signature against a key the document lists.

### Blob

A blob is a fixed size byte array addressed by the [multihash]. Usually blobs are used to represent set of IPLD blocks at different byte ranges.

### Blob Lifecycle

Within a space, a blob is in one of two states:

- **Allocated** — storage reserved but the blob not yet committed: after [Allocate Blob] and before [Accept Blob]. Content may have been uploaded via HTTP `PUT` without having been accepted yet. An allocated blob is abandoned with [Abort Blob], and the allocation expires if the blob is never accepted.
- **Accepted** — content delivered, verified and registered to the space: after [Accept Blob]. An accepted blob is removed with [Remove Blob].

A storage node identifies each allocation by the link of the [Allocate Blob] task that created it, and tracks claims on content per `(digest, space)` pair. An allocation made [without a digest][adding a blob without its digest] makes a claim on `(digest, space)` only once its data has been received and its digest computed. Removal releases only a single space's claim — the blob bytes are physically deleted only once no space holds any claim on the digest, allowing safe content-addressed deduplication across spaces.

### UCAN Primitives

This specification builds on the [UCAN] suite of specifications, in particular:

- [Delegation][UCAN delegation] — an issuer grants (attenuated) authority over a subject to an audience. Delegations do not carry a chain of authority; the chain is supplied as proofs (`prf`) when a delegated capability is invoked.
- [Invocation][UCAN invocation] — an issuer instructs an executor to perform a [command] (`cmd`) on a subject (`sub`) with arguments (`args`), providing proofs (`prf`) of their authority.
- [Task][UCAN task] — the portion of an invocation identifying the work to perform: `{sub, cmd, args, nonce}`. The task link (its CID) is the stable identifier that [receipt]s and [promise]s refer to.
- [Receipt][receipt] — a signed attestation from the executor describing the result of a task. See the [UCAN extensions spec][receipt] for the wire format.
- [Promise][UCAN promise] — a placeholder value in the arguments or result of a task that resolves to the result of another task, expressed as `{"await/ok": <task link>}`.
- [Container][UCAN container] — the transport envelope: a bundle of invocations, delegations and receipts transmitted together in a request or response.

### Common Types

Schemas in this document are described using [IPLD Schema] notation, accompanied by equivalent Go types whose `cborgen` tags define the wire keys. DIDs are encoded as strings and multihashes as raw bytes. The following types are shared by several capabilities:

```ipldsch
# A promise resolving to the success branch of another task's result,
# encoded as a single entry map keyed by "await/ok".
type AwaitOK struct {
  task Link (rename "await/ok") # task whose result resolves this promise
}

# Convention for failure values, see the receipt spec.
type Error struct {
  name    String # machine readable error name
  message String # human readable description
}
```

<details>
<summary>Go syntax</summary>

```go
// AwaitOK marshals as {"await/ok": Task}.
type AwaitOK struct {
	Task cid.Cid
}

type Error struct {
	Name    string `cborgen:"name"`
	Message string `cborgen:"message"`
}
```

</details>

# Capabilities

## Add Blob

An authorized agent MAY invoke the `/blob/add` capability on the [space] subject to store a specific byte array.

> Note that storing a blob does not imply advertising it on the network or making it publicly available.

### Add Blob Diagram

The following diagram illustrates the execution flow. Alice invokes `/blob/add`, which produces a receipt whose `site` field is an [await][promise] on the result of a `/blob/accept` task. The `/blob/allocate`, `/http/put` and `/blob/accept` tasks are returned alongside the receipt in the response [container][UCAN container]. Task arguments reference each other with awaits, predicting the execution flow.

```mermaid
flowchart TB
Add("⏯️ /blob/add 👩‍💻 🤖")
AddOK("🧾 { ok: { site } }")

subgraph accept
Accept("⏯️ /blob/accept 🗄️")
AcceptOK("🧾 { ok: { site, pdp } }")
end

subgraph put
Put("⏯️ /http/put 🔑")
PutOK("🧾 { ok: {} }")
end

subgraph allocate
Allocate("⏯️ /blob/allocate 🗄️")
AllocateOK("🧾 { ok: { size, address } }")
end

Site("📜 /assert/location 🗄️")

Add -.-> AddOK
AddOK -- 📦 --> allocate
AddOK -- 📦 --> put
AddOK -- 📦 --> accept
AddOK -- 🚦 site --> AcceptOK

Allocate -.-> AllocateOK

Put -- 🚦 destination --> AllocateOK
Put -.-> PutOK

Accept -- 🚦 _put --> PutOK
Accept -.-> AcceptOK
AcceptOK -- site --> Site
```

#### Iconography

- ⏯️ Task
- 📦 Task returned in the response container
- 🧾 Receipt
- 📜 Location Commitment
- 🚦 Await
- 👩‍💻 Alice
- 🤖 Upload Service
- 🗄️ Storage Node
- 🔑 Derived Principal

### Add Blob Invocation

#### Add Blob Arguments Schema

```ipldsch
type AddArguments struct {
  blob BlobSpec # blob to store
}

# A blob named by its digest, or by the code of the multihash function its
# digest is to be computed with. Exactly one of digest and digestCode is set.
type BlobSpec struct {
  digest     optional Bytes # multihash digest of the blob payload
  digestCode optional Int   # multicodec code of the multihash function
  size       Int            # number of bytes in the blob
}

type Blob struct {
  digest Bytes # multihash digest of the blob payload
  size   Int   # number of bytes in the blob
}
```

<details>
<summary>Go syntax</summary>

```go
type AddArguments struct {
	Blob BlobSpec `cborgen:"blob"`
}

// BlobSpec names a blob by its digest or by its digest code. Exactly one of
// Digest and DigestCode is set.
type BlobSpec struct {
	Digest     multihash.Multihash `cborgen:"digest,omitempty"`
	DigestCode *uint64             `cborgen:"digestCode,omitempty"`
	Size       uint64              `cborgen:"size"`
}

type Blob struct {
	Digest multihash.Multihash `cborgen:"digest"`
	Size   uint64              `cborgen:"size"`
}
```

</details>

Exactly one of `args.blob.digest` or `args.blob.digestCode` MUST be set. A multihash carries its own function code, so a digest needs no `digestCode` alongside it. This applies to every `BlobSpec` in this specification: an invocation with a `BlobSpec` that sets both fields, or neither, MUST fail _(error name `MalformedArguments`)_.

The `args.blob.digest` field, when set, MUST be a [multihash] digest of the blob payload bytes. The implementation SHOULD support the SHA2-256 algorithm. The implementation MAY support other hashing algorithms in addition.

The `args.blob.digestCode` field, when set, MUST be the [multicodec] code of the [multihash] function the digest of the blob is to be computed with as its data is uploaded. It lets a client add a blob before it knows the digest, as described in [Adding a Blob Without Its Digest]. A `/blob/add` invocation that sets `args.blob.digestCode` MUST carry a non-empty `nonce`, since two blobs of the same size and digest code would otherwise be the same task. The tasks it causes follow their own nonce rules; in particular, [Accept Blob] keeps its empty `nonce`.

The `args.blob.size` field MUST be set to the number of bytes in the blob content.

#### Add Blob Invocation Example

Shown invocation example illustrates Alice requesting to add a 2MiB blob to her space.

> ℹ️ Note: examples show the invocation payload; the enclosing signed envelope is elided. We use `// "/": "bafy.."` comments to denote the [task][UCAN task] link of the invocation, except where noted otherwise.

```jsonc
{ // "/": "bafy..add"
  "iss": "did:key:zAlice",
  "aud": "did:web:upload.example.com",
  "sub": "did:key:zAliceSpace",
  "cmd": "/blob/add",
  "args": {
    "blob": {
      // multihash of the blob as byte array
      "digest": { "/": { "bytes": "mEi...sfKg" } },
      // size of the blob in bytes
      "size": 2097152
    }
  },
  "prf": [{ "/": "bafy..dlgAliceSpace" }],
  "nonce": { "/": { "bytes": "TWFueSBoYW5kcw" } },
  "exp": 1735689600
}
```

### Add Blob Receipt

Invocation MUST fail if any of the following is true:

1. Provided subject space is not [provisioned with a provider].
1. Provided `blob.size` is outside of supported range.
1. Provided `blob` sets both `digest` and `digestCode`, or neither _(error name `MalformedArguments`)_.
1. Provided `blob.digest` is not a valid [multihash].
1. Provided `blob.digest` [multihash] hashing algorithm is not supported.
1. Provided `blob.digestCode` is set and the invocation has an empty `nonce` _(error name `MissingNonce`)_.
1. Provided `blob.digestCode` is set and the executor does not support adding a blob by digest code, or no storage node supports that digest code _(error name `UnsupportedDigestCode`)_. A client that receives this failure can compute the digest and add the blob with it instead.
1. No storage node is available to allocate the blob on _(error name `CandidateUnavailable`)_.

An executor that supports adding a blob by digest code MUST support SHA2-256 (`0x12`).

Invocation MUST succeed if none of the above is true. Success value MUST be an object with a `site` field set to an [await][promise] on the result of the task that produces a [location commitment].

An executor MUST answer a repeated `/blob/add` task that sets `blob.digestCode` with the result of its first execution, including the same promised tasks. A second allocation for the same task would share its [Put Blob] subject with the first.

#### Add Blob Receipt Schema

```ipldsch
type AddResult union {
  | AddOK "ok"
  | Error "error"
} representation keyed

type AddOK struct {
  site AwaitOK # promise of the /blob/accept task result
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

#### Add Blob Receipt Example

Shows an example receipt for the above `/blob/add` invocation. A [receipt] is itself an invocation of `/ucan/assert/receipt` issued by the executor. Receipt examples show only the salient payload fields.

```jsonc
{
  "iss": "did:web:upload.example.com",
  "sub": "did:web:upload.example.com",
  "cmd": "/ucan/assert/receipt",
  "args": {
    // the /blob/add task this receipt is for
    "ran": { "/": "bafy..add" },
    "out": {
      "ok": {
        // Result of the add is the content (location) commitment that is
        // produced as result of the "bafy..accept" task
        "site": {
          "await/ok": { "/": "bafy..accept" }
        }
      }
    }
  },
  "iat": 1735689500
}
```

#### Add Blob Promised Tasks

The task awaited by `site` MUST be present in the response [container][add blob task container].

A successful invocation MUST return a response [container][UCAN container] carrying, in addition to the [add blob] receipt, the invocations of the following tasks:

1. [Allocate Blob]
1. [Put Blob]
1. [Accept Blob]

The container MUST also carry the receipt of the [Allocate Blob] task, and MUST carry receipts of any of the other tasks that have already been executed. When content for the blob is already available on site, the executor MAY execute [Accept Blob] synchronously, in which case the container carries the receipts of all three tasks along with the [location commitment].

Since a receipt has no notion of effects, this container replaces the effect (`fx`) mechanism of earlier versions of this protocol: the tasks it carries describe the remaining workflow, and their arguments are chained with [promise]s.

Receipts for tasks that are executed asynchronously (in particular [Accept Blob]) MAY be retrieved from the upload service by issuing an HTTP `GET` request to the `/receipt/{task}` endpoint, where `{task}` is the string encoded [task][UCAN task] link. The response is a [container][UCAN container] carrying the receipt along with related invocations, delegations and receipts. The endpoint MUST respond with HTTP status 404 while no receipt for the task exists; clients SHOULD poll until the receipt becomes available.

## Allocate Blob

The upload service MAY invoke the `/blob/allocate` capability on a storage node subject to create a memory address where the `blob` content can be written via a HTTP `PUT` request.

The storage node is the subject of this capability: a storage node delegates it to the upload service when it joins the network. The space the allocation is made for travels in the arguments.

### Allocate Blob Invocation

#### Allocate Blob Arguments Schema

```ipldsch
type AllocateArguments struct {
  space String   # DID of the space the allocation is made for
  blob  BlobSpec
  cause Link     # /blob/add task that caused the allocation
}
```

<details>
<summary>Go syntax</summary>

```go
type AllocateArguments struct {
	Space did.DID  `cborgen:"space"`
	Blob  BlobSpec `cborgen:"blob"`
	Cause cid.Cid  `cborgen:"cause"`
}
```

</details>

The `args.space` field MUST be set to the [DID] of the user space where allocation takes place.

The `args.blob` field MUST be set to the `blob` of the [Add Blob] task that caused the allocation: its digest when that task named one, otherwise its digest code. For an allocation an [Add Stripe] task caused, it MUST name the digest code of that task and the length of the piece the allocation is for, and no digest.

The `args.cause` field MUST be set to the [task][UCAN task] link of the [Add Blob] or [Add Stripe] task that caused the allocation.

#### Allocate Blob Invocation Example

```jsonc
{ // "/": "bafy..alloc"
  "iss": "did:web:upload.example.com",
  "aud": "did:web:storage-node.example.com",
  "sub": "did:web:storage-node.example.com",
  "cmd": "/blob/allocate",
  "args": {
    // space where memory is allocated
    "space": "did:key:zAliceSpace",
    "blob": {
      // multihash of the blob as byte array
      "digest": { "/": { "bytes": "mEi...sfKg" } },
      // size of the blob in bytes
      "size": 2097152
    },
    // task that caused this invocation
    "cause": { "/": "bafy..add" }
  },
  "prf": [{ "/": "bafy..dlgStorageNode" }],
  "nonce": { "/": { "bytes": "YWxsb2NhdGU" } },
  "exp": 1735689600
}
```

### Allocate Blob Receipt

Allocation MUST fail if the invocation subject is not the storage node itself. Allocation MUST fail if `blob.size` exceeds the maximum blob size supported by the storage node _(error name `BlobSizeLimitExceeded`)_. Implementations SHOULD support blobs of at least 256MiB (268,435,456 bytes).

Allocation MUST fail if `blob.digestCode` is set and the storage node does not support that digest code _(error name `UnsupportedDigestCode`)_. A storage node that supports allocation by digest code MUST support SHA2-256 (`0x12`). The upload service SHOULD then try another storage node rather than fail the [Add Blob] invocation.

#### Allocate Blob Receipt Schema

```ipldsch
type AllocateResult union {
  | AllocateOK "ok"
  | Error      "error"
} representation keyed

type AllocateOK struct {
  size    Int # number of bytes allocated
  address optional BlobAddress
}

type BlobAddress struct {
  url     String
  headers optional { String: String }
  expires Int # Unix timestamp (seconds) at which the address expires
}
```

<details>
<summary>Go syntax</summary>

```go
type AllocateOK struct {
	Size    uint64       `cborgen:"size"`
	Address *BlobAddress `cborgen:"address,omitempty"`
}

type BlobAddress struct {
	URL     string            `cborgen:"url"`
	Headers map[string]string `cborgen:"headers,omitempty"`
	Expires int64             `cborgen:"expires"`
}
```

</details>

The `out.ok.size` MUST be set to the number of bytes that were allocated for the `Blob`. It MUST be equal to either:

1. The `args.blob.size` of the invocation.
2. `0` if the storage node already has memory allocated for the `args.blob` in the `args.space`.

The optional `out.ok.address` SHOULD be omitted when content for the allocated blob is already available on site. Otherwise it MUST be set to the `BlobAddress` that can receive the blob content.

When `args.blob` names no digest, the storage node cannot tell whether it already holds the content: `out.ok.size` MUST equal `args.blob.size` and `out.ok.address` MUST be set, so the data is always uploaded.

The `url` of the `BlobAddress` MUST be an HTTP(S) location that can receive blob content via HTTP `PUT` request, as long as HTTP headers from the optional `headers` dictionary are set on the request.

The `expires` of the `BlobAddress` MUST be set to the Unix timestamp (in seconds precision) after which the address is no longer expected to accept the blob content.

It is RECOMMENDED that the issued `BlobAddress` only accept a `PUT` payload that matches the requested `blob`, both content [multihash] and size. When `args.blob` names no digest, the address MUST reject a `PUT` whose body length differs from `args.blob.size`, and the storage node MUST compute the digest of the body with the function `args.blob.digestCode` names as it receives it, and record that digest against the allocation.

> ℹ️ If enforcing the above recommendation is not possible, implementation MUST enforce it in the [Accept Blob] invocation.

## Put Blob

Any agent MAY perform the `/http/put` task. The [add blob] capability provider MUST include the private key of the task's subject in the invocation `meta` field so that any agent in possession of the blob can perform the task and issue a receipt for it.

The agent that invoked the [add blob] capability is expected to perform this task and deliver a receipt on completion using the [UCAN conclusion] capability.

### Put Blob Invocation

#### Put Blob Arguments Schema

```ipldsch
type PutArguments struct {
  body        BlobSpec # content of the request body
  destination AwaitOK # promise of the /blob/allocate task result
}

# Transmitted in the invocation meta field.
type PutMetadata struct {
  keys KeyArchive
}

type KeyArchive struct {
  id   String            # DID of the subject principal
  keys { String: Bytes } # private key bytes, keyed by DID
}
```

<details>
<summary>Go syntax</summary>

```go
type PutArguments struct {
	Body        BlobSpec `cborgen:"body"`
	Destination AwaitOK  `cborgen:"destination"`
}
```

</details>

The subject SHOULD be a [`did:key`] corresponding to the [Ed25519] private key whose seed is the last 32 bytes of the blob [multihash]. The invocation issuer, audience and subject are all this derived principal, meaning any agent in possession of the blob (or its multihash) is able to derive the key and issue a valid receipt for the task.

When `args.body` names no digest, the subject MUST instead be the [`did:key`] of the [Ed25519] key whose seed is the last 32 bytes of the multihash of the [Add Blob] task link. Any agent that holds the task link can derive the key; the `nonce` the [Add Blob] task carries makes it unique to the upload.

The invocation `meta` field MUST contain a `keys` object with an `id` field set to the [`did:key`] of the subject and a `keys` field, an object mapping the subject [`did:key`] to the corresponding private key bytes. Key bytes are [multicodec] tagged (varint `0x1300` for an Ed25519 private key, followed by the 32 byte seed).

> ⚠️ The embedded private key is deterministically derived from the blob multihash, or the [Add Blob] task link, and is therefore knowable by anyone in possession of the blob, its digest or that task link. It is a public, single-purpose token — its only function is allowing the uploading agent to sign the receipt for this specific task. It MUST NOT be treated as a secret, MUST NOT be granted any other authority, and MUST NOT be reused for any other purpose.

The `destination` argument MUST be set to an [await][promise] on the result of the [Allocate Blob] task. It resolves to the `BlobAddress` — the request MUST be sent to the address `url` with the address `headers` (if any) set on the request.

The `body` argument MUST be set to the `blob` of the [Allocate Blob] task: its `digest` or `digestCode`, and its `size`, describe the content of the request body.

#### Put Blob Invocation Example

```jsonc
{ // "/": "bafy..put"
  // Ed25519 key derived from the blob multihash
  "iss": "did:key:zMh...der",
  "aud": "did:key:zMh...der",
  "sub": "did:key:zMh...der",
  "cmd": "/http/put",
  "args": {
    // body of the http request
    "body": {
      // multihash of the blob as byte array
      "digest": { "/": { "bytes": "mEi...sfKg" } },
      "size": 2097152
    },
    // upload destination, resolved from the allocation result
    "destination": {
      "await/ok": { "/": "bafy..alloc" }
    }
  },
  "meta": {
    // archive of the subject principal's keys
    "keys": {
      "id": "did:key:zMh...der",
      "keys": {
        "did:key:zMh...der": { "/": { "bytes": "mEy...priv" } }
      }
    }
  },
  "prf": [],
  "nonce": { "/": { "bytes": "cHV0" } },
  "exp": 1735689600
}
```

### Put Blob Receipt

The receipt is a signal to the upload service to proceed with [accept blob]. A service implementation that does not require a signal from the client MAY issue the receipt itself when content is uploaded.

ℹ️ The client MUST use the [UCAN conclusion] capability to deliver the receipt to the awaiting service. A client that uploaded several blobs MAY deliver all of their receipts in one conclusion, and SHOULD read each blob's [accept blob receipt] from the conclusion's response container rather than polling for it.

#### Put Blob Receipt Schema

```ipldsch
type PutResult union {
  | PutOK "ok"
  | Error "error"
} representation keyed

type PutOK struct {
  blob optional PutBlob
}

type PutBlob struct {
  digest Bytes # multihash digest the sender computed as it sent the data
}
```

<details>
<summary>Go syntax</summary>

```go
type PutOK struct {
	Blob *PutBlob `cborgen:"blob,omitempty"`
}

type PutBlob struct {
	Digest multihash.Multihash `cborgen:"digest"`
}
```

</details>

When `args.body` names no digest, `out.ok.blob` MUST be set, and `out.ok.blob.digest` MUST be the digest the sender computed, with the function `args.body.digestCode` names, as it sent the data. The upload service does not invoke [Accept Blob] for a receipt that reports no digest, or a digest of another function. Otherwise `out.ok.blob` MAY be omitted.

## Accept Blob

The upload service MAY invoke the `/blob/accept` capability on the storage node subject.

### Accept Blob Invocation

Invocation MUST succeed when the storage node holds the allocation and content has been delivered at the allocated address, and MUST fail otherwise.

The upload service SHOULD invoke [Accept Blob] once the client signals that content has been delivered using the [put blob receipt], delivered with the [UCAN conclusion] capability. An invocation that fails because content has not yet been delivered to an allocation that has not expired MAY be invoked again once the content has been delivered.

The [Accept Blob] task MUST be invoked without a `nonce` _(zero length byte array)_, making the task idempotent: its [task][UCAN task] link is deterministic and can be independently derived by any party from the task arguments.

ℹ️ Implementation that is unable to reject an HTTP PUT request for a payload that does not match blob [multihash] or `size` SHOULD enforce the invariant in this invocation by failing the task if no valid content has been delivered.

#### Accept Blob Arguments Schema

```ipldsch
type AcceptArguments struct {
  space String   # DID of the space the blob was added to
  blob  BlobSpec
  put   AwaitOK (rename "_put") # promise of the /http/put task result
}
```

<details>
<summary>Go syntax</summary>

```go
type AcceptArguments struct {
	Space did.DID  `cborgen:"space"`
	Blob  BlobSpec `cborgen:"blob"`
	Put   AwaitOK  `cborgen:"_put"`
}
```

</details>

The `args.blob` field MUST be set to the `blob` of the [Allocate Blob] task.

When `args.blob` names no digest, the digest is taken from the result the `_put` promise resolves to: `out.ok.blob.digest` of the [put blob receipt]. The [Put Blob] invocation and its receipt MUST be transmitted in the [container][UCAN container] with the accept blob invocation. The storage node MUST check that the receipt is issued by the subject of the [Put Blob] invocation, and that the put was made to an allocation for this space, size and digest code.

#### Accept Blob Invocation Example

```jsonc
{ // "/": "bafy..accept"
  "iss": "did:web:upload.example.com",
  "aud": "did:web:storage-node.example.com",
  "sub": "did:web:storage-node.example.com",
  "cmd": "/blob/accept",
  "args": {
    "space": "did:key:zAliceSpace",
    "blob": {
      // multihash of the blob as byte array
      "digest": { "/": { "bytes": "mEi...sfKg" } },
      "size": 2097152
    },
    // This task is blocked on the blob put result
    "_put": { "await/ok": { "/": "bafy..put" } }
  },
  "prf": [{ "/": "bafy..dlgStorageNode" }],
  "nonce": { "/": { "bytes": "" } },
  "exp": 1735689600
}
```

### Accept Blob Receipt

Invocation MUST fail if any of the following is true:

1. The storage node holds no allocation for the blob: the allocation was never made, was rejected, or was removed after it expired _(error name `AllocationNotFound`)_.
1. Content has not been delivered and the allocation has passed its expiry _(error name `AllocationExpired`)_.
1. Content has not been delivered and the allocation has not expired.
1. `args.blob` names no digest, and the container does not carry the [Put Blob] invocation that `_put` awaits and a successful receipt for it.
1. `args.blob` names no digest, and the [put blob receipt] is not issued by the subject of the [Put Blob] invocation, its signature does not verify, or it reports no digest.
1. `args.blob` names no digest, and the [Put Blob] invocation's `body` does not match `args.blob`, or its `destination` is not an allocation for `args.space` of this size and digest code.
1. `args.blob` names no digest, and the digest the storage node computed for the received content differs from the one the [put blob receipt] reports _(error name `BlobDigestMismatch`)_.

Invocation MUST succeed otherwise, including when the allocation has passed its expiry and content has been delivered. Success value MUST be an object with a `site` field set to the link of the [location commitment] invocation and a `pdp` field set to an [await][promise] on the result of a [`/pdp/accept`][PDP accept] task.

#### Accept Blob Receipt Schema

```ipldsch
type AcceptResult union {
  | AcceptOK "ok"
  | Error    "error"
} representation keyed

type AcceptOK struct {
  site Link    # link to the /assert/location invocation
  pdp  AwaitOK # promise of the /pdp/accept task result
}
```

<details>
<summary>Go syntax</summary>

```go
type AcceptOK struct {
	Site cid.Cid `cborgen:"site"`
	PDP  AwaitOK `cborgen:"pdp"`
}
```

</details>

The `out.ok.site` field MUST be set to the link of the [location commitment] invocation issued by the storage node. Note that unlike awaited task links elsewhere in this specification, this is a link to the signed invocation itself.

The [location commitment] invocation MUST be transmitted in the [container][UCAN container] alongside the accept blob receipt.

The `out.ok.pdp` field MUST be set to an [await][promise] on the result of a [`/pdp/accept`][PDP accept] task, which completes when the blob has been aggregated and the aggregate root added to the storage node's proof of data possession dataset. The `/pdp/accept` invocation MUST be transmitted in the [container][UCAN container] alongside the accept blob receipt. Proof of data possession is described in the [PDP protocol].

## Location Commitment

A location commitment represents a commitment from the issuer to the audience that content matching the `content` [multihash] can be read via HTTP [range request]s from the committed locations.

### Location Commitment Invocation

A location commitment is issued as an [invocation][UCAN invocation] of the `/assert/location` capability, signed by the storage node — it is a verifiable claim, not a task to be executed. Consumers of location commitments SHOULD verify the signature against the DID document of the issuer, as described under [Storage Node][storage node], and that the issuer is a storage node they recognize.

#### Location Commitment Arguments Schema

```ipldsch
type LocationArguments struct {
  space    String   # DID of the space the content was added to
  content  Bytes    # multihash digest of the committed content
  location [String] # URLs the content can be read from
  range    optional Range
}

type Range struct {
  start Int          # offset of the first byte
  end   optional Int # offset of the last byte (inclusive)
}
```

<details>
<summary>Go syntax</summary>

```go
type LocationArguments struct {
	Space    did.DID             `cborgen:"space"`
	Content  multihash.Multihash `cborgen:"content"`
	Location []string            `cborgen:"location"`
	Range    *Range              `cborgen:"range,omitempty"`
}

type Range struct {
	Start uint64  `cborgen:"start"`
	End   *uint64 `cborgen:"end,omitempty"`
}
```

</details>

The `args.content` field MUST be set to the [multihash] of the committed content.

The `args.location` field MUST be set to a list of URLs from which the committed content can be read.

The optional `args.range` field, if present, MUST describe the byte range at which the content can be read from the committed locations. `start` is the offset of the first byte and the optional `end` is the offset of the last byte _(inclusive)_.

The `iat` field MUST be set to the time the commitment was issued.

#### Location Commitment Example

```jsonc
{ // "/": "bafy..site" (invocation link)
  "iss": "did:web:storage-node.example.com",
  "aud": "did:web:storage-node.example.com",
  "sub": "did:web:storage-node.example.com",
  "cmd": "/assert/location",
  "args": {
    // space the content was added to
    "space": "did:key:zAliceSpace",
    // multihash of the committed content
    "content": { "/": { "bytes": "mEi...sfKg" } },
    // content is available from these urls
    "location": ["https://storage-node.example.com/blob/zQm..."],
    // at this byte range
    "range": {
      "start": 0,
      "end": 2097151
    }
  },
  "prf": [],
  "nonce": { "/": { "bytes": "c2l0ZQ" } },
  // does not expire
  "exp": null,
  // time the commitment was issued
  "iat": 1735689500
}
```

## List Blob

An authorized agent MAY invoke the `/blob/list` capability on the [space] subject to list blobs added to it at the time of invocation.

### List Blob Invocation

#### List Blob Arguments Schema

```ipldsch
type ListArguments struct {
  cursor optional String # cursor to start listing from
  size   optional Int    # desired page size
}
```

<details>
<summary>Go syntax</summary>

```go
type ListArguments struct {
	Cursor *string `cborgen:"cursor,omitempty"`
	Size   *uint64 `cborgen:"size,omitempty"`
}
```

</details>

The optional `args.cursor` MAY be specified in order to paginate over the list of the added blobs.

The optional `args.size` MAY be specified to signal desired page size, that is number of items in the result.

#### List Blob Invocation Example

Shown invocation example illustrates Alice requesting a page of the list of blobs stored on their space.

```jsonc
{ // "/": "bafy..list"
  "iss": "did:key:zAlice",
  "aud": "did:web:upload.example.com",
  "sub": "did:key:zAliceSpace",
  "cmd": "/blob/list",
  "args": {
    // cursor where to start listing from
    "cursor": "cursor-value-from-previous-invocation",
    // size of page
    "size": 40
  },
  "prf": [{ "/": "bafy..dlgAliceSpace" }],
  "nonce": { "/": { "bytes": "bGlzdA" } },
  "exp": 1735689600
}
```

### List Blob Receipt

#### List Blob Receipt Schema

```ipldsch
type ListResult union {
  | ListOK "ok"
  | Error  "error"
} representation keyed

type ListOK struct {
  cursor  optional String # cursor to fetch the next page from
  results [ListBlobItem]
}

type ListBlobItem struct {
  blob       Blob
  insertedAt Int # Unix timestamp (seconds) the blob was added
}
```

<details>
<summary>Go syntax</summary>

```go
type ListOK struct {
	Cursor  *string        `cborgen:"cursor,omitempty"`
	Results []ListBlobItem `cborgen:"results"`
}

type ListBlobItem struct {
	Blob       Blob  `cborgen:"blob"`
	InsertedAt int64 `cborgen:"insertedAt"`
}
```

</details>

The `out.ok.results` field MUST be set to the page of listed blobs. The `insertedAt` field of each item MUST be set to the Unix timestamp (in seconds precision) at which the blob was added to the space.

The optional `out.ok.cursor` field, if present, MAY be passed as the `cursor` argument of a subsequent invocation to fetch the next page.

#### List Blob Receipt Example

An example receipt for the above `/blob/list` invocation:

```jsonc
{
  "iss": "did:web:upload.example.com",
  "sub": "did:web:upload.example.com",
  "cmd": "/ucan/assert/receipt",
  "args": {
    // refers to the invocation from the example
    "ran": { "/": "bafy..list" },
    "out": {
      "ok": {
        // cursor where to start listing from on next call
        "cursor": "cursor-value-for-next-invocation",
        "results": [
          {
            "blob": {
              "digest": { "/": { "bytes": "mEi...sfKg" } },
              "size": 100
            },
            // Unix timestamp (in seconds precision) the blob was added
            "insertedAt": 1713282562
          }
          // ...
        ]
      }
    }
  },
  "iat": 1735689500
}
```

## Remove Blob

An authorized agent MAY invoke the `/blob/remove` capability on the [space] subject to release the space's claim on an [accepted][blob lifecycle] blob.

Removal releases only the invoking space's claim: content is physically deleted from storage nodes only once no space claims the digest at all. An [allocated][blob lifecycle] blob — one that was added but never accepted — is abandoned with [Abort Blob] instead.

### Remove Blob Invocation

#### Remove Blob Arguments Schema

```ipldsch
type RemoveArguments struct {
  digest Bytes # multihash digest of the blob to remove
}
```

<details>
<summary>Go syntax</summary>

```go
type RemoveArguments struct {
	Digest multihash.Multihash `cborgen:"digest"`
}
```

</details>

The `args.digest` field MUST be a [multihash] digest of the blob payload bytes. Implementation SHOULD support SHA2-256 algorithm. Implementation MAY in addition support other hashing algorithms.

#### Remove Blob Invocation Example

Shown invocation example illustrates Alice requesting to remove a blob stored on their space:

```jsonc
{ // "/": "bafy..remove"
  "iss": "did:key:zAlice",
  "aud": "did:web:upload.example.com",
  "sub": "did:key:zAliceSpace",
  "cmd": "/blob/remove",
  "args": {
    // multihash of the blob as byte array
    "digest": { "/": { "bytes": "mEi...sfKg" } }
  },
  "prf": [{ "/": "bafy..dlgAliceSpace" }],
  "nonce": { "/": { "bytes": "cmVtb3Zl" } },
  "exp": 1735689600
}
```

### Remove Blob Receipt

Executing the invocation, the upload service MUST recover every storage node holding the blob — including replicas — invoke [Release Blob] on each of them whose claim nothing else in the space relies on, and deregister the blob from the space last, so that the records needed to recover the storage nodes survive for a retry should forwarding fail.

Storage nodes MAY be recovered from the invocation log: the receipt of the [Add Blob] task that registered the blob awaits the [Accept Blob] task, whose subject is the storage node holding the blob.

A storage node keeps one claim for each digest and space, and a piece of one of the space's [stripes][erasure coding protocol] with the same digest on the same storage node relies on the same claim. The upload service MUST NOT invoke [Release Blob] on such a storage node: the claim stays until the stripe is removed.

Release forwarding is best-effort: a failed [Release Blob] MUST NOT fail the removal. Release is idempotent, so a missed storage node MAY be reconciled by retries or provider hygiene processes.

Removal MUST be idempotent: removing a blob that is unknown or already removed MUST succeed.

#### Remove Blob Receipt Schema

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

## Release Blob

The upload service MAY invoke the `/blob/release` capability on a storage node subject to drop a space's claim on an [accepted][blob lifecycle] blob. It is the translation of a [Remove Blob] invocation to a storage node holding the blob. The upload service also invokes it for a piece of a stripe, when the space [removes the stripe][Remove Stripe] or the stripe [fails][Accept Stripe] after the storage node accepted the piece.

The storage node is the subject of this capability: a storage node delegates it to the upload service when it joins the network. The space releasing its claim travels in the arguments.

### Release Blob Invocation

#### Release Blob Arguments Schema

```ipldsch
type ReleaseArguments struct {
  space  String # DID of the space releasing its claim
  digest Bytes  # multihash digest of the blob
  cause  Link   # task that justifies the release
}
```

<details>
<summary>Go syntax</summary>

```go
type ReleaseArguments struct {
	Space  did.DID             `cborgen:"space"`
	Digest multihash.Multihash `cborgen:"digest"`
	Cause  cid.Cid             `cborgen:"cause"`
}
```

</details>

The `args.space` field MUST be set to the [DID] of the space releasing its claim. The space is explicit — matching [Allocate Blob] and [Accept Blob] — because the invocation subject is the storage node.

The `args.digest` field MUST be a [multihash] digest of the blob payload bytes.

The `args.cause` field MUST be set to the [task][UCAN task] link of the task that justifies the release: a [Remove Blob], [Remove Stripe] or [Accept Stripe] task. The linked invocation MUST be transmitted in the request [container][UCAN container]. The storage node does not take the upload service's word that the claim is to be dropped, and checks the cause as [Release Blob Causes] describes.

#### Release Blob Invocation Example

```jsonc
{ // "/": "bafy..release"
  "iss": "did:web:upload.example.com",
  "aud": "did:web:storage-node.example.com",
  "sub": "did:web:storage-node.example.com",
  "cmd": "/blob/release",
  "args": {
    // space releasing its claim
    "space": "did:key:zAliceSpace",
    // multihash of the blob as byte array
    "digest": { "/": { "bytes": "mEi...sfKg" } },
    // task that caused this invocation
    "cause": { "/": "bafy..remove" }
  },
  "prf": [{ "/": "bafy..dlgStorageNode" }],
  "nonce": { "/": { "bytes": "cmVsZWFzZQ" } },
  "exp": 1735689600
}
```

### Release Blob Receipt

Invocation MUST fail if the invocation linked from `args.cause` is not present in the request [container][UCAN container], or is not a [Remove Blob], [Remove Stripe] or [Accept Stripe] task _(error name `UnknownCause`)_. Invocation MUST fail if the linked invocation fails the checks for its command in [Release Blob Causes] _(error name `InvalidCause`)_.

The storage node MUST drop the space's allocation, acceptance and location claim for the blob. Blob bytes MUST be retained while any other space holds a claim on the digest. Once no claims remain the bytes MAY be deleted. Deletion SHOULD be performed asynchronously, re-verifying that no claims exist — and retiring the blob from the node's [proof of data possession][PDP protocol] dataset — before any destructive step is taken.

Release MUST be idempotent: releasing a blob the space holds no claim on MUST succeed.

#### Release Blob Receipt Schema

```ipldsch
type ReleaseResult union {
  | ReleaseOK "ok"
  | Error     "error"
} representation keyed

type ReleaseOK struct {}
```

<details>
<summary>Go syntax</summary>

```go
type ReleaseOK struct{}
```

</details>

### Release Blob Causes

A removal by the space travels with its proofs. The storage node MUST check that it is a valid invocation whose subject is `args.space`, with a proof chain rooted at the space, and that it is one of:

- A [Remove Blob] task whose digest equals `args.digest`.
- A [Remove Stripe] task. A stripe is removed by the link of its [stripe record], which names no digest, so the `meta` field of the release MUST hold the record under the key `record`, as its DAG-CBOR bytes. The storage node MUST check that the link of the record is the `stripe` the removal names, and that the record holds `args.digest`: as one of the `pieces` of a Reed-Solomon stripe, or as the `digest` of a copies stripe.

A stripe that failed was never stored, so the space has no removal to issue for it. Its cause is the [Accept Stripe] task that failed. The request [container][UCAN container] MUST also carry the receipt of that task, and the space's [Add Stripe] invocation with its proofs. The storage node MUST check that:

1. The [Accept Stripe] invocation and its receipt are signed by the issuer of the release, and the receipt is a failure.
1. The `space` in the task's arguments equals `args.space`.
1. The [Accept Blob] task that made the storage node's claim on `args.digest` for `args.space` is one of those the task's `_accept` names.
1. The allocation that claim accepted names the [Add Stripe] task as its `cause`, and that invocation is valid, with `args.space` as its subject and a proof chain rooted at the space.

The last two checks tie the release to the space: only a piece allocated for a stripe the space added can be released this way. Both tasks are issued when the stripe is added, and the stripe may fail after they expire. The storage node MUST validate the [Add Stripe] invocation as of the moment before its expiry, and MUST NOT check the expiry of the [Accept Stripe] invocation, whose receipt shows that it ran.

A storage node records, for each claim, the [Accept Blob] task that made it and the allocation it accepted.

## Abort Blob

An authorized agent MAY invoke the `/blob/abort` capability on the [space] subject to abandon an in-flight upload — an [allocated][blob lifecycle] blob that was added but never accepted. The upload is identified by the [Add Blob] task that started it, so an upload made [without a digest][adding a blob without its digest] can be aborted before its digest is known.

### Abort Blob Invocation

#### Abort Blob Arguments Schema

```ipldsch
type AbortArguments struct {
  add Link # /blob/add task that started the upload
}
```

<details>
<summary>Go syntax</summary>

```go
type AbortArguments struct {
	Add cid.Cid `cborgen:"add"`
}
```

</details>

The `args.add` field MUST be set to the [task][UCAN task] link of the [Add Blob] task that started the upload. An allocated blob has no registration to look the storage node up by, so the upload service recovers the storage node and the [Allocate Blob] task from the linked task's receipt chain: the [Add Blob] receipt awaits the [Accept Blob] task, whose subject is the storage node, and the [Put Blob] task that [Accept Blob] awaits names the [Allocate Blob] task as its destination.

#### Abort Blob Invocation Example

Shown invocation example illustrates Alice abandoning an upload to their space:

```jsonc
{ // "/": "bafy..abort"
  "iss": "did:key:zAlice",
  "aud": "did:web:upload.example.com",
  "sub": "did:key:zAliceSpace",
  "cmd": "/blob/abort",
  "args": {
    // the /blob/add task that started the upload
    "add": { "/": "bafy..add" }
  },
  "prf": [{ "/": "bafy..dlgAliceSpace" }],
  "nonce": { "/": { "bytes": "YWJvcnQ" } },
  "exp": 1735689600
}
```

### Abort Blob Receipt

Invocation MUST fail if any of the following is true:

1. `args.add` is missing, does not link to an [Add Blob] task the upload service knows, or links to one whose subject is not the subject of the abort _(error name `MissingCause`)_. The last check stops a space from aborting another space's upload, since [Reject Blob] does not carry the space.
1. The storage node has accepted the blob through this allocation _(error name `BlobAccepted`, surfaced from [Reject Blob])_. An accepted blob is removed with [Remove Blob] instead.

Executing the invocation, the upload service MUST invoke [Reject Blob] on the recovered storage node, naming the recovered [Allocate Blob] task. No other upload service state changes: an allocated blob is not registered, since registration only happens at acceptance.

Abort MUST be idempotent: aborting an upload that is unknown to the storage node or already rejected MUST succeed.

#### Abort Blob Receipt Schema

```ipldsch
type AbortResult union {
  | AbortOK "ok"
  | Error   "error"
} representation keyed

type AbortOK struct {}
```

<details>
<summary>Go syntax</summary>

```go
type AbortOK struct{}
```

</details>

## Reject Blob

The upload service MAY invoke the `/blob/reject` capability on a storage node subject to drop an [allocation][blob lifecycle] for a blob that was never accepted. It is the translation of an [Abort Blob] invocation to the storage node holding the allocation.

The storage node is the subject of this capability: a storage node delegates it to the upload service when it joins the network. The allocation is named by the [Allocate Blob] task that made it, and records the space and blob it is for.

### Reject Blob Invocation

#### Reject Blob Arguments Schema

```ipldsch
type RejectArguments struct {
  allocation Link # /blob/allocate task whose allocation is dropped
}
```

<details>
<summary>Go syntax</summary>

```go
type RejectArguments struct {
	Allocation cid.Cid `cborgen:"allocation"`
}
```

</details>

The `args.allocation` field MUST be set to the [task][UCAN task] link of the [Allocate Blob] task whose allocation is dropped.

#### Reject Blob Invocation Example

```jsonc
{ // "/": "bafy..reject"
  "iss": "did:web:upload.example.com",
  "aud": "did:web:storage-node.example.com",
  "sub": "did:web:storage-node.example.com",
  "cmd": "/blob/reject",
  "args": {
    // the /blob/allocate task whose allocation is dropped
    "allocation": { "/": "bafy..alloc" }
  },
  "prf": [{ "/": "bafy..dlgStorageNode" }],
  "nonce": { "/": { "bytes": "cmVqZWN0" } },
  "exp": 1735689600
}
```

### Reject Blob Receipt

Invocation MUST fail if the named allocation was itself accepted _(error name `BlobAccepted`)_ — an accepted blob is released with [Release Blob] instead. The guard is scoped to the allocation: an acceptance of the same digest through another allocation, by the same space or another, MUST NOT block the rejection, since otherwise one upload's acceptance would strand another upload's allocation until it expired.

The storage node MUST drop the named allocation and only that one. If a later [Allocate Blob] of the same digest in the same space has replaced it, the storage node MUST leave the later allocation in place. Received bytes MAY be deleted once no space holds an allocation or acceptance for the digest, subject to the same asynchronous deletion safeguards as [Release Blob]. Data received for an allocation [without a digest][adding a blob without its digest] that never makes a claim on a digest MAY be deleted at once.

Reject MUST be idempotent: rejecting an unknown or already-rejected allocation MUST succeed.

#### Reject Blob Receipt Schema

```ipldsch
type RejectResult union {
  | RejectOK "ok"
  | Error    "error"
} representation keyed

type RejectOK struct {}
```

<details>
<summary>Go syntax</summary>

```go
type RejectOK struct{}
```

</details>

# Adding a Blob Without Its Digest

A client that knows the size of a blob but not its digest MAY add it by naming only the hash function, in `blob.digestCode`. This lets a proxy, such as an S3 gateway, stream data to a storage node as it arrives instead of storing the whole blob to hash it first. The client and the storage node each compute the digest as the data passes, and [Accept Blob] succeeds only if the two match.

The flow is the one shown in the [Add Blob Diagram], with these differences:

1. The [Add Blob] task carries a `nonce`, and its link identifies the upload: the [Put Blob] subject is derived from it.
1. The [Allocate Blob] receipt always carries an address, and the storage node hashes the body of the `PUT` as it receives it.
1. The [put blob receipt] reports the digest the client computed while sending.
1. The [Accept Blob] invocation takes its digest from that receipt, which travels with it, and fails with `BlobDigestMismatch` if the storage node computed a different one.

The [location commitment] names the agreed digest. A client MUST record it, since [Remove Blob] identifies an accepted blob by its digest. An upload is abandoned with [Abort Blob] before or after its data is sent.

When the agreed digest matches content the storage node already holds, the newly received copy is a duplicate, and the storage node MAY delete it once the blob is accepted.

## Example

An S3 gateway adds a 2MiB blob to Alice's space without knowing its digest. The digest code `18` (`0x12`) is SHA2-256.

```jsonc
{ // "/": "bafy..add"
  "iss": "did:web:s3.example.com",
  "aud": "did:web:upload.example.com",
  "sub": "did:key:zAliceSpace",
  "cmd": "/blob/add",
  "args": {
    "blob": {
      // multihash function code for the digest to come (sha2-256)
      "digestCode": 18,
      "size": 2097152
    }
  },
  "prf": [{ "/": "bafy..dlgAliceSpace" }],
  // required when the blob names no digest
  "nonce": { "/": { "bytes": "dHJhaWxlcg" } },
  "exp": 1735689600
}
```

The upload service allocates on a storage node that supports the digest code. The [Put Blob] task it returns names the digest code, and its subject is derived from the [Add Blob] task link:

```jsonc
{ // "/": "bafy..put"
  // Ed25519 key derived from the /blob/add task link
  "iss": "did:key:zAdd...der",
  "aud": "did:key:zAdd...der",
  "sub": "did:key:zAdd...der",
  "cmd": "/http/put",
  "args": {
    "body": {
      "digestCode": 18,
      "size": 2097152
    },
    "destination": { "await/ok": { "/": "bafy..alloc" } }
  },
  "meta": {
    "keys": {
      "id": "did:key:zAdd...der",
      "keys": {
        "did:key:zAdd...der": { "/": { "bytes": "gCY...priv" } }
      }
    }
  },
  "prf": [],
  "nonce": { "/": { "bytes": "cHV0" } },
  "exp": 1735689600
}
```

The [Accept Blob] task names the digest code too, so its link can still be derived from its arguments:

```jsonc
{ // "/": "bafy..accept"
  "iss": "did:web:upload.example.com",
  "aud": "did:web:storage-node.example.com",
  "sub": "did:web:storage-node.example.com",
  "cmd": "/blob/accept",
  "args": {
    "space": "did:key:zAliceSpace",
    "blob": {
      "digestCode": 18,
      "size": 2097152
    },
    // resolves to the /http/put result, which carries the digest
    "_put": { "await/ok": { "/": "bafy..put" } }
  },
  "prf": [{ "/": "bafy..dlgStorageNode" }],
  "nonce": { "/": { "bytes": "" } },
  "exp": 1735689600
}
```

The gateway sends a `PUT` of exactly 2,097,152 bytes to the allocated address, hashing the bytes as it sends them, then issues the [put blob receipt] with the derived key and delivers it with the [UCAN conclusion] capability:

```jsonc
{
  "iss": "did:key:zAdd...der",
  "sub": "did:key:zAdd...der",
  "cmd": "/ucan/assert/receipt",
  "args": {
    "ran": { "/": "bafy..put" },
    "out": {
      "ok": {
        "blob": {
          // digest the gateway computed while sending
          "digest": { "/": { "bytes": "EiC...9xQw" } }
        }
      }
    }
  },
  "iat": 1735689560
}
```

The upload service invokes [Accept Blob] with this receipt in the container. If the storage node computed the same digest, it issues a [location commitment] for `EiC...9xQw`. If the bytes were corrupted in transit, the digests differ and the accept fails:

```jsonc
{
  "iss": "did:web:storage-node.example.com",
  "sub": "did:web:storage-node.example.com",
  "cmd": "/ucan/assert/receipt",
  "args": {
    "ran": { "/": "bafy..accept" },
    "out": {
      "error": {
        "name": "BlobDigestMismatch",
        "message": "received data hashes to EiC...a1Rk, /http/put reports EiC...9xQw"
      }
    }
  },
  "iat": 1735689570
}
```

No location commitment is issued, and the allocation is released when the client aborts the upload or the allocation expires.

## Security Considerations

The storage node commits to the digest it computed from the data it received, and accepts only when that digest matches the one the client reports, so a client cannot obtain a location commitment for data it did not send.

Anyone who holds the [Add Blob] task link can derive the [Put Blob] key and issue a put receipt with another digest. Such a receipt can only make the [Accept Blob] task fail with `BlobDigestMismatch`. It can disrupt that one upload, but cannot make the storage node commit to data it does not hold, as is already true of anyone who holds a blob digest.

[multihash]:https://github.com/multiformats/multihash
[IPLD Schema]:https://ipld.io/docs/schemas/
[multicodec]:https://github.com/multiformats/multicodec
[space]:#space
[storage node]:#storage-node
[subject]:#roles
[blob lifecycle]:#blob-lifecycle
[location commitment]:#location-commitment
[add blob]:#add-blob
[Remove Blob]:#remove-blob
[Release Blob]:#release-blob
[Release Blob Causes]:#release-blob-causes
[Abort Blob]:#abort-blob
[Reject Blob]:#reject-blob
[add blob task container]:#add-blob-promised-tasks
[Put Blob]:#put-blob
[put blob receipt]:#put-blob-receipt
[Allocate Blob]:#allocate-blob
[Accept Blob]:#accept-blob
[Add Blob Diagram]:#add-blob-diagram
[adding a blob without its digest]:#adding-a-blob-without-its-digest
[accept blob receipt]:#accept-blob-receipt
[DID]:https://www.w3.org/TR/did-core/
[range request]:https://developer.mozilla.org/en-US/docs/Web/HTTP/Range_requests
[`did:key`]:https://w3c-ccg.github.io/did-key-spec/
[`did:web`]:https://w3c-ccg.github.io/did-method-web/
[Ed25519]:https://en.wikipedia.org/wiki/EdDSA#Ed25519
[UCAN conclusion]:./ucan.md#conclusion
[receipt]:./ucan.md#receipt
[provisioned with a provider]:./provider.md
[PDP protocol]:./pdp.md
[Add Stripe]:./stripe.md#add-stripe
[Accept Stripe]:./stripe.md#accept-stripe
[Remove Stripe]:./stripe.md#remove-stripe
[stripe record]:./stripe.md#stripe-record
[erasure coding protocol]:./stripe.md
[PDP accept]:./pdp.md#pdp-accept
[principal]:https://github.com/ucan-wg/spec#principals
[UCAN]:https://github.com/ucan-wg/spec
[UCAN delegation]:https://github.com/ucan-wg/delegation
[UCAN invocation]:https://github.com/ucan-wg/invocation
[UCAN task]:https://github.com/ucan-wg/invocation#task
[UCAN promise]:https://github.com/ucan-wg/promise
[UCAN container]:https://github.com/ucan-wg/container
[command]:https://github.com/ucan-wg/spec#command
[promise]:https://github.com/ucan-wg/promise
