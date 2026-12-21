<!-- START doctoc generated TOC please keep comment here to allow auto update -->

<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Gloas - Honest Validator](#gloas---honest-validator)
  - [Introduction](#introduction)
  - [Constants](#constants)
    - [Modified Constants](#modified-constants)
  - [Containers](#containers)
    - [New Containers](#new-containers)
      - [`BuilderRequestAuth`](#builderrequestauth)
      - [`SignedBuilderRequestAuth`](#signedbuilderrequestauth)
      - [`BuilderPreferences`](#builderpreferences)
      - [`BuilderPreferencesRequest`](#builderpreferencesrequest)
  - [Submitting Builder Preferences](#submitting-builder-preferences)
    - [`max_execution_payment`](#max_execution_payment)
  - [Bid Request](#bid-request)
    - [Constructing the `BuilderRequestAuth`](#constructing-the-builderrequestauth)
      - [Default auth data](#default-auth-data)
  - [Proposer Preferences](#proposer-preferences)
  - [Validating a `SignedExecutionPayloadBid`](#validating-a-signedexecutionpayloadbid)
  - [Block proposal](#block-proposal)
    - [Constructing the `BeaconBlockBody`](#constructing-the-beaconblockbody)
      - [Receiving ExecutionPayloadBid](#receiving-executionpayloadbid)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Gloas - Honest Validator

## Introduction

This document explains how a beacon-chain validator can participate in the
external block building market with the Builder-API post ePBS.

Validators request a [`SignedExecutionPayloadBid`][signed-execution-payload-bid]
from the external builder network to put it in their `SignedBeaconBlock`. The
external builder network broadcasts the
[`SignedExecutionPayloadEnvelope`][signed-execution-payload-envelope]
corresponding to the included bid to the PTC committee.

## Constants

### Modified Constants

| Name                               | Value | Units          |
| ---------------------------------- | ----- | -------------- |
| `BUILDER_PROPOSAL_DELAY_TOLERANCE` | 500   | millisecond(s) |

## Containers

### New Containers

#### `BuilderRequestAuth`

`BuilderRequestAuth` is used to authenticate requests to a builder. This is
useful so that other builders do not DDOS or run replay attacks on the builder.

```python
class BuilderRequestAuth(Container):
    data: ByteList[MAX_BUILDER_AUTH_DATA_SIZE]
    slot: Slot
```

#### `SignedBuilderRequestAuth`

```python
class SignedBuilderRequestAuth(Container):
    message: BuilderRequestAuth
    signature: BLSSignature
```

#### `BuilderPreferences`

`BuilderPreferences` communicates a proposer's per-builder preferences to a
specific builder ahead of the bid request.

```python
class BuilderPreferences(Container):
    max_execution_payment: Gwei
```

#### `BuilderPreferencesRequest`

```python
class BuilderPreferencesRequest(Container):
    preferences: BuilderPreferences
    auth: SignedBuilderRequestAuth
```

## Submitting Builder Preferences

The validator MAY submit its
[`BuilderPreferencesRequest`](#builderpreferencesrequest) to each builder via
the [`submitBuilderPreferences`][submit-builder-preferences-api] API call in the
epoch prior to the epoch in which they will be proposing, as determined from
`state.proposer_lookahead`. This ensures builders have the preferences before
the bid request arrives.

The validator constructs a `BuilderPreferences` with:

- `max_execution_payment`: The maximum execution layer payment counted when this
  builder's bid is valued. See
  [`max_execution_payment`](#max_execution_payment).

The validator then constructs a `BuilderPreferencesRequest` with the
`BuilderPreferences` as `preferences` and a `SignedBuilderRequestAuth` as
`auth`, and submits it to the
[`submitBuilderPreferences`][submit-builder-preferences-api] endpoint for its
`proposer_pubkey`. The `SignedBuilderRequestAuth` is constructed as described in
[Constructing the `BuilderRequestAuth`](#constructing-the-builderrequestauth);
its `auth.message.data` is the authentication data the builder expects and its
`auth.message.slot` is the proposal slot the preferences apply to. The builder
MUST verify the `auth` signature against the `proposer_pubkey` path parameter,
returning a 401 response if it fails to verify, and MUST reject the request with
a 400 response if `auth.message.data` does not match the value it agreed with
the proposer. The builder MUST also reject, with a 400 response, a request whose
`auth.message.slot` is before the current slot, so that a replay cannot roll
preferences back to a stale value.

A builder MUST honor the `max_execution_payment` cap in any bid it serves for a
slot it has stored preferences for; without them it MAY serve a bid with any
`execution_payment`. The proposer's locally configured per-builder limits are
the backstop: the proposer values a bid at its `value` plus
`min(execution_payment, max_execution_payment)`, so payment above the cap adds
nothing to the bid's chances.

### `max_execution_payment`

`max_execution_payment` is the maximum execution layer payment (in Gwei) that
counts when this builder's bid is valued: the bid is valued at its `value` plus
`min(execution_payment, max_execution_payment)`. A value of `0` counts no
execution payment, leaving the bid valued at its trustless `value` alone. A
value of `MAX_EXECUTION_PAYMENT` counts any execution payment amount in full.
Proposers may adjust this parameter based on their level of trust in the
builder's reliability and reputation.

`max_execution_payment` is communicated exclusively via the
[`submitBuilderPreferences`][submit-builder-preferences-api] endpoint.

## Bid Request

When calling [`getExecutionPayloadBid`][get-execution-payload-bid-api], the
validator MUST send a [`SignedBuilderRequestAuth`](#signedbuilderrequestauth) as
the request body to authenticate the request. The body MAY be encoded as JSON
(`Content-Type: application/json`) or SSZ
(`Content-Type: application/octet-stream`); `BuilderRequestAuth` is
fork-versioned, so the `Eth-Consensus-Version` header is required. Proposer
duties are known an epoch in advance, so the validator can sign the
`SignedBuilderRequestAuth` ahead of time, off the proposal hot path.

Honest proposers SHOULD set `X-Timeout-Ms` to `BUILDER_PROPOSAL_DELAY_TOLERANCE`
on each bid request, giving builders until `Date-Milliseconds` plus
`BUILDER_PROPOSAL_DELAY_TOLERANCE` to provide a `SignedExecutionPayloadBid`.

### Constructing the `BuilderRequestAuth`

The validator constructs a `BuilderRequestAuth` with the following fields:

- `data`: opaque authentication data agreed with the builder out of band whose
  meaning is left to the two parties. It is not tied to an endpoint, so one
  `SignedBuilderRequestAuth` can authenticate the proposer for both
  `getExecutionPayloadBid` and `submitBuilderPreferences`. When no value has
  been agreed out of band, the validator SHOULD use the
  [default auth data](#default-auth-data) derived from the builder URL. A
  zero-length `data` is invalid.
- `slot`: The proposal slot this request is authorized for, not the slot at
  which the request is signed or sent.

The proposer's public key is already carried as a path parameter in the relevant
API request, so it does not need to be carried inside `BuilderRequestAuth`.

The validator then constructs the `SignedBuilderRequestAuth` by signing the
`BuilderRequestAuth`. The signature lets builders authenticate the requesting
validator and discard requests from other parties (e.g. DDOS or replay attempts
from competing builders).

#### Default auth data

The default `data` is the hostname of the builder's URL: lowercased, in its
ASCII form, with an IPv6 literal written in its compressed form
([RFC 5952][rfc-5952]) inside brackets, using hexadecimal groups only and never
the mixed IPv4 notation. Scheme, userinfo, port, path, query and fragment are
not part of the builder's identity and are dropped, so differences in how the
URL is written, such as a trailing `/` or an explicit default port, do not
change the signed bytes. An internationalized hostname MUST be given in its
punycode form.

```python
def get_default_auth_data(url: str) -> bytes:
    host = urlsplit(url).hostname  # lowercased, userinfo and port removed
    assert host is not None and host.isascii()
    if ":" in host:  # IPv6 literal
        host = f"[{compress_ipv6(host)}]"
    return host.encode("ascii")
```

`compress_ipv6` returns the address in the text form described above.

| URL                                        | `data`                |
| ------------------------------------------ | --------------------- |
| `https://builder.example.com/`             | `builder.example.com` |
| `HTTPS://Builder.Example.com:443/bids?x=1` | `builder.example.com` |
| `https://builder.example.com:8080`         | `builder.example.com` |
| `https://user:pw@builder.example.com/`     | `builder.example.com` |
| `https://10.0.0.5:18550/eth/v1/builder`    | `10.0.0.5`            |
| `https://[0:0:0:0:0:0:0:1]:8443/`          | `[::1]`               |
| `https://[::ffff:192.0.2.1]/`              | `[::ffff:c000:201]`   |

A builder that needs a finer identity than its hostname, for example one host
serving several builders on different paths or ports, agrees `data` with its
proposers out of band instead.

## Proposer Preferences

*Note*: Validator registrations (`ValidatorRegistrationV1`) are **deprecated**
in favor of [`ProposerPreferences`][proposer-preferences] from the consensus
specs.

General validator preferences are now communicated via the
[`proposer_preferences`][proposer-preferences-topic] gossip topic defined in the
[Gloas consensus specs][gloas-consensus-specs]. At the beginning of each epoch,
validators broadcast [`SignedProposerPreferences`][proposer-preferences]
messages for their proposal slots in the next epoch.

Builders SHOULD subscribe to this gossip topic to learn about proposer
preferences for upcoming slots.

## Validating a `SignedExecutionPayloadBid`

When the proposer receives a
[`SignedExecutionPayloadBid`][signed-execution-payload-bid] from a builder, it
can validate the bid using `validate_bid`. It can discard the bid if the
conditions are not satisfied.

*Note*: `hash_tree_root`, `get_randao_mix`, `get_current_epoch`,
`get_previous_epoch`, `compute_epoch_at_slot`,
[`get_shuffling_dependent_root`][get-shuffling-dependent-root], and
[`PAYLOAD_BUILDER_VERSION`][payload-builder-version] are defined in the
[Gloas consensus specs][gloas-consensus-specs], and
[`get_blob_parameters`][get-blob-parameters] in the Fulu consensus specs. The
predicates [`is_active_builder`][is-active-builder],
[`can_builder_cover_bid`][can-builder-cover-bid],
[`is_gas_limit_target_compatible`][is-gas-limit-target-compatible], and
[`verify_execution_payload_bid_signature`][verify-execution-payload-bid-signature]
are also defined in the consensus specs.

```python
def validate_bid(
    store: Store,
    state: BeaconState,
    parent_hash: Hash32,
    proposer_preferences: Dict[Tuple[Slot, Root], ProposerPreferences],
    parent_gas_limit: uint64,
    parent_execution_requests: ExecutionRequests,
    signed_bid: SignedExecutionPayloadBid,
):
    bid = signed_bid.message

    assert is_active_builder(state, bid.builder_index)
    assert state.builders[bid.builder_index].version == PAYLOAD_BUILDER_VERSION
    assert (
        len(bid.blob_kzg_commitments)
        <= get_blob_parameters(get_current_epoch(state)).max_blobs_per_block
    )
    assert bid.slot == state.slot
    dependent_root = get_shuffling_dependent_root(
        store, bid.parent_block_root, compute_epoch_at_slot(bid.slot)
    )
    assert (bid.slot, dependent_root) in proposer_preferences
    preferences = proposer_preferences[(bid.slot, dependent_root)]
    assert bid.fee_recipient == preferences.fee_recipient
    # The bid builds on the FULL or EMPTY parent the proposer requested
    assert bid.parent_block_hash == parent_hash
    assert bid.block_hash != bid.parent_block_hash
    assert bid.parent_block_root == hash_tree_root(state.latest_block_header)
    # The parent's execution requests must not exit the builder
    if bid.parent_block_hash == state.latest_execution_payload_bid.block_hash:
        builder = state.builders[bid.builder_index]
        for request in parent_execution_requests.builder_exits:
            if request.pubkey == builder.pubkey:
                assert request.source_address != builder.execution_address
    assert bid.prev_randao == get_randao_mix(state, get_current_epoch(state))
    assert is_gas_limit_target_compatible(
        parent_gas_limit, bid.gas_limit, preferences.target_gas_limit
    )

    if bid.value > 0:
        # Applying a FULL parent from before the previous epoch adds its payment
        # to the builder's pending withdrawals, so the builder must also cover it
        amount = bid.value
        parent_bid = state.latest_execution_payload_bid
        parent_epoch = compute_epoch_at_slot(state.latest_block_header.slot)
        if (
            bid.parent_block_hash == parent_bid.block_hash
            and bid.builder_index == parent_bid.builder_index
            and parent_epoch < get_previous_epoch(state)
        ):
            amount += parent_bid.value
        assert can_builder_cover_bid(state, bid.builder_index, amount)

    assert verify_execution_payload_bid_signature(state, signed_bid)
```

`state` is the post-state of the `parent_root` requested via
[`getExecutionPayloadBid`][get-execution-payload-bid-api], advanced to
`bid.slot`, and `parent_hash` is the requested `parent_hash`, chosen as
described in the [Gloas validator specs][gloas-validator-specs].

`proposer_preferences` holds the [`ProposerPreferences`][proposer-preferences]
known to the beacon node, keyed by `(proposal_slot, dependent_root)`, whether
submitted by its validator client or seen on the
[`proposer_preferences`][proposer-preferences-topic] topic.

`parent_gas_limit` is the gas limit of the parent execution payload identified
by `bid.parent_block_hash`.

`parent_execution_requests` are the execution requests of the parent execution
payload identified by `bid.parent_block_hash`.

The validator's locally configured `max_execution_payment`, the same value it
submits via [`submitBuilderPreferences`][submit-builder-preferences-api] when it
submits preferences, is not a validity condition: it caps how much of
`bid.execution_payment` counts when the bid is valued, whether or not
preferences were submitted.

Note that the fee recipient specified in `bid.fee_recipient` does not
necessarily correspond to the fee recipient of the execution payload. Even if a
builder pays the validator via execution layer payments, we require that the
bid's fee recipient matches the fee recipient in the proposer's preferences and
not the builder's fee recipient.

## Block proposal

### Constructing the `BeaconBlockBody`

#### Receiving ExecutionPayloadBid

To obtain execution payloads for a given `slot`, a block proposer building a
block on top of a beacon `state` must take the following actions:

1. Call upstream builder software to get a
   [`SignedExecutionPayloadBid`][signed-execution-payload-bid] using the
   [`getExecutionPayloadBid`][get-execution-payload-bid-api] API call. The
   validator signs a `SignedBuilderRequestAuth` and the beacon node sends it
   unchanged in the request body to authenticate the request.
2. Assemble a `SignedBeaconBlock` according to the process outlined in the
   [Gloas validator specs][gloas-validator-specs] but with the best
   [`SignedExecutionPayloadBid`][signed-execution-payload-bid] from the prior
   step.
3. The validator publishes the `SignedBeaconBlock` to its beacon node, which
   returns it to the upstream block building software via
   [`submitSignedBeaconBlock`][submit-signed-beacon-block] API call. The
   validator does not call builders directly.
4. The upstream block building software constructs the corresponding
   [`SignedExecutionPayloadEnvelope`][signed-execution-payload-envelope] and
   broadcasts it to the PTC committee.

[can-builder-cover-bid]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/beacon-chain.md#new-can_builder_cover_bid
[get-blob-parameters]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/fulu/beacon-chain.md#new-get_blob_parameters
[get-execution-payload-bid-api]: ./../../apis/builder/execution_payload_bid.yaml
[get-shuffling-dependent-root]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/fork-choice.md#modified-get_shuffling_dependent_root
[gloas-consensus-specs]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas
[gloas-validator-specs]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/validator.md#block-and-sidecar-proposal
[is-active-builder]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/beacon-chain.md#new-is_active_builder
[is-gas-limit-target-compatible]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/p2p-interface.md#new-is_gas_limit_target_compatible
[payload-builder-version]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/beacon-chain.md#builder-versions
[proposer-preferences]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/p2p-interface.md#new-proposerpreferences
[proposer-preferences-topic]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/p2p-interface.md#new-proposer_preferences
[rfc-5952]: https://www.rfc-editor.org/rfc/rfc5952
[signed-execution-payload-bid]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/beacon-chain.md#signedexecutionpayloadbid
[signed-execution-payload-envelope]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/beacon-chain.md#signedexecutionpayloadenvelope
[submit-builder-preferences-api]: ./../../apis/builder/builder_preferences.yaml
[submit-signed-beacon-block]: ./../../apis/builder/beacon_blocks.yaml
[verify-execution-payload-bid-signature]: https://github.com/ethereum/consensus-specs/blob/v1.7.0/specs/gloas/beacon-chain.md#new-verify_execution_payload_bid_signature
