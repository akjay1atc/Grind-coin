# Grind-coin<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>$GRIND – The Hustler’s Coin</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="container">
    <h1>$GRIND</h1>
    <p class="tagline">We don't sleep. We scale.</p>

    <section class="about">
      <h2>About</h2>
      <p>$GRIND is the meme coin for the jobless warriors, late-night builders, and broke believers. From zero to savage — this is your redemption arc.</p>
    </section>

    <section class="tokenomics">
      <h2>Tokenomics</h2>
      <ul>
        <li><strong>Total Supply:</strong> 1,000,000,000</li>
        <li><strong>Buy Tax:</strong> 0%</li>
        <li><strong>Sell Tax:</strong> 3% (to growth fund)</li>
        <li><strong>Liquidity Locked:</strong> 1 Year</li>
        <li><strong>Contract:</strong> [Paste your deployed contract address here]</li>
      </ul>
    </section>

    <section class="links">
      <h2>Join the Movement</h2>
      <a href="https://t.me/GrindClub" target="_blank">Telegram</a> |
      <a href="https://twitter.com/grindcoin" target="_blank">Twitter</a> |
      <a href="#" target="_blank">Buy on Uniswap</a>
    </section>

    <footer>
      <p>🚀 Built by the Hustlers. $GRIND 2025</p>
    </footer>
  </div>
</body>
</html>body {
  background: white;
  color: black;
  font-family: 'Segoe UI', sans-serif;
  margin: 0;
  padding: 0;
  text-align: center;
}

.container {
  padding: 3rem;
}

h1 {
  font-size: 4rem;
  margin-bottom: 0;
}

.tagline {
  font-size: 1.5rem;
  margin-top: 0.2rem;
  color: #555;
}

section {
  margin-top: 3rem;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  margin: 0.5rem 0;
}

a {
  color: #000;
  font-weight: bold;
  text-decoration: none;
  margin: 0 0.5rem;
}

footer {
  margin-top: 4rem;
  font-size: 0.9rem;
  color: #888;
}// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract GRIND is ERC20, Ownable {
    constructor() ERC20("GRIND", "GRIND") {
        _mint(msg.sender, 1000000000 * 10 ** decimals()); // 1 billion $GRIND
    }

    function burn(uint256 amount) public {
        _burn(msg.sender, amount);
    }
}# $GRIND – The Hustler’s Coin

**$GRIND** is a meme coin built on the Base network for the jobless dreamers and keyboard warriors.  
We don't sleep. We scale.

## Token Info
- Name: GRIND
- Symbol: $GRIND
- Supply: 1,000,000,000
- Buy Tax: 0%
- Sell Tax: 3%
- LP: Locked 1 Year
- Ownership: Renounced

## Quick Links
- Telegram: https://t.me/GrindClub
- Twitter: https://twitter.com/grindcoin
- Website: Coming Soon

## How to Contribute
Submit memes, docs, or PRs to this repo. Let’s grind together.
