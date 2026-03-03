# Pots Money Tokenomics

## Dual-Token Architecture

Pots Money employs a carefully designed dual-token system where each token serves distinct economic functions. This separation of concerns allows the protocol to balance immediate stability needs with long-term governance and incentive structures.

> **Design Principle**
> 
> Dual-token systems separate operational stability (through $IBS) from long-term value preservation (through $POTS), enabling each token to optimize for its specific economic function.

## $IBS: Derivative Bond Contract Token

### Purpose and Role

$IBS (Derivative Bond Contract Token) functions as the operational currency of Pots Money's yield mechanisms. It represents claims on the protocol's generated value and serves as the primary vehicle for yield distribution.

Unlike traditional stablecoins that maintain a fixed peg, $IBS operates with elastic supply, algorithmically adjusted based on protocol health metrics and market demand. This elasticity allows the protocol to respond to changing conditions without requiring governance votes.

### Supply Mechanism

The supply of $IBS is determined by algorithmic parameters rather than fixed rules. The protocol continuously monitors key metrics including:

- **Collateralization Ratio:** The ratio of backing assets to outstanding IBS tokens
- **Yield Demand:** The aggregate demand for yield across both yield layers
- **Protocol Health Indicators:** Metrics indicating whether the system operates within safe parameters

Based on these inputs, the protocol adjusts the rate at which new IBS tokens are issued. During periods of high demand and strong protocol health, issuance may increase to meet market needs. During periods of stress, issuance contracts to preserve system stability.

### Issuance Channels

New $IBS tokens enter circulation through two primary channels:

**Bond Mechanism:** When users purchase bonds using USDT, the protocol automatically mints IBS tokens and pairs them with the USDT to create liquidity pool positions. This mechanism ensures that new IBS issuance is always backed by real capital inflow.

**Yield Distribution:** As the protocol generates value through various activities, a portion is distributed to IBS holders as yield. This yield is automatically compounded every 8 hours, creating a continuous increase in effective token supply for participating users.

### Token Characteristics

| Characteristic | Details |
|---|---|
| **Supply Type** | Elastic (algorithmically adjusted) |
| **Primary Function** | Yield bearing, operational currency |
| **Issuance Method** | Bond-based and yield distribution |
| **Stability Mechanism** | Algorithmic parameter adjustment |
| **Yield Bearing** | Yes, continuous accrual |

## $POTS: Prediction Market Native Token

### Purpose and Role

$POTS (Prediction Market Native Token) serves as the governance and incentive token for the Pots ecosystem. While Pots Money provides the economic foundation through yield mechanisms, POTS provides the long-term credibility commitment that makes the ecosystem viable.

POTS holders participate in protocol governance, including decisions about parameter adjustments, new feature implementation, and resource allocation. The fixed supply creates a deflationary dynamic over time as tokens are burned through various protocol mechanisms.

### Supply Mechanism

Unlike $IBS, $POTS maintains a fixed total supply of **21,000,000 tokens**. This quantitative limit reflects a commitment to long-term value preservation and distinguishes POTS from inflationary governance tokens common in DeFi.

The fixed supply creates a deflationary dynamic over time as tokens are burned through transaction fees, penalty mechanisms, and other protocol activities. This gradual reduction in supply, combined with increasing protocol adoption, creates natural upward pressure on POTS token value.

### Issuance Method

$POTS tokens are distributed through **Liquidity Pool Auctions (LPA)**, a mechanism that ensures fair price discovery and prevents artificial scarcity. Rather than allocating tokens through centralized decisions or pre-sales, the LPA mechanism allows market participants to determine POTS value through transparent bidding processes.

The LPA mechanism operates as follows:

1. **Auction Initialization:** A defined quantity of POTS tokens is offered for sale
2. **Bidding Period:** Participants submit bids indicating the price they're willing to pay
3. **Price Discovery:** The protocol identifies the clearing price where supply meets demand
4. **Allocation:** Participants receive POTS tokens at the clearing price

This mechanism ensures that POTS distribution reflects genuine market valuation rather than arbitrary pricing decisions.

### Token Characteristics

| Characteristic | Details |
|---|---|
| **Supply Type** | Fixed (21,000,000 total) |
| **Primary Function** | Governance, long-term incentives |
| **Issuance Method** | Liquidity Pool Auctions |
| **Supply Adjustment** | One-time fixed allocation |
| **Yield Generation** | Indirect through governance participation |

## Comparative Analysis: $IBS vs $POTS

| Aspect | $IBS | $POTS |
|---|---|---|
| **Supply Model** | Elastic | Fixed (21M) |
| **Primary Use** | Yield bearing, staking | Governance, voting |
| **Issuance** | Continuous, algorithmic | Periodic auctions |
| **Stability Focus** | Short-term equilibrium | Long-term value |
| **Holder Benefit** | Direct yield accrual | Governance rights |
| **Deflationary Mechanism** | Yield burning | Transaction fees |

## Economic Interdependence

While $IBS and $POTS serve distinct functions, they operate within an interconnected economic system. The health of one token affects the viability of the other:

### IBS Stability Supports POTS Value

When Pots Money operates smoothly and generates consistent yield, the protocol attracts capital and grows. This growth increases demand for POTS governance tokens and creates value for POTS holders through increased protocol relevance.

### POTS Governance Enables IBS Stability

POTS holders make decisions that affect protocol parameters, including those that influence IBS supply and yield rates. Effective governance ensures that IBS mechanisms remain sustainable and responsive to market conditions.

### Shared Ecosystem Benefits

Both tokens benefit from the overall success of the Pots ecosystem. As more users participate in Pots Money and Pots Market, both tokens appreciate in value through increased demand and network effects.

> **Tip: Understanding Token Dynamics**
> 
> Think of $IBS as the "operational engine" that generates yield, and $POTS as the "governance steering wheel" that guides the protocol's evolution. Both are essential for protocol success.

## Token Distribution Strategy

The distribution of both tokens reflects a commitment to decentralization and long-term sustainability:

### Community Participation

Both tokens are distributed through mechanisms that reward active participation rather than privileged early access. This ensures that token holders have genuine stakes in protocol success.

### Gradual Release

Rather than releasing all tokens immediately, the protocol distributes tokens over time. This creates ongoing incentives for participation and prevents sudden market flooding that could destabilize prices.

### Alignment of Interests

Distribution mechanisms are designed to align the interests of token holders with protocol health. Those who receive tokens have incentives to ensure the protocol operates sustainably.

## Supply Dynamics Over Time

### Short-Term (0-3 Months)

During the initial phase, $IBS supply grows as new capital enters through bond purchases. $POTS supply remains stable as tokens are distributed through auctions.

### Medium-Term (3-12 Months)

As the protocol matures, $IBS supply stabilizes as the protocol reaches equilibrium between new issuance and burning. $POTS supply begins to decrease as tokens are burned through protocol activities.

### Long-Term (1+ Years)

Both tokens reach equilibrium states. $IBS supply adjusts dynamically based on market conditions. $POTS supply gradually decreases through deflationary mechanisms, creating long-term value appreciation for holders.

## Governance and Parameter Adjustment

$POTS holders participate in governance decisions that affect token economics:

- **Yield Rate Adjustments:** Voting on changes to reference yield rates
- **Supply Parameters:** Decisions about IBS issuance rates and mechanisms
- **Fee Structures:** Adjustments to transaction fees and protocol charges
- **New Features:** Voting on implementation of new protocol features

> **Note: Governance Process**
> 
> Governance decisions follow a transparent, time-locked process to ensure community participation and prevent sudden changes that could harm stakeholders.

## Next Steps

Understanding how these tokens function within the protocol's mechanisms is essential for effective participation. Proceed to the [Core Mechanisms](core-mechanisms.md) section to learn how $IBS and $POTS are utilized in the Bond Owned Yield Layer and Single-Token Staking Layer.

For practical information about acquiring and using these tokens, see the [User Guides](user-guides.md) section.

---

**Key Takeaway:** The dual-token architecture of Pots Money enables the protocol to optimize for both immediate operational stability ($IBS) and long-term governance ($POTS), creating a balanced ecosystem that serves multiple stakeholder needs.
