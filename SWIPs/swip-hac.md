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
A hash addressed chunk (HAC) is a BMT chunk whose address commits to a span and a 2-byte nonce, letting uploaders steer content addressed chunks into chosen postage batch buckets without altering their payload.

## Abstract
Within the SWIP-26 chunk type framework, HAC takes a new type id and a fixed-length header (type, version, span, nonce). HAC supersedes CAC: a CAC is a HAC with nonce 0, and CAC is to be removed in its favour. Its address is the hash of span, nonce and BMT root. The nonce only steers the chunk into a postage batch bucket and has no other meaning. HAC stays content addressed: any holder of the content can rebuild a valid HAC by searching the nonce.

## Motivation
Postage batches are divided into buckets by address prefix. Content addressed chunks (CAC) land in buckets fixed by their content, so the first full bucket ends a batch's usefulness long before its capacity is used.

Earlier proposals mine for a bucket by appending random bytes to the payload. This perturbs the data: payload and span change, readers must strip the padding, and the same content gets unrelated addresses. HAC moves the freedom into the header and leaves the payload untouched.

## Specification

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

where $\mathcal{H}$ is `keccak256` and $\text{BMT}(\cdot)$ is the BMT root over the zero-padded 4096-byte payload. The preimage is 42 bytes, against 40 bytes for CAC, so HAC and CAC addresses for the same content are distinct.

Figure adapted from The Book of Swarm (needs `tikz` with the `trees` library):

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
          child { node[mtnode] {$H^3_{30}$} child[ellip] }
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

### Nonce Size
Buckets are keyed by at most the first 16 address bits, so a batch has at most $2^{16}$ buckets and a 2-byte nonce is the ceiling. The uploader does not target one bucket: it increments the nonce from 0 until the address lands in any bucket with a free slot.

Let a bucket hold $C$ slots and let $f$ be the fraction of buckets that are full. Each try lands in a free bucket with probability $1-f$, so the expected number of tries is

$$\mathbb{E}[\text{tries}] = \frac{1}{1-f}$$

Because the search always picks a free bucket, free buckets fill at equal rates. Modelling each as a Poisson process with $N \sim \text{Poisson}(\tau)$ (a mean-field approximation, $\tau$ a time parameter), utilisation $u$ and $f$ are

$$u(\tau) = \frac{\mathbb{E}[\min(N, C)]}{C}, \qquad f(\tau) = \Pr[N \ge C]$$

$f$ against $u$ is a sigmoid. With $C = 16$ (batch depth 20, bucket depth 16) this gives:

| utilisation | 50% | 90% | 99% | 99.9% |
|-------------|-----|-----|-----|-------|
| expected tries | 1.0 | 2.2 | 15 | 128 |

The mean over the whole fill is about 2.2 tries. Only the last slivers of a batch approach $2^{16}$. A plain CAC cannot do this: with no nonce, the first bucket overflows at about 31% utilisation ($B \cdot \Pr[\text{Poisson}(Cu) > C] = 1$ for $B = 2^{16}$).

![Buckets full and expected nonce tries against batch utilisation](assets/swip-hac/nonce-cost.svg)

### Validation
A receiver:

1. Checks `type = 0x02`, `version = 0x00` and a 10-byte type-specific header.
2. Checks span and payload length as for CAC.
3. Computes the address above and compares it with the expected address.

Stamp validation is unchanged.

### Wire Representation
Following SWIP-26:

- **HAC (type=0x02, version=0)**: `payload` = span (8 bytes) || nonce (2 bytes) || BMT chunk data

References to HACs are ordinary 32-byte addresses; the nonce travels with the chunk.

## Rationale

**Still content addressed.** Anyone holding the content can enumerate the candidate addresses and recover the stored HAC. This enables riding on someone else's stamps, as with CAC; the nonce enables little else.

**Hash first.** Retrieval nearly always starts from an address and unwraps content. Verification adds two bytes of hash input, so the format is sufficient and efficient for most uses. The reverse, given content find the chunk, is satisfied by the nonce search; a known bucket narrows candidates to about one.

**One chunk type.** HAC replaces CAC for leaf chunks. Intermediate chunks, which hold child addresses, use nonce 0 (plain CAC addresses until CAC is removed), since they are few and need no bucket steering.

**Payload untouched.** Data, span and BMT root are those of the plain content, so inclusion proofs and payload readers work as for CAC.

## Backwards Compatibility
HAC is a new type; SOC is unchanged. CAC is deprecated in favour of HAC with nonce 0 and removed in a later version. HAC addresses differ from legacy CAC addresses for the same content (42-byte preimage against 40), so existing CAC data stays addressable only until CAC is removed. Deployment requires the SWIP-26 typed wire format and a coordinated upgrade.

## Test Cases

1. Address derivation vectors for fixed span, nonce and payload.
2. Rejection after altering nonce, span or header length.
3. Distinct HAC and CAC addresses for identical payloads.
4. Nonce search reaching a target bucket at various bucket depths.

## Implementation

1. Register type `0x02` in the Swarm Specifications.
2. Implement HAC validation in the node.
3. Add a chunker mode mining nonces for a batch's free buckets, recording them for re-stamping.

## Security Considerations

**Re-stamping cost.** Re-stamping requires the uploader to retain the nonce used per chunk address. Two bytes per chunk is cheap; alternatively the nonce is recomputable by search from content and address, or read from the retrieved chunk.

**Bucket targeting.** Nonce mining aims chunks at buckets, already possible with SOCs or padding; HAC adds no new placement power.

## Copyright Waiver

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
