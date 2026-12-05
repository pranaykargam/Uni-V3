# Velodrome Slipstream · Zealynx Shadow Arena #017

My notes from the shadow audit of [Velodrome Slipstream](https://github.com/ZealynxSecurity/shadow-arena-velodrome-slipstream), a Uniswap V3 fork with a `CLGauge` staking and rewards layer.

| Item | Detail |
|---|---|
| Platform | Zealynx Academy · Shadow Arena |
| Type | DEX / AMM (Uniswap V3 fork) |
| Scope | 8 contracts · ~1,848 SLOC |
| Findings | 8 (7 High, 1 Medium) |
| **My score** | **3 / 8 found** |

## Contents

- [Summary](#summary)
- [Findings](#findings)
- [Key Lessons](#key-lessons)

## Summary

| ID | Title | Category | Layer | Result |
|---|---|---|---|---|
| H-01 | Reward double count | Reward accounting | Fork-delta | ✅ Found |
| H-02 | Wrong-pool deposit | Input validation | Fork-delta | ✅ Found |
| H-04 | No rollover on second notify | Reward accounting | Fork-delta | ✅ Found |
| H-03 | Stake write on cleared tick | State lifecycle | Fork-delta | ❌ Missed |
| H-05 | No ETH refund | Fund loss / periphery | Canonical V3 | ❌ Missed |
| H-06 | Wrong payment check | Logic / comparison | Canonical V3 | ❌ Missed |
| H-07 | No contract existence check | EVM low-level call | Canonical V3 | ❌ Missed |
| M-01 | Zero-liquidity price move | Price manipulation | Canonical V3 | ❌ Missed |

---

## Findings

### H-01 · Reward double count ✅

**Bug:** `_updateRewardsGrowthGlobal` and `_earned` give a non-zero `timeDelta` whenever the epoch changes. Past-epoch rewards get added again on top of the rollover, so claimable rewards end up bigger than the gauge's balance.

**Category:** Reward accounting / time math

**Vulnerable pattern**

```solidity
if (epochStart(timestamp) != epochStart(_lastUpdated)) {
    timeDelta = epochNext(_lastUpdated) - _lastUpdated; // adds rewards for a past window again
}
```

**Upstream fix** (`CLGauge._earned`): reward is only added when a reward reserve and staked liquidity exist, and it is capped by the reserve.

```solidity
function _earned(uint256 tokenId) internal view returns (uint256) {
    uint256 lastUpdated = pool.lastUpdated();
    uint256 timeDelta = block.timestamp - lastUpdated;

    uint256 rewardGrowthGlobalX128 = pool.rewardGrowthGlobalX128();
    uint256 rewardReserve = pool.rewardReserve();

    if (timeDelta != 0 && rewardReserve > 0 && pool.stakedLiquidity() > 0) {
        uint256 reward = rewardRate * timeDelta;
        if (reward > rewardReserve) reward = rewardReserve;

        rewardGrowthGlobalX128 += FullMath.mulDiv(reward, Q128, pool.stakedLiquidity());
    }
    // ...
}
```

**Checklist**
- [ ] For each accumulator update, which time window does it cover?
- [ ] Can the same window be counted twice across an epoch boundary?
- [ ] Do all reward functions agree with each other?

### H-02 · Wrong-pool deposit ✅

**Bug:** `CLGauge.deposit()` doesn't check that the NFT's liquidity comes from this gauge's pool.

**Category:** Input validation

**Vulnerable pattern**

```solidity
function deposit(uint256 tokenId) external {
    // missing: check that the NFT's pool == this gauge's pool
    nft.safeTransferFrom(msg.sender, address(this), tokenId);
}
```

**Upstream fix** (`CLGauge.deposit`)

```diff
 function deposit(uint256 tokenId) external override nonReentrant {
     require(nft.ownerOf(tokenId) == msg.sender, "NA");
     require(voter.isAlive(address(this)), "GK");
     (,, address _token0, address _token1, int24 _tickSpacing, int24 tickLower, int24 tickUpper,,,,,) =
         nft.positions(tokenId);
+    require(token0 == _token0 && token1 == _token1 && tickSpacing == _tickSpacing, "PM");
```

**Checklist**
- [ ] Is every NFT, position or token input from *my* pool?

### H-04 · No rollover on second notify ✅

**Bug:** When rewards are added a second time in the same epoch, the unpaid rewards from earlier aren't rolled over.

**Category:** Reward accounting

**Upstream fix** (`CLGauge._notifyRewardAmount`): the rollover is added to `_amount` before either branch, so it applies on every notify. The `else` branch also carries the leftover.

```solidity
IERC20(rewardToken).safeTransferFrom(_sender, address(this), _amount);
// rolling over stuck rewards from previous epoch (if any)
_amount += pool.rollover();

if (timestamp >= periodFinish) {
    rewardRate = _amount / timeUntilNext;
    pool.syncReward({rewardRate: rewardRate, rewardReserve: _amount, periodFinish: nextPeriodFinish});
} else {
    uint256 _leftover = timeUntilNext * rewardRate;
    rewardRate = (_amount + _leftover) / timeUntilNext;
    pool.syncReward({rewardRate: rewardRate, rewardReserve: _amount + _leftover, periodFinish: nextPeriodFinish});
}
```

**Checklist**
- [ ] Notify twice in one epoch. Is anything lost?

### H-03 · Stake write on cleared tick ❌

**Bug:** `decreaseStakedLiquidity()` calls `burn()`, which can clear the ticks. Then `stake()` writes `stakedLiquidityNet` onto those dead ticks, leaving −L on the lower tick and +L on the upper tick. Swaps then read the wrong staked liquidity.

**Category:** State lifecycle / tick bookkeeping

```diff
-ticks.updateStake(tickLower, delta, false); // no `initialized` check
-ticks.updateStake(tickUpper, delta, true);
+if (ticks[tickLower].initialized) ticks.updateStake(tickLower, delta, false);
+if (ticks[tickUpper].initialized) ticks.updateStake(tickUpper, delta, true);
```

**Checklist**
- [ ] For each new field a fork adds, check its init, update, clear and cross.
- [ ] Can anything write to the struct after `clear()`?
- [ ] Prereq: Uniswap V3 `Tick.sol` (`liquidityGross`, `liquidityNet`, `clear`, `cross`).

### H-05 · No ETH refund ❌ (Must Find)

**Bug:** The `SwapRouter` swap functions keep unused `msg.value`, and anyone can sweep it with `refundETH()`.

**Category:** Fund loss / periphery

```diff
 function exactInputSingle(...) external payable {
     amountOut = exactInputInternal(...);
+    refundETH();
 }
```

**Checklist**
- [ ] Does every `payable` function return unused ETH on every exit path?
- [ ] Can anyone sweep funds left in the contract?
- [ ] Prereq: Uniswap V3 periphery (`SwapRouter`, `PeripheryPayments`).

### H-06 · Wrong payment check ❌ (Must Find)

**Bug:** The comparison operator in the swap payment check is flipped, so paying 0 passes and anyone can drain the pool for free.

**Category:** Logic error / comparison

```diff
-require(balanceBefore + amountIn >= balanceOfToken(tokenIn), "IIA");
+require(balanceBefore + amountIn <= balanceOfToken(tokenIn), "IIA");
```

**Checklist**
- [ ] Read every `require` operator out loud.
- [ ] Try a payment of 0 in every callback.
- [ ] Prereq: Trail of Bits Uniswap V3 audit (TOB-UNI-005).

### H-07 · No contract existence check ❌

**Bug:** A low-level `call` to an address with no code returns success, so `safeTransfer` passes even though no tokens moved.

**Category:** EVM low-level call

```solidity
(bool success, bytes memory data) = token.call(transfer(...));
require(success && (data.length == 0 || abi.decode(data, (bool))));
```

**Fix:** check that the token has code before the call.

```diff
+require(token.code.length > 0);
 (bool success, bytes memory data) = token.call(transfer(...));
 require(success && (data.length == 0 || abi.decode(data, (bool))));
```

**Checklist**
- [ ] Is there a low-level `.call` to a token? Does it check the code exists?
- [ ] Prereq: TOB-UNI-009, and how the EVM handles a call to an empty account.

### M-01 · Zero-liquidity price move ❌

**Bug:** When liquidity is 0, a 1 wei swap jumps the price to the next tick. Repeating that moves the price anywhere.

**Category:** Price manipulation / AMM math

```solidity
// liquidity == 0, so amountIn == 0
if (amountRemainingLessFee >= amountIn) sqrtRatioNextX96 = sqrtRatioTargetX96;
```

**Fix:** There's no clean fix in the math. Document the risk and use a TWAP instead of the spot price.

**Checklist**
- [ ] What happens when `liquidity == 0` (a new pool, or one fully drained)?
- [ ] Does anything trust the spot price?
- [ ] Prereq: TOB-UNI-008, and `SwapMath.computeSwapStep`.

---

## Key Lessons

### 1. Fork = old bugs first
3 of my 5 misses (H-06, H-07, M-01) were known Trail of Bits Uniswap V3 findings.
- [ ] Diff the fork against the original repo.
- [ ] Read the original's audit reports and check each finding in the new code.

### 2. Easy bugs before deep bugs
Both "Must Find" bugs I missed were one-liners: a flipped `>=` and a missing refund.
- [ ] First pass: read every `require` and comparison, and try 0, max and equal values.
- [ ] Check every `payable` function. Where does unused ETH go?
- [ ] Check every external call. What if the target has no code, or reverts?

### 3. Fork bugs live at the seams
H-01, H-03 and H-04 sit where the new gauge code meets the old pool and tick code.
- [ ] List every field and function the fork adds.
- [ ] Trace full sequences (mint, stake, decrease, burn, swap, notify, claim), not single functions.
- [ ] Ask what happens if X runs right after Y clears or resets state.

### 4. Test the edge states
- [ ] Zero liquidity, zero supply, an empty pool.
- [ ] Epoch boundaries, a second call in the same epoch, and a period with no stakers.
- [ ] The first user and the last user.

### 5. Don't skip any file in scope
I found nothing in `SwapRouter` and `TransferHelper`, but 2 bugs were there.
- [ ] Give every in-scope file a pass, even the "boring" periphery and helper files.

### 6. Study next
- Trail of Bits Uniswap V3 audit (TOB-UNI-005, 008, 009)
- Uniswap V3 periphery: `SwapRouter`, `PeripheryPayments`
- EVM low-level calls and empty accounts
- Reward accumulators (Synthetix StakingRewards style)