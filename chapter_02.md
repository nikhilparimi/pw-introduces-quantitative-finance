<div align="center">

# Chapter 2: Derivatives

</div>

---

## Table of Contents ##
- [2.2. Options](#22-options)
- [2.3. Definition of Common Terms](#23-definition-of-common-terms)

---

## 2.2. Options ##

The holder of a **futures** or **forward** contract are obliged to trade at the maturity of the contract.

An **option** gives the holder the right to buy or sell an asset at a predetermined price in the future, but takes away the obligation. If the stock price moves unfavourably, the holder can let the option expire without exercising it.

A **call option** is the right to buy a particular asset for an agreed amount at a specified time in the future. At **expiry** the option is worth:

$$ \max(S-E, 0) $$

This function of the underlying asset is called the **payoff function** where:
- $S:$ stock price
- $E:$ strike price

A **put option** is the right to sell a particular asset for an agreed amount at a specified time in the future. The payoff function for a put option is:

$$ \max(E-S, 0) $$

**Relationship between strike price and option price:**

| Strike price | Call price | Put price | 
|:------------:|:----------:|:---------:|
| Increases | Decreases | Increases |
| Decreases | Increases | Decreases |



## 2.3. Definition of Common Terms ##

**Definitions:**
- **Premium:** the amount paid for the contract initially
- **Underlying asset:** the financial instrument on which the option value is based on such as:
    - Stocks, commodities, currencies and indices
- **Strike price:** the amount for which the underlying asset can be bought (call) or sold (put)
- **Expiry / Expiration date:** the date on which the option can be exercised
- **Exercise an option:** using the right to buy or sell the stock at the agreed strike price
- **Intrinsic value:** the value an option would have if it expired today
- **Time value:** the additional value an option has above its intrinsic value (reflecting the potential for the underlying asset's price to move  favourably before expiry)
- **In the money:** an option with positive intrinsic value:
    - Call option where the asset price > strike price
    - Put option where the asset price < strike price
- **Out of the money:** an option with no intrinsic value:
    - Call option where the asset price < strike price
    - Put option where the asset price > strike price
- **At the money:** an option with a strike price that is close to the current asset price
- **Volume:** the number of option contracts traded during a period
- **Covered call:** selling a call option while owning the underlying shares
- **Naked call:** selling a call option without owning the underlying shares
- **Cash-secured put:** selling a put option while holding enough cash to buy the shares if assigned
- **Assignment:** when an options seller is required to fulfil their contractual obligation
    - Put seller assigned $\implies$ obligated to buy the shares
    - Call seller assigned $\implies$ obligated to sell the shares
- **Rollover / Rolling an option:** closing an existing options contract and simultaneously opening a new one with a different expiration date or strike price
- **Long position:** buying an asset expecting its price to rise
- **Short position:** selling an asset expecting its price to fall


