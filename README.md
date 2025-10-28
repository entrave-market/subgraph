# Entrave Protocol Subgraph

This subgraph tracks events from the PresaleManager and TokenFactory smart contracts, providing indexed data about presales, contributions, token creation, and liquidity events.

## Overview

The subgraph monitors the following key events:

### PresaleManager Events
- `PresaleCreated` - When a new presale is created
- `PresaleContributed` - When someone contributes to a presale
- `TokensCreated` - When Yes/No tokens are created for a presale
- `LiquidityCreated` - When liquidity is added to Uniswap
- `PresaleResolved` - When a presale is resolved based on Reality.eth
- `PresaleRedeemed` - When contributors redeem their tokens
- `ContributionWithdrawn` - When contributions are withdrawn

### TokenFactory Events
- `TokensCreated` - When tokens are created through the factory

## Schema

The subgraph tracks the following entities:

- **Protocol** - Overall protocol statistics and configuration
- **Presale** - Individual presale information
- **Contributor** - Contributors to presales
- **Contribution** - Individual contribution events
- **TokenCreation** - Token creation events
- **LiquidityCreation** - Liquidity pool creation events
- **PresaleResolution** - Presale resolution events
- **PresaleRedemption** - Token redemption events
- **ContributionWithdrawal** - Contribution withdrawal events

## Setup

1. Install dependencies:
```bash
npm install
```

2. Generate types:
```bash
npm run codegen
```

3. Build the subgraph:
```bash
npm run build
```

## Deployment

### Local Development
```bash
# Start a local Graph Node
docker-compose up -d

# Create the subgraph
npm run create-local

# Deploy to local node
npm run deploy-local
```

### Production
```bash
# Deploy to The Graph Network
npm run deploy
```

## Configuration

Update the following in `subgraph.yaml`:
- Contract addresses
- Start block numbers
- Network configuration

## Queries

Example queries you can run against the subgraph:

```graphql
# Get all presales
{
  presales {
    id
    question
    targetAmount
    raisedAmount
    creator
    createdAt
  }
}

# Get protocol statistics
{
  protocol(id: "presale-manager-protocol") {
    totalPresales
    totalContributions
    totalVolumeUSD
  }
}

# Get contributions for a specific presale
{
  contributions(where: { presale: "0x..." }) {
    amount
    contributor
    timestamp
  }
}
```

## Development

The subgraph is built using:
- Graph Protocol CLI
- AssemblyScript for mappings
- GraphQL for the schema

Key files:
- `schema.graphql` - GraphQL schema definition
- `subgraph.yaml` - Subgraph configuration
- `src/mappings/core.ts` - Event handlers
- `abis/` - Contract ABIs