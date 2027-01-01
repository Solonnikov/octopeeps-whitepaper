---
description: >-
  $FATH is the OctoPeeps utility token on Polygon. Supply is permanently final: minting is disabled and contract ownership is renounced.
---

# $FATH

<figure><img src="../.gitbook/assets/fath-coin.png" alt="The $FATH coin logo" width="160"><figcaption></figcaption></figure>

**Fathom ($FATH) is the native utility token of the OctoPeeps ecosystem, deployed on the Polygon blockchain.**

* Symbol: $FATH
* Contract: `0xFc5B2a8947DFd3f7BD2ffE11e97238240aF5F868`
* Total ever created: 150,000,000 $FATH
* Minting: permanently disabled
* Logo and brand kit: <https://octopeeps.com/brand#fath>

### The supply is final

$FATH was minted as NFT staking rewards from a fixed cap. In September 2026 that programme ended and the contract was permanently closed.

* 25 Sep 2026 - final staking snapshot, all reward rates set to zero, 22,507,834.46 $FATH airdropped to 161 wallets
* 27 Sep 2026 - the remaining unminted supply was sent to the burn address, every minting permission was removed, and contract ownership was renounced

No one can mint another $FATH - not the team, not anyone. The `owner()` function returns the zero address and every minting permission has been removed. From here $FATH only moves between holders.

### A note on the number you see on explorers

Polygonscan shows a total supply of 100,000,000, while 150,000,000 tokens really exist.

This is a quirk of the contract, not hidden supply. The 50,000,000 minted at deployment was created through a path that does not increment the counter the `totalSupply()` function reports; only the 100,000,000 minted afterwards as staking rewards is counted. Every token in every wallet is real and verifiable, and because minting is renounced, neither number can ever increase.

### What $FATH is used for

* Raid Boss - community boss hunts in Discord, with $FATH rewards
* Bocto - pay for Bocto Pro in $FATH, and every $FATH paid is burned on the monthly Burn Day, apart from referral shares and the Holder Rewards share: <https://bocto.app/en/pricing>
* Badges - the FATH Millionaire badge for holders of 1,000,000 or more: <https://octopeeps.com/dapps/tba>
* Raffle Market - buy raffle tickets

### Monthly Burn Day

On the 1st of every month the team burns the $FATH that came in from the community the month before:

* Bocto Pro - every $FATH paid for a Pro subscription, minus the referral share paid in $FATH to whoever brought the server and, for payments from January 2027, the 10% that goes to holders through [Holder Rewards](holder-rewards.md)
* Raffle Market - every $FATH spent on tickets
* Raid relics - every $FATH paid to recharge a relic in the Raid Boss game, from January 2027
* On-chain games - the 1% platform fee from bets placed before the games closed in November 2026

It all goes to the burn address `0x000000000000000000000000000000000000dEaD`, where nobody, including the team, can ever move it. Card and other crypto payments for Bocto Pro are not affected. The first Burn Day is 1 December 2026, and every burn will be listed here with its transaction.

#### Burn history

| Month | Burned | Bocto Pro | Raffle Market | Casino fees | Transactions |
| --- | --- | --- | --- | --- | --- |
| November 2026 | 1,037,782 | 1,027,226 | 0 | 10,556 | [0x1daf…05dc](https://polygonscan.com/tx/0x1daf52ca0fda9332018ba7d46eab4184279e79505426f6bcda870c21201d05dc), [0x9ac2…a1cf](https://polygonscan.com/tx/0x9ac26fca3d9ddf52c17f61664c1654ac2223e9a98d5183b3dc9034a53dbca1cf) |
| December 2026 | 1,529,900 | 1,529,900 | 0 | 0 | [0x99a7…0be9](https://polygonscan.com/tx/0x99a742f8b8185b4d144bc853afdb9cf8b878f20ccaebfde8bfc11db72d2e0be9) |

### How to earn $FATH

Staking has ended, but $FATH is still earned by beating the Raid Boss in Discord, voting for Bocto on top.gg, and through community giveaways, raffles and campaigns. These pay out from the community treasury, not from new supply.

### How to buy $FATH

* QuickSwap, deepest liquidity: [FATH / POL](https://dapp.quickswap.exchange/swap?type=v3&from=ETH&to=0xFc5B2a8947DFd3f7BD2ffE11e97238240aF5F868&chainId=137&version=v3)
* Any Polygon DEX aggregator - 1inch, Jumper, OKX DEX
* Chart and liquidity: [DexScreener](https://dexscreener.com/polygon/0xFc5B2a8947DFd3f7BD2ffE11e97238240aF5F868)

Always verify the contract address before swapping: `0xFc5B2a8947DFd3f7BD2ffE11e97238240aF5F868`
