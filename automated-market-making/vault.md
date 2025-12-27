---
hidden: true
---

# Vault

The ALEX Vault is a centralized asset management system that holds and manages the assets of all ALEX pools. This architectural separation of pool logic from asset custody provides significant benefits including reduced transaction costs, improved capital efficiency, and a more developer-friendly environment for building custom pools.

{% hint style="info" %}
If you are looking for technical details and implementation design please refer to the [Developers Protocol Contracts section](../developers/protocol-contracts/#vault-amm-vault-v2-01.clar).
{% endhint %}

## Architecture Benefits

### Separation of Concerns

The Vault architecture separates two distinct responsibilities:

1. **Pool Logic** (amm-pool contracts): Handles pricing, swaps, and liquidity management
2. **Asset Custody** (amm-vault contract): Manages token storage and transfers

This separation provides several advantages:

**For Users**:
- **Lower Gas Costs**: Reduced transaction complexity means cheaper swaps and liquidity operations
- **Consistent Interface**: All pools interact with assets through the same vault interface
- **Enhanced Security**: Centralized security auditing of asset custody logic

**For Developers**:
- **Faster Development**: Build custom pools without reimplementing asset management
- **Reduced Complexity**: Focus on pool logic without worrying about token custody
- **Easier Testing**: Simplified contract interactions make testing more straightforward
- **Composability**: Vault enables advanced features like flash loans across all pools

### Capital Efficiency

By aggregating assets from all pools into a single vault:

- **Shared Liquidity**: Assets can be utilized more efficiently across the protocol
- **Flash Loans**: Enables uncollateralized borrowing of any vault-held asset
- **Cross-Pool Operations**: Facilitates complex multi-pool strategies
- **Reduced Fragmentation**: Eliminates duplicate token holdings across pools

## Flash Loans

Aggregating the assets of all ALEX pools into a single vault allows for the offering of Flash Loan, [popularized by AAVE](https://aave.com/flash-loans/).

Flash Loans are uncollateralized loans that must be repaid (plus interest) in the same transaction as it is borrowed. Since everything done with the loan must be completed in a single transaction, there are codified guarantees that make it impossible for borrowers to run away with the tokens.

Flash Loan allows arbitrageurs to take advantages of any price discrepancies in two or more pools without the needs for holding any input tokens.

### How Flash Loans Work

#### 1. Request Phase

A user calls the vault's flash loan function with:
- **Token**: Which asset to borrow
- **Amount**: How much to borrow
- **Callback Contract**: The contract that will execute logic with the borrowed funds

#### 2. Execution Phase

The vault:
1. Transfers the requested tokens to the callback contract
2. Calls the callback contract's `execute` function
3. The callback contract performs its operations (arbitrage, liquidation, etc.)
4. The callback contract must return the borrowed amount plus fee

#### 3. Validation Phase

The vault verifies:
- The borrowed amount plus fee has been returned
- The transaction reverts if repayment is insufficient
- All operations succeed or the entire transaction reverts atomically

### Flash Loan Use Cases

**Arbitrage Without Capital**:
```
1. Flash loan 10,000 STX from vault
2. Swap STX → USDA on Pool A at favorable rate
3. Swap USDA → STX on Pool B at different rate
4. Repay 10,000 STX + fee
5. Keep the profit
```

**Collateral Swaps**:
```
1. Flash loan USDA to repay debt
2. Unlock collateral (STX)
3. Swap STX for different collateral
4. Deposit new collateral
5. Borrow USDA to repay flash loan
```

**Liquidation Assistance**:
```
1. Flash loan tokens needed for liquidation
2. Execute liquidation and receive collateral
3. Swap collateral for borrowed token
4. Repay flash loan
5. Keep liquidation bonus
```

**Complex DeFi Strategies**:
- Multi-hop swaps across multiple pools
- Yield optimization strategies
- Portfolio rebalancing
- Debt refinancing

### Flash Loan Fees

Flash loans charge a small fee (typically 0.05-0.09% of borrowed amount) that:
- Compensates liquidity providers for temporary capital usage
- Prevents spam and frivolous usage
- Accrues to the protocol treasury or is distributed to LPs

### Security Mechanisms

**Reentrancy Protection**:
- Vault uses reentrancy guards to prevent recursive calls
- State changes occur before external calls
- Strict validation of returned amounts

**Access Control**:
- Only approved flash loan user contracts can borrow
- Whitelist mechanism prevents malicious contracts
- Emergency pause functionality for discovered vulnerabilities

**Atomic Execution**:
- All operations must complete in single transaction
- Partial execution is impossible
- Either full success or complete revert

## Vault Operations

### Reserve Management

The vault tracks reserves for each token:

- **Total Reserves**: Sum of all pool assets plus accumulated fees
- **Available Liquidity**: Tokens available for flash loans and swaps
- **Reserved Amounts**: Tokens locked in active operations

### Fee Accumulation

Swap fees collected by pools accumulate in the vault:

- **Protocol Fees**: Portion allocated to protocol treasury
- **LP Fees**: Distributed to liquidity providers
- **Flash Loan Fees**: From flash loan operations

### Asset Registration

New tokens must be registered with the vault before use:

- **Token Trait**: Must conform to SIP-010 fungible token standard
- **Authorization**: Only authorized pool contracts can register tokens
- **Configuration**: Set parameters like flash loan availability

## Developer Integration

### Building with the Vault

Developers creating custom pools can leverage the vault:

#### Basic Pool Integration

```clarity
;; Register your pool with the vault
(contract-call? .amm-vault-v2-01 add-approved-contract .my-custom-pool)

;; Transfer tokens into vault
(contract-call? .amm-vault-v2-01 add-to-reserve token-x amount)

;; Transfer tokens from vault
(contract-call? .amm-vault-v2-01 remove-from-reserve token-x amount recipient)
```

#### Flash Loan User Contract

```clarity
(impl-trait .trait-flash-loan-user.flash-loan-user-trait)

(define-public (execute (token <ft-trait>) (amount uint) (data (buff 2048)))
  (begin
    ;; Your arbitrage/liquidation logic here
    ;; Must return borrowed amount + fee
    (ok true)
  )
)
```

### Best Practices

**For Pool Developers**:
- Always validate vault responses
- Handle edge cases (insufficient liquidity, paused vault)
- Implement proper access controls
- Test thoroughly on testnet

**For Flash Loan Users**:
- Calculate fees accurately before execution
- Ensure profitable execution before borrowing
- Handle all error cases gracefully
- Use try-catch patterns for external calls

## Technical Specifications

### Supported Token Standards

- **SIP-010**: Fungible tokens (customized for 8-digit fixed notation)
- **SIP-013**: Semi-fungible tokens (for LP tokens)

### Gas Optimization

The vault is optimized for minimal gas usage:

- **Batch Operations**: Multiple transfers in single transaction
- **Efficient Storage**: Optimized data structures for reserve tracking
- **Minimal Validation**: Only essential checks performed

### Upgrade Path

The vault supports upgrades through:

- **Proxy Pattern**: Logic upgrades without asset migration
- **Migration Tools**: Safe asset transfer to new vault versions
- **Backward Compatibility**: Maintains interface stability

## Monitoring and Analytics

### On-Chain Metrics

Track vault health through:

- **Total Value Locked (TVL)**: Sum of all assets in vault
- **Reserve Ratios**: Available vs. utilized liquidity
- **Flash Loan Volume**: Usage statistics and fees collected
- **Pool Distribution**: How assets are allocated across pools

### Integration with ALEX Ecosystem

The vault integrates with:

- **AMM Pools**: All trading pools use vault for asset custody
- **Farming Campaigns**: Staking rewards managed through vault
- **Orderbook**: Settlement can utilize vault liquidity
- **Launchpad**: Token launches can leverage vault infrastructure

## Security Considerations

### Audit Status

The vault contract has undergone:
- Professional security audits
- Formal verification of critical functions
- Community review and testing

See [Security Audits](../bitcoin-oracle/security-audits.md) for details.

### Risk Mitigation

**Operational Risks**:
- Multi-signature controls for administrative functions
- Timelock delays for critical parameter changes
- Emergency pause mechanism
- Real-time monitoring and alerting

**Smart Contract Risks**:
- Comprehensive test coverage
- Bug bounty program
- Gradual rollout of new features
- Conservative upgrade procedures

## Future Enhancements

Planned vault improvements:

- **Cross-Chain Support**: Integration with Bitcoin L1 assets
- **Advanced Flash Loans**: Multi-token flash loans in single transaction
- **Yield Optimization**: Automatic deployment of idle assets
- **Enhanced Analytics**: Detailed reporting and metrics dashboard

## Additional Resources

- [Vault Technical Documentation](../developers/protocol-contracts/amm-vault-v2-01.clar.md)
- [Flash Loan User Trait](https://github.com/alexgo-io/alex-dao-2/blob/main/contracts/traits/trait-flash-loan-user.clar)
- [ALEX GitHub Repository](https://github.com/alexgo-io/alex-dao-2)
- [Developer Discord Channel](https://discord.gg/alexlab)
