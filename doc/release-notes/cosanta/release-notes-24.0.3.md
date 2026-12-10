# Cosanta Core v24.0.3

Cosanta Core v24.0.3 incorporates Dash Core v24.0.5. It improves InstantSend
under mempool load, raises the default mempool limit to 500 MB, and speeds up
legacy wallet migration. Dash skipped v24.0.4. Cosanta v24.0.3 follows
Cosanta v24.0.2. [Published Cosanta release](https://github.com/cosanta/cosanta-core/releases/tag/v24.0.3-cosa)

## InstantSend and the mempool

- When the mempool fills, nodes retain InstantSend-locked transactions and their
  unconfirmed ancestors. If a transaction leaves the mempool, its lock remains
  until the transaction or a conflicting transaction is ChainLocked.
- Transactions with a known lock or quorum evidence for an input can be admitted
  below the rolling mempool minimum fee. The minimum relay fee still applies.
- As locked transactions occupy more of a masternode's mempool, the fee rate
  required to lock an unconfirmed transaction rises. Above half the configured
  mempool limit or 250 MB, whichever is lower, new locks wait until the
  transaction is mined. `getmempoolinfo` reports the current fee rate as
  `instantsendminfee` in COSA/kB.
- The default `-maxmempool` is 500 MB, up from 300 MB. Unused mempool memory
  is shared with the UTXO cache.

## Wallet and Qt

- Migrating a large legacy wallet to descriptor format is faster. Descriptor
  wallets with many descriptors also detect their transactions faster.
- Selected rows in the Cosanta theme use a lighter burgundy that distinguishes
  them from table headers in Coin Selection, Peers, Governance, and Masternodes.
  [Cosanta Qt change](https://github.com/cosanta/cosanta-core/commit/af4ca03b76139454c829ed4d004d6e97e691a637)

## Upgrading

Shut down the node or wallet and wait for it to exit before replacing the
binaries. Masternode operators who set `-maxmempool` below `500` must remove the
setting or raise it to at least `500` before restarting. A lower value prevents
the masternode from starting. Keep staking wallets in legacy format.

For upgrades from v23.1.x or earlier, review the first-start index migration
and configuration changes. [Cosanta Core v24.0.0 upgrade notes](release-notes-24.0.0.md#how-to-upgrade)

See the [Dash Core v24.0.5 release notes](https://github.com/dashpay/dash/blob/v24.0.5/doc/release-notes.md)
for the full list of upstream fixes.
