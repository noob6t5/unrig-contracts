# Unrig Contracts Audit Notes (fork: noob6t5/unrig-contracts)

- Upstream: unrig-contracts, tag v1.0.0, commit f16914f (detached HEAD)
- Date: 2026-12-25
- Scope per program: src contracts listed as deployed in README (incl. MarketMath)
    + used libraries/interfaces/base, at v1.0.0
- Out of scope: Markets, Staking, Lens, StakingSplit, _BuildCheck, other deployments,
  tests/scripts (note: Markets/Staking read only for cross-checks, not reportable alone)
- Rules: report to security@unrig.io only, NO public issue/PR upstream,
  NO mainnet/public testnet testing, local Foundry POC required
- Rewards: max USD 200,000; Critical USD 50,000-200,000
- Tooling: forge 1.6.0-v1.7.0, slither present, aderyn not installed; `forge build` exit 0

## Outcome

NO valid finding yet. No POC written, no report submitted.
Codebase is heavily hardened: docs/known-issues.md is 2456 lines,
Measure Twice audit Dec 2026 (MT-01 High fixed; MT-02..MT-05, O-1 kept/acknowledged).
Manual reading has hit diminishing returns; remaining chance is invariant fuzzing
on the big cores (StakingPersonal / StakingGlobal / MarketsSplit).

## Checked clean / dead ends (do not re-hunt)

### Auth / boundary
- StakeLedger boundary: sync/writeCut/flush/escrow/payReward all `onlyStaking`
    + nonReentrant; advance permissionless (intended). aAtMany view.
- Markets/MarketsSplit registerMarket: `OnlyFactory`; collect failure reverts all.
- Converter auth, StakeLedger onlyStaking boundary auth.

### StakeVote / quota / cache
- quotaOf external, no auth, no nonReentrant, writes nextCap cache: NOT poisonable.
  _nextEffective only caches after minterEffective(e); revokePendingMinter only
  while not effective (UnrigMintLedger:154), so cache cannot go stale.
- Slot constants S_ACCT1=0 S_ACCT2=1 S_KEYLIST=5 S_UK1=6 S_UK2=7 S_PBALLOT=8 S_CKPT=10
  match StakingPersonal layout; StakeRaw/StakeVote slot decoding verified.
- Flash-stake 3-day lookback: known-issues 4.5, single point 72h before,
  no continuous holding required. Intentional, dropped.
- Classification swap, escrow R handling, _lockedQ key window (35) disorder bound.

### Token / mint
- UnrigMintLedger: reserve/release/releaseAndMint cap invariant holds
  (sum <= r <= held); register/revoke owner-only, revoke last-entry + pre-effective only.
- Token: mintEarlyRewards only EarlyRewards, cap checked; ecosystem/earlyRewards distinct.
- Erc20Oz: standard OZ-style, no permit/burn/hooks; self-transfer safe.

### Math / time / oracle
- Windows: per/bnd/lockEnd/escrowWindow/lookback boundaries consistent;
  relNum safe (prefix sums s0/s1 monotonic, s0Act >= s0Full).
- PriceOracle: min(Uniswap TWAP, Chainlink), rounds price low every step,
  min TWAP 1800, Chainlink staleness 7200, expWad error margin subtracted.
- MarketMath delegation, ExitMath, MarketAcc finalize weight, 1-wei weight = known issue.
- Widths/CAP 1<<124, um netOwed underflow, MT-03 boundary sibling: all dead.

### Markets / settlement / voting
- MarketsSplit exit/ExitMath, Settlement duplicate/referral claim, Outcome timing,
  SovereignVoting tie/commit, UMA adapter/labels, PayoutLib collect/pay/send,
  unchecked own-token transfer, global ledger append/cursor,
  Markets vs MarketsSplit diff, EarlyRewards allocate/credit/claim: clean.

### Small contracts (2026-12-25 session)
- Admin: registerPromoter permissionless but id/count guarded (uint32 max check);
  owner only setNewMarketsStopped; UMA adapter immutable.
- EcosystemFund: all onlyOperator; vesting _released/_available saturates;
  surplus = balance - own unspent, sweep cannot reach unreleased funds.
- MarketFactory: gates stopped->version effective->params->UTF8 strict RFC3629;
  reserved "void" label check ASCII-only (documented intentional);
  SSTORE2 chunks 24,575 bytes; textLength uint32 / chunkCount uint8 truncation
  unreachable under block gas (needs >6MB calldata).
- MktSlots: Lens-only raw decoding, view-only impact.
- Staking.sol / StakingSplit.sol: boundary hooks identical wiring;
  nextCap in heads slot (single) vs NextCap struct (split), _capWrite field-only.

### Slither
- Mostly noise. Leads triaged: unchecked transfer, buyIn reserve reentrancy,
  UMA ordering, chunks initialization. None verified as exploitable.

## Remaining to test (in priority order)

1. Invariant fuzzing (Foundry) StakingPersonal + StakingGlobal:
      - sum(personal stake) == global total stake after stake/unstake/escrow/classify
      - dividends: total claimed + escrowed + pending <= total injected per asset
      - quota: escrowed per voter <= quotaOf at escrow time, across classification
      - _lockedQ (personal) == StakeVote._lockedQ for same account/history
      - checkpoint _balBefore monotonic; lookback cap with next-minter boundary
2. Differential fuzz Markets vs MarketsSplit and Staking vs split layout:
   same call sequence -> same balances/events/state roots on shared fields.
3. Reentrancy matrix: token/ETH recipient callbacks during claimReward, exit,
   buyIn reserve, PayoutLib.collect with converter callback; cross-contract
   StakeFund -> StakeVote.quotaOf callback while locks held (transient slots:
   unrig.lock.staking vs unrig.lock.stakeVote are per-contract isolated).
4. Raw-slot layout regression: forge inspect storageLayout for StakingPersonal,
   MarketsSplit vs S_* constants in StakeVote/MktSlots/StakeRaw. Any mismatch = finding.
5. PriceOracle expWad relative-error bound: fuzz tick in [-887272, 887272],
   check (r - ceil(r*1e6/1e18) - 1) <= true exp lower bound; LN_LO/LN_HI constants.
6. Boundary time fuzz: escrowWindow R = now+24h / now+48h exact seconds,
   commit/reveal E+120/144/168h edges, lockEnd g+M+2 scan-stop edge,
   minter effectiveAt == block.timestamp edge (cache + revoke same block).
7. Classification edge: ballot classified correct/incorrect/void with prevAmt
   decrease-then-increase, maxClassify partial classification across calls,
   KeyWindowTooNarrow reachability with 35+ live keys.
8. Known-issues re-read before ANY report: check MT-02..05, O-1, section 4.5
   to avoid duplicate/informational.

## If a hypothesis survives
- Local Foundry POC only (test/ in fork, never upstream PR/issue).
- Report by email to security@unrig.io with POC + impact + scope line.
- Do not test mainnet/public testnet.
