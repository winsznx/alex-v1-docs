---
description: Stacks networks environments and deployed addresses
---

# Networks

ALEX protocol is deployed across multiple Stacks network environments to support different stages of development, testing, and production use. This section provides comprehensive information about each network environment, deployed contract addresses, and guidance for developers.

## Available Networks

* [Mainnet](mainnet.md) - Production environment for live applications
* [Testnet](testnet.md) - Testing environment for development and integration

## Network Comparison

| Feature | Mainnet | Testnet |
|---------|---------|---------|
| **Purpose** | Production deployment | Development and testing |
| **STX Tokens** | Real value | Test tokens (no value) |
| **Stability** | Stable, permanent | May reset periodically |
| **API Endpoint** | Standard Stacks API | `https://stacks-node-api.testnet.alexlab.co/` |
| **Explorer** | Hiro Explorer | `https://explorer.testnet.alexlab.co/` |
| **Web Interface** | `https://app.alexlab.co/` | `https://app.testnet.alexlab.co/` |
| **Use Case** | Live trading, real funds | Testing, development, learning |

## Choosing the Right Network

### Use Mainnet When:
- Deploying production applications
- Trading with real assets
- Providing liquidity for real returns
- Building integrations for end users
- Conducting audits on live contracts

### Use Testnet When:
- Developing new features
- Testing contract integrations
- Learning ALEX protocol
- Debugging issues
- Running integration tests
- Experimenting with new strategies

## Getting Started

### Mainnet Setup

1. **Get a Wallet**: Use Leather, Xverse, or another Stacks-compatible wallet
2. **Acquire STX**: Purchase STX from exchanges or on-ramps
3. **Connect to ALEX**: Visit [app.alexlab.co](https://app.alexlab.co/)
4. **Start Trading**: Swap tokens, provide liquidity, or use other ALEX features

### Testnet Setup

1. **Get a Wallet**: Same wallets work on testnet
2. **Switch to Testnet**: Configure your wallet for testnet network
3. **Get Test STX**: Use the [Stacks testnet faucet](https://explorer.hiro.so/sandbox/faucet?chain=testnet)
4. **Connect to ALEX Testnet**: Visit [app.testnet.alexlab.co](https://app.testnet.alexlab.co/)
5. **Experiment Freely**: Test features without risking real funds

## Network-Specific Considerations

### Mainnet

**Security**:
- All contracts are audited and battle-tested
- Real funds at risk - use caution
- Multi-signature controls for protocol governance
- Emergency pause mechanisms in place

**Performance**:
- Subject to Bitcoin block times (~10 minutes)
- Microblocks provide faster confirmation
- Gas fees vary with network congestion
- High liquidity and trading volume

**Support**:
- Community support via [Discord](https://discord.gg/alexlab)
- Documentation at [docs.alexlab.co](https://docs.alexlab.co/)
- Bug bounty program for security issues

### Testnet

**Limitations**:
- May be reset without notice for maintenance
- Test tokens have no real value
- Lower liquidity than mainnet
- Fewer active pools and pairs

**Advantages**:
- Risk-free experimentation
- Faster iteration for developers
- Puppet mode for advanced testing scenarios
- Same contract interfaces as mainnet

**Best Practices**:
- Don't rely on persistent state
- Test thoroughly before mainnet deployment
- Use testnet for integration testing
- Report bugs and issues via Discord

## Contract Deployment Addresses

### Key Differences

**Mainnet Deployer**: `SP3K8BC0PPEVCV7NZ6QSRWPQ2JE9E5B6N3PA0KBR9`
**Testnet Deployer**: `ST29E61D211DD0HB0S0JSKZ05X0DSAJS5G5QSTXDX`

Contract names are generally consistent across networks, but always verify addresses before integration.

### Core Contracts (Both Networks)

- **Vault**: Asset custody and flash loans
- **AMM Pools**: Trading pool implementations
- **Registry**: Pool registration and management
- **Launchpad**: Token launch platform
- **Governance**: ALEX token and DAO

See network-specific pages for complete address listings.

## Developer Integration

### Network Detection

```javascript
// Detect which network the user is on
const network = window.StacksProvider?.getNetwork();
if (network === 'mainnet') {
  // Use mainnet contracts
  const vaultAddress = 'SP3K8BC0PPEVCV7NZ6QSRWPQ2JE9E5B6N3PA0KBR9.alex-vault';
} else {
  // Use testnet contracts
  const vaultAddress = 'ST29E61D211DD0HB0S0JSKZ05X0DSAJS5G5QSTXDX.alex-vault';
}
```

### Environment Configuration

```javascript
const config = {
  mainnet: {
    network: 'mainnet',
    deployer: 'SP3K8BC0PPEVCV7NZ6QSRWPQ2JE9E5B6N3PA0KBR9',
    apiUrl: 'https://api.alexlab.co',
  },
  testnet: {
    network: 'testnet',
    deployer: 'ST29E61D211DD0HB0S0JSKZ05X0DSAJS5G5QSTXDX',
    apiUrl: 'https://stacks-node-api.testnet.alexlab.co',
  }
};
```

### Testing Workflow

1. **Local Development**: Use Clarinet for local testing
2. **Testnet Integration**: Deploy and test on ALEX testnet
3. **Testnet Validation**: Verify all features work correctly
4. **Mainnet Deployment**: Deploy to production
5. **Mainnet Monitoring**: Monitor for issues and performance

## API Endpoints

### Mainnet
- **ALEX API**: `https://api.alexlab.co`
- **Stacks API**: Standard Stacks mainnet endpoints
- **Explorer**: `https://explorer.hiro.so`

### Testnet
- **ALEX API**: `https://api.testnet.alexlab.co` (if available)
- **Stacks API**: `https://stacks-node-api.testnet.alexlab.co`
- **Explorer**: `https://explorer.testnet.alexlab.co`

## Token Availability

### Mainnet
- Full range of production tokens
- Real STX, BTC-pegged assets
- BRC20 bridged tokens
- Major Stacks ecosystem tokens
- See [Mainnet Token List](mainnet.md#token-list)

### Testnet
- Limited test token selection
- Wrapped STX, xBTC, xUSD, USDA
- ALEX and autoALEX tokens
- Sufficient for most testing scenarios
- See [Testnet Contract List](testnet.md#smart-contracts)

## Network Status and Monitoring

### Check Network Health
- **Mainnet Status**: Monitor via Stacks Status page
- **Testnet Status**: Check ALEX Discord for announcements
- **API Health**: Test API endpoints for responsiveness

### Common Issues

**Mainnet**:
- High gas fees during congestion
- Slower confirmation during Bitcoin network issues
- Wallet connection problems (check wallet network settings)

**Testnet**:
- Testnet resets (data loss)
- Faucet rate limiting
- Lower reliability than mainnet

## Migration Path

When moving from testnet to mainnet:

1. **Audit Contracts**: Ensure security review is complete
2. **Update Addresses**: Change all contract addresses to mainnet
3. **Test Thoroughly**: Final testing on mainnet with small amounts
4. **Monitor Closely**: Watch for issues after deployment
5. **Have Rollback Plan**: Prepare for potential issues

## Additional Resources

- [Protocol Contracts Documentation](../protocol-contracts/)
- [REST API Reference](../api-references.md)
- [ALEX GitHub](https://github.com/alexgo-io)
- [Developer Discord](https://discord.gg/alexlab)
- [Stacks Documentation](https://docs.stacks.co)

## Support

For network-specific questions or issues:

- **General Support**: [Discord #support](https://discord.gg/alexlab)
- **Developer Questions**: [Discord #developers](https://discord.gg/alexlab)
- **Bug Reports**: [GitHub Issues](https://github.com/alexgo-io)
- **Security Issues**: security@alexlab.co
