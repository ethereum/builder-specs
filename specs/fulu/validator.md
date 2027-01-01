# Fulu -- Honest Validator

## Table of contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->

<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Introduction](#introduction)
- [Bid processing](#bid-processing)
  - [Modified `process_bid`](#modified-process_bid)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Introduction

This is the modification of the honest validator specification accompanying the
Fulu upgrade.

## Bid processing

### Modified `process_bid`

A `bid` is considered valid if the following function completes without raising
any assertions. It adds to the Bellatrix
[`process_bid`](../bellatrix/validator.md#bid-processing) the blob limit that
[`process_execution_payload`][process-execution-payload] applies to the block.

*Note*: `get_current_epoch` and [`get_blob_parameters`][get-blob-parameters] are
defined in the [Fulu consensus specs][fulu-consensus-specs].

```python
def process_bid(state: BeaconState, bid: SignedBuilderBid):
    # Verify execution payload header
    header = bid.message.header
    assert header.parent_hash == state.latest_execution_payload_header.block_hash

    # [New in Fulu:EIP7892]
    # Verify commitments are under limit
    assert (
        len(bid.message.blob_kzg_commitments)
        <= get_blob_parameters(get_current_epoch(state)).max_blobs_per_block
    )

    # Verify bid signature
    assert verify_bid_signature(state, bid)
```

[fulu-consensus-specs]: https://github.com/ethereum/consensus-specs/blob/v1.6.1/specs/fulu
[get-blob-parameters]: https://github.com/ethereum/consensus-specs/blob/v1.6.1/specs/fulu/beacon-chain.md#new-get_blob_parameters
[process-execution-payload]: https://github.com/ethereum/consensus-specs/blob/v1.6.1/specs/fulu/beacon-chain.md#modified-process_execution_payload
