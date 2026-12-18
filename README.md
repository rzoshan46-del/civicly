# Civicly

Civicly is a community issue-reporting prototype. Its React/Vite interface is paired with an ethers.js wallet integration, a Solidity issue-reporting contract, and a small Express backend with IPFS-related dependencies.

## Features in this repository

- Issue-reporting interface for community problems.
- Solidity contract and deployment script for report records.
- Wallet connection and contract calls through ethers.js.
- Express backend with upload and IPFS packages.

Blockchain and storage actions require the correct wallet, network, deployed contract and service configuration. Do not treat the demo as production-ready or submit real personal data without reviewing those integrations.

## Run the frontend

1. Install Node.js (LTS).
2. From the repository root, run `npm install`.
3. Configure the required local settings without committing secrets.
4. Run `npm run dev` and open the Vite URL.

The backend has a separate `backend/package.json`; install its dependencies from `backend/` and start it with `npm start` after setting its required environment values.

## Project structure

```text
civicly/
├── src/                  # React interface and wallet integration
├── public/               # Public frontend assets
├── backend/              # Express server
├── contracts/            # Solidity issue-report contract
├── scripts/              # Contract deployment script
├── artifacts/            # Contract build artifacts
├── hardhat.config.cjs
├── package.json          # Vite frontend scripts
└── README.md
```

## Main commands

- Frontend: `npm run dev`, `npm run build`, `npm run lint`
- Backend: from `backend/`, `npm start`
- Contract deployment: review `hardhat.config.cjs` and `scripts/deploy.cjs` before deploying to any network.

Never publish wallet secrets, private keys, service credentials or personal data.