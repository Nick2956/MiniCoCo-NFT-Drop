# MiniCoCo NFT Drop
A repository for launching and managing NFT collections inspired by Bitcoin & lifestyle aesthetics.

## Overview
This project provides smart contracts, minting scripts, and UI for your NFT drops — all fully customizable.

## Structure
- `/contracts`: Solidity NFT contract (ERC721 / ERC1155)
- `/frontend`: React minting dApp (Wagmi + RainbowKit)
- `/metadata`: NFT traits and rarity layers

## Installation
1. Clone: `git clone https://github.com/IrynaLast/minicoco-nft-drop.git`
2. Install dependencies: `npm install`
3. Compile contract: `npx hardhat compile`

## Usage
- Run `npx hardhat node` to start local blockchain  
- Deploy contract: `npx hardhat run scripts/deploy.js --network localhost`  
- Mint NFTs via the web interface

## Goals
- Build a stylish NFT collection  
- Learn contract deployment & metadata integration  
- Combine art + blockchain in a clean UX

## Contributing
Fork, improve minting UX or add rarity logic.  
Issues welcome for suggestions or features.

## License
MIT — open for creators.

## Contact
Open an Issue or reach out on [Twitter](https://twitter.com/minicoco)
