---
title: "Sender-Side Track Switching"
abbrev: "SSTS"
category: std

docname: draft-wilaw-moq-moqt-ssts-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "Media Over QUIC"
keyword:
 - moq
 - moqt
 - abr
venue:
  group: "Media Over QUIC"
  type: "Working Group"
  mail: "moq@ietf.org"

author:
  - name: Will Law
    organization: Akamai
    email: "wilaw@akamai.com"
  - name: Ian Swett
    organization: Google
    email: ianswett@google.com
  - name: Suhas Nandakumar
    organization: Cisco
    email: snandaku@cisco.com
  - name: Mo Zanaty
    organization: Cisco
    email: mzanaty@cisco.com
  - name: Victor Vasiliev
    organization: Google
    email: vasilvv@google.com
  - name: Ali Begen
    organization: Ozyegin University
    email: ali.begen@ozyegin.edu.tr
  - name: Zafer Gurel
    organization: Ozyegin University
    email: zafer.gurel@ozu.edu.tr
  - name: Gwendal Simon
    organization: Synamedia
    email: gsimon@synamedia.com

normative:
  MOQT: I-D.draft-ietf-moq-transport-23

--- abstract

This draft defines an extension to MOQT to enable Sender-Side Track Switching.


--- middle

# Introduction

Sender Side Track Switching (SSTS) is a subscriber-initiated and controlled behavior in which
a publisher dynamically selects which track to forward from a switching set based on
various algorithms. Each algorithm defines a set of attributes which are passed in the
SWITCHING_SET_ASSIGNMENT parameter {{switching-set-assignment-param}} along with a
complimentary set of rules for subscriber behavior and publisher behavior.

This specification defines a default algorithm - type 0. Other algorithms are referenced in the
"SSTS Algorithms" registry ({{iana-ssts-algorithms}}).

SSTS is a MOQT extension (see Section 6.3.2 of {{MOQT}}).

# Conventions and Definitions

{::boilerplate bcp14-tagged}

> Implementation note (to be removed before publication): This document uses
> MOQT draft-23 as its baseline. The common switching procedure depends on
> SWITCH_FROM as proposed in
> [MOQT PR #2070](https://github.com/moq-wg/moq-transport/pull/2070), which is
> not part of draft-23.

# Extension negotiation

During MOQT SETUP, an endpoint communicates which SSTS algorithms it supports by passing the
SSTS_ALGORITHMS Setup Option {{ssts-algorithms}}.

A subscriber MUST use only an algorithm advertised by both endpoints in
SSTS_ALGORITHMS. If either endpoint omits the option or sends an empty list,
the endpoints MUST NOT use SSTS on the session.

## SSTS_ALGORITHMS {#ssts-algorithms}
This specification defines a new MOQT Setup Option called SSTS_ALGORITHMS. The SSTS_ALGORITHMS
option (Option Type 0x0D) communicates the list of SSTS algorithms which the endpoint supports.
Supported algorithms are serialized as a sequence of varints. Returning an empty sequence is
acceptable and indicates that SSTS is not supported. Algorithms are registered in the SSTS-Algorithms
registry (see {{iana-ssts-algorithms}}).

# General behaviors for all SSTS algorithms {#ssts-general-requirements}

The subscriber is responsible for grouping tracks into switching sets based on application-level
knowledge. A switching set is a collection of tracks representing the same content encoded at
different throughput levels, typically from a single source. Tracks within a switching set are
aligned by Group ID at switching boundaries. A publisher forwards at most one
track from a switching set for any given Group ID.

The switching algorithm selects a track, or selects no track. All algorithms use
the subscription management and switching procedure defined in this section.
The publisher MUST use the procedure in {{executing-switches}} to act on the
algorithm's selection.

A subscriber assigns a subscription to a switching set in one of two ways:

* For an individual SUBSCRIBE, the subscriber includes SWITCHING_SET_ASSIGNMENT
  and PAUSED=1 in SUBSCRIBE.
* For a subscription initiated with PUBLISH, the subscriber accepts a paused
  PUBLISH with PUBLISH_OK, then sends SWITCHING_SET_ASSIGNMENT in a
  REQUEST_UPDATE on the same subscription stream. If the subscriber uses
  SUBSCRIBE_TRACKS to discover the tracks, it includes PAUSED=1 in
  SUBSCRIBE_TRACKS so that the resulting subscriptions start paused.

In both cases, tracks are grouped into a switching set by specifying the same
Switching Set ID and Algorithm ID. A switching set is scoped to one MOQT session
and one subscriber. The publisher MUST reject an assignment that specifies a
different Algorithm ID from that of an existing set.

## Subscription management {#ssts-subscription-management}

An SSTS member subscription uses an open-ended subscriber-requested
LOCATION_FILTER. The subscriber MAY omit the filter or specify a start at a
Group boundary, either as a relative start or as an absolute location with
Object ID 0. These restrictions also apply to subsequent updates. An SSTS
member subscription MUST NOT use explicitly supplied SWITCH_FROM or
FILL_PARAMETERS. After assignment, the subscriber MUST NOT change PAUSED
directly. The publisher MUST reject an assignment or update that would violate
these restrictions using the applicable MOQT error handling.

Assigning a subscription to a switching set authorizes the publisher to change
its effective LOCATION_FILTER and PAUSED state and to open SSTS fill fetch
streams. The assignment is the subscriber's request for those state changes
under Section 9.10 of {{MOQT}}. The publisher MUST retain the requested start separately
from its effective filter, resolving relative starts as specified by {{MOQT}}.
It MAY replace a temporary SSTS start or end when it selects that subscription
again. Subscription and fill delivery MUST respect the subscriber-requested
start, authorization, and other object filters.

Before accepting a first assignment, the publisher MUST ensure that the
subscription is paused and that it has sent no Objects on it. The publisher
keeps the subscription paused until selected. A relay SHOULD keep upstream
subscriptions for all members unpaused.

A subscriber can add a member by assigning a subscription to the set, and can
remove a member by canceling its subscription. When a member subscription ends,
the publisher MUST remove it from the set. The publisher deletes the set when
its last member leaves.

Each algorithm defines when selection is enabled and how the subscriber can
control that state, if applicable. When selection is disabled, the publisher
MUST cancel any pending switch and continue current delivery, subject to the
subscription's lifetime and filters. An enabled algorithm can select no track,
which pauses delivery as described in {{executing-switches}}.

## Executing a track selection {#executing-switches}

Selecting the current track leaves delivery in place. Selecting no track cancels
any pending switch and pauses the currently selected subscription. If there is
no current track, the publisher starts the selected subscription at an eligible
Group boundary and reports the effective state with PUBLISH_STATE_NOTIFY. After
a pause or the loss of a member, that boundary MUST be later than every Group
the publisher already started delivering from the set.

To switch between members, the publisher MUST use the MOQT SWITCH_FROM
transition procedure on the existing target subscription, with Existing Request
ID set to the current subscription's initial Request ID and Switch Timeout set
to 0 (publisher-chosen). This is a local invocation of the transition procedure.
The publisher sends the resulting PUBLISH_STATE_NOTIFY messages on the existing
subscription streams. There is no new SUBSCRIBE, REQUEST_UPDATE, or request
acknowledgment for the switch.

The publisher keeps at most one pending switch per set. While it is pending,
the publisher MUST continue normal delivery on the current subscription without
holding back its next Group for the target. A change in the selected target or
the end of either participating subscription cancels the attempt. Selecting the
same pending target does not restart the timeout.

### Choosing the transition Group {#ssts-transition-group}

A transition Group N MUST be eligible under the target's subscriber-requested
start and MUST be greater than every Group already started on the switching set,
including on a fill fetch stream. The publisher MUST check that condition again
when it executes the switch. A temporary end from an earlier switch does not
limit this choice.

If the publisher can fill from the start of an eligible Group through the
target's current Largest Object, it MUST use the earliest such Group and open
a fill fetch stream as described in {{ssts-fill}}. Otherwise, it invokes the
non-fill SWITCH_FROM procedure with Next Group as the target start, intersected
with the subscriber-requested range. Next Group is LOCATION_FILTER type 0x01
with StartGroup set to 0, resolved when the attempt begins. If the current
subscription starts a candidate Group before the target is ready, the publisher
continues looking for a later eligible Group until the timeout expires.

### Applying the switch {#ssts-apply-switch}

At the handoff, the publisher applies the two effective subscription changes
together. It caps the old subscription at the end of Group N-1 and allows
delivery within that cap to finish. If that range is empty, it instead sets
PAUSED to 1. It enables delivery on the target starting at {N, 0}, or partitions
that delivery between fill and live delivery as specified in {{ssts-fill}}.
It MUST send PUBLISH_STATE_NOTIFY on both subscriptions with their changed
effective LOCATION_FILTER and PAUSED values, as applicable. It MUST also
notify the subscriber when selection of no track pauses delivery.
PUBLISH_STATE_NOTIFY MUST include LARGEST_OBJECT when known, as specified in
Section 9.10 of {{MOQT}}.

If the attempt times out or otherwise fails before the handoff, the publisher
discards the attempt and leaves both subscriptions in their existing states.
It does not send PUBLISH_DONE with SWITCH_FAILED for a publisher-initiated SSTS
attempt. Both subscriptions remain available for a later selection, subject to
their normal lifetimes.

### Fill-assisted handoff {#ssts-fill}

At the handoff, the publisher snapshots the target's Largest Object as H. It
MUST be able to serve the fill range from {N, 0} through H and MUST restrict the
range to objects allowed by the subscriber. The publisher sets the live
LOCATION_FILTER to start immediately after H and reports that filter in
PUBLISH_STATE_NOTIFY. The associated fill fetch stream delivers the preceding
range, beginning at {N, 0}. The publisher MUST NOT deliver that range again on
the live subscription as part of this handoff.

For an SSTS fill, FETCH_HEADER MUST carry the target subscription's initial
Request ID. The subscriber MUST accept such a fill stream on an SSTS member
subscription and associate it with that subscription using this ID. Several
successive fills can refer to the same subscription. Each QUIC stream has its
own fill delivery state, and notifications and fill streams can arrive in
either order. The publisher MUST send a fill only when it executes a handoff.

For example, if the old rendition has started Group 101 and the target has
Objects through {102, 5}, the publisher can end the old rendition at Group 101,
fill {102, 0} through {102, 5} on the target, and start live target delivery at
{102, 6}.

# SWITCHING_SET_ASSIGNMENT Parameter {#switching-set-assignment-param}

This extension defines a new MOQT Parameter named SWITCHING_SET_ASSIGNMENT.

The SWITCHING_SET_ASSIGNMENT parameter (Parameter Type 0x41) MAY appear in
SUBSCRIBE or in REQUEST_UPDATE on a subscription stream. This parameter assigns
a subscription to a switching set and identifies its algorithm. The algorithm
definition specifies any fields that follow the common fields below.

~~~
SWITCHING_SET_ASSIGNMENT {
  Switching Set ID (vi64),
  Algorithm ID (vi64),
  [Algorithm-specific fields (...)]
}
~~~

* Switching set ID: Integer identifying the switching set. A track MUST only be assigned
  to one switching set at a time. If a subscription attempts to assign a track that is
  already assigned to a different switching set, the publisher MUST reject the
  request with REQUEST_ERROR.
* Algorithm ID: Integer identifying the algorithm that selects the track.

# Default switching algorithm

This specification defines a default SSTS algorithm with a type of 0.

## SWITCHING_SET_ASSIGNMENT fields
This algorithm extends the base definition of the SWITCHING_SET_ASSIGNMENT parameter
{{switching-set-assignment-param}} to add the following fields:

~~~
SWITCHING_SET_ASSIGNMENT {
  Switching Set ID (vi64),
  Algorithm ID (vi64),
  Throughput threshold (vi64),
  Set throughput weight (vi64),
  Activate switching (vi64),
  Set rank (8)
}
~~~

* Throughput threshold: Minimum throughput (kbps) required to select this track.

* Set throughput weight: Relative weight for bandwidth allocation among switching sets
  that share the same 'set.rank' value, expressed as an integer 1 <= N <= 10. Sets
  sharing a rank divide the bandwidth available to that rank tier proportionally to
  their weight — e.g. weights of 6, 4, 3 (sum = 13) among three same-rank sets allocate
  46%, 31%, 23% of that tier's available bandwidth, respectively. Weight has no effect
  across different rank values; a higher-priority set (lower 'set.rank') is served
  ahead of a lower-priority set regardless of relative weight. See
  {{allocation-algorithm}} for details. When multiple subscriptions in the same
  switching set specify different weight values, the publisher MUST use the value from
  the most recently received message for that set.

* Activate switching: Zero disables selection. A positive value N enables
  selection once at least N member subscriptions are established. Selection
  begins when the publisher receives or publishes an Object in a Group larger
  than any previously observed for the set. The subscriber can set this field
  in a REQUEST_UPDATE on any member subscription. The publisher MUST use the
  most recently accepted value for the set and MUST decrement that value by
  one when a member subscription ends, with a floor of zero.

* Set rank: Degradation priority when bandwidth is constrained, expressed as an 8-bit unsigned
  integer (0-255). Default is 0. Lower values indicate higher priority (protected from degradation).
  See {{allocation-algorithm}} for details. When multiple subscriptions in the same switching set
  specify different rank values, the publisher MUST use the value from the most recently received
  message for that set.

## Bandwidth Allocation {#allocation-algorithm}

Algorithm 0 selects a track using the following bandwidth allocation procedure.
It passes each selection, including a null selection, to {{executing-switches}}.

The publisher maintains:
- 'B_total': Estimated downstream bandwidth capacity for the subscriber connection in kbps. The
  publisher maintains a bandwidth estimate for each downstream subscriber. The timebase of this
  estimate SHOULD be at least the Group duration of the track, if that is known or can be estimated
  by the publisher, or several seconds if it is unknown. The estimate is obtained
  periodically from the transport stack (e.g., congestion window pacing rate, smoothed RTT)
  and MAY be supplemented by external sources or application-level feedback. The exact mechanism
  is not defined by this algorithm and might vary between implementations.
- 'set.weight': for each switching set, the switching set weight, as defined by the set
  throughput weight of the SWITCHING_SET_ASSIGNMENT {{switching-set-assignment-param}} parameter.
- 'set.rank': for each switching set, the switching set rank, as defined by the set
  rank field of the SWITCHING_SET_ASSIGNMENT {{switching-set-assignment-param}} parameter.

Switching sets are allocated bandwidth using strict priority: 'set.rank' establishes a total
order across switching sets, and a switching set MUST receive its full computed allocation
before any switching set of lower priority (a higher 'set.rank' value) receives any bandwidth.
'set.weight' only arbitrates between switching sets that share the same 'set.rank' value; it
has no effect across different rank values.

On a periodic update interval or at a minimum when an object is received/published on a group
larger than previously largest group, the publisher executes the following algorithm:

~~~
B_remaining = B_total
for each distinct set.rank value r present among active switching sets, in ascending order:
  active = { switching sets with set.rank == r }
  tier_pool = B_remaining
  repeat:
    sum_W_active = sum of set.weight for set in active
    for each set in active:
      set.target = tier_pool × set.weight / sum_W_active
      set.selected = null
      if ( set.target >= lowest track.throughput_threshold in set )
          set.selected = track in set with highest throughput_threshold
                         where track.throughput_threshold <= set.target
    saturated = { set in active : set.selected == highest-throughput_threshold
                                   track available in set }
    for each set in saturated:
      tier_pool -= (set.selected != null) ? set.selected.throughput_threshold : 0
      remove set from active
  until ( active is empty OR saturated is empty )
  for each set with set.rank == r:
    B_remaining -= (set.selected != null) ? set.selected.throughput_threshold : 0
~~~

A switching set that is the only one at its rank receives up to the entirety of
'B_remaining' as its target, since 'sum_W_active' reduces to its own weight — this is what
allows a higher-priority set to consume as much of 'B_total' as it needs, independent of
weight. A switching set that shares a rank with others initially divides that tier's
opening bandwidth proportionally by weight.

If a switching set in a tier cannot use its full proportional share — either because it
has already selected the highest-bitrate track available to it, or because no track in
the set can make use of the additional bandwidth — the unused portion of its share is
reallocated among the remaining switching sets in the same tier, recomputed proportionally
to their weights, and this repeats until every switching set in the tier has either
selected its highest-available track or the tier's bandwidth is fully claimed. Only
bandwidth that no switching set in the tier can use at all carries forward, via
'B_remaining', to the next, lower-priority tier.

Each redistribution round removes at least one switching set from further consideration
within its tier, or terminates outright; the process therefore converges within at most
as many rounds as there are switching sets sharing that rank. Since a switching set
typically contains a small number of tracks, this adds negligible computational cost
compared to a single-pass allocation.

If the allocated throughput for a set is lower than the lowest throughput
threshold of any track in that set, the selection is null.

# Security Considerations
This document relies on the session security properties of {{MOQT}} and does
not modify MOQT's authentication or authorization model. The risks discussed
below concern resource exhaustion enabled by an already-authorized subscriber,
not confidentiality or integrity.

## Asymmetric Resource Exhaustion via Switching Set Fan-out
A subscriber can assign a large number of high-bitrate tracks to a single
switching set while consuming little or no downstream bandwidth. Because
relays SHOULD keep upstream subscriptions for all members unpaused (see
{{ssts-subscription-management}}), a publisher can be induced to fetch and cache
a large volume of upstream content while forwarding little or nothing to the
subscriber.

Each assignment adds one subscription, and a switching set can have many
members. As with the general MOQT case, the resulting imbalance SHOULD be
mitigated by general-purpose protections at the publisher and any
intermediate nodes performing the switching, such as per-subscriber limits on
the number and aggregate bitrate of concurrently subscribed tracks, quotas on
upstream fetch and cache resources, and monitoring for subscribers whose
upstream resource consumption is disproportionate to their delivered
downstream rate. This document does not define new protocol mechanisms for
this purpose.

## Misrepresented Throughput Threshold
The Throughput Threshold field of the SWITCHING_SET_ASSIGNMENT parameter
({{switching-set-assignment-param}}) is supplied by the subscriber and is not
independently verified by the publisher. A subscriber can declare a
Throughput Threshold far in excess of a track's actual encoded bitrate (for
example, declaring 500Mbps for a track encoded at 16Mbps). Because the
bandwidth allocation algorithm ({{allocation-algorithm}}) only selects a
track once `set.target` meets or exceeds its declared threshold, an
inflated threshold ensures the track is effectively never selected for
downstream delivery.

An unpaused upstream subscription can therefore continue consuming receive
bandwidth and cache space indefinitely while the relay delivers none of its
Objects downstream. Publishers MAY apply the resource protections described
above and MAY use a gross mismatch between the declared threshold and the
track's observed or announced bitrate as a signal for additional scrutiny.

# IANA Considerations

## SSTS_ALGORITHMS Setup Option

IANA is requested to add the following entry to the "Setup Options"
registry (Section 16.4 of {{MOQT}}):

| Type | Name                   | Specification  |
|------|------------------------|----------------|
| 0x0D | SSTS_ALGORITHMS  | This document  |

The proposed value 0x0D supports experimentation before IANA assignment.

SSTS_ALGORITHMS is a Setup Option (see {{ssts-algorithms}}) that an
endpoint includes in its SETUP message to indicate support for the
SSTS extension defined in this document.

## SWITCHING_SET_ASSIGNMENT Parameter

IANA is requested to add the following entry to the "Message Parameters"
registry (Section 16.7 of {{MOQT}}):

| Parameter Type | Parameter Name  | Specification  |
|------|------------------------|----------------|
| 0x41 | SWITCHING_SET_ASSIGNMENT  | This document  |

SWITCHING_SET_ASSIGNMENT is a Parameter (see {{switching-set-assignment-param}})
that assigns a subscription to a switching set, defines the switching algorithm
to be used and passes optional parameters as required by the algorithm.

## SSTS-Algorithms {#iana-ssts-algorithms}

This document establishes a registry for SSTS algorithms. The
registration policy is Specification Required (per {{!RFC8126,
Section 4.6}}).

| Type | Name       | Specification |
|-----:|:-----------|:--------------|
| 0x0  | Default  | This document  |


# Acknowledgments

IETF moq working group.
