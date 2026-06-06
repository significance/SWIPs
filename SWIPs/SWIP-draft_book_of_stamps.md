---
SWIP: <to be assigned>
title: Book of Stamps Portable Key File
author: sig (@significance)
status: Draft
type: Standards Track
category: Interface
created: 2026-05-13
updated: 2026-06-06
---

## Simple Summary

A text-based file format that bundles the private key of a postage batch owner with batch metadata and bucket utilisation state, so that batch credentials can be distributed as a single portable file.

## Abstract

Using a Swarm postage batch requires both the batch identifier and the private key of the address that owns it. These two pieces of information are typically configured separately, which introduces friction when batches are purchased on behalf of others or transferred between applications. This proposal defines the **Book of Stamps** format: a PEM-style text file carrying RFC 822 headers for batch metadata, an optional trie-compressed bucket state rendered in xxd notation, and a base64-encoded secp256k1 private key in the body. The format accommodates both freshly minted batches and partially consumed ones, preserving enough state for client-side stamping to be suspended in one application and resumed in another.

## Motivation

The word *book* is borrowed from philately. A book of stamps is a small folded card containing a sheet of adhesive postage stamps, sold at post offices and vending machines for the convenience of the buyer. The analogy is deliberate: a Book of Stamps file is a compact, self-contained unit of postage, ready for use.

Three scenarios motivate the format:

1. **Third-party provisioning.** A stamp vending machine generates an ephemeral wallet, purchases a batch on Gnosis chain with that wallet as owner, and hands the user a single file. Without a standard format, the user would need to copy a private key and a batch identifier separately into their application.

2. **Application migration.** A user moves from one Swarm client to another. The Book of Stamps file carries everything needed to resume uploading — including the per-bucket stamp counters — in one import.

3. **Delegation of upload rights.** An organisation purchases batches centrally and distributes Book of Stamps files to team members. Each file is self-contained; the recipient needs no further configuration.

## Specification

### Envelope

The file is plain UTF-8 text. It opens with the delimiter `-----BEGIN BOOK OF STAMPS-----` and closes with `-----END BOOK OF STAMPS-----`. Content between the delimiters is divided into two sections — headers and body — separated by a single blank line.

```
-----BEGIN BOOK OF STAMPS-----
Version: 1
Batch-Id: <64 hex characters>
Owner: <40 hex characters>
Depth: <integer>
Bucket-Depth: <integer>
Amount: <integer>
Usage: <usage representation>

<base64-encoded private key>
-----END BOOK OF STAMPS-----
```

A trailing newline after the closing delimiter is permitted but not required.

### Headers

Headers follow RFC 822 conventions: a case-sensitive field name, a colon, a single space, and the value. Each header occupies one line. All headers are required.

| Header | Format | Description |
|--------|--------|-------------|
| `Version` | decimal integer | Format version. MUST be `1` for this specification. |
| `Batch-Id` | 64 hex characters | The 32-byte postage batch identifier, without `0x` prefix. |
| `Owner` | 40 hex characters | The Ethereum address of the batch owner wallet, without `0x` prefix. |
| `Depth` | decimal integer | Batch depth $d$. The batch can accommodate $2^d$ chunks. |
| `Bucket-Depth` | decimal integer | Bucket depth $b$. The stamper distributes chunks across $2^b$ buckets. |
| `Amount` | decimal integer | Balance per chunk, denominated in plurs (the smallest unit of BZZ: $1\ \text{BZZ} = 10^{16}\ \text{plurs}$). |
| `Usage` | see below | A summary of batch utilisation, optionally followed by encoded bucket state. |

A blank line terminates the header section.

### Usage field

The `Usage` header describes how much of the batch has been consumed. It takes one of two forms.

**Fresh form.** When no per-bucket state is present — either because the batch has not been used, or because every bucket counter is zero — the field contains a fraction:

$$
\texttt{Usage: } u \texttt{/} 2^d
$$

where $u$ is the total number of stamps consumed across all buckets and $d$ is the batch depth. Example: `Usage: 0/1048576` for a fresh depth-20 batch.

**Stateful form.** When one or more buckets have non-zero counters, the bucket state is preserved so that a receiving application can resume stamping from the correct position. The field contains the fraction, a byte count, and the word `bytes`, followed on subsequent lines by the trie-encoded state rendered in xxd notation:

```
Usage: 18/1048576 87 bytes
00000000: 0110 1401 0101 0101 0101 0101 0101 0101  ................
00000010: 0101 0102 0500 0000 0000 0000 0000 0100  ................
```

The binary data within the xxd block is a trie-encoded representation of the bucket array, described in the following sections.

### Trie encoding

The bucket array — a sequence of $2^b$ unsigned 32-bit integers — is compressed into a binary trie. The encoding exploits the sparsity typical of partially-used batches: an empty batch compresses to four bytes; a batch with a handful of used buckets compresses to tens of bytes rather than the $2^{18}$ bytes of an uncompressed array.

#### Header

The first three bytes of the encoded form carry format metadata:

| Offset | Field | Value |
|--------|-------|-------|
| 0 | version | Trie encoding version. MUST be `0x01`. |
| 1 | bucketDepth | The bucket depth parameter $b$. |
| 2 | batchDepth | The batch depth parameter $d$. |

#### Node tags

After the header, the trie is a recursive structure of tagged nodes. Each node begins with a single-byte tag:

| Tag | Name | Meaning |
|-----|------|---------|
| `0x00` | ZERO | The entire subtree is zero. No further data follows. |
| `0x01` | BRANCH | The subtree is split in two. The left child follows immediately, then the right. |
| `0x02` | DATA | A leaf node. The bucket counter follows, encoded as a LEB128 unsigned varint. |

The root node spans the full bucket array. At each BRANCH, the range is halved: the left child covers the lower indices, the right child the upper. Recursion terminates when a subtree is entirely zero (tag ZERO) or when the range contains a single bucket (tag DATA).

#### LEB128 varints

Counter values are encoded using unsigned LEB128 (Little-Endian Base 128). Each byte contributes seven bits of data; the high bit indicates whether another byte follows. The encoding is the same as that used in WebAssembly, DWARF, and Protocol Buffers.

Examples: the value $5$ encodes as `0x05`; the value $300$ encodes as `0xAC 0x02`.

### Xxd notation

The trie-encoded bytes are rendered in xxd format for human readability and safe embedding within the text envelope. Each line contains:

- An eight-character hexadecimal offset, followed by a colon and a space.
- Up to eight groups of two bytes each (four hex digits per group), space-separated.
- Two spaces, then the ASCII interpretation of the same bytes. Printable characters (`0x20` through `0x7E`) appear as themselves; all others appear as a period.

Lines are 16 bytes wide. The final line may be shorter. The format is identical to the output of the Unix `xxd` utility.

```
00000000: 0110 1400 0102 0305 0001 0200 0000 0000  ................
00000010: 0000 0000 0000 00                        .......
```

Parsers locate the hex portion by splitting on the colon and then on the double-space separator. Hex groups are read left to right, two characters at a time.

### Body

The body section — everything between the blank line and the closing delimiter — contains the base64 (RFC 4648 §4) encoding of the raw 32-byte secp256k1 private key belonging to the batch owner wallet. Lines SHOULD be wrapped at 64 characters, following PEM convention. For a 32-byte key the base64 output is 44 characters, fitting on a single unwrapped line.

### Filename convention

Files use the `.txt` extension and follow the naming pattern:

```
book-of-stamps-<first 8 hex characters of Batch-Id>.txt
```

### MIME type

The recommended MIME type is `text/plain; charset=utf-8`. No dedicated media type registration is proposed at this time.

### Parsing algorithm

1. Locate the opening and closing delimiters. Reject the input if either is absent or if the closing delimiter precedes the opening one. Content before the opening delimiter is ignored, permitting embedding within larger documents.
2. Between the delimiters, read lines as headers until the first blank line. Each header is split on the first occurrence of `: ` (colon-space). Lines matching the pattern `^[0-9a-f]{8}:` are xxd data belonging to the preceding Usage header.
3. Verify that all required headers are present.
4. If xxd lines were collected, decode them from xxd notation and then from the trie encoding to reconstruct the bucket array.
5. Concatenate the remaining non-empty lines after the blank separator and decode the result as base64 to obtain the 32-byte private key.

### On-chain verification

Applications importing a Book of Stamps SHOULD verify the batch on-chain before use:

1. Call `batches(bytes32)` on the PostageStamp contract (`0x45a1502382541Cd610CC9068e88727426b696293` on Gnosis chain, chain ID 100) with the `Batch-Id`.
2. Verify the returned `owner` matches the `Owner` header.
3. Verify the returned `depth` matches the `Depth` header.
4. Verify the normalised balance is greater than zero, indicating the batch has not expired.

### Security considerations

- **Ephemeral key.** Each Book of Stamps contains a unique private key generated for the sole purpose of stamping chunks for that batch. The key does not hold funds and MUST NOT be reused across batches or repurposed for other operations. One key per book, one book per batch.
- **Key material.** Although the key holds no funds, it grants control over the postage batch. Files should be handled with care to prevent unauthorised use of the batch.
- **Untrusted sources.** Applications SHOULD warn users before importing a Book of Stamps from an untrusted origin.
- **Transport.** Files SHOULD NOT be transmitted over unencrypted channels.
- **Owner verification.** On import, applications SHOULD derive the Ethereum address from the private key and compare it with the `Owner` header to detect tampering.

## Rationale

**PEM-style delimiters** were chosen because they are universally recognised, trivially greppable, and visually distinct within a terminal or text editor. The header section adds structured metadata without requiring a binary parser.

**RFC 822 headers** over JSON or TOML: the header section is deliberately flat — key-value pairs with no nesting. This keeps parsing to a handful of string operations in any language. JSON would introduce quoting and brace-matching for no benefit in a flat schema.

**Trie-compressed xxd** for bucket state, rather than raw base64 of the full array: a $2^{16}$-entry `Uint32Array` occupies 262,144 bytes uncompressed. For a typical partially-used batch with a few hundred active buckets, the trie compresses this to a few hundred bytes. Rendering the compressed bytes in xxd notation serves two purposes — it is human-inspectable (useful during debugging and audits) and it avoids binary content within the text envelope.

**LEB128 varints** for counter values: the encoding is widely implemented, self-delimiting, and compact for the small counter values that dominate in practice.

**Base64 body** rather than hex: consistent with PEM convention and more compact (44 characters for 32 bytes versus 64 hex characters).

**`.txt` extension** rather than `.pem`: the file contains application-specific metadata beyond a bare key. The `.txt` extension avoids confusion with standard PEM key files and ensures the file opens in a text editor by default, where the user can inspect its contents.

## Backwards Compatibility

This is a new format. No existing implementations or file formats are affected.

## Test Cases

### 1. Fresh batch

A depth-20 batch with no stamps consumed and a private key of 32 `0x42` bytes:

```
-----BEGIN BOOK OF STAMPS-----
Version: 1
Batch-Id: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
Owner: bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
Depth: 20
Bucket-Depth: 16
Amount: 1000000000
Usage: 0/1048576

QkJCQkJCQkJCQkJCQkJCQkJCQkJCQkJCQkJCQkJCQkI=
-----END BOOK OF STAMPS-----
```

### 2. Partially-used batch

The same batch after consuming 5 stamps in bucket 0, 12 in bucket 1000, and 1 in bucket 65535:

```
-----BEGIN BOOK OF STAMPS-----
Version: 1
Batch-Id: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
Owner: bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
Depth: 20
Bucket-Depth: 16
Amount: 1000000000
Usage: 18/1048576 87 bytes
00000000: 0110 1401 0101 0101 0101 0101 0101 0101  ................
00000010: 0101 0102 0500 0000 0000 0000 0000 0100  ................
00000020: 0100 0100 0100 0101 0001 0101 020c 0000  ................
00000030: 0000 0000 0000 0001 0001 0001 0001 0001  ................
00000040: 0001 0001 0001 0001 0001 0001 0001 0001  ................
00000050: 0001 0001 0002 01                        .......

QkJCQkJCQkJCQkJCQkJCQkJCQkJCQkJCQkJCQkJCQkI=
-----END BOOK OF STAMPS-----
```

### 3. Round-trip property

For any valid Book of Stamps text $F$:

$$
\texttt{serialize}(\texttt{deserialize}(F)) = F
$$

### 4. Missing header rejection

A file missing any required header MUST be rejected with a descriptive error naming the absent field.

### 5. Trie version validation

A trie-encoded block whose first byte is not `0x01` MUST be rejected with an error indicating an unsupported version.

## Implementation

Reference implementation in TypeScript: the [`book-of-stamps`](https://github.com/significance/swapchat2/tree/main/book-of-stamps) package in the swapchat2 repository, providing `serialize` and `deserialize` functions together with the trie codec (`trie.ts`) and xxd formatter (`xxd.ts`).

The reference implementation passes round-trip serialisation tests, header validation tests, and trie compression tests via vitest.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
