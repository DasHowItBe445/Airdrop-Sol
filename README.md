This project demonstrates how to create a new Solana wallet, check its balance, and request an airdrop of SOL tokens using the Solana Devnet with the @solana/web3.js library.

Features:

Creates a new Solana wallet (public and secret key)

Connects to the Solana Devnet

Requests an airdrop of 1 SOL

Displays wallet balance before and after the airdrop

Technologies Used:

Node.js

@solana/web3.js

Prerequisites:

Node.js (v16 or above)

npm (Node Package Manager)

Installation & Usage:

1] Clone the repository
  git clone https://github.com/your-username/solana-airdrop.git
  cd solana-airdrop

2] Install dependencies
  npm install @solana/web3.js

3] Run the script
  node index.js

How It Works

1] A new Solana wallet is generated using the Keypair() function.

2] The script connects to the Solana Devnet using:
  const connection = new Connection(clusterApiUrl("devnet"), "confirmed");

3] It checks the wallet balance using:
  connection.getBalance(publicKey);

4] It requests an airdrop of 1 SOL:
  connection.requestAirdrop(publicKey, 1 * LAMPORTS_PER_SOL);

5] The transaction is confirmed and the wallet balance is displayed before and after the airdrop.
  Example Output
  Public Key: 6EZCSLwNdgB3UxubHe4bTiCUCkvaTT8YFrQnrxXfDE2d
  Wallet balance: 0 SOL
  Wallet balance: 1 SOL

Troubleshooting

If you see an “Internal error” during the airdrop, try again after a few minutes — the Devnet faucet might be overloaded.

Make sure you are connected to the Devnet (not Mainnet).

You can also manually airdrop SOL from the Solana Faucet

References:
1] https://solana-labs.github.io/solana-web3.js/
2] https://solfaucet.com/
