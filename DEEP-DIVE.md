# The Deep Dive: Canton Network & DAML — From Zero to Options Market

> A complete guide for developers who want to **understand every concept** behind
> the Canton Options Market POC. Covers Canton architecture, DAML programming,
> smart contract patterns, testing, and the full development lifecycle.

---

## Table of Contents

1. [What is Canton? (The Big Picture)](#1-what-is-canton)
2. [Canton Architecture Deep Dive](#2-canton-architecture)
3. [DAML Programming Fundamentals](#3-daml-programming)
4. [Smart Contract Patterns (With Our Code)](#4-smart-contract-patterns)
5. [Our Options Market — Module-by-Module Walkthrough](#5-module-walkthrough)
6. [Daml Script Testing — How & Why](#6-testing)
7. [Development Lifecycle: Local → DevNet → MainNet](#7-development-lifecycle)
8. [Privacy, Security & Authorization Deep Dive](#8-privacy-security)
9. [Advanced Topics](#9-advanced)
10. [Quick Reference & Cheat Sheet](#10-cheat-sheet)

---

## 1. What is Canton? <a id="1-what-is-canton"></a>

### The One-Liner

Canton is a **privacy-first blockchain network** where multiple organizations can
run smart contracts together, seeing only the data they need to see, with
**atomic transactions** that work across different sub-networks.

### Why Not Just Use Ethereum/Solana/etc?

| Feature | Ethereum | Canton |
|---------|----------|--------|
| **Privacy** | Everything public | Need-to-know only |
| **Composability** | Within one chain | Across sub-networks atomically |
| **Regulatory** | Pseudonymous | GDPR-compliant, pruning |
| **Smart Contracts** | Solidity (imperative) | DAML (functional, authorization-first) |
| **Finality** | Probabilistic/Slow | Deterministic/Fast |
| **Target Users** | Retail/DeFi | Banks, Exchanges, Institutions |

### Canton's Core Promise

> **"Multiple organizations can collaborate on shared workflows with complete
> privacy, atomic composability, and regulatory compliance."**

Think of it like this: A bank (JPMorgan), an exchange (NYSE), and a custodian
(BNY Mellon) all run Canton nodes. They can create a tokenized Treasury bond,
trade options on it, and settle atomically — without ANY of them seeing data
they shouldn't.

---

## 2. Canton Architecture Deep Dive <a id="2-canton-architecture"></a>

### The Network Topology

```
┌─────────────────────────────────────────────────────────────┐
│                    Canton Network                           │
│                                                             │
│  ┌─────────────┐    ┌──────────────────┐    ┌────────────┐ │
│  │ Participant  │    │  Synchronizer    │    │Participant │ │
│  │   Node A     │◄──►│  (Domain)        │◄──►│  Node B    │ │
│  │ (JPMorgan)   │    │  (NYSE Domain)   │    │ (Goldman)  │ │
│  └──────┬───────┘    └──────────────────┘    └─────┬──────┘ │
│         │                                          │        │
│         │         ┌──────────────────┐              │        │
│         └────────►│ Global           │◄─────────────┘        │
│                   │ Synchronizer     │                       │
│                   │ (Backbone)       │                       │
│                   └──────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

### Key Components

#### 1. Participant Nodes
These are the **application servers** of Canton. Each organization runs one.

**What they do:**
- Store contracts (Active Contract Set — ACS)
- Run DAML smart contracts
- Host parties (users/identities)
- Expose APIs (Ledger API, Admin API)

**In our POC:** Each party (Exchange, Issuer, MarketMaker, Traders) would run
on a separate participant node in production. In the sandbox, they all share one.

#### 2. Synchronizers (Domains)
These are the **consensus layer** — they order transactions and ensure everyone
agrees on what happened, WITHOUT seeing the data.

**Critical insight:** Synchronizers see **encrypted** transaction data. They
know WHEN things happened and WHO is involved, but NOT the contract contents.
This is how Canton achieves privacy + consensus.

#### 3. Global Synchronizer
The decentralized backbone that connects all sub-networks. Runs the Canton Coin
(CC/Amulet) payment system and enables cross-subnet atomic transactions.

### How a Transaction Works (Step by Step)

Let's trace what happens when Alice exercises a call option in our POC:

```
Alice's App          Alice's Participant     Synchronizer      MM's Participant
    │                       │                     │                   │
    │  1. exerciseCmd       │                     │                   │
    │  ExerciseCall ───────►│                     │                   │
    │                       │                     │                   │
    │                       │  2. Build TX        │                   │
    │                       │  (read contracts,   │                   │
    │                       │   compute result)   │                   │
    │                       │                     │                   │
    │                       │  3. Submit TX ──────►│                   │
    │                       │  (encrypted)        │                   │
    │                       │                     │  4. Sequence ────►│
    │                       │                     │  (notify MM)      │
    │                       │                     │                   │
    │                       │  5. Confirm ────────►│                   │
    │                       │                     │  6. Confirm ──────│
    │                       │                     │                   │
    │  7. Result ◄──────────│                     │                   │
    │  (bonds received)     │                     │                   │
```

**Key takeaway:** Only Alice and MM see the transaction details. The
synchronizer only sees encrypted blobs + party identifiers.

---

## 3. DAML Programming Fundamentals <a id="3-daml-programming"></a>

DAML is a **functional programming language** built specifically for multi-party
smart contracts. If you know Haskell, it'll feel familiar. If not, here's
everything you need.

### 3.1 The Mental Model

> **Every DAML contract is like a physical legal agreement in a filing cabinet.**
> - It has **signatories** (parties who signed it)
> - It has **observers** (parties who can see it)
> - It has **choices** (actions that can be taken on it)
> - When you act on it, the old agreement is **shredded** (archived) and a new
>   one is created

### 3.2 Templates — The Blueprint

A `template` defines a type of contract. It's like a class in OOP, but
immutable-first.

```daml
template Token                    -- Name of the contract type
  with                            -- Fields (the data stored on-ledger)
    issuer : Party                -- Who issued this token
    owner  : Party                -- Who owns it now
    amount : Decimal              -- How much
    meta   : TokenMeta            -- Metadata (name, symbol, decimals)
  where                           -- Rules section
    signatory issuer              -- WHO must sign for this to exist
    observer  owner               -- WHO can see this (besides signatories)
    ensure amount > 0.0           -- INVARIANT: always true while contract exists
```

**Line-by-line breakdown from our `Token.daml`:**

| Line | What it means |
|------|---------------|
| `template Token` | Defines a new contract type called "Token" |
| `with` | Start of field definitions |
| `issuer : Party` | A field called "issuer" of type "Party" (a Canton identity) |
| `amount : Decimal` | Arbitrary-precision decimal number |
| `where` | Start of rules (signatory, observer, choices) |
| `signatory issuer` | The issuer MUST sign for this contract to exist on the ledger |
| `observer owner` | The owner can see this contract but didn't need to sign |
| `ensure amount > 0.0` | Precondition — contract CANNOT exist if amount ≤ 0 |

### 3.3 Signatories vs Observers — THE Most Important Concept

This is where DAML differs from EVERY other smart contract language:

```
┌──────────────────────────────────────────────────────────┐
│  SIGNATORY                                               │
│  ─────────                                               │
│  • MUST agree (sign) for the contract to be created      │
│  • MUST agree for the contract to be archived            │
│  • CAN see the contract always                           │
│  • Their authority is needed for any mutation             │
│                                                          │
│  Think: "The parties whose rights are affected"          │
├──────────────────────────────────────────────────────────┤
│  OBSERVER                                                │
│  ────────                                                │
│  • CAN see the contract                                  │
│  • CANNOT create or archive it                           │
│  • Can exercise choices marked with their controller     │
│                                                          │
│  Think: "The parties who need to know, but don't sign"   │
└──────────────────────────────────────────────────────────┘
```

**In our POC:**

```daml
-- Token.daml
template Token
  where
    signatory issuer    -- Issuer controls token existence
    observer  owner     -- Owner can see and trade, but can't force-create

-- Roles.daml
template MarketMakerLicense
  where
    signatory exchange, marketMaker   -- BOTH must agree (Propose/Accept)

-- Options.daml
template OptionContract
  where
    signatory exchange, writer, buyer  -- ALL THREE agreed to this
```

**Why does this matter?**
- No one can create obligations on you without your consent
- No one can see your data without being a signatory or observer
- Multi-party contracts require everyone to agree (via Propose/Accept)

### 3.4 Choices — Actions on Contracts

Choices are the **functions** you can call on a contract. They're the only way
to interact with ledger data.

```daml
    -- From Token.daml
    choice Transfer : ContractId Token     -- Return type
      with                                 -- Parameters
        newOwner : Party                   -- Who receives
      controller owner                     -- WHO can trigger this
      do                                   -- Body (Update monad)
        create this with owner = newOwner  -- Archive old, create new
```

**Anatomy of a choice:**

| Part | Example | Meaning |
|------|---------|---------|
| `choice Transfer` | Name of the action | How you call it: `exerciseCmd cid Transfer` |
| `: ContractId Token` | Return type | What you get back |
| `with newOwner : Party` | Arguments | Input parameters |
| `controller owner` | Authorization | ONLY the `owner` can trigger this |
| `do ... create this with owner = newOwner` | Body | What happens atomically |

**Types of choices:**

```daml
-- CONSUMING (default) — archives the contract after execution
choice Transfer : ContractId Token    -- Old token destroyed, new one created
  controller owner
  do create this with owner = newOwner

-- NONCONSUMING — contract stays alive after execution
nonconsuming choice Mint : ContractId Token   -- Manager stays, new token born
  controller issuer
  do create Token with ...
```

### 3.5 Data Types — Structuring Your Data

DAML has several ways to define data:

```daml
-- RECORD (struct/class equivalent)
data TokenMeta = TokenMeta
  with
    name     : Text       -- String
    symbol   : Text
    decimals : Int         -- Integer
  deriving (Eq, Show)      -- Auto-generate equality & display

-- SUM TYPE (enum on steroids)
data OptionType = Call | Put    -- Can ONLY be one of these
  deriving (Eq, Show)

-- USING OPTIONAL (like Maybe in Haskell, null-safety)
data OptionContract = OptionContract
  with
    bondCollateralCid  : Optional (ContractId LockedBond)   -- Might be None
    tokenCollateralCid : Optional (ContractId LockedToken)  -- Might be None
```

### 3.6 The Update Monad — What Runs On-Ledger

Everything inside a `choice` body runs in the **Update monad**. Think of it
as "the set of operations you can do on the ledger."

```daml
-- Things you can do inside a choice body:

create Token with ...              -- Create a new contract
exercise cid Transfer with ...     -- Exercise a choice on another contract
fetch cid                          -- Read a contract's data
archive cid                        -- Destroy a contract
getTime                            -- Get current ledger time
assertMsg "error" condition        -- Assert a condition or abort
abort "message"                    -- Fail the entire transaction
pure value                         -- Return a value
let x = expression                 -- Local variable
```

**Critical rule:** Everything in a choice body is **ATOMIC**. If any line
fails (assertion, authorization error), the ENTIRE transaction is rolled back.
Nothing is partially applied.

```daml
-- From Options.daml — this is ALL atomic:
choice ExerciseCall : (ContractId TreasuryBond, ContractId Token)
  controller buyer
  do
    -- If ANY of these fail, NOTHING happens
    assertMsg "Can only exercise a Call" (terms.optionType == Call)
    now <- getTime
    assertMsg "Option has expired" (now < terms.expiryTime)
    payment <- fetch paymentCid
    assertMsg "Payment insufficient" (payment.amount >= requiredPayment)
    bondCid <- exercise collCid ClaimBond          -- Leg 1: bonds to buyer
    paymentToWriter <- exercise paymentCid Transfer -- Leg 2: USDC to writer
    pure (bondCid, paymentToWriter)
    -- ↑ Either BOTH legs execute, or NEITHER does. That's atomic DvP.
```

### 3.7 Key DAML Types

| Type | What it is | Example |
|------|-----------|---------|
| `Party` | A Canton identity (person, org, node) | `issuer : Party` |
| `ContractId a` | A reference to a live contract of type `a` | `ContractId Token` |
| `Text` | UTF-8 string | `"USDC"` |
| `Int` | Integer | `6` |
| `Decimal` | Fixed-point decimal (38 digits, 10 scale) | `1000.0` |
| `Bool` | True/False | `True` |
| `Time` | UTC timestamp | `time (date 2026 Jun 30) 23 59 59` |
| `Optional a` | Some value or None | `Some 42` / `None` |
| `[a]` | List of `a` | `[party1, party2]` |
| `(a, b)` | Tuple | `(contractId1, contractId2)` |

---

## 4. Smart Contract Patterns (With Our Code) <a id="4-smart-contract-patterns"></a>

These are the **official Canton design patterns** — battle-tested approaches
for common multi-party scenarios.

### 4.1 Propose/Accept Pattern ⭐ (Most Important)

**Problem:** How do you create a contract that requires multiple signatories?
You can't force someone to sign. They must agree.

**Solution:** One party PROPOSES, the other ACCEPTS.

```
           ┌─────────────┐           ┌─────────────────┐
Exchange──►│ MM Proposal  │──MM───── │ MM License       │
           │ sig: exchange│ accepts  │ sig: exchange, mm│
           │ obs: mm      │─────────►│                  │
           └─────────────┘           └─────────────────┘
```

**Our code (Roles.daml):**

```daml
-- Step 1: Exchange proposes (only exchange signs)
template MarketMakerProposal
  with
    exchange : Party
    candidate : Party
  where
    signatory exchange              -- Only exchange needs to sign
    observer  candidate             -- Candidate can see it

    choice AcceptMarketMaker : ContractId MarketMakerLicense
      controller candidate          -- CANDIDATE decides to accept
      do
        create MarketMakerLicense with
          exchange
          marketMaker = candidate   -- Now BOTH are signatories ✅

-- Step 2: The result — both parties signed
template MarketMakerLicense
  where
    signatory exchange, marketMaker  -- Both agreed
```

**Where we use this pattern in the POC:**
- `Roles.daml`: `MarketMakerProposal` → `MarketMakerLicense`
- `Roles.daml`: `TraderProposal` → `TraderLicense`
- `Options.daml`: `OptionProposal` → `OptionContract`
- `Bond.daml`: `BondIssuanceProposal` → `TreasuryBond`

### 4.2 Locking Pattern 🔒

**Problem:** How do you freeze assets as collateral while allowing them to be
claimed by a specific beneficiary later?

**Solution:** Archive the original asset, create a "locked" version with restricted
choices.

```
   ┌──────────┐   Lock()    ┌──────────────┐   Claim()    ┌──────────┐
   │  Token   │────────────►│ LockedToken  │─────────────►│  Token   │
   │ owner=MM │             │ owner=MM     │              │owner=Alice│
   │          │             │ beneficiary= │              │           │
   └──────────┘             │   Alice      │              └──────────┘
                            │ locker=      │
                            │   Exchange   │
                            └──────┬───────┘
                                   │ Release()
                                   ▼
                            ┌──────────┐
                            │  Token   │
                            │ owner=MM │  (returned to original owner)
                            └──────────┘
```

**Our code (Token.daml):**

```daml
template LockedToken
  with
    issuer      : Party
    owner       : Party       -- Who locked it (gets it back on Release)
    beneficiary : Party       -- Who can claim it
    locker      : Party       -- Who controls release (e.g., exchange)
    amount      : Decimal
    meta        : TokenMeta
  where
    signatory issuer, owner
    observer  beneficiary, locker

    -- Release back to owner (e.g., option expired worthless)
    choice Release : ContractId Token
      controller locker
      do create Token with issuer, owner, amount, meta

    -- Claim by beneficiary (e.g., option exercised)
    choice Claim : ContractId Token
      controller beneficiary
      do create Token with issuer, owner = beneficiary, amount, meta
```

**Where we use this:**
- `Token.daml`: `Token.LockToken` → `LockedToken` (USDC collateral for puts)
- `Bond.daml`: `TreasuryBond.LockBond` → `LockedBond` (bond collateral for calls)
- `Options.daml`: `ExpireOption` calls `Release`, `ExerciseCall` calls `ClaimBond`

### 4.3 Role Pattern 👤

**Problem:** How do you manage permissions? Who can write options? Who can trade?

**Solution:** Create "license" contracts that prove a party is authorized.

```daml
-- ExchangeRole is a singleton — one per exchange
template ExchangeRole
  with
    exchange : Party
  where
    signatory exchange

    -- Only the exchange can propose new licenses
    nonconsuming choice ProposeMarketMaker : ContractId MarketMakerProposal
      controller exchange
      do create MarketMakerProposal with ...
```

**Key insight:** The `nonconsuming` keyword means the ExchangeRole contract
survives after the choice is exercised. It's reusable — the exchange can
propose many market makers without recreating its role.

### 4.4 DvP (Delivery vs Payment) Pattern 🔄

**Problem:** How do you swap two assets atomically? Alice gives USDC, MM gives
bonds — either BOTH happen or NEITHER happens.

**Solution:** Put both legs inside ONE choice body (which is atomic).

```daml
-- From Options.daml — ExerciseCall
choice ExerciseCall : (ContractId TreasuryBond, ContractId Token)
  controller buyer
  do
    -- LEG 1: Bonds from collateral → buyer
    bondCid <- exercise collCid ClaimBond

    -- LEG 2: USDC from buyer → writer
    paymentToWriter <- exercise paymentCid Transfer with newOwner = writer

    -- BOTH happen or NEITHER. Atomic.
    pure (bondCid, paymentToWriter)
```

**Why this works:** Everything in the `do` block is one transaction. If
`ClaimBond` succeeds but `Transfer` fails, the ENTIRE transaction rolls back.
The bonds are never delivered without payment.

### 4.5 Time Constraint Pattern ⏰

**Problem:** Options expire. How do you enforce time-based rules?

**Solution:** Use `getTime` to read the ledger clock and assert.

```daml
-- In ExerciseCall — can't exercise after expiry
now <- getTime
assertMsg "Option has expired" (now < terms.expiryTime)

-- In ExpireOption — can't expire before expiry
now <- getTime
assertMsg "Option has not expired yet" (now >= terms.expiryTime)
```

### 4.6 Factory Pattern 🏭

**Problem:** A party needs to create many similar contracts without recreating
its role/authority each time.

**Solution:** Use `nonconsuming` choices on a manager contract.

```daml
template TokenManager
  with
    issuer : Party
    meta   : TokenMeta
  where
    signatory issuer

    -- This choice can be called many times — manager survives
    nonconsuming choice Mint : ContractId Token
      with
        to     : Party
        amount : Decimal
      controller issuer
      do create Token with issuer, owner = to, amount, meta
```

**Power move:** The `TokenManager` acts as a factory. The issuer creates ONE
manager, then mints thousands of tokens through it. Each `Mint` call produces
a new `Token` without consuming the manager.

---

## 5. Module Walkthrough — Our Options Market <a id="5-module-walkthrough"></a>

### Architecture Diagram

```
                    ┌──────────────────────────────────┐
                    │        Options.daml               │
                    │  OptionProposal → OptionContract  │
                    │  ExerciseCall / ExercisePut       │
                    │  ExpireOption                     │
                    │                                   │
                    │  Uses: LockedBond, LockedToken    │
                    └───────────┬──────┬───────────────┘
                                │      │
                    ┌───────────┘      └───────────┐
                    ▼                              ▼
        ┌───────────────────┐          ┌───────────────────┐
        │    Bond.daml      │          │    Token.daml      │
        │  TreasuryBond     │          │  Token             │
        │  LockedBond       │          │  LockedToken       │
        │  BondIssuance-    │          │  TokenManager      │
        │    Proposal       │          │                    │
        └───────────────────┘          └───────────────────┘
                                               │
                    ┌──────────────────┐        │
                    │  Settlement.daml │        │
                    │  DvPProposal     │────────┘
                    │  PremiumPayment  │   (uses Token)
                    └──────────────────┘

        ┌───────────────────┐
        │   Roles.daml      │
        │  ExchangeRole     │  (independent — onboarding only)
        │  MarketMaker-     │
        │    License        │
        │  TraderLicense    │
        └───────────────────┘
```

### 5.1 Token.daml — The Foundation

**What:** CIP-0056-inspired fungible token system.

**Templates:**

| Template | Signatories | Purpose |
|----------|-------------|---------|
| `TokenManager` | `issuer` | Factory for minting/burning tokens |
| `Token` | `issuer` (obs: `owner`) | A holding of fungible tokens |
| `LockedToken` | `issuer, owner` (obs: `beneficiary, locker`) | Frozen tokens for collateral |

**Choice flow:**

```
TokenManager ──Mint──► Token ──Transfer──► Token (new owner)
                               ──Split──► (Token, Token) two parts
                               ──LockToken──► (LockedToken, Optional Token)
                                                    │
                                    Release ◄───────┤
                                    Claim ◄─────────┘
```

**Why `signatory issuer` / `observer owner`?**

This mirrors the CIP-0056 Token Standard (CIP56Holding). The issuer's signature
guarantees the token is legitimate. The owner as observer can see and exercise
choices (like Transfer) but cannot forge tokens.

When you `Transfer`, the old Token is archived and a new one is created with
`owner = newOwner`. The issuer's authority flows through because:
1. Token has `signatory issuer`
2. Inside the Transfer choice body, we have issuer's authority (from signatories)
3. `create this with owner = newOwner` creates a new Token — needs `signatory issuer` ✅

### 5.2 Bond.daml — RWA Tokenization

**What:** Tokenized Treasury Bonds with full financial metadata.

**The RWA data:**

```daml
data BondInfo = BondInfo
  with
    cusip         : Text       -- "912828Z87" (US standard identifier)
    isin          : Text       -- "US912828Z871" (international standard)
    name          : Text       -- "US Treasury 2Y Note"
    couponRate    : Decimal    -- 0.045 (4.5% annual)
    faceValue     : Decimal    -- 1000.0 (per unit)
    maturityDate  : Time       -- When the bond matures
    issuingEntity : Text       -- "US Department of the Treasury"
```

**Why this matters:** In production, these fields map to real financial
instruments. The CUSIP/ISIN allow interop with existing financial systems.
When you settle a trade, the metadata travels with the token.

**Propose/Accept for issuance:** The issuer can't just create bonds in
someone's account — the recipient must accept.

```daml
-- Issuer proposes → MM accepts → TreasuryBond created
BondIssuanceProposal ──AcceptBondIssuance──► TreasuryBond
```

### 5.3 Roles.daml — Authorization

**What:** The organizational structure of the exchange.

```
                    ExchangeRole
                    (signatory exchange)
                        │
            ┌───────────┴───────────┐
            ▼                       ▼
    ProposeMarketMaker        ProposeTrader
            │                       │
            ▼                       ▼
    MarketMakerProposal     TraderProposal
    (sig: exchange,         (sig: exchange,
     obs: candidate)         obs: candidate)
            │                       │
       Accept                  Accept
            │                       │
            ▼                       ▼
    MarketMakerLicense      TraderLicense
    (sig: exchange, mm)     (sig: exchange, trader)
```

**Multi-party signatory insight:** `MarketMakerLicense` has `signatory
exchange, marketMaker`. This means:
- Neither party can unilaterally create it (Propose/Accept needed)
- Either party can archive it (revoke/surrender)
- Both parties can prove the license exists

### 5.4 Options.daml — The Core Business Logic

**What:** Call/Put options with collateral, exercise, and expiry.

**Data types:**

```daml
data OptionType = Call | Put     -- Sum type — only two possibilities

data OptionTerms = OptionTerms
  with
    optionType    : OptionType  -- What kind of option
    underlying    : Text        -- What asset it's on (e.g., "TBOND")
    strikePrice   : Decimal     -- Price per unit to exercise
    quantity      : Decimal     -- How many units
    premium       : Decimal     -- Cost to buy the option
    expiryTime    : Time        -- When it expires
```

**The authority chain (most complex part):**

When Alice exercises her call option, here's the authority flow:

```
OptionContract                        (signatories: exchange, writer, buyer)
  └─ ExerciseCall                     (controller: buyer)
       │                              Authority context: {exchange, writer, buyer}
       │
       ├─ exercise collCid ClaimBond
       │   └─ LockedBond              (signatories: issuer, owner=writer)
       │       ClaimBond controller: beneficiary=buyer
       │       Authority: {issuer, writer} + {buyer} + inherited {exchange, writer, buyer}
       │       Creates TreasuryBond   (signatory: issuer, observer: buyer) ✅
       │
       └─ exercise paymentCid Transfer
           └─ Token                   (signatory: issuer, observer: owner=buyer)
               Transfer controller: owner=buyer
               Authority: {issuer} + {buyer} + inherited {exchange, writer, buyer}
               Creates Token          (signatory: issuer, observer: writer) ✅
```

**Key insight:** Because the `OptionContract` has all three parties as
signatories, and each leg (`ClaimBond`, `Transfer`) adds the sub-contract's
signatories, we accumulate enough authority to create tokens for any party.
This is **Daml's authorization model at work**.

### 5.5 Settlement.daml — Generic DvP

**What:** Reusable DvP templates (independent from options).

Two templates:
- `DvPProposal`: One party proposes a swap, other party accepts with their asset
- `PremiumPayment`: Simplified one-way payment (buyer pays writer)

These are **generic** building blocks. The Options module implements DvP
**inline** (within ExerciseCall/ExercisePut), but these templates can be used
for any token-vs-token swap.

---

## 6. Daml Script Testing <a id="6-testing"></a>

### What is Daml Script?

Daml Script is DAML's **testing and automation framework**. It lets you
simulate multi-party interactions in a sandbox without deploying anything.

```daml
-- A test is a Script action
testTokenLifecycle : Script ()
testTokenLifecycle = script do
  -- Allocate parties (creates virtual identities)
  issuer <- allocatePartyByHint (PartyIdHint "issuer")
  alice  <- allocatePartyByHint (PartyIdHint "alice")

  -- Submit commands as a specific party
  tmCid <- submit issuer do
    createCmd TokenManager with issuer, meta = usdcMeta

  -- Exercise choices
  aliceCid <- submit issuer do
    exerciseCmd tmCid Mint with to = alice, amount = 1000.0

  -- Verify results
  token <- queryContractId alice aliceCid
  assertMsg "Should have 1000" (fmap (.amount) token == Some 1000.0)
```

### Key Script Commands

| Command | What it does | Example |
|---------|-------------|---------|
| `allocatePartyByHint` | Create a test party | `alice <- allocatePartyByHint (PartyIdHint "Alice")` |
| `submit party do` | Submit commands as a party | `submit alice do createCmd ...` |
| `submit (actAs [p1, p2]) do` | Submit as multiple parties | `submit (actAs [exchange, mm]) do ...` |
| `submitMustFail party do` | Assert that submission FAILS | `submitMustFail mallory do ...` |
| `createCmd` | Create a contract | `createCmd Token with ...` |
| `exerciseCmd` | Exercise a choice | `exerciseCmd cid Transfer with ...` |
| `queryContractId` | Look up a contract | `queryContractId alice cid` |
| `query @Template party` | Find all contracts of a type | `query @Token alice` |
| `assertMsg` | Assert or fail | `assertMsg "msg" (x == y)` |
| `debug` | Print to console | `debug "test passed"` |
| `passTime` | Advance sandbox clock | `passTime (days 3)` |
| `getTime` | Read current sandbox time | `now <- getTime` |

### Our Test Structure

```daml
-- Test/Main.daml structure:

-- 1. Helpers
allocate : Text -> Script Party          -- Party creation shorthand
sampleBondInfo : BondInfo                -- Reusable test data
usdcMeta : TokenMeta                     -- Reusable test data

-- 2. Individual tests (each is independent)
testTokenLifecycle : Script ()           -- Mint/Transfer/Split/Lock/Claim/Burn
testRWABondIssuance : Script ()          -- Propose/Accept bond issuance
testRoleOnboarding : Script ()           -- Exchange onboards MM + Trader
testCoveredCallExercise : Script ()      -- Full call option DvP
testPutExpiry : Script ()                -- Put expires, collateral returned
testDvPSettlement : Script ()            -- Generic token swap
testNegativeCases : Script ()            -- Authorization failures

-- 3. Master orchestrator
setup : Script ()                        -- Runs ALL tests in sequence
```

### Negative Tests — Proving Security

```daml
-- Mallory (unauthorized) tries to steal Alice's tokens
submitMustFail mallory do
  exerciseCmd aliceUsdc Transfer with newOwner = mallory
-- ↑ This MUST fail. If it succeeds, we have a security bug.

-- Try to mint zero tokens (should violate ensure clause)
submitMustFail issuer do
  exerciseCmd usdcManager Mint with to = alice, amount = 0.0

-- Try to split more than you have
submitMustFail alice do
  exerciseCmd aliceUsdc Split with splitAmount = 1001.0
```

### Running Tests

```bash
# Build the DAR (compiled package)
export PATH="$HOME/.dpm/bin:$PATH"
dpm build

# Run ALL test scripts
dpm test

# Expected output:
# testRWABondIssuance:     ok, 2 active contracts, 4 transactions.
# testRoleOnboarding:      ok, 3 active contracts, 5 transactions.
# testNegativeCases:       ok, 2 active contracts, 6 transactions.
# testDvPSettlement:       ok, 4 active contracts, 6 transactions.
# testTokenLifecycle:      ok, 3 active contracts, 9 transactions.
# testPutExpiry:           ok, 4 active contracts, 9 transactions.
# testCoveredCallExercise: ok, 7 active contracts, 12 transactions.
# setup:                   ok, 25 active contracts, 51 transactions.
```

---

## 7. Development Lifecycle <a id="7-development-lifecycle"></a>

### The Journey: Local → DevNet → TestNet → MainNet

```
┌─────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐
│  LocalNet   │───►│   DevNet   │───►│  TestNet   │───►│  MainNet   │
│  (Sandbox)  │    │            │    │            │    │            │
│             │    │            │    │            │    │            │
│ dpm test    │    │ Real nodes │    │ Full       │    │ Production │
│ dpm sandbox │    │ Multi-org  │    │ rehearsal  │    │ Live $$$   │
│             │    │ No real $$  │    │ Test coins │    │            │
└─────────────┘    └────────────┘    └────────────┘    └────────────┘
```

### Stage 1: LocalNet (Where We Are Now)

```bash
# What we've been doing:
dpm build          # Compile DAML → DAR (Daml Archive)
dpm test           # Run scripts against in-memory sandbox
dpm sandbox        # Start a persistent local sandbox
```

**What a DAR file is:**

```
.daml/dist/canton-options-market-0.0.1.dar
│
├── Main DALF (compiled DAML-LF bytecode)
│   ├── Token module
│   ├── Bond module
│   ├── Roles module
│   ├── Options module
│   ├── Settlement module
│   └── Test.Main module
│
├── Dependency DALFs
│   ├── daml-prim
│   ├── daml-stdlib
│   └── daml-script
│
└── Manifest (package ID, name, version)
```

### Stage 2: DevNet (Real Network, Test Data)

```bash
# 1. Start a Canton participant (connects to DevNet synchronizer)
canton-console --config participant.conf

# 2. Upload your DAR
canton.participants.local.dars.upload("canton-options-market-0.0.1.dar")

# 3. Allocate parties
val exchange = canton.participants.local.parties.enable("Exchange")
val issuer   = canton.participants.local.parties.enable("Issuer")

# 4. Connect to a synchronizer (domain)
canton.participants.local.domains.connect("devnet-sync", "https://sync.devnet.canton.network")

# 5. Run scripts via Ledger API / JSON API
# OR use Daml Shell for interactive testing
```

### Stage 3: TestNet → MainNet

```bash
# MainNet differences:
# - Real Canton Coins (CC/Amulet) for transaction fees
# - SV-operated Global Synchronizer
# - Validator-run participant nodes
# - Real organizations hosting parties
# - External signing (HSMs, KMS)

# Deployment:
# 1. Package your DAR (production version, no daml-script dep)
# 2. Upload to participant via Admin API
# 3. Configure external signing
# 4. Connect to Global Synchronizer
# 5. Onboard parties (real organizations)
```

### Project Structure Best Practices

**For production, split into multiple DARs:**

```
daml/
├── multi-package.yaml       # Ties packages together
├── common/                  # Shared types (TokenMeta, BondInfo)
│   ├── daml.yaml
│   └── src/Common/Types.daml
├── token/                   # Token templates (NO daml-script)
│   ├── daml.yaml
│   └── src/Token.daml
├── options/                 # Options templates (depends on token)
│   ├── daml.yaml
│   └── src/Options.daml
├── token-tests/             # Tests ONLY (has daml-script)
│   ├── daml.yaml
│   └── src/Test/Token.daml
└── options-tests/
    ├── daml.yaml
    └── src/Test/Options.daml
```

**Why split?** The compiler warns you about this:

> *"This package defines templates and depends on daml-script.
> Uploading will bloat the package store. Move scripts to a separate package."*

In production, templates and tests live in separate DARs. Templates are
uploaded to the participant, tests stay local.

### The daml.yaml File

```yaml
sdk-version: 3.4.11              # Daml SDK version
name: canton-options-market       # Package name (must be unique)
source: daml                      # Where to find .daml files
init-script: Test.Main:setup      # Script to run on `dpm sandbox`
version: 0.0.1                    # Your version (for upgrades)
dependencies:                     # What this package needs
  - daml-prim                     # Core primitives
  - daml-stdlib                   # Standard library
  - daml-script                   # Testing framework
```

---

## 8. Privacy, Security & Authorization <a id="8-privacy-security"></a>

### Privacy Model: Need-To-Know

```
 Alice's view                    Bob's view
 ┌────────────────┐              ┌────────────────┐
 │ Token(Alice)   │              │ Token(Bob)     │
 │ LockedBond(→A) │              │ OptionContract │
 │ OptionContract │              │   (as writer)  │
 │   (as buyer)   │              │ MarketMakerLic │
 │ TraderLicense  │              │                │
 └────────────────┘              └────────────────┘
 Alice sees only                 Bob sees only
 contracts where                 contracts where
 she is signatory                he is signatory
 or observer                     or observer
```

**Rule:** A party can only see contracts where they are a `signatory` or
`observer`. PERIOD. No exceptions. No global state. No shared memory.

**In our POC:**
- When MM locks bonds, Alice doesn't see the LockedBond until the
  OptionProposal makes her an observer
- When Alice exercises, MM only sees the settlement result (new USDC), not
  Alice's other holdings
- The Exchange sees OptionContracts (as signatory) but NOT individual token
  balances

### Authorization Rules

```
To CREATE a contract:     Need authority of ALL signatories
To EXERCISE a choice:     Need authority of ALL controllers
To ARCHIVE (consuming):   Happens through choice exercise
To FETCH:                 Need visibility (signatory or observer)
```

**Authority propagation in choice chains:**

```
When you exercise a choice, inside the choice body you have:
  Authority = signatories of THIS contract
            + controller of THIS choice
            + inherited authority from the PARENT choice
```

This is why the `OptionContract.ExerciseCall` can exercise `ClaimBond` and
`Transfer` — the combined authority from all signatories flows through.

### Security Checklist

| Check | Our Code | Status |
|-------|----------|--------|
| No implicit observers | All `observer` explicit in templates | ✅ |
| Ensure clauses | `ensure amount > 0.0` on all tokens | ✅ |
| Controller validation | Only authorized parties control choices | ✅ |
| Time validation | Expiry checked in exercise/expire | ✅ |
| Amount validation | Positive amounts, sufficient balance | ✅ |
| Negative tests | Unauthorized access, zero amounts | ✅ |

---

## 9. Advanced Topics <a id="9-advanced"></a>

### 9.1 CIP-0056 Token Standard (Production)

Our POC implements a **simplified** version. The full Token Standard adds:

```daml
-- Official interfaces (from splice-api)
interface instance Holding for CIP56Holding where
  view = HoldingView with
    owner, instrumentId, amount, lock, meta

interface instance TransferFactory for CIP56TransferFactory where
  -- Validates compliance, handles multi-holding inputs,
  -- computes change, and settles atomically
```

**When to upgrade:** When deploying to DevNet/MainNet, implement the full
`Holding` and `TransferFactory` interfaces. This lets your token interop
with wallets, exchanges, and other Canton apps.

### 9.2 Cross-Subnet Composability

Canton's killer feature: atomic transactions across DIFFERENT synchronizers.

```
Synchronizer A (NYSE)           Synchronizer B (CME)
   ┌──────────┐                    ┌──────────┐
   │Bond Token│ ──── atomic ──── │Cash Token│
   │  (sell)  │    transaction    │  (buy)   │
   └──────────┘                    └──────────┘
```

This is enabled by the **Global Synchronizer** — it coordinates transaction
ordering across sub-networks. Your DAML code doesn't change; the Canton
runtime handles cross-domain routing.

### 9.3 Upgrades

DAML supports **non-breaking upgrades**:

```yaml
# Version 1
name: canton-options-market
version: 0.0.1

# Version 2 (add new field with Optional)
name: canton-options-market
version: 0.0.2
upgrades: canton-options-market-0.0.1
```

Rules for safe upgrades:
- **Add** new `Optional` fields → ✅ Safe
- **Remove** fields → ❌ Breaking
- **Change** field types → ❌ Breaking
- **Add** new choice → ✅ Safe
- **Remove** choice → ❌ Breaking

### 9.4 Integration APIs

```
┌──────────────────────────────────────────┐
│              Your Application            │
│  (Next.js / React / Java / Python)       │
└──────┬──────────────┬───────────────────┘
       │              │
  ┌────▼────┐   ┌─────▼─────┐
  │ Ledger  │   │  JSON API  │
  │  API    │   │ (REST/WS)  │
  │ (gRPC)  │   │            │
  └────┬────┘   └─────┬──────┘
       │              │
  ┌────▼──────────────▼──────┐
  │     Canton Participant    │
  │     (runs your DARs)     │
  └──────────────────────────┘
```

**Language bindings:**
- **TypeScript**: `@c7/ledger` (official Canton SDK)
- **Java/Scala**: Codegen from DAR → Java classes
- **Python**: `dazl` (community)
- **Go**: `go-daml`

### 9.5 Observability

```
Canton Participant ──► Prometheus metrics ──► Grafana
                  ──► Loki (logs)
                  ──► Tempo (distributed traces)
```

### 9.6 PQS (Participant Query Store)

For complex queries over historical data, Canton offers PQS — a PostgreSQL
mirror of the Active Contract Set with full query capabilities.

```bash
# Interactive querying
daml-shell --pqs-url "postgresql://..."
```

---

## 10. Quick Reference & Cheat Sheet <a id="10-cheat-sheet"></a>

### DAML Syntax Cheat Sheet

```daml
-- Module declaration
module MyModule where

-- Import
import OtherModule
import DA.Time (time, days)

-- Data type (record)
data MyRecord = MyRecord with field1 : Text, field2 : Int
  deriving (Eq, Show)

-- Data type (enum/sum)
data MyEnum = OptionA | OptionB
  deriving (Eq, Show)

-- Template
template MyContract
  with
    party1 : Party
    party2 : Party
    value  : Decimal
  where
    signatory party1
    observer  party2
    ensure value > 0.0

    -- Consuming choice (archives after execution)
    choice DoSomething : ContractId MyContract
      with arg1 : Text
      controller party2
      do create this with value = value + 1.0

    -- Nonconsuming choice (survives after execution)
    nonconsuming choice ViewInfo : Decimal
      controller party1
      do pure value

-- Script
myTest : Script ()
myTest = script do
  p <- allocatePartyByHint (PartyIdHint "p")
  cid <- submit p do createCmd MyContract with ...
  submit p do exerciseCmd cid DoSomething with arg1 = "hi"
  pure ()
```

### CLI Commands

```bash
# Build
dpm build                              # Compile DAML → DAR

# Test
dpm test                               # Run all test scripts

# Sandbox
dpm sandbox                            # Start local sandbox

# Canton Console
dpm canton-console                     # Interactive Canton shell

# Codegen
dpm codegen-java                       # Generate Java bindings
dpm codegen-js                         # Generate JS/TS bindings

# Inspect
dpm inspect-dar .daml/dist/my.dar      # See contents of a DAR
```

### Links

| Resource | URL |
|----------|-----|
| Build Docs (3.4) | https://docs.digitalasset.com/build/3.4/ |
| DAML Language Ref | https://docs.digitalasset.com/build/3.4/reference/daml/ |
| Smart Contracts Guide | https://docs.digitalasset.com/build/3.4/sdlc-howtos/smart-contracts/ |
| Token Standard (CIP-0056) | https://docs.sync.global/app_dev/token_standard/ |
| cn-quickstart | https://github.com/digital-asset/cn-quickstart |
| Discord | https://discord.com/invite/canton |

---

> **You now understand Canton from architecture to code.** The POC you have
> demonstrates every core pattern. When you're ready to go to production, the
> path is: split into multi-DAR packages, implement full CIP-0056 interfaces,
> connect to DevNet, then MainNet.
