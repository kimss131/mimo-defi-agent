# MiMo DeFi Agent

An autonomous DeFi agent that uses MiMo as the reasoning backbone for multi-chain operations.

## Features
- Multi-chain swap execution (Ethereum, Base, Arbitrum, Optimism)
- Cross-chain bridge orchestration with optimal route selection
- Yield farming strategy automation
- Gas optimization via MiMo reasoning
- Risk assessment for DeFi positions

## Architecture
```
User (Telegram) → Agent Controller → MiMo LLM → Chain Executors
                                            ↓
                                    Transaction Builder → RPC Nodes
```

## Tech Stack
- **LLM**: MiMo (Xiaomi MiMo 100T) for planning and reasoning
- **Runtime**: Node.js + ethers.js v6
- **Chains**: Ethereum, Base, Arbitrum, Optimism, Polygon
- **Communication**: Telegram Bot API

## Usage
```bash
npm install
cp .env.example .env  # Add RPC URLs and keys
node src/index.js
```

## License
MIT
