## Polymath-Core Smart Contract Overview

Intro on smart contract infrastructure

### Getting Started

[Read the whitepaper](https://github.com/PolymathNetwork/polymath-core/blob/master/whitepaper.pdf)

### Dependencies

- truffle: `npm install -g truffle`

### Set Up

- Install local node dependencies: `npm install`
- Run test suite: `npm test`

### Contract Addresses (Mainnet)

- [PolyToken](https://github.com/PolymathNetwork/polymath-token-distribution/blob/master/contracts/PolyToken.sol) : [0x9992eC3cF6A55b00978cdDF2b27BC6882d88D1eC](https://etherscan.io/address/0x9992eC3cF6A55b00978cdDF2b27BC6882d88D1eC)
- [Compliance](https://github.com/PolymathNetwork/polymath-core/blob/master/contracts/Compliance.sol) : [0x076719c05961a0c3398e558e2199085d32717ca6](https://etherscan.io/address/0x076719c05961a0c3398e558e2199085d32717ca6)
- [Customers](https://github.com/PolymathNetwork/polymath-core/blob/master/contracts/Customers.sol) : [	0xeb30a60c199664ab84dec3f8b72de3badf1837f5](https://etherscan.io/address/0xeb30a60c199664ab84dec3f8b72de3badf1837f5)
- [SecurityTokenRegistrar](https://github.com/PolymathNetwork/polymath-core/blob/master/contracts/SecurityTokenRegistrar.sol) : [0x56e30b617c8b4798955b6be6fec706de91352ed0](https://etherscan.io/address/0x56e30b617c8b4798955b6be6fec706de91352ed0)

### Interfaces

- ICompliance.sol
  - setRegistrarAddress()
  - createTemplate()
  - proposeTemplate()
  - proposeOfferingContract()
  - cancelTemplateProposal()
  - setSTO()
  - cancelOfferingProposal()
  - updateTemplateReputation()
  - updateOfferingReputation()
  - getTemplateByProposal()
  - getOfferingByProposal()

- ICustomers.sol
  - newProvider()
  - changeFee()
  - getCustomer()
  - getProvider()

- IERC20.sol
  - balanceOf()
  - transfer()
  - transferFrom()
  - approve()
  - allowance()

- ISTRegistrar.sol
  - createSecurityToken()

- ISecurityToken.sol
  - SecurityToken()
  - selectTemplate()
  - updateComplianceProof()
  - selectOfferingProposal()
  - startOffering()
  - addToWhitelist()
  - withdrawPoly()
  - voteToFreeze()
  - issueSecurityTokens()
  - getTokenDetails()
  - transfer()
  - transferFrom()
  - approve()
  - allowance()

- ITemaplate.sol
  - addJurisdiction()
  - addDivisionJurisdiction()
  - addRoles()
  - updateDetails()
  - finalizeTemplate()
  - checkTemplateRequirements()
  - getTemplateDetails()
  - getUsageDetails()


