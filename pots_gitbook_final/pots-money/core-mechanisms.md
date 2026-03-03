# Pots Money Core Mechanisms

## Overview

Pots Money implements two distinct yield mechanisms that work in concert to create a comprehensive ecosystem for capital deployment and yield generation. These mechanisms—Bond Owned Yield Layer and Single-Token Staking Yield Layer—provide different risk-return profiles while maintaining protocol stability through algorithmic parameter management.

> **Mechanism Philosophy**
> 
> Rather than forcing all participants into a single economic model, Pots Money offers multiple pathways to yield generation, accommodating diverse participant preferences and capital strategies.

## Bond Owned Yield Layer

### Mechanism Design

The Bond Owned Yield Layer represents an innovative approach to capital acquisition that combines the benefits of bond financing with automated yield distribution. When a user purchases bonds using USDT, the protocol executes a sophisticated sequence of operations that create sustainable yield while building protocol liquidity.

### Participation Requirements

Users must maintain a minimum holding of **100 USDT (or equivalent value)** to participate in the Bond Owned Yield Layer. This threshold ensures that participants have sufficient capital to benefit from the mechanism while maintaining protocol efficiency.

### Operational Flow

The Bond Owned Yield Layer operates through the following sequence:

{% tabs %}
{% tab title="Step 1: Bond Purchase" %}
A user initiates a bond purchase by depositing USDT into the protocol. The user specifies the desired bond duration (90, 180, 360, 540, or 720 days).
{% endtab %}

{% tab title="Step 2: Automatic LP Formation" %}
The protocol automatically executes:
- Mints new $IBS tokens equivalent to the USDT deposit
- Pairs the USDT with the newly minted IBS in a 50:50 ratio
- Creates a liquidity pool position (LP token)
{% endtab %}

{% tab title="Step 3: LP Locking" %}
The newly created LP is deposited into the Pots Owned Liquidity (POL) protocol, where it remains locked for the bond duration. This locking mechanism ensures protocol stability.
{% endtab %}

{% tab title="Step 4: Yield Distribution" %}
Throughout the bond term, the protocol distributes yield continuously. Yield is automatically compounded every 8 hours, creating exponential growth.
{% endtab %}

{% tab title="Step 5: Principal Release" %}
The original USDT principal is released linearly on a daily basis throughout the bond term, providing flexibility while maintaining capital structure.
{% endtab %}
{% endtabs %}

### Yield Parameters

The Bond Owned Yield Layer offers differentiated yield rates based on bond duration. Longer commitments receive higher yields, incentivizing capital lock-up that benefits protocol stability.

| Bond Duration | Daily Reference Yield | Maximum Reference APY | Token Purchase Discount |
|---|---|---|---|
| 90 days | 0.23% - 0.80% | 1,747% | 98-100% |
| 180 days | 0.24% - 0.90% | 2,558% | 95-100% |
| 360 days | 0.25% - 1.00% | 3,724% | 90-100% |
| 540 days | 0.26% - 1.10% | 5,402% | 85-100% |
| 720 days | 0.27% - 1.20% | 7,814% | 80-100% |

### Discount Mechanism

A distinctive feature of the Bond Owned Yield Layer is the **token purchase discount**. When users purchase bonds, they acquire $IBS tokens at a discount to current market price. This discount ranges from 80-100% depending on bond duration, with longer commitments receiving deeper discounts.

**Benefits of the Discount Mechanism:**

- **Capital Efficiency:** Users acquire more IBS tokens per USDT invested, increasing yield base
- **Protocol Incentivization:** Rewards long-term commitment and capital lock-up
- **Market Dynamics:** Discounts adjust based on market conditions to maintain equilibrium

### Automatic Compounding

Yield is automatically compounded every 8 hours, creating powerful exponential growth. The compounding formula operates as follows:

```
Effective_Yield = Principal × (1 + Daily_Yield_Rate)^(Number_of_Compounding_Periods)
```

For example, a 90-day bond at 0.80% daily yield compounds 270 times (90 days × 3 compounding periods per day), creating the substantial APY figures shown in the yield table above.

### Claiming and Continuation Options

Users have complete flexibility in managing bond positions:

{% tabs %}
{% tab title="Claim Principal and Yield" %}
Users can withdraw both their linearly-released principal and accumulated yield at any time, terminating their bond position.
{% endtab %}

{% tab title="Claim Yield Only" %}
Users can claim accumulated yield while leaving principal in the protocol to continue compounding.
{% endtab %}

{% tab title="Continue Compounding" %}
Users can leave both principal and yield in the protocol, allowing continuous compounding to maximize total returns.
{% endtab %}
{% endtabs %}

This flexibility accommodates diverse capital strategies without penalizing long-term commitment.

## Single-Token Staking Yield Layer

### Mechanism Design

The Single-Token Staking Yield Layer provides an alternative yield pathway for users who prefer to avoid LP complexity or who have already acquired IBS tokens. This mechanism enables direct staking of IBS tokens with comparable yield to the Bond Owned Layer.

### Participation Requirements

Like the Bond Owned Yield Layer, the Single-Token Staking Layer requires a minimum holding of **100 USDT (or equivalent value)** in total personal holdings to participate.

### Operational Flow

The Single-Token Staking Yield Layer operates through a simpler sequence than the Bond Owned Layer:

{% tabs %}
{% tab title="Step 1: Token Acquisition" %}
Users acquire $IBS tokens through decentralized exchanges or other market mechanisms. No discount is available for direct staking—users pay market prices.
{% endtab %}

{% tab title="Step 2: Manual Staking" %}
Users manually deposit their IBS tokens into the staking smart contract, specifying the desired staking duration (flexible, 90, 180, 360, 540, or 720 days).
{% endtab %}

{% tab title="Step 3: Yield Accrual" %}
The protocol immediately begins distributing yield on the staked tokens. Yield is automatically compounded every 8 hours.
{% endtab %}

{% tab title="Step 4: Principal Release" %}
Like the Bond Owned Layer, principal is released linearly on a daily basis throughout the staking term.
{% endtab %}

{% tab title="Step 5: Claiming Options" %}
Users can claim principal, yield, or both at any time, or continue compounding.
{% endtab %}
{% endtabs %}

### Yield Parameters

The Single-Token Staking Layer offers yield rates comparable to the Bond Owned Layer, with the primary difference being the absence of token purchase discounts.

| Staking Duration | Daily Reference Yield | Maximum Reference APY |
|---|---|---|
| Flexible Term | 0.20% - 0.60% | 792% |
| 90 days | 0.23% - 0.80% | 1,747% |
| 180 days | 0.24% - 0.90% | 2,558% |
| 360 days | 0.25% - 1.00% | 3,724% |
| 540 days | 0.26% - 1.10% | 5,402% |
| 720 days | 0.27% - 1.20% | 7,814% |

### Flexible Term Option

The Single-Token Staking Layer uniquely offers a **flexible term** option with no lock-up period. Users can stake IBS tokens and withdraw at any time without penalty, though the yield rate for flexible staking is lower than for fixed-term positions.

**Benefits of Flexible Staking:**

- **Liquidity Provision:** Users needing occasional capital access can still generate yield
- **Protocol Stability:** Flexible staking provides a buffer of liquid capital
- **Risk Management:** Users uncomfortable with long-term commitments can participate

## Automatic Compounding System

### Compounding Schedule

Both yield layers implement automatic compounding every 8 hours (3 times per day). This frequent compounding creates powerful exponential growth:

- **Daily Compounding Frequency:** 3 times per day
- **Annual Compounding Frequency:** 1,095 times per year
- **Compounding Formula:** `Effective_Return = (1 + Period_Yield)^Number_of_Periods - 1`

### Yield Distribution

Yield is distributed continuously throughout each compounding period rather than accumulating and distributing all at once. This creates a smooth growth curve and enables users to claim yield at any time.

### Claiming Mechanics

Users can claim accumulated yield at any time without affecting their principal or future yield accrual. The protocol maintains separate accounting for:

- **Principal:** The original capital deposited
- **Accrued Yield:** Yield accumulated since the last claim
- **Compounded Yield:** Yield that has been reinvested

## Parameter Adjustment Mechanism

### Dynamic Yield Adjustment

The yield rates shown in the tables represent reference rates, not fixed guarantees. The protocol continuously monitors system health and adjusts actual yield rates within the specified ranges based on:

- **Protocol Health Metrics:** Optimal efficiency moves yields toward upper ranges; stress indicators move yields downward
- **Market Demand:** High demand pushes yields upward; low demand results in reductions
- **Collateralization Ratios:** Adjustments help restore equilibrium when ratios deviate from targets

### Algorithmic Governance

All parameter adjustments are executed algorithmically based on pre-defined rules. No governance votes or manual interventions are required for yield adjustments.

> **Transparency Guarantee**
> 
> All participants can predict how parameters will adjust based on observable system metrics. This ensures fairness and prevents arbitrary changes.

## Collateralization and Safety

### Multiple Safeguard Layers

The protocol maintains multiple layers of collateralization to ensure all outstanding obligations can be met:

- **LP Backing:** All IBS tokens minted through the Bond Owned Layer are backed by LP positions containing equivalent USDT value
- **Reserve Maintenance:** The protocol maintains reserves of both USDT and other stable assets
- **Liquidation Mechanisms:** If collateralization ratios fall below safe thresholds, the protocol automatically liquidates positions

### Smart Contract Security

All yield mechanisms are implemented through audited smart contracts that enforce rules automatically. No manual intervention can override protocol rules or redirect user funds.

## Yield Calculation Examples

### Bond Owned Yield Example

**Scenario:** User deposits 1,000 USDT for a 90-day bond at 0.80% daily yield

- Initial $IBS Acquired: ~1,000 IBS (at 100% discount)
- Compounding Periods: 270 (90 days × 3 per day)
- Final Value: 1,000 × (1.008)^270 ≈ 8,470 IBS
- Total Gain: ~7,470 IBS (747% return)

### Single-Token Staking Example

**Scenario:** User stakes 1,000 IBS for 90 days at 0.80% daily yield

- Initial Stake: 1,000 IBS
- Compounding Periods: 270 (90 days × 3 per day)
- Final Value: 1,000 × (1.008)^270 ≈ 8,470 IBS
- Total Gain: ~7,470 IBS (747% return)

> **Important Note**
> 
> These examples use maximum reference yields. Actual yields depend on current protocol conditions and may vary. Always check current yield rates before participating.

## Next Steps

For users ready to participate in these mechanisms, the [User Guides](user-guides.md) section provides step-by-step instructions for purchasing bonds, staking tokens, calculating expected returns, and managing positions throughout their lifecycle.

---

**Key Takeaway:** Pots Money's dual-layer yield architecture provides flexible pathways to sustainable yield generation, with automatic compounding and algorithmic parameter management ensuring both user benefit and protocol stability.
