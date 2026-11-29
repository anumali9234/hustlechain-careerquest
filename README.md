# HustleChain // CareerQuest: Pakistan Edition

**MG3012 Blockchain Technology for Business — Final Project (BSFT 5th Semester, Fall 2026)**

A two-player, split-screen career RPG set across Pakistani universities. Graduates duel in a brain test, study industry courses, mint **Soulbound skill-certificate NFTs**, survive network attacks and get hired by **job contracts that check their certificates on-chain**. The economy runs on **HustleCoin (HUSTLE)**, our ERC-20 token.

The idea behind it is simple: fake degrees and padded CVs are a real problem in hiring. If every credential is a non-transferable NFT tied to the graduate's wallet, a recruiter can verify a CV in one call instead of trusting a PDF.

| | |
|---|---|
| **Group members** | Anum Ali(24i-5531)_Shazil Khan(24i-5557)
| **Network** | Ethereum Sepolia testnet (chain ID 11155111) |
| **CareerQuest contract (ERC-721 Soulbound CV)** | `0xF123E46c29204fD0e0bdc2eecC7B608A8b57689F` → https://sepolia.etherscan.io/address/0xF123E46c29204fD0e0bdc2eecC7B608A8b57689F|
| **HustleCoin token (ERC-20, HUSTLE)** | `0x4E9C1D0CDFe515b9176DA09c686a9F3643d6755c` → https://sepolia.etherscan.io/token/0x4E9C1D0CDFe515b9176DA09c686a9F3643d6755c |
| **GitHub repository** | https://github.com/anumali9234/hustlechain-careerquest/tree/main|


---

## 1. Theme

Cyberpunk-meets-campus. Two graduates (cyan Player 1 vs amber Player 2) pick a Pakistani university (NUST, FAST-NUCES, LUMS, UET, IBA, IST), each with its own starting perk. They then compete on one screen to build the strongest verified CV. Every visual element follows the theme: neon split-screen arena, animated walking avatars, generated portraits that change with career stage, confetti on hires, siren effects during attacks, and synthesized sound effects (Web Audio API).

## 2. How the game plays

1. **Draft lobby**: each player sets a name, gender and university.
2. **3-mode Brain Duel** (played at the same time on both halves of the screen): a logic question, a tick/cross tic-tac-toe match against a bot, and a target-lock reflex round. The result becomes a Brain IQ score.
3. **Campus corridor**: each player walks their own half of the campus (WASD / arrow keys) to five stations:
   - **Skill Academy**: study notes, then a 3-question exam. Passing mints a Soulbound skill NFT.
   - **Ethics Lab**: a 6-scenario integrity audit. Only PASS/FAIL is recorded.
   - **Leadership Hub**: a written crisis case study, scored by a keyword rubric.
   - **Career Portal**: 8 jobs, each gated by specific skill NFTs.
   - **CV Desk**: the live Soulbound CV.
4. **Autonomous interceptor attacks** (3 waves): a player's screen freezes until they solve a proof-of-work equation. Skipping unlocks the screen but permanently stamps a security breach on the CV.
5. **AI Council showdown**: five scoring bots vote on skills, integrity, leadership, network defence and IQ. The winner can claim the Principal CTO role.

## 3. What happens on-chain

One MetaMask wallet is linked to one player (Player 1 by default; the **🦊→P1** button swaps it on the setup screen). That player's key actions are real Sepolia transactions. The other player plays locally on the same screen.

| Game action | Contract call | Token effect |
|---|---|---|
| Enter the campus | `registerGraduate(name, university)` | +100 HUSTLE welcome grant (minted) |
| Pass a course exam | `mintSkillCertificate(skillId, sha256Hash)` | Mints a Soulbound ERC-721 NFT, burns a 10 HUSTLE exam fee |
| Get hired | `claimJob(jobId)`; the contract checks the required NFTs | Salary minted (70–380 HUSTLE) |
| Click **Seal CV On-Chain** | `recordAchievements(iq, ethicsPassed, leadership, defences, skips)` | — |
| Click **🔍 Verify** on a certificate | `verifyCertificate(holder, skillId, hash)` (free read) | — |
| Click **💸 Send HUSTLE** | `HustleCoin.transfer(to, amount)` | Standard ERC-20 transfer |
| Win the showdown and take the CTO job | `recordAchievements` + `claimJob(7)` | +380 HUSTLE, if the contract's executive checks pass |

Transactions are queued so they confirm in order. Registration is sent automatically before your first action if needed. The game never blocks while a transaction is pending. If the contract rejects something, its revert reason appears in the toast and ticker (for example *"Missing SBT: Web3 Security Auditing"*).

## 4. Smart contracts (`contracts/`)

Solidity `^0.8.20`, OpenZeppelin Contracts v5.

### `HustleCoin.sol`: ERC-20 "HustleCoin" (HUSTLE), 18 decimals
| Function | Purpose |
|---|---|
| `mint(to, amount)` | `onlyOwner`: pays welcome grants and salaries |
| `burnFee(from, amount)` | `onlyOwner`: burns the certification exam fee (token sink) |
| `transfer`, `balanceOf`, … | Standard ERC-20 |

The owner is the CareerQuest contract itself, which deploys HustleCoin in its constructor. No person can mint HUSTLE; only game logic can.

### `CareerQuest.sol`: ERC-721 "CareerQuest Soulbound CV" (SBCV)
| # | Function | What it does |
|---|---|---|
| 1 | `registerGraduate(fullName, university)` | Creates the Soulbound CV once per wallet and mints 100 HUSTLE. Names are length-checked and filtered for characters that would break the metadata. |
| 2 | `mintSkillCertificate(skillId, certHash)` | Only for the 6 known skills, one per skill per wallet. Burns 10 HUSTLE, mints the NFT and stores the SHA-256 hash. Follows checks-effects-interactions. |
| 3 | `recordAchievements(...)` | Writes Brain IQ, ethics result, leadership score and PoW record to the CV. Bounds-checked, and **PoW breaches can never be decreased**. |
| 4 | `claimJob(jobId)` | Checks every required skill NFT on-chain. The CTO role also needs a passed ethics audit, leadership ≥ 60 and zero PoW skips. Pays the salary in HUSTLE; each job can be claimed once. |
| 5 | `verifyCertificate(holder, skillId, hash)` | Recruiter check: true only if this wallet holds that skill NFT with that exact hash. |
| 6 | `getCV(holder)` | Returns the full CV struct. |
| 7 | `getJob(jobId)` | Returns a job's title, company, salary and requirements. |
| — | `tokenURI(tokenId)` | Fully on-chain JSON metadata with an SVG certificate badge (Base64), so the NFT displays in wallets and explorers. |
| — | `_update(...)` override | **Soulbound rule**: reverts any transfer after minting. |

Events: `GraduateRegistered`, `SkillCertified`, `CVUpdated`, `Hired` (plus the standard ERC-20/721 `Transfer` events).

**Tokenomics in one line:** 100 HUSTLE in on registration, 10 burned per certificate, 70–380 earned per job, freely transferable between players.

## 5. Frontend (`frontend/`)

- **`index.html`**: layout (50/50 split-screen, top bar, HUD, contract panel, transfer panel).
- **`script.js`**: game engine plus Web3 integration with **ethers.js v6**:
  - Connect MetaMask, auto-switch to Sepolia, react to account/network changes.
  - Contract address set in `CONTRACT_ADDRESS`, or pasted at runtime in the **📜 Contract** panel (saved in the browser).
  - Live on-chain HUSTLE balance and NFT count in the top bar and in the player HUD.
  - Etherscan links for every transaction and every minted certificate.
- **`style.css`**: Tailwind CSS compiled at build time (`npm run build:css`) plus custom animations, so the page doesn't depend on the Tailwind CDN.
- **`vendor/ethers.umd.min.js`**: ethers v6 bundled locally so the demo works on weak Wi-Fi.

## 6. Tools used

Solidity 0.8, OpenZeppelin Contracts 5.1, Hardhat 2 (compile, test, deploy), Remix IDE + MetaMask (Sepolia deployment), ethers.js v6, Tailwind CSS 3, vanilla JavaScript, Web Audio API, Web Crypto API (SHA-256 certificate hashes).

## 7. Project structure

```
├── contracts/
│   ├── HustleCoin.sol          # ERC-20 token
│   └── CareerQuest.sol         # Soulbound ERC-721 CV + job board (main contract)
├── frontend/
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   └── vendor/ethers.umd.min.js
├── scripts/deploy.js           # Hardhat deploy script
├── test/CareerQuest.test.js    # 10 contract tests
├── styles/input.css            # Tailwind source for style.css
├── hardhat.config.js
├── tailwind.config.js
├── package.json
├── .env.example
├── README.md
└── screenshots/
```

## 8. Deployment

### Option A: Remix (what we used)
1. Open https://remix.ethereum.org and create `contracts/HustleCoin.sol` and `contracts/CareerQuest.sol`.
2. **Solidity Compiler**: version 0.8.24 or newer, with **Enable optimization (200 runs)** ticked.
3. **Deploy & Run**: Environment = *Injected Provider – MetaMask* (on Sepolia). Select **CareerQuest** and click **Deploy**. HustleCoin is created automatically by the constructor.
4. Copy the CareerQuest address. Read `hustle()` to get the HustleCoin address.
5. Paste the CareerQuest address into `CONTRACT_ADDRESS` at the top of `frontend/script.js`.

### Option B: Hardhat
```bash
npm install
cp .env.example .env          # add a Sepolia RPC URL and a TEST wallet private key
npm run compile
npm test
npm run deploy:sepolia
```

## 9. Running the dApp

MetaMask doesn't inject into `file://` pages, so serve the folder over HTTP:
```bash
npx serve frontend            # or VS Code "Live Server", or: cd frontend && python -m http.server 5500
```
Open the URL, click **🦊 Connect MetaMask** and approve the switch to Sepolia. The top bar should show `⛓️ Sepolia • 0 HUSTLE • 0 SBT`. Then play. Without MetaMask the game still runs fully off-chain (Demo Node mode).

## 10. Testing

`npm test` runs 10 Hardhat tests covering deployment and token ownership, registration and the welcome grant, minting and exam-fee burn, duplicate and unknown skills, on-chain metadata, the Soulbound transfer block, recruiter verification, skill-gated hiring and salaries, the permanent PoW-breach rule, the CTO executive checks, and ERC-20 transfers with mint/burn access control.

The whole frontend was also run end to end in headless Chrome against a local Hardhat chain using Sepolia's chain ID: registration → 3 NFT mints → a rejected job (revert reason shown) → a successful hire → sealing the CV → recruiter verification → a 25 HUSTLE transfer → the CTO claim. The final balance matched the expected 495 HUSTLE. The images in `screenshots/` come from that run; the Sepolia deployment screenshots are named `sepolia-*.png`.

## 11. Two-minute demo script

1. **(15 s)** The problem: fake CVs. Our answer: Soulbound credentials and a HUSTLE economy.
2. **(20 s)** Connect MetaMask; show Sepolia and the contract in the 📜 panel. Start the Brain Duel and play one round.
3. **(40 s)** Campus: P1 passes a course exam → MetaMask pops up → NFT minted. Show the 10 HUSTLE fee burn in the top bar and the Etherscan link.
4. **(20 s)** Apply for a job you don't qualify for → the contract rejects it with *"Missing SBT"*. Apply for one you do → salary paid.
5. **(15 s)** CV Desk → **Seal CV On-Chain** → **🔍 Verify** a certificate. Try transferring the NFT on Etherscan or Remix → *"Soulbound: non-transferable"*.
6. **(10 s)** 💸 Send HUSTLE to a teammate.

## 12. Known limitations (and what production would need)

- **Game results are self-reported.** IQ, ethics and leadership scores come from the browser, so a technical user could call `recordAchievements` directly. A production version would have a backend or oracle sign results, with the contract checking the signature.
- **The "Zero-Knowledge" ethics audit is part of the theme**, not a cryptographic ZK proof. The answers stay in the browser and only PASS/FAIL goes on-chain.
- **One wallet per browser**: only the wallet-linked player is on-chain; the second player plays locally.
- **Two kinds of HUSTLE**: the in-game HUSTLE score includes local bonuses; the token balance in the wallet reflects only on-chain actions.
- The game contract can burn the exam fee without an `approve`. That's convenient for a game token but is a central privilege, which is why only CareerQuest owns HustleCoin.
