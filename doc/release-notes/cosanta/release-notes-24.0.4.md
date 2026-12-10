# Cosanta Core v24.0.4

Cosanta Core v24.0.4 is based on Dash Core v24.0.6. It brings fixes for
governance voting, ChainLock validation, the masternode list database, and
several denial-of-service issues. It also restores readable wallet button labels
on Windows and Linux. [Dash Core v24.0.6 release notes](https://github.com/dashpay/dash/blob/v24.0.6/doc/release-notes.md)

## Release numbering

| Cosanta Core | Dash Core base | Highlights |
| --- | --- | --- |
| [24.0.0](release-notes-24.0.0.md) | 24.0.0 | `v24` network upgrade, shared masternode collateral, and multi-party payouts. |
| [24.0.1](release-notes-24.0.1.md) | 24.0.2 | Checkpoint-based proof-of-stake header synchronization and 10-second staking slots. |
| [24.0.2](release-notes-24.0.2.md) | 24.0.3 | New Cosanta wallet theme and fixes for the wallet, governance, and reindexing. |
| [24.0.3](release-notes-24.0.3.md) | 24.0.5 | InstantSend protection in a full mempool, adaptive lock fees, and faster wallet migration. |
| **24.0.4** | **24.0.6** | Governance and ChainLock fixes, network hardening, and wallet UI fixes. |

## Governance and ChainLocks

- Masternodes can vote and sign superblock triggers only with their registered
  collateral outpoint. During governance sync, nodes enforce the trigger limit.
  Nodes also reject triggers for invalid heights or heights more than two
  superblock cycles ahead and discard expired triggers.
- Initial governance sync now has a five-minute limit. Nodes continue requesting
  missing votes after initial sync.
- Block validation checks that a locally known ChainLock covers the same block
  before skipping a signature check. The exemption from checking superblock
  payments applies only on the ChainLocked chain.

## Node reliability

- The node limits memory used by pending InstantSend locks and validates the
  shape of CoinJoin collateral before checking its inputs.
- DKG members must contribute before their complaints can exclude other members.
  Masternodes also cap the number of inbound connections protected from eviction
  while they authenticate.
- Reconnecting a block no longer aborts the node with `EvoDB list diff mismatch`.
  [Dash PR #8362](https://github.com/dashpay/dash/pull/8362)
- The first restart after an initial sync skips a full scan of stored masternode
  lists. `-forceevodbrepair` still runs that scan.
  [Dash PR #8316](https://github.com/dashpay/dash/pull/8316)

## Wallet and Qt

- Fixed a crash on shutdown while blocks are still being connected and a crash
  in the transaction list while the wallet is syncing.
  [Dash PR #8369](https://github.com/dashpay/dash/pull/8369),
  [Dash PR #8311](https://github.com/dashpay/dash/pull/8311)
- On macOS, Light and Dark context menus display rounded corners without light
  pixels outside the menu. [Dash PR #8239](https://github.com/dashpay/dash/pull/8239)
- Wallet button labels remain readable on Windows and Linux, including the
  Send, Add, and Clear buttons. [Cosanta PR #7](https://github.com/cosanta/cosanta-core/pull/7)

## Upgrading

Shut down Cosanta Core and wait for it to exit before replacing the binaries.
Upgrading from Cosanta v24.0.3 requires no additional migration. Masternodes
upgrading from older versions with `-maxmempool` set below `500` must remove the
setting or raise it to at least `500` before restarting. Staking still requires
a legacy wallet.

We recommend this update for masternode operators and nodes that rely on
governance. For upgrades from v23.1.x or earlier, review the first-start index
migration and configuration changes. [Cosanta Core v24.0.0 upgrade notes](release-notes-24.0.0.md#how-to-upgrade)
