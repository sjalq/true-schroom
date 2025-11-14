# True Schroom

A tool for querying token holders on the Base blockchain by address and threshold amount.

## Overview

True Schroom allows you to:
- Query a specific ERC-20 token on Base blockchain by contract address
- Filter holders by a minimum token balance threshold
- Return a list of all holders who meet or exceed that threshold

## Features

- 🔍 Query token holders by contract address
- 📊 Filter by minimum balance threshold
- ⚡ Fast queries using Base blockchain RPC
- 📋 Export holder lists

## Prerequisites

- Node.js (v18 or higher recommended)
- Access to Base blockchain RPC endpoint
- Token contract address on Base

## Installation

```bash
npm install
```

## Configuration

Create a `.env` file with your Base RPC endpoint:

```env
BASE_RPC_URL=https://mainnet.base.org
```

## Usage

```bash
# Query holders with minimum balance
node index.js --token <TOKEN_ADDRESS> --threshold <AMOUNT>
```

### Example

```bash
# Find all holders with at least 1000 tokens
node index.js --token 0x1234567890abcdef1234567890abcdef12345678 --threshold 1000
```

## Output

The tool returns a JSON array of holder addresses and their balances:

```json
[
  {
    "address": "0xabc...",
    "balance": "1500.25"
  },
  {
    "address": "0xdef...",
    "balance": "2000.50"
  }
]
```

## Development

```bash
# Run tests
npm test

# Run in development mode
npm run dev
```

## Technical Details

- **Blockchain**: Base (Ethereum L2)
- **Token Standard**: ERC-20
- **RPC Protocol**: JSON-RPC via HTTP/HTTPS

## License

MIT

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## Author

Built by sjalq

