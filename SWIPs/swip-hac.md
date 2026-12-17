---
SWIP: TBD
title: Hash Addressed Chunk (HAC)
author: sig (@significance)
status: Draft
type: Standards Track
category: Core
created: 2026-12-17
---

## Simple Summary
A hash addressed chunk (HAC) is a BMT chunk whose address also commits to a 2-byte nonce, letting uploaders fill postage batch buckets without altering the payload.

## Abstract
Within the SWIP-26 chunk type framework, HAC takes a new type id and a fixed-length header (type, version, span, nonce). Its address is the hash of span, nonce and BMT root. The nonce only steers the chunk into a postage batch bucket. HAC is used for leaf chunks and remains content addressed, since anyone holding the content can rebuild it by searching the nonce.

## Motivation
Postage batches are divided into buckets by address prefix. A CAC lands in a bucket fixed by its content, so the first full bucket ends a batch's usefulness long before its capacity is used.

**HAC raises postage batch efficiency from about 2–76% of capacity to nearly 100%, cutting storage costs by roughly 24–98% depending on batch depth (about 69% at depth 20), and makes small stamps viable that standard methods cannot use.** Figures come from the model in Nonce Size, assuming a 1024-try limit, taking cost per stored chunk as inversely proportional to usable fraction.

Earlier proposals mine for a bucket by appending random bytes to the payload, which changes the data and forces readers to strip padding. The same problem arises with encryption: changing an encrypted chunk's address means re-encrypting it under a different key and recomputing its BMT, which costs a full pass over 4096 bytes per try. HAC moves the freedom into the header and leaves the payload untouched, so each try is one hash over 42 bytes.

Appending bytes has two further costs:

1. **Payload change**: the span and the BMT root change with the padding.
2. **Format coupling**: every reader must know the padding scheme and strip it.

## Specification

### Chunk Structure

A HAC conceptually consists of the common header (type, version), the type-specific header (span, nonce) and the payload, as in SWIP-26. The address is not part of the chunk. It is derived from the contents.

### Type Registration

| Type ID | Name | Description |
|---------|------|-------------|
| 0x02    | HAC  | Hash addressed chunk |

### Header

| Field   | Size    | Description |
|---------|---------|-------------|
| type    | 1 byte  | `0x02` |
| version | 1 byte  | `0x00` |
| span    | 8 bytes | little-endian, as in CAC |
| nonce   | 2 bytes | big-endian, unconstrained |

Header: 12 bytes. Payload: BMT chunk data, as for CAC.

### Address Calculation

$$\text{Address} = \mathcal{H}(\text{span} \,\|\, \text{nonce} \,\|\, \text{BMT}(\text{payload}))$$

where $\mathcal{H}$ is `keccak256` and $\text{BMT}(\cdot)$ is the BMT root over the zero-padded 4096-byte payload. The preimage is 42 bytes, against 40 for CAC, so addresses differ.

![HAC address: span, nonce and BMT root hashed together](assets/swip-hac/hac-bmt.svg)

<details>
<summary>Figure source, adapted from The Book of Swarm (needs <code>tikz</code>, <code>trees</code>)</summary>

```latex
% requires \usepackage{tikz} and \usetikzlibrary{trees}
\tikzset{
level/.style={
  sibling distance={(width("$H^126$")+4pt)},
  level distance=15mm,
  line width=.5pt,
},
mtnode/.style={
  minimum width={width("$H^126$")+2pt},
  minimum height={.7cm},
  inner sep=2pt,
  outer sep=2pt,
  rectangle,
  rounded corners=1pt,
  draw,
  line width=.7pt
},
% edge from parent/.style={draw=none},
mtedge/.style={grow=down,draw=none,<-, edge from parent/.style={draw}},
link/.style={draw=none, edge from parent/.style={draw=none}},
mtedgeadj/.style={mtedge, shorten >=10pt  },
mpedge/.style={mtedge, line width=.7pt,densely dashed},
ellip/.style={draw,loosely dotted, shorten >=5mm, thick,<-, edge from parent/.style={draw}},
bubble/.style={minimum height={1cm}, draw=none, align=center},
data/.style={mtnode,fill=gray!50,line width=.7pt},
mppath/.style={mtnode,line width=.7pt},
mpext/.style={mtnode,line width=.7pt},
mpdata/.style={data,line width=.7pt},
mpdataext/.style={data,line width=.7pt}
}

\begin{tikzpicture}
                  % level 7
\node[mtnode](bmtroot){$H_R$}
  child[<-,grow=up,level distance=1cm] { node[bubble] (ash) {HAC hash}  }
  child[grow=down]{ node[mtnode] at (-4,0)(root) {$1337$}
    child[<-,grow=left,level distance=3cm] { node[bubble] (ash) {8 byte span}  }
  }
  child[grow=down]{ node[mtnode] at (-2,0)(nonce) {$n$}
    child[<-,grow=up,level distance=1cm] { node[bubble] (ash) {2 byte nonce}  }
  }
  child[grow=down]{ node[mtnode] at (2,0) (root) {$H^7_0$}
                  % level 6
  child[<-,grow=right,level distance=3cm] { node[bubble] (ash) {BMT Root}  }
  child { node[mppath] (6-0) {$H^6_0$}   % 0
                  % level 5
    child { node[mppath] (5-0) {$H^5_0$}          % 0
      % child[mpedge]
                  % level 4
                  % mppath goes the other way
      child { node[mpext] (4-0) {$H^4_0$}
        % % child[mtedgeadj]
                  % level 3
        child { node[mtnode] (3-0) {$H^3_0$}
              % level 2
          child { node[mtnode] (2-0) {$H^2_0$}
                % level 1
            child { node[mtnode] (1-0) {$H^1_0$}
                % level 0
              child { node[mtnode] (0-0) {$D^0_0$}
                % data level
                child[mtedge] { node[text width=3cm, align=center] (c-0) {32 byte segments.} }
              }
              % % child[mtedgeadj]
              child { node[mtnode] (0-1) {$D^0_1$}
              }
                % level 0
            }
                % level 1
            % child[mtedgeadj]
            child { node[mtnode] {$H^1_{1}$} child[ellip] }
          }
                % level 2
          % child[mtedgeadj]
          child { node[mtnode] {$H^2_{1}$} child[ellip] }
        }
                % level 3
        % child[mtedgeadj]
        child { node[mtnode] {$H^3_{1}$} child[ellip] }
      }
                % level 4
      child[missing]
      child[missing]
      child { node[mppath] (4-1) {$H^4_1$}                 % 1
                % level 3
        child { node[mpext] (3-4) {$H^3_4$} child[ellip] }
        % child[mpedge]
        child { node[mppath] (3-5) {$H^3_5$}  % 1
                % level 2
          % child[mpedge]
          child { node[mppath] (2-10) {$H^2_{10}$}           % 0
                % level 1
            child { node[mpext] (1-21) {$H^1_{21}$} child[ellip] }
            % child[mpedge]
            child { node[mppath] (1-22) {$H^1_{22}$}         % 1
                % level 0
              child { node[mppath] (0-42) {$D^0_{42}$}       % 0
              }
                % level 0
              % child[mpedge]
              child { node[mpext] (0-43) {$D^0_{43}$}
              }
                % level 0
            }
                % level 1
          }
                % level 2
          % child[mpedge]
          child { node[mpext] (2-11) {$H^2_{11}$} child[ellip] }
        }
                % level 3
        % child[missing]
      }
                % level 4
    }
                % level 5
    child[missing]
    % child[mpedge]
    child[missing]
    child { node[mpext] (5-1) {$H^5_1$} child[ellip] }
  }
                % level 6
  child[missing]
  child[missing]
  % child[mtedgeadj]
  child[missing]
  child  { node[mpext] (6-1) {$H^6_1$}
                % level 5
    child { node[mtnode] (5-2) {$H^5_2$} child[ellip] }
    child[missing]
    % child[mtedgeadj]
    child { node[mtnode] (5-3) {$H^5_3$}
                % level 4
      child { node[mtnode] {$H^4_{6}$} child[ellip] }
      % child[mtedgeadj]
      child { node[mtnode] (4-7) {$H^4_7$}
                % level 3
        child { node[mtnode] {$H^3_{14}$} child[ellip] }
        % child[mtedgeadj]
        child { node[mtnode] (3-15) {$H^3_{15}$}
                % level 2
          child { node[mtnode] {$H^2_{30}$} child[ellip] }
          % child[mtedgeadj]
          child { node[mtnode] (2-31) {$H^2_{31}$}
                % level 1
            child { node[mtnode] {$H^1_{62}$} child[ellip] }
            % child[mtedgeadj] {node {}}
            child { node[mtnode] (1-63) {$H^1_{63}$}
                % level 0
              child { node[mtnode] (0-126) {$D^0_{126}$}
              }
              % child[mtedgeadj]
              child { node[mtnode] (0-127) {$D^0_{127}$}
                child { node[draw=none, text width=6cm, align=center] (spanann) {zero padding if needed to fill 4Kb.} }
              }
                % 0
            }
                % 1
          }
                % 2
        }
                % 3
      }
                % 4
    }
               % 5
  }
}               % 6
 ;
\end{tikzpicture}
```

</details>

### Nonce Size
A batch has at most $2^{16}$ buckets, so a 2-byte nonce is the ceiling. The uploader increments the nonce from 0 until the address lands in any bucket with a free slot.

Let a bucket hold $C$ slots and $f$ be the fraction of full buckets. Each try succeeds with probability $1-f$, so the expected number of tries is

$$\mathbb{E}[\text{tries}] = \frac{1}{1-f}$$

Free buckets fill at equal rates. Modelling each as a Poisson process with $N \sim \text{Poisson}(\tau)$ (a mean-field approximation), utilisation $u$ and $f$ are

$$u(\tau) = \frac{\mathbb{E}[\min(N, C)]}{C}, \qquad f(\tau) = \Pr[N \ge C]$$

$f$ against $u$ is a sigmoid. With $C = 16$ (batch depth 20, bucket depth 16) this gives:

| utilisation | 50% | 90% | 99% | 99.9% |
|-------------|-----|-----|-----|-------|
| expected tries | 1.0 | 2.2 | 15 | 128 |

The mean over the whole fill is about 2.2 tries; only the last slivers of a batch approach $2^{16}$. A plain CAC has no such freedom: its first bucket overflows at about 31% utilisation.

![Buckets full and expected nonce tries against batch utilisation](assets/swip-hac/nonce-cost.svg)

### Uploading

An uploader fills a batch as follows:

1. Split the data into 4096-byte leaves and compute each BMT root once.
2. For each leaf, start at nonce 0 and compute the address.
3. If the address falls in a bucket with a free slot, stamp it and record the nonce. Otherwise increment the nonce and repeat.
4. Build the intermediate chunks over the leaf addresses as plain CACs.

Because the leaf addresses are fixed once chosen, the root reference commits to every nonce. A reader needs no extra information to fetch the data.

### Validation
A receiver:

1. Checks `type = 0x02`, `version = 0x00` and a 10-byte type-specific header.
2. Checks span and payload length as for CAC.
3. Recomputes the address and compares it.

### Wire Representation
- **HAC (type=0x02, version=0)**: `payload` = span (8 bytes) || nonce (2 bytes) || BMT chunk data

## Rationale

The design choices prioritise:

- Efficiency: filling a batch costs a few hash evaluations per chunk, not a failed upload.
- Simplicity: one new leaf format and one address function, with CAC unchanged.
- Isolation: the nonce is used for bucket placement only, so it never interacts with the data, its proofs or its encoding.

**Why two bytes.** A batch has at most $2^{16}$ buckets, so a 16-bit nonce can in principle reach any of them. In practice the search stops at the first free bucket, long before the field is exhausted, and the field only matters in the final fraction of a percent of a batch. A smaller field would cap the achievable fill. A larger one would add header bytes that are never used.

**Still content addressed.** Anyone holding the content can recover the stored HAC by enumerating nonces. This enables riding on someone else's stamps; the nonce enables little else.

**Hash first.** Retrieval starts from an address and unwraps content, so the format is sufficient and efficient for most uses. The reverse, given content find the chunk, is satisfied by the nonce search.

**Leaves only.** HAC replaces CAC at the leaf level. Intermediate chunks are few and need no bucket steering, so they remain CACs.

### Migration Path

Nodes should accept both CAC and HAC. Uploaders should emit HAC with a searched nonce for leaves and plain CAC for intermediate chunks.

## Backwards Compatibility
HAC is a new type; CAC and SOC are unchanged. HAC addresses differ from CAC addresses for the same content. Deployment requires the SWIP-26 typed wire format and a coordinated upgrade. Existing CAC data stays retrievable and stampable. A node without HAC support rejects the unknown type at the wire level, so HAC uploads should wait until enough of the network has fully upgraded to hold and serve the chunks reliably.

## Test Cases

Test cases should cover:

1. Address vectors for fixed span, nonce and payload.
2. Rejection after altering nonce, span or header length.
3. Distinct HAC and CAC addresses for identical payloads.
4. Nonce search reaching a free bucket at various fill levels.
5. Nonce 0 and nonce $2^{16}-1$ at the boundaries of the header field.
6. Malformed headers: wrong type, unknown version, truncated nonce.

## Implementation

1. Register type `0x02` in the Swarm Specifications.
2. Implement HAC validation in the node.
3. Add a chunker mode mining nonces for free buckets.
4. Teach stamping and re-stamping tools to read the nonce from the chunk header, so the record is optional.
5. Enable HAC leaves in uploaders once clients accept the type.

## Security Considerations

**Re-stamping cost.** Re-stamping requires the uploader to retain the nonce used per chunk address. If the same address lands in a bucket that is already full in a new batch, the nonce cannot change without changing the address and every parent that references it, so such data is re-uploaded as a subtree rather than re-stamped in place. The nonce is also recoverable by search from content and address, so a lost record costs compute, not data.

**Deduplication.** The same content may exist at several addresses, one per nonce actually used. Independent uploaders of identical data will often store it twice. This is the price of bucket control, and it is bounded: an uploader that finds the content already stored under a known address can simply reference that chunk.

**Bucket targeting.** Nonce search gives an uploader control over bucket placement. SOC identifiers and payload padding already allow this, so HAC adds no new capability. It makes the existing one cheap and honest.

**Mining cost.** Each try is one `keccak256` over 42 bytes after a single BMT computation, so search cost is dominated by the hash rate, not by the data size.

## Copyright Waiver

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
