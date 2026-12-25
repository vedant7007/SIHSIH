# VSMART: blue carbon registry

A registry for mangrove, seagrass and coastal restoration projects. NGOs submit field evidence, admins review it, and approved projects become carbon credits on a blockchain.

Built for Smart India Hackathon 2025, problem statement SIH25038. Reached the Top 50 in our college's internal round.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white)

```mermaid
flowchart LR
  NGO[NGO submits project] --> AI[AI photo checks]
  NGO --> SAT[Satellite data]
  AI --> ADM[Admin review]
  SAT --> ADM
  ADM --> MINT[Credits minted]
  MINT --> BUY[Buyer purchases and retires]
```

## Inside `blue-carbon-registry/`

| Folder | What it is |
| :-- | :-- |
| `mobile/` | Flutter app with NGO, admin and buyer views |
| `backend/` | NestJS API with Prisma and PostgreSQL |
| `ai-service/` | FastAPI service for photo verification |
| `satellite-service/` | Python service for satellite data |
| `blockchain/` | ERC-1155 contract with minting and retirement, plus Hardhat tests |

## Run it

```bash
cd blue-carbon-registry
docker compose up postgres redis minio

# smart contract
cd blockchain
npm install
npx hardhat test
```

Setup for each service is in [DEPLOYMENT.md](./blue-carbon-registry/DEPLOYMENT.md), and the demo flow is in [DEMO_STORYLINE.md](./blue-carbon-registry/DEMO_STORYLINE.md).
