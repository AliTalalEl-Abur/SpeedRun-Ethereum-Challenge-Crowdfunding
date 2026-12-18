# Speedrun Ethereum Crowdfunding Challenge

A crowdfunding app built with [Scaffold-ETH 2](https://scaffoldeth.io) for the Speedrun Ethereum crowdfunding challenge. People send ETH to a campaign. After the deadline, anyone can settle it: if the campaign raised at least 1 ETH, the funds go to the recipient; otherwise each contributor can withdraw their own ETH.

The app in this repository is the Hardhat version, generated with `npx create-eth@2.1.0 -e challenge-crowdfunding`. The Solidity version is `0.8.20` and must stay on that version.

## Live deployment

| | |
| --- | --- |
| Frontend | https://nextjs-two-sandy-89.vercel.app |
| Network | Ethereum Sepolia |
| CrowdFund | https://sepolia.etherscan.io/address/0xf340a91ef2ecd5eecf088d859750ba34f3e42ea7 |
| FundingRecipient | https://sepolia.etherscan.io/address/0xf38c2716fabb26c7a5f655aca5f2158ce2cbf255 |

The Sepolia campaign deadline is two hours after the deployment block. `CrowdFund` is verified on Etherscan.

## How it works

`FundingRecipient` is the cause that receives the money. Its `complete()` function is payable and sets `completed` to `true`. That contract is not meant to be edited.

`CrowdFund` holds the contributions and decides the outcome.

- `contribute()` adds `msg.value` to the sender's balance and emits `Contribution(contributor, amount)`.
- Sending ETH directly to the contract hits `receive()`, which calls `contribute()`, so a plain transfer is recorded the same way.
- `threshold` is `1 ether`.
- `deadline` is `block.timestamp + 2 hours`, set when the contract is deployed.
- `timeLeft()` returns the seconds remaining, or `0` after the deadline.
- `execute()` reverts with `TooEarly` before the deadline. After the deadline, if the contract holds at least 1 ETH, it calls `fundingRecipient.complete` and forwards the whole balance. If the threshold was missed, it sets `openToWithdraw` to `true` and leaves the ETH in the contract.
- `withdraw()` reverts with `NotOpenToWithdraw` until refunds are open. It zeroes the caller's recorded balance first, then sends that amount. A failed transfer reverts with `WithdrawTransferFailed`.
- `contribute`, `withdraw`, and `execute` use the `notCompleted` modifier. After the recipient is marked completed, those calls revert with `AlreadyCompleted`.

The frontend reads the deployed ABI from `challenge-crowdfunding/packages/nextjs/contracts/deployedContracts.ts`. The Crowdfund page shows the time left, the connected wallet's contribution, and the total against the 1 ETH goal. **Contribute** sends 0.5 ETH, so two contributions meet the threshold. **Execute** calls `execute()`. **Withdraw** calls `withdraw()`.

## Repository layout

Commands below are run from `challenge-crowdfunding/`.

| Path | Purpose |
| --- | --- |
| `packages/hardhat/contracts/CrowdFund.sol` | Campaign contract |
| `packages/hardhat/contracts/FundingRecipient.sol` | Recipient contract |
| `packages/hardhat/test/CrowdFund.ts` | Checkpoint tests |
| `packages/hardhat/deploy/` | Deployment scripts |
| `packages/nextjs/` | Next.js frontend |
| `packages/nextjs/scaffold.config.ts` | Target network and wallet settings |
| `packages/nextjs/app/crowdfund/` | Campaign page |
| `packages/nextjs/app/contributions/` | Contribution event history |

The deployer key is created with `yarn generate` and stored encrypted in `packages/hardhat/.env`. That file is gitignored. Do not commit it.

## Requirements

- Node.js `>= 22.13.0`
- Yarn 4, provided by the repo (`packageManager` is `yarn@4.18.1`)
- A wallet or faucet with Sepolia ETH, only if you deploy again

## Run it locally

Install dependencies from `challenge-crowdfunding/`:

```bash
yarn install
```

In one terminal, start the local chain:

```bash
yarn chain
```

In another terminal, deploy the contracts. `--reset` deploys a fresh copy and restarts the deadline even when the source did not change:

```bash
yarn deploy --reset
```

Start the frontend:

```bash
yarn start
```

Open http://localhost:3000/crowdfund. On the local chain the burner wallet connects automatically. Use **Grab funds from faucet** in the account menu to fund it. A local deploy still uses the two-hour deadline in `CrowdFund.sol`. For a short local demo, change that line to `block.timestamp + 30 seconds`, deploy again with `--reset`, and put the two-hour deadline back before a public deploy.

Run every checkpoint test:

```bash
yarn test
```

A single checkpoint:

```bash
yarn test --grep "Checkpoint3"
```

## Challenge steps

### 1. Contributions

`contribute()` stores each sender's total and emits `Contribution`. The contributions page reads the named event fields `contributor` and `amount`.

### 2. Withdrawals

`withdraw()` is closed by default. When `openToWithdraw` is true, a contributor gets their full recorded balance back and cannot withdraw that amount again.

### 3. Deadline and settlement

`timeLeft()` counts down. `execute()` waits for the deadline, then either pays the recipient through `complete()` or opens withdrawals. The Crowdfund page is the place to try both cases: contribute at least 1 ETH before the deadline, or leave the total below 1 ETH and withdraw after **Execute**.

### 4. Direct transfers

`receive()` calls `contribute()`, so ETH sent to the contract address without calling `contribute()` is still credited to the sender.

### 5. Public deploy

Generate a deployer account and fund it with Sepolia ETH:

```bash
yarn generate
yarn account
```

Deploy to Sepolia without changing the default local network:

```bash
yarn deploy --network sepolia
```

`yarn deploy` asks for the password that encrypted the deployer key.

### 6. Frontend

`packages/nextjs/scaffold.config.ts` targets `chains.sepolia`. `burnerWalletMode` is `"allNetworks"` so a burner wallet can be used on Sepolia. Publish the app with:

```bash
yarn vercel --prod
```

The production site is https://nextjs-two-sandy-89.vercel.app.

### 7. Verification

Verify the deployed source on Sepolia Etherscan:

```bash
yarn verify --network sepolia
```

Submit these two URLs on Speedrun Ethereum:

- Deployed URL: https://nextjs-two-sandy-89.vercel.app
- Testnet contract URL: https://sepolia.etherscan.io/address/0xf340a91ef2ecd5eecf088d859750ba34f3e42ea7
