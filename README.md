# Canton Options Market POC

An institutional-grade **options market** on Canton Network demonstrating all core Canton & DAML concepts through covered calls and cash-secured puts on tokenized Treasury bonds.

## Quick Start

```bash
# Build the DAR
daml build

# Run all 7 test scenarios
daml test

# Launch Daml Studio (IDE)
daml studio
```

## Architecture

```
daml/
├── Token.daml          # CIP-0056 fungible token (USDC, EURC)
├── Bond.daml           # RWA tokenized Treasury bonds
├── Roles.daml          # Exchange/MarketMaker/Trader authorization
├── Options.daml        # Call/Put options with collateral
├── Settlement.daml     # DvP atomic settlement
└── Test/
    └── Main.daml       # 7 end-to-end test scenarios
```

## Concepts Demonstrated

| # | Concept | Module | Pattern |
|---|---------|--------|---------|
| 1 | **CIP-0056 Tokens** | `Token.daml` | TokenManager (mint/burn), Token (transfer/split), LockedToken (lock/release/claim) |
| 2 | **RWA Tokenization** | `Bond.daml` | TreasuryBond with CUSIP/ISIN/coupon metadata, BondIssuanceProposal |
| 3 | **Propose/Accept** | `Roles.daml`, `Options.daml` | Role onboarding, option creation, DvP proposals |
| 4 | **Collateral Locking** | `Options.daml` | Covered calls (bonds locked), cash-secured puts (USDC locked) |
| 5 | **DvP Settlement** | `Settlement.daml`, `Options.daml` | Atomic token swaps, option exercise settlement |
| 6 | **Role-Based Access** | `Roles.daml` | ExchangeRole → MarketMakerLicense / TraderLicense |
| 7 | **Time Constraints** | `Options.daml` | Option expiry via `getTime`, enforced in exercise/expire |
| 8 | **Privacy** | All modules | Explicit `signatory`/`observer` — need-to-know only |

## Parties

| Party | Role |
|-------|------|
| **Exchange** | Options exchange operator |
| **Issuer** | Token/bond minter |
| **MarketMaker** | Writes covered calls & cash-secured puts |
| **TraderAlice** | Buys and exercises call options |
| **TraderBob** | Buys put options (expires worthless) |

## Test Scenarios

| Test | Flow |
|------|------|
| `testTokenLifecycle` | Mint → Transfer → Split → Lock → Release → Claim → Burn |
| `testRWABondIssuance` | Bond proposal → Accept → Verify CUSIP/ISIN → Split → Lock |
| `testRoleOnboarding` | Exchange proposes → MM accepts → Trader accepts |
| `testCoveredCallExercise` | Lock bonds → Write call → Pay premium → Exercise → Atomic DvP |
| `testPutExpiry` | Lock USDC → Write put → Expire → Collateral returned |
| `testDvPSettlement` | USDC ↔ EURC atomic swap via DvP proposal |
| `testNegativeCases` | Unauthorized transfer, zero mint, over-split, over-lock |

## SDK Version

- **Daml SDK**: 3.4.11
- **Target**: Canton Network (LocalNet → DevNet → MainNet)

## Key Design Decisions

1. **`signatory issuer` / `observer owner`** — Mirrors CIP56Holding pattern for standalone POC
2. **3-party OptionContract** (`exchange, writer, buyer`) — Enables atomic DvP within exercise choices
3. **LockedToken/LockedBond** — Generic locking pattern for collateral, escrow, and settlement
4. **No Splice dependencies** — Standalone POC without `splice-api` (add for MainNet deployment)

## Next Steps (Production)

- Add Splice Token Standard interfaces (`Holding`, `TransferFactory`)
- Multi-DAR packaging (per workflow/stakeholder)
- External signing integration
- Observability (Grafana/Loki/Tempo)
- Cross-subnet composability via Global Synchronizer
