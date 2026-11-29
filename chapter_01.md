<div align="center">

# Chapter 1: Products and Markets: Equities, Commodities, Exchange Rates Forwards and Futures

</div>

---

## Table of Contents ##
- [1.2. Equities](#12-equities)
    - [1.2.1. Dividends](#121-dividends)
    - [1.2.2. Stock Splits](#122-stock-splits)
- [1.3. Commodities](#13-commodities)
- [1.4. Currencies](#14-currencies)
- [1.5. Indices](#15-indices)
- [1.6. The Time Value of Money](#16-the-time-value-of-money)
- [1.7. Fixed-Income Securities](#17-fixed-income-securities)
- [1.8. Inflation-Proof Bonds](#18-inflation-proof-bonds)
- [1.9. Forwards And Futures](#19-forwards-and-futures)
    - [1.9.1. The No-Arbitrage Principle](#191-the-no-arbitrage-principle)
- [1.10. More About Futures](#110-more-about-futures)
    - [1.10.1. Commodity Futures](#1101-commodity-futures)
    - [1.10.2. FX Futures](#1102-fx-futures)
    - [1.10.3. Index Futures](#1103-index-futures)
---

## 1.2. Equities ##

**Equity** / **Stock** / **Share**: ownership of a small part of the company. Raises capital by selling off future profits in the form of stake in the company.

**Shareholders** own the company between them & have some say in the running of the business.

**3 Stages of a company:**
1. **Private Company:** business is up and running; can raise further capital (for expansion) by issuing new shares (diluting ownership to private investors).
2. **Public Share Offering:** issue new shares to be sold to a wider audience. Wider investor base via public offering to investors such as:
    - Investment funds, pension funds, insurance companies, high net-worth investors and individual retail investors
3. **Stock-Market Listing:** quotation of shares on a regulated stock exchange, where capital can be raised efficiently.<br> **Important note:** The company only receives money when it issues new shares and sells them to investors.

**Stock exchange:** provide a structured and supervised marketplace for trading shares (stocks can be bought and sold freely).<br> **Examples:** London Stock Exchange, New York Stock Exchange, Nasdaq.

**Why is a stock exchange useful for raising capital?**<br>
This is because a liquid public market can make raising equity capital more **accessible** and potentially more **efficient**.<br> There are several reasons why:
- **Large pool of investors:** a listed company can potentially access thousands or millions of investors through access to a much larger capital market.
- **Liquidity:** investors are generally more willing to invest when they know there is an established market in which they can potentially sell their shares.
- **Price discovery:** the market continuously produces a share price based on buying and selling activity.
- **Ability to raise additional capital later:** being listed can provide a company with additional ways of raising equity capital in the future, e.g. initial listing $\rightarrow$ issue new shares $\rightarrow$ issue new shares $\rightarrow$ etc.

**Initial Public Offering (IPO):** the process through which a company's shares are offered to investors as part of becoming **publicly traded**. Before an IPO, the company is usually **privately owned** (founders + private investors).

Stock Prices have a large amount of **randomness** and modelling must be done in a **probabilistic** sense. This is because the situation lies somewhere between **complete predictability** and **perfect randomness**.

**Primary Market vs Secondary Market**
- **Primary market:** the company issues new shares and investors buy them (the company receives the capital).
- **Secondary market:** after the shares have been issued, investors trade those shares between themselves (the company generally receives none of this transaction money).

Coin toss to simulate the randomness of a stock price:
- **Multiplicative rule** ($\times 1.01$ or $\times 0.99$): **lognormal** / **geometric** random walk.
- **Additive rule** ($+ 1$ or $- 1$): **normal** / **arithmetic** random walk.



### 1.2.1. Dividends ###

**Dividends:** lump sum payments paid out every quarter or every six months to the holder of the stock (shareholder) usually from profits.

**Key terminology:** 
- **Declaration date:** company announces the dividend.
- **Ex-dividend date (ex-date):** determine who is entitled to the dividend (dependent on if the stock was bought before, on or after the ex-date).
- **Record date:** company determines eligible shareholders. 
- **Payment date:** dividend is paid out to eligible shareholders.

**cum-dividend vs ex-dividend:**
- **cum-dividend** (comes with dividend): share is trading with the right to receive the upcoming dividend.
- **ex-dividend** (excludes dividend): share is trading without the right to receive the upcoming dividend.

**Why do share prices fall on the ex-dividend date?**<br>
The share price drops by the exact amount of the dividend on the **ex-date** rather than on the **payment date** for a few reasons:
1. **Value leaves the company:** a dividend is a cash payment taken directly out of the company's assets and given to shareholders.
2. **Lower company value:** as the company has less cash, the total value of the business goes down by that same amount.
3. **No free money:** new buyers purchase the stock without the right to collect that specific dividend (ex-dividend), so they pay a lower price.

**Timeline:**<br>
declaration date $\rightarrow$ cum-dividend $\rightarrow$ ex-date $\rightarrow$ ex-dividend $\rightarrow$ record date $\rightarrow$ payment date $\rightarrow$ declaration date

**Entitlement to dividend:**
- **Buy before ex-date:** generally get the dividend.
- **Buy on / after ex-date:** generally don't get the dividend.
- **Sell before ex-date:** generally keep the dividend entitlement.
- **Sell on / after ex-date:** generally the buyer gets the share without that upcoming dividend.

**Note:** Often capital gains due to the rise in a stock price are taxed differently from a dividend (which is often treated as income).



### 1.2.2. Stock Splits ###

A **stock split** is when a company divides its existing shares into a larger number of shares, increasing the total number of shares while decreasing the price per share proportionally.

**Note:** The company's overall market value and the total value of an investor's holdings remain the same, as the value is simply divided among more shares. Companies often do this to make their stock more **accessible** and **affordable** to a wider range of investors.



## 1.3. Commodities ##

**Commodities** are basic raw materials or agricultural products that can be bought, sold and traded in large quantities.

**Hard Commodities:** natural resources that are mined, drilled or extracted.<br> Generally non-renewable and durable with long shelf lives.

|  Category  | Examples | What drives the price? |
|------------|----------|------------------------|
| Energy | Crude oil, Natural gas, Coal, Uranium | Global demand, production, conflicts, inventories, weather, geopolitics |
| Precious metals | Gold, Silver, Platinum | Investment demand, interest rates, inflation, industrial demand |
| Industrial metals | Copper, Aluminum, Zinc, Nickel, Iron, Palladium | Construction, manufacturing, global growth, supply |

**Soft Commodities:** agricultural products and livestock that are cultivated or farmed.<br> Renewable yet perishable, seasonal and sensitive to short-term supply shifts.

|  Category  |     Examples     | What drives the price? |
|------------|------------------|------------------------|
| Agriculture | Wheat, Corn, Coffee, Cocoa, Cotton, Lumber, Rubber | Weather, harvest yields, inventories, demand, supply concentration, geopolitics, government regulation, market sentiment |
| Livestock | Cattle, Poultry, Dairy | Feed costs, supply, demand, disease, government regulation |

Most trading is done on the **futures market**, making deals to buy or sell the commodity at some time in the future.



## 1.4. Currencies ##

**Exchange rate:** the rate at which one currency can be exchanged for another.<br> **Foreign exchange (FX or Forex for short)** is the global market where one currency is exchanged for another.

**Arbitrage profits** arise from exploiting temporary price differences for the same / highly correlated assets across different markets.

Strategy involves simultaneously buying the asset in the lower-priced market and selling it in the higher-priced market.



## 1.5. Indices ##

A typical **index** is made up from the weighted sum of a selection or basket of representative stocks.

**Why are indices important?**<br>
They are commonly used to:
- Analyse market performance.
- Compare investment performance between a portfolio and an index.
- Gauge market sentiment / economic direction.
- Provide investment products via funds and ETFs.

**Stock:** own a piece of a company.<br>
**Index:** tracking a broad basket of companies.

**Note:** You don't normally buy an index itself. You can instead buy an **index fund** or **ETF** designed to track it.

There are several different types of financial indices. These include:

### 1. Stock Market Indices ###

These track shares of a company.

|      Index      |     What it tracks     |
|-----------------|------------------------|
|      S&P 500    | 500 largest US companies |
| Dow Jones (DJIA)| 30 major US companies |
|    Nasdaq-100   | 100 largest non-financial Nasdaq-listed companies |
|     FTSE 100    | 100 largest companies listed in the UK |
|      DAX 40     | 40 largest German companies |
|      CAC 40     | 40 largest French companies |
|    Nikkei 225   | 225 largest Japanese companies |

### 2. Bond Indices ###

These track fixed-income securities.

|      Index      |     What it tracks     |
|-----------------|------------------------|
|       EMBI+     | Total returns for USD-denominated external debt instruments issued by sovereign emerging market governments |
|      GBI-EM     | Local-currency government bonds issued by developing economies |
|      CEMBI      | USD-denominated corporate bonds issued by companies in emerging market countries |

### 3. Commodities Indices ###

These track groups of commodities.

|      Index      |     What it tracks     |
|-----------------|------------------------|
|      S&P GSCI   | Performance of global commodity markets using exchange-traded future contracts. |
|       BCOM      | Performance of future contracts on physical commodities across multiple global sectors |
|       Gold      | Performance of gold mining companies, gold futures or market volatility rather than the physical metal itself |

### 4. Currency / FX Indices ###

These measure the value of a currency against a (weighted) basket of other foreign currencies.

|      Index      |     What it tracks     |
|-----------------|------------------------|
|        DXY      | Measure the US dollar **(USD)** against a basket of major currencies.<br> (Euro **(EUR)** 57.6% weight, Japanese Yen **(JPY)** 13.6% weight, Pound Sterling **(GBP)** 11.9% weight, Canadian Dollar **(CAD)** 9.1% weight, Swedish Krona **(SEK)** 4.2% weight, Swiss Franc **(CHF)** 3.6% weight) |
|  Euro Currency  | Measures the Euro **(EUR)** against a basket of major global currencies |



## 1.6. The Time Value of Money ##

$1 today is worth more than $1 in a year's time.

Banks borrow your money & reinvest it in various risky ways, but by spreading their risk over many investments they reduce their overall risk.
 
Free markets and the ability to **quickly** and **cheaply** change banks ensure that interest rates are fairly consistent from one bank to another.

**Definitions:**
- $A:$ Final amount
- $P:$ Initial amount (Principal)
- $r:$ Interest rate
- $t:$ Time

**Simple Interest:** interest is calculated only on the initial amount.

$$ A = P(1 + rt) $$

**Compound Interest:** interest is calculated on the initial amount plus previously earned interest.

$$ A = P(1 + r)^t $$

**Discretely Compounded:** interest is added at specific intervals (e.g. annually, quarterly, monthly, etc...).

$$ A = P \left ( 1 + \frac{r}{m} \right )^{mt} $$

**Where:**
- $m:$ number of interest payments per time period
- $\frac{r}{m}:$ interest rate per time period

**Continuously Compounded:** interest is added continuously, at every instant.

$$ A = Pe^{rt} $$

**Lemma:**

$$ \lim_{m \to \infty} \left ( 1 + \frac{r}{m} \right )^{mt} = e^{rt} $$

**Proof:**

Let us isolate the interest gained over 1 time period $: \ \left ( 1 + \frac{r}{m} \right )^m$<br>
Continuously paid interest over 1 time period $: \ \lim_{m \to \infty} \left ( 1 + \frac{r}{m} \right )^m = e^r $

**Sub-Proof:**

Recall that: $\ \lim_{n \to \infty} \left ( 1 + \frac{1}{n} \right )^{n} = e$

Let $\frac{1}{n} = \frac{r}{m} \implies n = \frac{m}{r} \implies m = nr$ and as $\ \substack{n \to \infty \\ m \to \infty}$ hence we can replace the limits directly.

$$ \therefore \quad \lim_{m \to \infty} \left ( 1 + \frac{r}{m} \right )^m = \lim_{n \to \infty} \left ( 1 + \frac{1}{n} \right )^{nr} = \lim_{n \to \infty} \Biggl ( \left ( 1 + \frac{1}{n} \right )^n \Biggr )^r = L $$

$L = e^r \leftarrow$ interest gained after 1 time period if continuously compounded.

After time $t$ time periods we have $L^t = e^{rt}$<br>
**Hence:** $A = Pe^{rt}$

Another way of deriving the result above is via a **differential equation**.

**Definitions:**
- $M:$ Amount
- $t:$ Time
- $M(t):$ Amount at time $t$
- $\frac{dM}{dt}:$ Rate at which the amount is changing

$$\frac{dM}{dt} = \frac{M(t+dt) - M(t)}{(t+dt) - t} = \frac{M(t+dt) - M(t)}{dt} $$

First, recall the **Taylor series expansion**.

The **Taylor series** expansion allows you to approximate a function as an infinite sum of simple polynomial terms. The series is built around a specific starting point, i.e. where $x = a :$

$$
\begin{align*}
f(x) &= f(a) + \frac{f'(a)}{1!}(x-a) + \frac{f^2(a)}{2!}(x-a)^2 + \dotsb \\
f(x) &= \lim_{n \to \infty} \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!}(x - a)^k
\end{align*}
$$

The **Maclaurin series** expansion is a special case of the **Taylor series** expansion where $a = 0 :$

$$
\begin{align*}
f(x) &= f(0) + \frac{f'(0)}{1!}x + \frac{f^2(0)}{2!}x^2 + \dotsb \\
f(x) &= \lim_{n \to \infty} \sum_{k=0}^{n} \frac{f^{(k)}(0)}{k!}x^k
\end{align*}
$$

**Goal:** We want to expand $M(t+dt)$ around the point $t$

$$
\begin{align*}
f(x) &\longrightarrow M(t+dt) \\
a &\longrightarrow t \\
x &\longrightarrow t+dt \\
\therefore \quad x - a &\longrightarrow (t+dt) - t = dt 
\end{align*}
$$

Applying the **Taylor series** expansion with this substitution:

$$
\begin{align*}
f(x) &\approx f(a) + \frac{f'(a)}{1!}(x-a) + \frac{f^2(a)}{2!}(x-a)^2 + \dotsb \\
M(t+dt) &\approx M(t) + \frac{M'(t)}{1!}dt + \frac{M^2(t)}{2!}(dt)^2 + \dotsb \\
M(t+dt) - M(t) &\approx M'(t) \cdot dt \\
&\text{where } M'(t) = \frac{dM}{dt}
\end{align*}
$$

We can exclude the latter terms as they are infinitesimally small and negligible as $dt \to 0$.<br>
Consequently we have derived $\Delta M = M(t+dt) - M(t) = \frac{dM}{dt}dt$

We also have that the interest received ($\Delta M$) must be proportional to the: amount $M$, the interest rate $r$ and the time step $dt$:

$$
\begin{align*}
\implies \Delta M &\propto M(t) \cdot r \cdot dt \\
\implies \Delta M &= M(t) \cdot r \cdot dt &\text{where the constant of proportionality } = 1 \\
\implies \frac{dM}{dt}dt &= M(t) \cdot r \cdot dt \\
\implies \frac{dM}{dt} &= M(t) \cdot r
\end{align*}
$$

Solving the differential equation:

$$
\begin{align*}
\int \frac{1}{M} \ dM &= \int r \ dt \\
\implies \quad \ln|M| &= rt + \ln(k) \\
\implies M(t) &= ke^{rt} \\
\text{finding the constant of integration } k \text{ at } t=0 &: \\
\implies M(0) &= ke^{r(0)} \\
\implies M(0) &= k \\
\implies M(t) &= M(0)e^{rt}
\end{align*}
$$

**Growth factor:** the number you multiply the **present** value by to find its **future** value.

$$ FV = PV \ \times \underbrace{e^{r(T-t)}}_{\text{Growth factor}} $$

**Discount factor:** the number you multiply a **future** value by to find its **present** value 

$$ PV = FV \ \times \underbrace{e^{-r(T-t)}}_{\text{Discount factor}} $$

**Where:**
- $PV:$ Present Value
- $FV:$ Future Value



## 1.7. Fixed-Income Securities ##

**Fixed-Income Security:** a financial instrument that allows an investor to lend money to a government, company or other issuer in exchange for payments according to agreed terms.

A **bond** is a financial loan made to a government, municipality or corporation.

A **coupon-bearing bond** is a **bond** that pays periodic interest **(coupon)** to the bondholder during its lifetime and then returns its full face value when it **matures**.

**Key bond terminology:**
- **Principal / Face Value:** the amount the issuer promises to repay at maturity.
- **Maturity Date:** the date when the principal is due to be repaid.
- **Coupon:** the interest payment received from the bond.
- **Coupon Rate:** the annual interest rate on the bond's principal.

**Examples by issuer:**
- **Government:** Government bonds, Treasury bills
- **Companies:** Corporate bonds
- **Banks:** CDs, ABS, MBS
- **Local Authorities:** Municipal bonds

|        Fixed-Income Security     |     How it works     |
|----------------------------------|----------------------|
|          Government bonds        | Governments borrow money from investors in exchange for regular interest payments and the return of the original investment when the bond expires |
|           Treasury bills         | A short-term government debt, usually sold at a discount (with respect to its maturity value) to raise money for public operations |
|           Corporate bonds        | Companies borrow money from investors and typically pay interest at regular intervals |
|   Certificates of Deposit (CDs)  | Fixed-term savings account offered by banks and credit unions that pays a guaranteed, fixed interest rate on a lump-sum deposit |
|   Asset-Backed Securities (ABS)  | Financial bonds collateralised by a pooled group of underlying non-mortgage income-generating debt assets such as: car loans, student loans, credit card balances, equipment leases, etc. |
| Mortgage-backed securities (MBS) | A specialised type of asset-backed security, backed by a pool of residential or commercial mortgages |
|           Municipal bonds        | Debt securities issued by local governments to finance public infrastructure projects such as: schools, roads, hospitals, water systems, etc. |


**Two types of interest payments:**
- **Fixed:** an interest rate that remains constant throughout a set period.
- **Floating:** an interest rate that periodically adjusts to reflect economic or financial conditions.

An **interest rate swap** is a financial contract in which two parties agree to exchange interest payments, usually with one paying a fixed interest rate and the other paying a variable (floating) interest rate.

**Note:** Bond prices are inversely correlated with interest rates: when interest rates go up, bond prices fall and vice versa.



## 1.8. Inflation-Proof Bonds ##

**Index-linked / Inflation-proof bonds**: have been around in the UK since 1981 and are investments designed to protect investors against inflation by linking their returns to changes in price level, ensuring that the purchasing power of both income and capital is maintained over time.

**With a conventional bond:**
- A fixed interest payment (coupon) is received.
- The original investment is repaid at maturity.
- Inflation reduces the purchasing power of the money received.

**With an inflation-proof bond:**
- The interest payments are adjusted in line with inflation.
- The amount repaid at maturity is also adjusted for inflation (dependent on the bond's structure).
- Helps protect the real value of the investment.

**Capital-indexed bonds:** both the original investment (principal) and interest payments are adjusted in line with inflation.

**Interest-only adjusted bonds:** interest payments are adjusted in line with inflation but the principal remains unchanged.

In the UK, inflation has traditionally been measured using the **Retail Price Index (RPI)**. It measures year-on-year inflation by tracking changes in the prices of a representative "basket" of goods and services. These include: food, groceries, clothing, housing costs, transport, recreation, etc. The index is published monthly and is used to determine the coupon payments and principal repayments of the corresponding index-linked bonds.

The **Consumer Price Index (CPI)** provides an alternative measure of inflation and is the main measure of consumer price inflation in both the UK and the US. The CPI excludes certain costs included in RPI, notably mortgage interest payments and council tax.

Interest rates have an important relationship with inflation:
1. Changes in interest rates can directly affect mortgage repayments (which are included in RPI but excluded from CPI). 
2. Central banks can use interest rates as a monetary policy tool to influence borrowing and spending, helping control inflation.



## 1.9. Forwards and Futures ##

**Forwards** and **futures** are **financial derivatives**.

**Financial derivatives:** financial contracts whose value is derived from the price or performance of an underlying asset such as: shares, commodities, bonds or foreign currency.

**Forward contract:** a private agreement between two parties to buy or sell an asset at an agreed price on a specific future date.
- The price is set at the time that the forward contract is entered into.
- The transaction takes place on a future date (**delivery date** / **maturity** of contract).
- Contracts are customised to suit the two parties.
- They are traded **over-the-counter (OTC)**, rather than on an exchange.

**Futures contract:** similar to a forward contract except that it is standardised and traded on an organised exchange.
- The price is set at the time that the futures contract is entered into.
- The contract has a specified delivery or settlement date.
- Gains and losses are usually settled daily through a process known as **Marking-to-Market (MTM)**.
- Contract sizes and terms are standardised.
- They are regulated and managed through an exchange.

**Note:** Futures and forwards typically have zero initial contract value as they require no net initial investment.

**Key terminology:**
- **Delivery date:** the agreed future date when the underlying asset must be delivered / the contract is financially settled.
- **Maturity:** the date when the contract expires and the obligations are settled.
- **Forward price:** the price agreed in the present for buying or selling the asset at a specified future date.
- **Futures price:** the exchange-traded price agreed for a futures contract.
- **Zero initial contract value:** The derivative has no value at the time the contract is established.
- **Zero net initial investment:** The overall strategy requires no net upfront payment.

There are two main uses of forward and futures contracts:

**A. Speculation**<br>
Speculation involves using derivatives to make a profit from expected changes in market price. Investors take positions based on whether they believe prices will rise or fall:
- **Long position (buy):** buying an asset $\longrightarrow$ enter a contract in anticipation of a price increase.
    - Generates a profit from rising prices and a loss from falling prices.
- **Short position (sell):** selling an asset $\longrightarrow$ enter a contract in anticipation of a price decrease.
    - Generates a profit from falling prices and a loss from rising prices.

**B. Hedging**<br>
Hedging involves using derivatives to reduce the risk of losses caused by future price movements. Businesses use forwards and futures to protect themselves against uncertainty.



### 1.9.1. The No-Arbitrage Principle ###

**No-arbitrage:** you cannot make a risk-free profit with no net initial investment.

**Law of one price:** identical assets with identical future cash flows must have the same price.

A more general no-arbitrage equation:

$$ V_0 = \sum_{t=1}^T \frac{CF_t}{(1+r)^t} $$

**Where:**
- $V_0:$ current value of the asset
- $CF_t:$ expected cash flow at time $t$
- $r:$ appropriate discount rate
- $t:$ time period
- $T:$ total number of time periods

In other words, the current value of an asset ($V_0$) is equal to the sum of all its expected future cash flows ($CF_t$), discounted using a discount rate ($r$).

**More definitions:**
- $t:$ the present date
- $S(t):$ the present value of the asset (**spot price**)
- $F:$ final settlement at maturity / delivery date (**forward price**)
- $T:$ contract expiry date
- $S(T):$ future value of the asset at time $T$

A forward contract entitles one to $S(T) - F$ at expiry (which is unknown). We can eliminate all randomness as follows:
1. Enter into the forward contract.
2. Simultaneously sell the asset (going short).
    - We now have $S(t)$ in cash, a forward contract and a short asset position.
3. Put the cash in a bank / investment to receive interest / appreciation respectively.
4. At maturity we hand over $F$ and receive the asset which cancels the short asset position regardless of the value at $T$, $S(T)$.
    - Here, we are left with a guaranteed $-F$ in cash as well as the money invested.

A continuously  compounded initial investment of $S(t)$ has a value at maturity of:

$$ S(t)e^{r(T-t)} $$

The net position at maturity is therefore:

$$ S(t)e^{r(T-t)} - F $$

Since the initial portfolio value is zero and the final value is predictable, the predicted final value must also be zero. Thus, it follows that:

$$ F = S(t)e^{r(T-t)} $$

This is the relationship between the **spot price** $S(t)$ and the **forward price** $F$.

**Cashflows in a hedged portfolio of asset and forward:**

|   Holding  |  Worth today ($t$) |  Worth at maturity ($T$) |
|------------|:------------------:|------------------------|
|   Forward  | $0$ | $S(T) - F$ |
|  $-$ Stock | $-S(t)$ | $-S(T)$ |
|    Cash    | $S(t)$ | $S(T)e^{r(T-t)}$ |
|    Total   | $0$ | $S(T)e^{r(T-t)} - F$ |

**Long forward position:** agreeing to buy the asset at a future date for $F$.<br>
**Short stock position:** borrow a stock, sell it immediately for $S(t)$ with the intention of buying it back at a future date for $S(T)$.

**$-$ Stock:** short selling the stock.



## 1.10. More About Futures ##

**Futures** are usually traded through an exchange. This means that they are **very liquid** instruments and have lots of rules and regulations surrounding them.

**Liquid / High liquidity:** assets that can be converted into cash quickly and easily. Examples:
- Cash, current / savings account, certificates of deposit (CDs), publicly-traded stocks, bonds, treasury bills, etc.

**Illiquid / Low liquidity:** assets that take time to sell / require a steep discount to sell fast due to: limited buyers, transfer restrictions or complex valuations. Examples:
- Real estate / infrastructure, private equity, venture capital, collectibles, art, vehicles, over-the-counter (OTC) stocks, equipment, specialised machinery, inventory, etc.

Key characteristics of a futures contract:

**A. Available assets**<br>
A futures contract will specify the asset being traded, its required grade or quality as well as the quantity that must be delivered.

**B. Delivery and settlement**<br>
The futures contract will specify when the asset is to be delivered.

**C. Margin**<br>
Futures contracts are settled each day in a process called **marking to market (MTM)**.

To reduce the likelihood of one party defaulting or being unable / unwilling to pay, the exchanges insist on traders depositing a sum of money to cover changes in the value of their positions. This money is deposited in a **margin account**. As the position is marked to market daily, money is deposited or withdrawn from this margin account.

Margin comes in two forms, the **initial margin** and **maintenance margin**.

**Initial margin:** the amount deposited at the initiation of the contract.

**Maintenance margin:** the minimum amount of money an investor must keep in their margin account when holding a futures contract.

**Note:** If the account balance falls below this minimum level due to losses, the investor will receive a **margin call**, requiring them to deposit additional funds (or equivalent in bonds, stocks, etc.) to bring the balance back up to the required level. The levels of these margins vary from market to market.



## 1.10.1. Commodity Futures ##

Unlike other financial assets such as shares, commodities have storage costs and practical benefits from physically owning them. This means their futures prices don't always follow / obey the no-arbitrage law.

There are two opposing forces:

**A. Storage costs (push futures prices up):**<br>
If you physically own a commodity, you have to pay to store it. The holder of the futures contract must compensate the holder of the commodity for their storage costs. Storage costs are represented by $s$, which is added to the risk-free interest rate $r$.

**B. Convenience yield (push futures prices down):**<br>
Owning a physical commodity can provide benefits that simply holding a futures contract cannot. This benefit is called the convenience yield, represented by $c$. 

When convenience yield increases, investors and businesses receive greater value from holding the physical commodity today rather than agreeing to receive it in the future. This makes the **spot price** of the commodity more valuable relative to the **futures price**, reducing the price of the futures contracts.

**Combining these effects yields:**

$$ F = S(t)e^{(r+s-c)(T-t)} $$

**Contango:**<br>

$$ F > S(t)e^{r(T-t)} $$

The combined effect of storage costs is greater than the convenience yield, i.e. it costs a lot to store the commodity and there is relatively little benefit to holding it physically.

**Backwardation:**<br>

$$ F < S(t)e^{r(T-t)} $$

The convenience yield is greater than the storage costs.

Convenience yield generally increases when the physical commodity becomes scarce or difficult to obtain. Factors that contribute to this include:
- **Low inventory levels:** inventories fall below normal levels relative to demand
- **Supply disruptions:** unexpected events that interrupt the production or transportation of a commodity
- **Unexpected demand:** demand increases suddenly beyond what the market had anticipated
- **Shortages:** available supply is insufficient to meet current demand
- **Limited availability:** geographical, logistical or market constraints that limit access to the commodity



## 1.10.2. FX Futures ##

Unlike physical assets, currencies do not incur storage costs. Therefore the standard no-arbitrage relationship must be modified to incorporate the interest earned on the foreign currency $r_f$:

$$ F = S(t)e^{(r-r_f)(T-t)} $$

Holding foreign currency allows investors to earn a return at the **foreign interest rate** $r_f$.

An increase in the foreign interest rate makes holding foreign currency more attractive, as investors can earn a higher return on their holdings. This makes holding foreign currency more beneficial than agreeing to purchase it at a future date. Therefore, the futures price must fall to maintain the no-arbitrage relationship.



## 1.10.3. Index Futures ##

Although no storage costs need to be considered, dividends paid by stocks must be factored into the calculation of the futures price (where $q$ is the **dividend yield**):

$$ F = S(t)e^{(r-q)(T-t)} $$

Owning shares in an index allows investors to benefit from rising share prices, while also receiving dividend payments from the underlying companies.

If you hold a futures contract rather than the underlying shares, you are not entitled to receive the dividends. Futures must therefore be priced lower to reflect the dividends that shareholders would otherwise receive.
