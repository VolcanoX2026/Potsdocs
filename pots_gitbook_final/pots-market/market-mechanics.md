# Pots Market: Market Mechanics

## Complete Market Lifecycle

Pots Market implements a well-defined lifecycle that ensures fair price discovery and accurate outcome determination. Understanding each phase is essential for effective participation.

> **Lifecycle Overview**
> \n> Every market progresses through six distinct phases: Creation → Trading → Resolution → Dispute → Settlement → Redemption. Each phase has specific rules and participant roles.

## Phase 1: Creation

### Market Specification

Market creators specify the event to be predicted with precise language that eliminates ambiguity:

**Essential Elements:**

- **Event Description:** Clear, unambiguous description of the event being predicted
- **Outcome Definitions:** Precise definitions of each possible outcome
- **Resolution Criteria:** Specific criteria for determining which outcome occurred
- **Resolution Source:** The source or mechanism for determining the actual outcome
- **Market Duration:** The timeframe during which trading occurs
- **Liquidity Provision:** Initial liquidity to enable trading

### Market Types and Parameters

Different market types serve different prediction scenarios:

{% tabs %}
{% tab title="Binary Markets" %}
**Structure:** Two mutually exclusive outcomes (Yes/No)

**Example:** "Will Bitcoin exceed $100,000 by December 31, 2026?"

**Parameters:**
- Outcome A: Yes (Bitcoin exceeds $100,000)
- Outcome B: No (Bitcoin does not exceed $100,000)
- Resolution: CoinMarketCap price data on December 31, 2026
{% endtab %}

{% tab title="Multi-Outcome Markets" %}
**Structure:** Three or more mutually exclusive outcomes

**Example:** "Which candidate will win the 2028 U.S. Presidential Election?"

**Parameters:**
- Outcome A: Candidate A
- Outcome B: Candidate B
- Outcome C: Candidate C
- Outcome D: Other
- Resolution: Official election results
{% endtab %}

{% tab title="Scalar Markets" %}
**Structure:** Continuous outcome within a specified range

**Example:** "What will the average temperature be in New York on June 21, 2026?"

**Parameters:**
- Range: 60°F to 90°F
- Resolution: National Weather Service data
- Granularity: 0.1°F increments
{% endtab %}

{% tab title="Conditional Markets" %}
**Structure:** Outcomes dependent on other events

**Example:** "If the Federal Reserve cuts rates in 2026, what will the S&P 500 close at?"

**Parameters:**
- Condition: Federal Reserve cuts rates
- Outcomes: S&P 500 price ranges
- Resolution: Conditional on first event occurring
{% endtab %}
{% endtabs %}

### Fee Structure

Market creators specify the fee structure, which incentivizes market creation while ensuring reasonable costs for traders:

| Fee Type | Typical Rate | Purpose |
|---|---|---|
| **Trading Fee** | 0.5% - 2% | Paid by traders on each transaction |
| **Creator Fee** | 0.1% - 1% | Earned by market creator from trading fees |
| **Protocol Fee** | 0.2% - 1% | Earned by protocol from trading fees |
| **Resolution Fee** | Fixed amount | Paid to outcome reporters |

## Phase 2: Trading

### Price Discovery Mechanism

During the trading phase, participants buy and sell outcome shares. The market price reflects the collective belief about outcome probabilities.

**Price Mechanics:**

- **Share Price Range:** Typically $0.00 to $1.00 per share
- **Probability Interpretation:** A share priced at $0.75 implies a 75% probability
- **Liquidity:** Higher liquidity enables tighter spreads and easier trading

### Trading Strategies

Participants employ different strategies based on their information and beliefs:

**Bullish Strategy:** Buy outcome shares if you believe they're underpriced (market probability too low)

**Bearish Strategy:** Sell outcome shares if you believe they're overpriced (market probability too high)

**Arbitrage Strategy:** Exploit price discrepancies between related markets or between market price and external information

**Hedging Strategy:** Take positions to offset risks from other investments

### Market Dynamics

As trading progresses, market prices evolve based on:

- **New Information:** Events that change outcome probabilities
- **Participant Trading:** Buying and selling based on beliefs
- **Time Decay:** Natural price movements as the event approaches
- **Liquidity Changes:** Addition or removal of liquidity

> **Tip: Information Advantage**
> 
> Participants with better information or analysis can profit by identifying market mispricing before other participants recognize it.

## Phase 3: Resolution

### Outcome Reporting

Once the event occurs, the protocol records the actual outcome. Resolution mechanisms vary by market type:

### Designated Reporter

For many markets, a designated reporter (often the market creator or a trusted entity) reports the outcome:

1. Reporter observes the event outcome
2. Reporter submits outcome report to the protocol
3. Report is recorded on-chain
4. Dispute period begins

### Decentralized Oracle

For some markets, outcomes are determined by decentralized oracles that aggregate data from multiple sources:

1. Oracle nodes monitor relevant data sources
2. Nodes submit outcome data to the protocol
3. Protocol aggregates submissions (typically using median or weighted average)
4. Aggregated outcome is recorded on-chain

### Automated Resolution

For markets with objective, verifiable outcomes (e.g., cryptocurrency prices), resolution may be fully automated:

1. Protocol monitors relevant data source (exchange API, etc.)
2. At market close time, protocol automatically records outcome
3. No manual reporting required

## Phase 4: Dispute

### Dispute Mechanism

After an outcome is reported, there's a dispute period during which participants can challenge the reported outcome:

**Dispute Process:**

1. **Challenge Submission:** A participant stakes collateral and submits a dispute
2. **Dispute Period:** A defined window (typically 24-72 hours) during which disputes can be submitted
3. **Dispute Resolution:** The protocol uses various mechanisms to resolve disputes:
   - **Voting:** $POTS token holders vote on the correct outcome
   - **Escalation:** Complex disputes are escalated to higher-level resolution mechanisms
   - **Arbitration:** Designated arbitrators make final decisions

### Dispute Incentives

The protocol incentivizes honest reporting and correct dispute resolution:

- **Correct Reporters:** Receive rewards for accurate reporting
- **Correct Dispute Resolvers:** Receive rewards for correct decisions
- **Incorrect Reporters:** Lose staked collateral
- **Incorrect Dispute Resolvers:** Lose staked collateral

> **Important: Dispute Finality**
> 
> Disputes must be resolved before settlement. The protocol ensures that the final outcome is accurate before distributing winnings.

## Phase 5: Settlement

### Position Settlement

After disputes are resolved, the protocol settles all positions:

**Settlement Process:**

1. **Outcome Finalization:** The final outcome is confirmed after all disputes are resolved
2. **Share Valuation:** Shares representing the winning outcome are valued at $1.00; losing shares are valued at $0.00
3. **Position Settlement:** Each participant's position is settled based on their holdings
4. **Fee Deduction:** Trading fees and protocol fees are deducted from winnings

### Settlement Calculation

For each participant:

```
Winnings = (Winning Shares Held × $1.00) - (Losing Shares Held × $0.00) - Fees
```

**Example:**

- Participant holds 1,000 shares of winning outcome (purchased at $0.60)
- Participant holds 500 shares of losing outcome (purchased at $0.40)
- Trading fees: $50

Settlement:
```
Winnings = (1,000 × $1.00) - (500 × $0.00) - $50 = $950
```

## Phase 6: Redemption

### Claiming Winnings

After settlement, participants redeem their winning shares for cash:

**Redemption Process:**

1. **Claim Submission:** Participant initiates a redemption request
2. **Verification:** Protocol verifies the participant's holdings and settlement amount
3. **Fund Transfer:** Funds are transferred to the participant's wallet
4. **Confirmation:** Transaction is recorded on-chain

### Redemption Timeline

- **Settlement:** Immediate after dispute resolution
- **Redemption Window:** Typically 30-90 days
- **Unclaimed Funds:** After redemption window, unclaimed funds may be distributed to protocol or charity

> **Tip: Timely Redemption**
> 
> Redeem your winnings promptly to avoid missing redemption windows or incurring additional fees.

## Market Price Dynamics

### Price Convergence

As the event approaches, market prices typically converge toward the actual outcome probability:

**Pre-Event Phase:** Prices reflect distributed beliefs about outcome probabilities

**As Event Approaches:** New information narrows probability distributions

**Post-Event (Pre-Resolution):** Prices converge toward $0.00 or $1.00 based on known outcome

### Liquidity Impact

Market liquidity affects price dynamics:

**High Liquidity:**
- Tight bid-ask spreads
- Efficient price discovery
- Easier position entry and exit

**Low Liquidity:**
- Wide bid-ask spreads
- Slower price discovery
- Difficult position entry and exit

## Advanced Mechanics

### Combinatorial Markets

Some platforms support combinatorial markets that combine multiple related markets:

**Example:** "If Candidate A wins, will they implement Policy X?"

These markets enable sophisticated analysis of conditional outcomes and scenario planning.

### Liquidity Pools

Automated market makers (AMMs) provide liquidity for trading:

- **Constant Product Formula:** Maintains liquidity even with large trades
- **Slippage:** Larger trades experience worse prices due to liquidity depletion
- **Fee Earnings:** Liquidity providers earn fees from trades

### Shorting and Leverage

Advanced participants may use shorting and leverage strategies:

**Shorting:** Selling shares you don't own to profit from price declines

**Leverage:** Using borrowed capital to amplify returns (and risks)

> **Warning: Advanced Strategies**
> 
> Shorting and leverage amplify both potential gains and losses. Only use these strategies if you fully understand the risks.

## Market Health Monitoring

### Key Metrics

Monitor these metrics to assess market health:

| Metric | Importance | Interpretation |
|---|---|---|
| **Trading Volume** | High | Indicates market liquidity and interest |
| **Bid-Ask Spread** | Low | Indicates efficient price discovery |
| **Volatility** | Moderate | Indicates information flow and uncertainty |
| **Dispute Rate** | Low | Indicates accurate outcome reporting |
| **Liquidity** | High | Enables efficient trading |

### Market Warnings

Watch for these warning signs:

- **Extremely High Volatility:** May indicate manipulation or information shock
- **Persistent Mispricing:** May indicate market inefficiency or manipulation
- **Low Liquidity:** May indicate lack of interest or market problems
- **High Dispute Rate:** May indicate ambiguous resolution criteria

## Next Steps

To participate in Pots Market:

1. **Create a Market** - Specify an event and launch a market
2. **Trade in Markets** - Buy and sell outcome shares
3. **Participate in Resolution** - Report outcomes or resolve disputes
4. **Claim Winnings** - Redeem your profits

For detailed participation instructions, see the [Participation Guide](participation-guide.md).

---

**Key Takeaway:** Understanding the complete market lifecycle—from creation through redemption—is essential for effective participation in Pots Market. Each phase has specific rules and participant roles that contribute to fair price discovery and accurate outcome determination.
