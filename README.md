# CrowdFix

Report a pothole, a broken streetlight or a garbage dump on the blockchain, and earn points when it gets fixed. Built on the Aptos testnet.

## How it works

1. Connect a Petra wallet.
2. Report an issue with a category, a description and your location. The report is saved on Aptos.
3. The admin reviews open issues and resolves them.
4. The person who reported it gets 10 CrowdPoints, and the leaderboard updates.

The contract also keeps a profile for each wallet: issues reported, issues resolved, points and daily streak.

## Built with

| Part | Tools |
| --- | --- |
| Smart contract | Move, on Aptos testnet |
| Website | Next.js 14, TypeScript, Tailwind CSS |
| Wallet | Petra, through the Aptos wallet adapter |

## Project structure

```
move/sources/crowdfix.move    the smart contract
frontend/src/app/report       report an issue
frontend/src/app/admin        resolve issues
frontend/src/app/leaderboard  points ranking
frontend/src/app/profile      your own stats
```

## Run it

```bash
git clone https://github.com/Saket207/Crowd_Chain.git
cd Crowd_Chain/frontend
npm install --legacy-peer-deps
npm run dev
```

Open http://localhost:3000 with the Petra wallet set to testnet. To use your own contract, publish the `move` folder with the Aptos CLI and put its address in `frontend/src/constants.ts`.

## Limits

- The home page feed shows sample issues. Reports, admin and leaderboard read from the contract.
- Photos are previewed only. The contract stores a placeholder link instead of the image.
- The Reject button is not connected yet.
- `npm run build` stops on a type error in the wallet call, so use `npm run dev` for now.
