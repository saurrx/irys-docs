# Irys Complete Documentation

 
---

## Table of Contents

1. [What Irys Is](#what-irys-is)
2. [What Irys Isn't](#what-irys-isn't)
3. [Why Irys Exists](#why-irys-exists)
4. [What a Datachain Is](#what-a-datachain-is)
5. [How Irys Solves These Problems](#how-irys-solves-these-problems)
6. [Quickstart](#quickstart)
7. [Mainnet / Devnet](#mainnet-/-devnet)
8. [Irys in the Browser](#irys-in-the-browser)
9. [Downloading](#downloading)
10. [Querying](#querying)
11. [Migrating](#migrating)
12. [Troubleshooting](#troubleshooting)
13. [Balance Approvals](#balance-approvals)
14. [Using IPFS CIDs](#using-ipfs-cids)
15. [Manually Creating a Tx](#manually-creating-a-tx)
16. [Mutability](#mutability)
17. [Onchain Folders](#onchain-folders)
18. [Receipts](#receipts)
19. [Supported Tokens](#supported-tokens)
20. [Tags](#tags)
21. [Transaction IDs](#transaction-ids)
22. [General Routes](#general-routes)
23. [Account Routes](#account-routes)
24. [Chunk Routes](#chunk-routes)
25. [Price Routes](#price-routes)
26. [Transaction Routes](#transaction-routes)

---

## 1. What Irys Is

**URL:** https://docs.irys.xyz/learn/what/what-irys-is

# [What Irys Is](#what-irys-is)

Imagine, for a moment, the dawn of the internet. In those early days, it was little more than a scattered network of static web pages—useful, yet fundamentally constrained. The true transformation occurred when the internet became programmable; that shift unlocked email, social media, gaming, search engines (and more)—enabling a vast ecosystem where data, applications, and people could connect in ways previously unimaginable.

Now, something similar is happening onchain. Until recently, datachains operated only as repositories, like lonely vaults where data was held—static, isolated, untouchable. But what if data weren’t just stored, but dynamically engaged across systems, flowing, adapting and evolving to power applications beyond **just** storage?

Irys is that vision **realized**—something beyond a datachain, beyond data storage. It's something entirely new: the world's first programmable datachain, where data doesn't just exist; it becomes active, fluid, valuable across applications. And it's this evolution—from passive to programmable—that marks the true primitive.

---

## 2. What Irys Isn't

**URL:** https://docs.irys.xyz/learn/what/what-irys-isnt

# [What Irys Isn't](#what-irys-isnt)

To understand what Irys does, let’s first clarify what it’s not.

Most blockchains you know—Ethereum, Bitcoin, Solana—are built for deploying smart contracts, processing payments, and executing code. But when it comes to storage, they’re inadequate: storage is limited, hard to access, and can be astronomically expensive.

These networks simply weren’t designed for data storage.

To address this issue, the first datachains were created, designed specifically to store large volumes of data affordably onchain. They did their job well enough—storing data relatively cheap, holding it somewhat securely, but similar to how blockchains optimized for execution came with data limitations, datachains optimized for **only** storage came with their own limitations: data was locked in place, unable to interact or support broader applications. It’s like a library where the books are stored in locked rooms, out of reach.

---

## 3. Why Irys Exists

**URL:** https://docs.irys.xyz/learn/what/why-irys-exists

# [Why Irys Exists](#why-irys-exists)

## [The Complexity Problem](#the-complexity-problem)

Developers face a labyrinth of fragmented storage solutions. Each system adds layers of complexity, leading to higher costs, slower processes, and bottlenecks that stifle innovation. Managing these disparate systems is far more than a simple inconvenience—it’s a major barrier to scaling applications effectively.

## [The Static Data Problem](#the-static-data-problem)

Data without support for meaningful interaction is data that’s stuck. Early datachains treated storage and execution as separate worlds. This static nature of stored data limits its potential, making it difficult to build applications that make commitments about that data. It’s a system built for storage, not for innovation.

## [The Centralization Problem](#the-centralization-problem)

True decentralization means no single entity holds too much power. Yet, first-generation datachains are dominated by a few players, risking manipulation and reducing the trust and security the system promises. This centralization undermines the very principles blockchains were designed to uphold.

## [The Unreliable Pricing Problem](#the-unreliable-pricing-problem)

Unpredictable, high costs are a developer’s nightmare. Building applications that rely on onchain data should be an economically feasible venture, but fluctuating storage fees make it difficult to budget and plan long-term projects. Without cost stability, innovation is stifled, and many promising ideas never leave the drawing board.

---

## 4. What a Datachain Is

**URL:** https://docs.irys.xyz/learn/what/what-a-datachain-is

# [What a Datachain Is](#what-a-datachain-is)

A datachain is a blockchain designed for one task: storing data. Unlike blockchains optimized **only** for executing smart contracts—where storage is exceptionally expensive—datachains focus on keeping data onchain affordably. They make it possible to store large quantities of data without the excessive costs associated with typical execution-heavy blockchains like Ethereum or Solana.

The early datachains solved one clear problem: the need for economical onchain storage. But while they excelled at storing information, they stopped there. A stored piece of data remains just that—stored. It isn’t part of any system where it can react, interact, or fuel other applications.

The next step is making stored data useful and versatile, capable of driving an ecosystem.

---

## 5. How Irys Solves These Problems

**URL:** https://docs.irys.xyz/learn/what/how-irys-solves-these-problems

# [How Irys Solves These Problems](#how-irys-solves-these-problems)

## [Addressing the Bottleneck of Complexity](#addressing-the-bottleneck-of-complexity)

Every inefficiency costs time and money. Today, developers wrestle with disjointed systems, piecing together fragmented storage solutions just to get their applications running. This complexity is a drain on resources, slowing progress and driving up costs. Irys offers a clear, straightforward answer: a unified network that is optimized for both storage (data) and execution (smart contracts)—meaning that for the first time, smart contracts can natively access the data stored within the same network.

This integration eliminates the needless back-and-forth between protocols, allowing developers to streamline their workflow, reduce expenses, and focus entirely on innovation.

## [Addressing the Stagnation of Static Data](#addressing-the-stagnation-of-static-data)

At its core, Irys integrates a multi-ledger architecture that optimizes how data transitions from temporary validation to permanent storage. This system is designed to balance efficiency, reliability, and cost-effectiveness, while laying the groundwork for advanced applications that need programmable data.

All data on Irys will first enter through the Submit Ledger, a space where it’s temporarily held for validation. Once verified, it earns its place in the Publish Ledger, where it becomes permanent and, most importantly, trustworthy. Think of it as promoting data through a life cycle, from temporary use to verified permanence, where it becomes part of a larger, interconnected system.

While Irys will launch with two ledgers to start, its protocol is built for adaptability. Developers and users can expect the creation of additional term ledgers tailored to specific needs, whether for short-term or permanent storage. This dynamic approach ensures that as utilization grows, Irys evolves in response to real demand—not assumptions.

In this way, Irys isn’t just prepared for the future—it’s shaped by the needs of the people building it.

## [Addressing the Threat of Centralization](#addressing-the-threat-of-centralization)

Centralization undermines the foundation of blockchain’s promise—distributed power, trustless systems, and resilience against single points of failure. When control is concentrated among a few, the system becomes vulnerable to manipulation.

This is a fundamental flaw that first-generation datachains haven’t effectively addressed.

Irys takes proactive measures to prevent centralization through its unique consensus mechanism, blending Proof of Work (PoW) with Proof of Stake (PoS).

Here’s how:

- **Stake-Activated Mining**: Miners must stake resources to activate a mining address on the network, signaling their commitment.

- **Controlled Hashpower Distribution**: The protocol enforces that no mining address can control more than 10% of the network’s mining hashpower. This ensures power remains distributed and controls the risk of a single entity dominating the network.

- **Graduated Commitments**: Adding a new partition to an existing mining address is significantly more cost-effective than creating a new address. This design makes it uneconomical for miners to operate multiple mining addresses, removing any financial incentive to do so.

## [Addressing the Burden of Unpredictable Costs](#addressing-the-burden-of-unpredictable-costs)

In the world of business, uncertainty is a killer. You can’t budget, you can’t plan, and you certainly can’t innovate when costs fluctuate wildly. Most blockchains today leave developers guessing, with storage costs swinging unpredictably and threatening to derail projects before they even get off the ground—Irys puts an end to that. We’ve built a system where pricing isn’t a mystery but a promise. Every block on Irys carries a timestamp and a miner’s best approximation of the USD/IRYS price. These price estimates are tracked over time, and through an Exponential Moving Average (EMA), we stabilize the cost of storage. This means predictable, reliable pricing.

But we didn’t stop there. Miners are incentivized to keep their price estimates accurate. If they report something off, their blocks can be rejected by other miners. It’s a self-correcting system that keeps everyone honest and keeps your costs stable. Builders don’t have to gamble on storage anymore.

With Irys, you know exactly what you’re getting and exactly what it’s going to cost.

---

## 6. Quickstart

**URL:** https://docs.irys.xyz/build/d/quickstart

# [Irys SDK](#irys-sdk)

## [Installing](#installing)

This example uses ETH for payment. You can use any of the [supported tokens](/build/d/features/supported-tokens).

Install using npm:

```
npm install @irys/upload @irys/upload-ethereum

```

## [Connecting to the network](#connecting-to-the-network)

The following code is for using ETH for payment, we [also have examples covering all supported tokens](/build/d/sdk/setup).

```
import { Uploader } from "@irys/upload";
import { Ethereum } from "@irys/upload-ethereum";

const getIrysUploader = async () => {
  const irysUploader = await Uploader(Ethereum).withWallet(process.env.PRIVATE_KEY);
  return irysUploader;
};

```

## [Funding Irys](#funding-irys)

Fund your account on the Irys network using any of our [supported tokens](/build/d/features/supported-tokens):

```
const fundAccount = async () => {
	const irysUploader = await getIrysUploader();
	try {
		const fundTx = await irysUploader.fund(irysUploader.utils.toAtomic(0.05));
		console.log(`Successfully funded ${irysUploader.utils.fromAtomic(fundTx.quantity)} ${irysUploader.token}`);
	} catch (e) {
		console.log("Error when funding ", e);
	}
};

```

## [Uploading](#uploading)

### [Uploading Data](#uploading-data)

```
const uploadData = async () => {
	const irysUploader = await getIrysUploader();
	const dataToUpload = "hirys world.";
	try {
		const receipt = await irysUploader.upload(dataToUpload);
		console.log(`Data uploaded ==> https://gateway.irys.xyz/${receipt.id}`);
	} catch (e) {
		console.log("Error when uploading ", e);
	}
};

```

### [Uploading a File](#uploading-a-file)

```
const uploadFile = async () => {
	const irysUploader = await getIrysUploader();
	// Your file
	const fileToUpload = "./myImage.png";

	const tags = [{ name: "application-id", value: "MyNFTDrop" }];

	try {
		const receipt = await irysUploader.uploadFile(fileToUpload, { tags: tags });
		console.log(`File uploaded ==> https://gateway.irys.xyz/${receipt.id}`);
	} catch (e) {
		console.log("Error when uploading ", e);
	}
};

```

### [Uploading a Folder](#uploading-a-folder)

You can upload a group of files as a single transaction from both the server and the browser.

ℹ️When [uploading a folder](/build/d/sdk/upload/uploadFolder), files can be accessed either directly at
`https://gateway.irys.xyz/:transactionId` or `https://gateway.irys.xyz/:manifestId/:fileName`

```
const uploadFolder = async () => {
	const irysUploader = await getIrysUploader();

	// Upload an entire folder
	const folderToUpload = "./my-images/"; // Path to folder
	try {
		const receipt = await irysUploader.uploadFolder("./" + folderToUpload, {
			indexFile: "", // Optional index file (file the user will load when accessing the manifest)
			batchSize: 50, // Number of items to upload at once
			keepDeleted: false, // whether to keep now deleted items from previous uploads
		}); // Returns the manifest ID

		console.log(`Files uploaded. Manifest ID ${receipt.id}`);
	} catch (e) {
		console.log("Error when uploading ", e);
	}
};

```

## [3rd-Party Build Tools](#3rd-party-build-tools)

### [Parcel](#parcel)

If using [Parcel](https://parceljs.org/), you will need to [manually enable package exports](https://parceljs.org/features/dependency-resolution/#package-exports) by adding the following to the `package.json` file in your project root directory.

```
{
	"@parcel/resolver-default": {
		"packageExports": true
	}
}

```

---

## 7. Mainnet / Devnet

**URL:** https://docs.irys.xyz/build/d/networks

# [Networks](#networks)

Irys has two Bundler networks:

- **Mainnet**: Uploads are paid for with real tokens. At mainnet L1 launch, all data uploaded to these bundlers will be uploaded to mainnet, with no changes to transaction IDs.

- **Devnet**: Uploads are paid for with free faucet tokens. Data is deleted after ~60 days.

As well as an [L1 testnet](/build/programmability/introduction).

## [Connecting to the Mainnet bundler](#connecting-to-the-mainnet-bundler)

ℹ️
The following code is for using ethereum only, we [also have examples covering all of the tokens we support for payment](/build/d/sdk/setup).

```
import { Uploader } from "@irys/upload";
import { Ethereum } from "@irys/upload-ethereum";
 
const getIrysUploader = async () => {
  const irysUploader = await Uploader(Ethereum).withWallet(process.env.PRIVATE_KEY);
  return irysUploader;
};

```

## [Connecting to the Devnet bundler](#connecting-to-the-devnet-bundler)

ℹ️
The following code is for using ethereum only, we [also have examples covering all of the tokens we support for payment](/build/d/sdk/setup).

To connect to devnet, append the functions `withRpc()` and `devnet()`. RPC URLs are required when using devnet.

```
import { Uploader } from "@irys/upload";
import { Ethereum } from "@irys/upload-ethereum";
 
const getIrysUploader = async () => {
  // RPC URLs change often. Use a current one from https://chainlist.org/
  const rpcURL = ""; 
  const irysUploader = await Uploader(Ethereum)
    .withWallet(process.env.PRIVATE_KEY)
    .withRpc(rpcURL)
    .devnet();

  return irysUploader;
};

```

---

## 8. Irys in the Browser

**URL:** https://docs.irys.xyz/build/d/irys-in-the-browser

# [Irys in The Browser](#irys-in-the-browser)

The Irys SDK reduces dependency bloat by providing dedicated packages for each token. Your install statements, import and connection code will differ depending on the token used for payment and the provider used.

Choose the code for your provider:

🚀If you're using Irys with React, follow
[these extra setup steps](/build/d/guides/irys-react). If you're using Irys with Vite, [follow these steps](/build/d/guides/vite).

[Ethers v5](#ethers-v5) |  [Ethers v6](#ethers-v6) | [Viem v2](#viem-v2) | [Solana](#solana) | [Aptos](#aptos)

## [EVM Chains](#evm-chains)

When connecting from an EVM chain, your connection code will differ based on the token you're using. The examples below use Ethereum and the `WebEthereum` class. To change tokens, use one from the following list.

TokenClass NamePolygon`WebMatic`Binance Coin`WebBNB`Avalanche C-Chain`WebAvalanche`Base Ethereum`WebBaseEth`USDC (on Ethereum)`WebUSDCEth`Arbitrum`WebArbitrum`Chainlink`WebChainlink`USDC (on Polygon)`WebUSDCPolygon`Berachain`WebBera`Scroll Ethereum`WebScrollEth`Linea Ethereum`WebLineaEth`IoTeX`WebIotex`Ethereum`WebEthereum`

### [Ethers v5](#ethers-v5)

Installing:

```
npm install \
    @irys/web-upload \
    @irys/web-upload-ethereum \
    ethers@5

```

Importing & Configuring:

```
import { WebUploader } from "@irys/web-upload";
import { WebEthereum } from "@irys/web-upload-ethereum";

const getIrysUploader = async () => {
  const provider = new ethers.providers.Web3Provider(window.ethereum);
  const irysUploader = await WebUploader(WebEthereum).withProvider(provider);

  return irysUploader;
};

```

### [Ethers v6](#ethers-v6)

Installing:

```
npm install \
    @irys/web-upload \
    @irys/web-upload-ethereum \
    @irys/web-upload-ethereum-ethers-v6 \
    ethers@6

```

Importing & Configuring:

```
import { WebUploader } from "@irys/web-upload";
import { WebEthereum } from "@irys/web-upload-ethereum";
import { EthersV6Adapter } from "@irys/web-upload-ethereum-ethers-v6";
import { ethers } from "ethers";

const getIrysUploader = async () => {
  const provider = new ethers.BrowserProvider(window.ethereum);
  const irysUploader = await WebUploader(WebEthereum).withAdapter(EthersV6Adapter(provider));

  return irysUploader;
};

```

### [Viem v2](#viem-v2)

Installing:

```
npm install \
    @irys/web-upload \
    @irys/web-upload-ethereum \
    @irys/web-upload-ethereum-viem-v2 \
    viem

```

Importing & Configuring:

```
import { WebUploader } from "@irys/web-upload";
import { WebEthereum } from "@irys/web-upload-ethereum";
import { ViemV2Adapter } from "@irys/web-upload-ethereum-viem-v2";

const getIrysUploader = async () => {
  const [account] = await window.ethereum.request({ method: "eth_requestAccounts",});

  const provider = createWalletClient({
    account,
    chain: sepolia,
    transport: custom(window.ethereum),
  });

  const publicClient = createPublicClient({
    chain: sepolia,
    transport: custom(window.ethereum),
  });

  const irysUploader = await WebUploader(WebEthereum).withAdapter(ViemV2Adapter(provider, { publicClient }));

  return irysUploader;
};

```

## [Solana](#solana)

Installing:

```
npm install \
    @irys/web-upload \
    @irys/web-upload-solana
    @solana/wallet-adapter-base \
    @solana/wallet-adapter-react \
    @solana/wallet-adapter-react-ui \
    @solana/wallet-adapter-wallets \
    @solana/web3.js

```

Importing & Configuring:

The Solana library uses the React provider pattern. Start by setting up a top-level file named `ClientProviders.tsx` that wraps all your child components.

```
"use client";

import { ReactNode, useMemo } from "react";
import { ConnectionProvider, WalletProvider } from "@solana/wallet-adapter-react";
import { WalletAdapterNetwork } from "@solana/wallet-adapter-base";
import { UnsafeBurnerWalletAdapter } from "@solana/wallet-adapter-wallets";
import { WalletModalProvider } from "@solana/wallet-adapter-react-ui";
import { clusterApiUrl } from "@solana/web3.js";

require("@solana/wallet-adapter-react-ui/styles.css");

export default function ClientProviders({ children }: { children: ReactNode }) {
 const network = WalletAdapterNetwork.Devnet;

 const endpoint = useMemo(() => clusterApiUrl(network), [network]);
 const wallets = useMemo(
   () => [new UnsafeBurnerWalletAdapter()],
   [network]
 );

 return (
   
     
       
         {children}
       
     
   
 );
}

```

Then load this component via `layout.tsx`:

```
import type { Metadata } from "next";
import ClientProviders from "@/app/components/ClientProviders";
import { Inter } from "next/font/google";
const inter = Inter({ subsets: ["latin"] });

export default function RootLayout({
 children,
}: Readonly) {
 return (
   
     
       
         {children}
       
     
   
 );
}

```

[Solana's wallet-adapter library](https://solana.com/developers/cookbook/wallets/connect-wallet-react) make it easy to manage wallet connections. Create a component using this library to connect to a Solana wallet:

```

"use client";

import React, { useEffect, useState } from "react";
import { WalletMultiButton, WalletDisconnectButton } from "@solana/wallet-adapter-react-ui";

import "@solana/wallet-adapter-react-ui/styles.css";

const ConnectSolana: React.FC = () => {
  const [isClient, setIsClient] = useState(false);

  // Prevent hydration errors by ensuring this runs only on the client side
  useEffect(() => {
    setIsClient(true);
  }, []);

  if (!isClient) {
    return null;
  }

  return (
    
      {/* Solana wallet connect button */}
      
        
      
      {/* Solana wallet disconnect button */}
      
        
      
    
  );
};

export default ConnectSolana;

```

Then create a component called `ConnectIrys.tsx` that connects to an Irys bundler.

```

"use client";

import { useState } from "react";
import { useWallet } from "@solana/wallet-adapter-react";
import { WebUploader } from "@irys/web-upload";
import { WebSolana } from "@irys/web-upload-solana";
  
const getIrysUploader = async (wallet: any) => {
 try {
   const irysUploader = await WebUploader(WebSolana).withProvider(wallet);
    
   return irysUploader; 
 } catch (error) {
   console.error("Error connecting to Irys:", error);
   throw new Error("Error connecting to Irys");
 }
};

const ConnectIrys = (): JSX.Element => {
 const wallet = useWallet();
 const [isConnected, setIsConnected] = useState(false);

 const connectToIrys = async () => {
   if (!wallet) {
     console.log("Wallet not connected");
     return;
   }

   try {
     const irysUploader = await getIrysUploader(wallet);
     console.log(`Connected to Irys from ${irysUploader.address}`);
     setIsConnected(true);
   } catch (error) {
     console.log("Error connecting to Irys");
   }
 };

 return (
   
     
       {isConnected ? "Connected to Irys" : "Connect Irys"}
     
   
 );
};

export default ConnectIrys;

```

And load them all through your `page.tsx` file:

```
import Image from "next/image";
import ConnectSolana from "./components/ConnectSolana";
import ConnectIrys from "./components/ConnectIrys";

export default function Home() {
  return (
    
      
      
    
  );
}

```

## [Aptos](#aptos)

Start by scaffolding a blank Aptos project using [`npx create-aptos-dapp`](https://aptos.dev/en/build/create-aptos-dapp).

Next, install the following packages needed by Irys:

```
npm install \
    @irys/web-upload \
    @irys/web-upload-aptos \
    axios

```

Replace your `App.tsx` file with the following:

```
import React, { useState } from "react";
import { useWallet } from "@aptos-labs/wallet-adapter-react";
import { WebUploader } from "@irys/web-upload";
import { WebAptos } from "@irys/web-upload-aptos";

// Radix UI Components
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Header } from "@/components/Header";

function App() {
  const { connected } = useWallet();
  const wallet = useWallet();
  const [irysStatus, setIrysStatus] = useState("Not connected");

  const connectIrys = async () => {
    console.log("connect irys called");
    console.log({wallet})
    try {
      const irysUploader = await WebUploader(WebAptos).withProvider(wallet);
      console.log({irysUploader})

      setIrysStatus(`Connected to Irys: ${irysUploader.address}`);
    } catch (error) {
      console.error("Error connecting to Irys:", error);
      setIrysStatus("Error connecting to Irys");
    }
  };

  return (
    <>
      
      
        
          
            {connected ? (
              
                
                  {irysStatus === "Not connected" ? "Connect Irys" : irysStatus}
                
              
            ) : (
              To get started, connect a wallet
            )}
          
        
      
    
  );
}

export default App;

```

The `npx create-aptos-dapp` CLI uses React + Vite. Vite does not automatically polyfill Node.js core modules like crypto, stream, os, or path. To fix compatibility issues, install the necessary polyfill packages:

```
npm install --save-dev \
    crypto-browserify \
    stream-browserify \
    os-browserify \
    path-browserify \
    vite-plugin-node-polyfills

```

Modify your `vite.config.js` to use `vite-plugin-node-polyfills` to handle the polyfills required for Node.js core modules:

```
import path from "path";
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { nodePolyfills } from "vite-plugin-node-polyfills";

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [
    react(),
    nodePolyfills({
      // Enable polyfills for specific globals and modules
      globals: {
        Buffer: true,
        global: true,
        process: true,
      },
      protocolImports: true, // Polyfill node: protocol imports
    }),
  ],
  resolve: {
    alias: {
      // Polyfill Node.js core modules
      crypto: "crypto-browserify",
      stream: "stream-browserify",
      os: "os-browserify/browser",
      path: "path-browserify",
      "@": path.resolve(__dirname, "./frontend"), 
    },
  },
  build: {
    outDir: "dist", // Output directory
  },
  server: {
    open: true, 
  },
});

```

After making these changes, restart your development server:

```
npm run dev

```

---

## 9. Downloading

**URL:** https://docs.irys.xyz/build/d/downloading

# [Downloading Data](#downloading-data)

Once data is uploaded, it becomes instantly accessible via our gateway. To download data, make a GET request.

**URL format**

`https://gateway.irys.xyz/:transactionId`

## [Example](#example)

`https://gateway.irys.xyz/CO9EpX0lekJEfXUOeXncUmMuG8eEp5WJHXl9U9yZUYA`

ℹ️
Irys is currently in alpha testnet. At mainnet launch, all data uploaded to bundlers will be migrated from testnet to mainnet, with no changes to transaction IDs.

---

## 10. Querying

**URL:** https://docs.irys.xyz/build/d/graphql

# [Querying With GraphQL](#querying-with-graphql)

You can query Irys transaction metadata using GraphQL.

## [GraphQL Clients](#graphql-clients)

You can query using an HTTP library like fetch or axios, or use specialized clients like [Apollo Client](https://www.apollographql.com/) or [urql](https://formidable.com/open-source/urql/).

## [Endpoint](#endpoint)

[https://uploader.irys.xyz/graphql](https://uploader.irys.xyz/graphql)

## [Anatomy of a Query](#anatomy-of-a-query)

A GraphQL query is made up of:

- Query Arguments: Specify search parameters, limit the number of results returned, or enable pagination.

- Results Fields: Fields that define the data you want to retrieve.

## [Query Arguments](#query-arguments)

Any of the following query arguments can be used as search parameters:

FieldDescription`ids`An array of transaction IDs passed as strings. Values are ORed together, matching results will include transactions that have any of the supplied IDs.`owner`The address used when posting the transaction. Can be a native address from [any of the chains supported by Irys](/build/d/features/supported-tokens). Note in results fields, this is referred to as `address`.`token`The [token](/build/d/features/supported-tokens) used to pay for the transaction.`tags`An array of tag name / value pairs passed as JSON objects.

## [Results Fields](#results-fields)

When building a query, any of the following values be included in your results:

FieldDescription`id`The transaction ID.`address`The address used when posting the transaction. Can be a native address from any of the chains supported by Irys. Note in query arguements, this is referred to as `owner`.`token`The token used to pay for the transaction.`receipt { `
  `deadlineHeight `
  `signature  `
  `version `
`}`An optional receipt, only exists if a user requested one at upload.
 `deadlineHeight`: The block number by which the transaction must be finalized. 
`signature`: A signed deep hash of the JSON receipt.`tags {    `
  `name     `
  `value`
`}`An array of tags supplied as name / value pairs. Exists if the user added them at upload.`timestamp`The timestamp, accurate to the millisecond of when the transaction was posted. This value is the same as the receipt timestamp.

## [GraphQL Sandbox](#graphql-sandbox)

Clicking on the [endpoint URL](https://uploader.irys.xyz/graphql) above will take you to the GraphQL Sandbox used for building and testing queries. Press Control+Space at any time to see an interactive popup window of either query arguments or results fields.

## [Sample Queries](#sample-queries)

Queries return transaction metadata. To then retrieve data, use the returned transaction ID and download the data from the Irys gateway using a URL formed as follows:

`https://gateway.irys.xyz/:transactionId`.

### [Transaction IDs](#transaction-ids)

Search by transaction IDs.

```
query getByIds {
	transactions(ids: ["--52WQHJIJod_rni8pkl1Vxt9MFGoXZAm8SC7ex6C1o", "--52THRWpX_RJzGcNXmtQ2DSP37d1e1VQ4YmvbY5ZXo"]) {
		edges {
			node {
				id
				tags {
					name
					value
				}
			}
		}
	}
}

```

### [Timestamps](#timestamps)

Search by timestamps:

```
query getByTimestamp {
	transactions(timestamp: { from: 1688144401000, to: 1688317201000 }) {
		edges {
			node {
				id
			}
		}
	}
}

```

ℹ️Irys timestamps are accurate to the millisecond, so you need to provide a timestamp in millisecond format when querying. You can
convert from human-readable time to UNIX timestamp using websites like [Epoch101](https://www.epoch101.com/), be sure
to convert in **millisecond** format, not **second**.

### [Owners](#owners)

Search for transactions matching the wallet address used when posting the transaction:

```
query getByOwner {
	transactions(owners: ["0xBcb812C6e26F4F0F78Bd7B6222461FF24F2942AE", "0xaC568a981B1370B2e1bAA8cE30BD5AC9E28C572D"]) {
		edges {
			node {
				id
				address
			}
		}
	}
}

```

### [Tags](#tags)

Search for transactions matching [tag](/build/d/features/tags) name / value pairs:

```
query getAllPNGs {
	transactions(tags: [{ name: "Content-Type", values: ["image/png"] }]) {
		edges {
			node {
				id
				address
			}
		}
	}
}

```

Search for transactions matching the tag with name **Content-Type** and the values of **image/png** OR **image/jpg**:

```
query getTagsWithOR {
	transactions(tags: [{ name: "Content-Type", values: ["image/png", "image/jpg"] }]) {
		edges {
			node {
				tags {
					name
					value
				}
			}
		}
	}
}

```

Search for transactions matching the tag with name **Content-Type** and the values of **image/png** AND **image/jpg**:

```
query getTagsWithAnd {
	transactions(
		tags: [{ name: "Content-Type", values: ["image/jpg"] }, { name: "Content-Type", values: ["image/png"] }]
	) {
		edges {
			node {
				tags {
					name
					value
				}
			}
		}
	}
}

```

### [Limiting Results](#limiting-results)

Limit the number of results returned by including the `limit` parameter:

```
query getAllPNGs {
	transactions(limit: 10, tags: [{ name: "Content-Type", values: ["image/png"] }]) {
		edges {
			node {
				id
				address
			}
		}
	}
}

```

### [Pagination](#pagination)

You can request a maximum of 100 results returned from each query, to obtain additional results use pagination.

When using pagination you:

- Retrieve the `cursor` field, this acts like a bookmark in the search results you can then return to.

- Use saved `cursor` value to obtain subsequent search results.

The following query returns 10 transactions tagged `image/png` occurring after the cursor with value: `LS02d1NsM3R6aUprd3dKUzVjN1FXaWg5aUxsbXh5dVJJbGlydHJtNlpPbw`. To then obtain the next 10 transactions, use the final `cursor` value returned from this query as the value of the `after` parameter in the following query.

```
query getPNGs {
	transactions(
		limit: 10
		tags: [{ name: "Content-Type", values: ["image/png"] }]
		after: "LS02d1NsM3R6aUprd3dKUzVjN1FXaWg5aUxsbXh5dVJJbGlydHJtNlpPbw"
	) {
		edges {
			node {
				id
			}
			cursor
		}
	}
}

```

### [Sorting](#sorting)

You can sort results by timestamp in either ascending or descending order using the `order` field.

```
query getAllByOwnerAsc {
	transactions(owners: ["0xBcb812C6e26F4F0F78Bd7B6222461FF24F2942AE"], order: ASC) {
		edges {
			node {
				id
				address
			}
		}
	}
}

```

```
query getAllByOwnerDesc {
	transactions(owners: ["0xBcb812C6e26F4F0F78Bd7B6222461FF24F2942AE"], order: DESC) {
		edges {
			node {
				id
				address
			}
		}
	}
}

```

---

## 11. Migrating

**URL:** https://docs.irys.xyz/build/d/migrating

# [Migrating to the Irys L1](#migrating-to-the-irys-l1)

The Irys testnet is now live with support for permanent data uploads, and temporary data support coming soon. In the coming weeks, we’ll also introduce the [IrysVM](https://docs.irys.xyz/learn/why-build-on-irys/irysvm) and [Programmable Data](https://docs.irys.xyz/learn/why-build-on-irys/programmable-data). **Irys provides early access to all these new features for developers building on our platform.**

At mainnet launch, all data uploaded to bundlers will be migrated from testnet to mainnet, with no changes to transaction IDs.

ℹ️
If you're not ready to migrate yet, you do not have to do anything. Irys's bundlers and gateway for Arweave will continue to operate as normal.

## [How to Migrate](#how-to-migrate)

The new Irys Bundler SDK reduces dependency bloat by providing dedicated packages for each token. Previously, Irys used a single import statement and connection code regardless of token, with our new SDK, code is unique per token.

**Migrating your code is simple and straight-forward.**

### [NodeJS](#nodejs)

Change This:

```
import Irys from "@irys/sdk";

const getIrys = async () => {
	const irys = new Irys({
		network: "mainnet", 
		token: "ethereum",
		key: process.env.PRIVATE_KEY, 
	});
	return irys;
};

```

To This:

```
import { Uploader } from "@irys/upload";
import { Ethereum } from "@irys/upload-ethereum";

const getIrysUploader = async () => {
  const irysUploader = await Uploader(Ethereum).withWallet(process.env.PRIVATE_KEY);
  return irysUploader;
};

```

ℹ️
The above code is for ethereum only, [we also have examples](/build/d/sdk/setup) covering all supported tokens.

### [Browser](#browser)

Change This:

```
import { WebIrys } from "@irys/sdk";
import { ethers } from "ethers";

const getWebIrys = async () => {
	await window.ethereum.enable();
	const provider = new providers.Web3Provider(window.ethereum);
	const wallet = { rpcUrl: rpcUrl, name: "ethersv5", provider: provider };
	const webIrys = new WebIrys({ network: "mainnet", token: "ethereum", wallet });
	await webIrys.ready();
 
	return webIrys;
};

```

To This:

```
import { WebUploader } from "@irys/web-upload";
import { WebEthereum } from "@irys/web-upload-ethereum";
import { EthereumEthersv5 } from "@irys/web-upload-ethereum-ethers-v5";
 
const getIrysUploader = async () => {
  const provider = new ethers.providers.Web3Provider(window.ethereum);
  const irysUploader = await WebUploader(WebEthereum).withProvider(EthereumEthersv5(provider));
  return irysUploader;
};

```

ℹ️
The above code is for ethereum with ethers v5 only, [we also have examples](/build/d/irys-in-the-browser) covering all supported tokens and providers.

## [Support](#support)

Need help or just have questions? Come [find us in Discord](https://discord.gg/irys).

---

## 12. Troubleshooting

**URL:** https://docs.irys.xyz/build/d/troubleshooting

# [Troubleshooting](#troubleshooting)

Troubleshooting common errors during installation and use.

Errors:

- [bigint: Failed to load bindings, pure JS will be used (try npm run rebuild?)](#bigint)

- [Error: Not enough balance for transaction](#insufficient-balance)

- [Error: Transaction simulation failed: Blockhash not found](#blockhash-not-found)

## [bigint](#bigint)

**Error message:** bigint: Failed to load bindings, pure JS will be used (try npm run rebuild?)

This error can be safely ignored, it will not cause any issues. To make the error go away, you'll need to install updated Python and C++ build tools.

**MacOS**

Current versions of MacOS come pre-built with Python. To install the C++ build tools:

- First install [XCode](https://developer.apple.com/xcode/download/)

- Once XCode is installed, go to Preferences, Downloads, and install the Command Line Tools

**Windows**

Windows users need to install both Python and C++ build tools. These commands must be run with administrator permissions.

```
// First run:
npm i -g --add-python-to-path --vs2015 --production windows-build-tools

// Then run:
npm i -g node-gyp@latest

```

**UNIX**

Most UNIX distributions come with Python installed. To install C++ build tools, the following works for most Debian-based systems. For others, use your package manager to install "GCC build tools".

```
sudo apt-get install build-essential

```

## [Insufficient Balance](#insufficient-balance)

**Error message**: Error: Not enough balance for transaction

This error occurs when you try to upload to a node without first funding it.

Tokens for use on our devnet bundler can be obtained for free from common faucets like the ones for [Solana](https://faucet.solana.com/) and [Sepolia](https://sepoliafaucet.com/).

## [Blockhash Not Found](#blockhash-not-found)

**Error message**: Error: Transaction simulation failed: Blockhash not found

Irys depends on transactions being confirmed, however, in some situations, it may be necessary to wait for the transaction to be finalized.

This can be fixed by configuring Irys as follows:

```
const irys = new Irys({
	url: nodeUrl,
	token,
	provider,
	config: { tokenOpts: { commitment: "finalized" } },
});

```

---

## 13. Balance Approvals

**URL:** https://docs.irys.xyz/build/d/features/balance-approvals

# [Balance Approvals](#balance-approvals)

Use balance approvals to share balances between multiple addresses. This helps to onboard users without requiring them to own tokens.

With balance approvals:

- You pay for transactions.

- Users sign transactions.

Balance approvals:

Are based on the token set when connecting to an Irys node. Both approver and approvee must use the same
token.
- Are registered instantly upon upload completion.

- Are non-transferable.

- Can be configured to expire automatically.

## [Create an Approval](#create-an-approval)

To update an existing approval, create a new approval with the same address (it will overwrite the existing approval).

```
const receipt = await irys.approval.createApproval({
	amount: irys.utils.toAtomic(1), // Amount in atomic units
	approvedAddress: "",
	expiresInSeconds: 100, // Expires in 100 seconds. Delete to remove expiration.
});

```

## [Upload Using an Approval](#upload-using-an-approval)

```
const receipt = await irys.upload("Hirys World", { upload: { paidBy: "" } });

```

Combine approvals and tags:

```
const uploadOptions = {
	upload: {
		paidBy: "",
	},
	tags: [{ name: "Content-Type", value: "text/plain" }],
};
const receipt = await irys.upload(dataToUpload, uploadOptions);

```

## [Revoke an Approval](#revoke-an-approval)

```
const receipt = await irys.approval.revokeApproval({ approvedAddress: "" });

```

## [Get Balances You're Approved To Use](#get-balances-youre-approved-to-use)

Get approvals from the array of addresses provided:

```
const approvals = await irys.approval.getApprovals({
	payingAddresses: [""],
});

```

Get the first 100 approvals:

```
const approvals = await irys.approval.getApprovals({});

```

Return type:

```
{
	amount: string; // Amount approved in atomic units
	payingAddress: string; // Address of the payer's wallet
	approvedAddress: string; // Address of the wallet that received the approval
	expiresBy: number; // Timestamp (in milliseconds) when approval expires
	timestamp: number; // Timestamp (in milliseconds) when the approval was created
	token: string; // Approved token
}
[];

```

## [Get Approvals You've Created](#get-approvals-youve-created)

Get approvals for the array of addresses provided:

```
const createdApprovals = irys.approval.getCreatedApprovals({
	approvedAddresses: [""],
});

```

Get the first 100 approvals you've created:

```
const createdApprovals = irys.approval.getCreatedApprovals({});

```

Return type:

```
{
	amount: string; // Amount approved in atomic units
	payingAddress: string; // Address of the payer's wallet
	approvedAddress: string; // Address of the wallet that received the approval
	expiresBy: number; // Timestamp (in milliseconds) when approval expires
	timestamp: number; // Timestamp (in milliseconds) when the approval was created
	token: string; // Approved token
}
[];

```

## [Get Balance Approvals via HTTP](#get-balance-approvals-via-http)

You can also request balance approvals via HTTP:

**Mainnet**:

```
https://uploader.irys.xyz/account/approval?payingAddress=&token=&approvedAddress=

```

---

## 14. Using IPFS CIDs

**URL:** https://docs.irys.xyz/build/d/features/ipfs-cid

# [IPFS Content IDs](#ipfs-content-ids)

In addition to using Irys transaction IDs, you can also use IPFS Content IDs (CIDs) when addressing data on Irys.

ℹ️
Irys does not currently verify that CIDs match their uploaded data. This will be added in a future release.

## [Content IDs vs transaction IDs](#content-ids-vs-transaction-ids)

IPFS and Irys take a different approach to identifying data, IPFS uses Content Identifiers (CIDs) and Irys uses transaction IDs.

- IPFS Content Identifiers (CIDs) are generated by hashing the content being uploaded. The same data uploaded twice will generate the same CID.

- Irys transaction IDs are generated by hashing the content + metadata being uploaded. All uploads have a unique transaction ID.

## [Uploading with a CID](#uploading-with-a-cid)

To upload data to Irys using a CID, embed it as the value of the `IPFS-CID` tag when uploading data.

ℹ️
Use a token-specific version of `getIrysUploader()` to connect to an Irys Bundler before uploading. Choose [one from here](/build/d/sdk/setup).

```
import IPFS from "ipfs-only-hash";

const generateCID = async (content) => {
	return await IPFS.of(content);
};

const uploadToIrysWithCID = async () => {
	const irys = await getIrysUploader();

	const dataToUpload = "Irys + IPFS Content ID";
	const contentID = await generateCID(dataToUpload);
	console.log(`ContentID=${contentID}`);

	const tags = [
		{ name: "Content-Type", value: "text/html" },
		{ name: "IPFS-CID", value: contentID },
	];
	const receipt = await irys.upload(dataToUpload, { tags: tags });

	// You can download using either the Irys transaction ID or IPFS Content ID
	console.log(`Transaction ID URL https://gateway.irys.xyz/${receipt.id}`);
	console.log(`Content ID URL https://gateway.irys.xyz/ipfs/${contentID}`);
};

```

ℹ️This code example generates a CID using the `ipfs-only-hash` package which uses the SHA-256 algorithm by default. IPFS
also allows CIDs to be generated using SHA3 and Blake2, all of which are supported when uploading to Irys.

## [Downloading with a CID](#downloading-with-a-cid)

To download data tagged with a CID, request it from the Irys gateway using a URL in the format `https://gateway.irys.xyz/ipfs/:contentID`.

ℹ️If the same CID is assigned to more than one transaction, the Irys gateway will always return the one with the
earliest timestamp.

```
const fetchData = async (ipfsCID) => {
	const url = `https://gateway.irys.xyz/ipfs/${ipfsCID}`;
	console.log(`URL: ${url}`);

	const response = await fetch(url);
	const data = await response.text();
	console.log(`DATA: ${data}`);
};

```

## [Migrating data from IPFS to Irys](#migrating-data-from-ipfs-to-irys)

You can migrate data from IPFS to Irys by first downloading the data from an IPFS gateway and then uploading it to Irys. Users can choose to tag the uploads with the original IPFS CID and continue to retrieve data using the CID, or switch to using Irys transaction IDs.

This code example shows how to:

- Download data from an IPFS gateway

- Determine the data's content type (for example: `image/png`)

- Re-upload the data to Irys while tagging it with the existing content type

ℹ️Prior to uploading, users must fund an Irys node. Most users will choose to up-front
fund where they pre-fund an Irys node with sufficient tokens to cover all data
being migrated. Users can also choose to [lazy-fund](/build/d/sdk/payment/fund#lazy-funding) the uploads where you fund each
separate upload.

```
import fetch from "node-fetch";
import { fileTypeFromBuffer } from "file-type";

const uploadToIrysWithCID = async (dataToUpload, contentType, contentID) => {
	const irys = await getIrysUploader();

	const tags = [
		{ name: "Content-Type", value: contentType },
		{ name: "IPFS-CID", value: contentID },
	];
	const receipt = await irys.upload(dataToUpload, { tags: tags });
	console.log(`Direct URL: https://gateway.irys.xyz/${receipt.id}`);
	console.log(`Content ID URL: https://gateway.irys.xyz/ipfs/${contentID}`);
};

const downloadAndDetermineContentType = async (ipfsCID) => {
	try {
		const ipfsURL = `https://ipfs.io/ipfs/${ipfsCID}`;
		const response = await fetch(ipfsURL);
		const arrayBuffer = await response.arrayBuffer();
		const buffer = Buffer.from(arrayBuffer);

		const contentType = await fileTypeFromBuffer(buffer);

		if (contentType) {
			console.log(`Content Type: ${contentType.mime}`);
			await uploadToIrysWithCID(buffer, contentType.mime, ipfsCID);
		} else {
			console.error("Unable to determine content type");
		}
	} catch (error) {
		console.error("Error:", error);
	}
};

const ipfsCID = "QmUgL4YbnW9vMWZXLdAFzgxJwxpxJapZRLpjoT2ubU5WmF";
downloadAndDetermineContentType(ipfsCID);

```

---

## 15. Manually Creating a Tx

**URL:** https://docs.irys.xyz/build/d/features/manual-tx

# [Manually Creating a Transaction](#manually-creating-a-transaction)

In addition to uploading using the SDK functions [`irys.upload()`](/build/d/sdk/upload/upload),[`irys.uploadFile()`](/build/d/sdk/upload/uploadFile),
and [`irys.uploadFolder()`](/build/d/sdk/upload/uploadFolder), you can also manually create, sign, and upload a transaction in separate steps.

## [Workflow](#workflow)

- `const tx = irys.createTransaction()`

- `await tx.sign()`

- `await tx.upload()`

After calling `tx.sign()`, you can access the transaction ID via `tx.id`, this facilitates use cases where you need access to the ID before uploading the full transaction.

ℹ️
You must call `tx.sign()` before using the value of `tx.id`.

## [Creating, Signing, Uploading](#creating-signing-uploading)

Basic workflow.

ℹ️
Use a token-specific version of `getIrysUploader()` to connect to an Irys Bundler before uploading. Choose [one from here](/build/d/sdk/setup).

```
const createSignUpload = async () => {
	// Get a reference to a pre-configured Irys object
	const irys = await getIrysUploader();

	// Create the transaction
	const tx = irys.createTransaction("Hirys World!", { tags: [{ name: "Content-Type", value: "text/plain" }] });

	// Sign the transaction
	await tx.sign(); // ID is now set
	console.log(`Tx created and signed, ID=${tx.id}`);

	// Upload the transaction
	const receipt = await tx.upload();
	console.log(`Tx uploaded. https://gateway.irys.xyz/${receipt.id}`);
};

```

## [Serializing a Transaction](#serializing-a-transaction)

Serialize a transaction and recreate it later.

```
const serializationUpload = async () => {
	// Get a reference to a pre-configured Irys object
	const irys = await getIrysUploader();

	// Create the transaction
	const tx1 = irys.createTransaction("Hirys World!", { tags: [{ name: "Content-Type", value: "text/plain" }] });
	// Note: You can sign before *or* after serializing
	await tx1.sign(); // ID is now set
	console.log(`Tx created and signed, ID=${tx1.id}`);

	// Serialize the transaction
	const txSerialized = tx1.getRaw();

	// Recreate the transaction from the serialized version
	const tx2 = irys.transaction.fromRaw(txSerialized);
	// ID is the same as before
	console.log(`Tx re-created from serialized, ID=${tx2.id}`);

	// Upload the tx
	const receipt = await tx2.upload();

	console.log(`Tx uploaded. https://gateway.irys.xyz/${receipt.id}`);
};

```

## [Deterministic ID](#deterministic-id)

Use a deterministic ID in cases where you need access to a transaction ID before uploading, but can't or don't want to store a reference to the transaction object.

First, generate an anchor and use that to create a transaction with your data. Then, sign the transaction and you can access the ID. Finally, you can recreate the transaction using the same anchor and data and your ID will be the same.

```
const deterministicIDUpload = async () => {
	// Get a reference to a pre-configured Irys object
	const irys = await getIrysUploader();

	// Generate 32 bytes through Buffer.from(anchor)
	const anchor = randomBytes(16).toString("hex");
	const tx1 = irys.createTransaction("Hirys Irys!", {
		tags: [{ name: "content-type", value: "text/plain" }],
		anchor,
	});
	await tx1.sign();
	console.log(`Tx1 ID ${tx1.id}`); // ID is now set

	const tx2 = irys.createTransaction("Hirys Irys!", {
		tags: [{ name: "content-type", value: "text/plain" }],
		anchor,
	});
	await tx2.sign();
	console.log(`Tx2 ID ${tx2.id}`); // ID is the same
	const receipt = await tx2.upload();
	console.log(`Tx uploaded. https://gateway.irys.xyz/${receipt.id}`);
};

```

---

## 16. Mutability

**URL:** https://docs.irys.xyz/build/d/features/mutability

# [Mutability](#mutability)

Data on Irys is immutable. However, you can simulate mutability on using mutable references.

With mutable references you create a single, static URL that is linked to a sequential series of transactions. You can add a new transaction to the series at any time, and the URL will always resolve to the most recent transaction in the chain.

To create a mutable reference:

- Upload a base transaction to Irys and reference it using a URL in the following format `https://gateway.irys.xyz/mutable/:txId`

ℹ️
Use a token-specific version of `getIrysUploader()` to connect to an Irys Bundler before uploading. Choose [one from here](/build/d/sdk/setup).

```
const irysUploader = await getIrysUploader();
const receiptOne = await irysUploader.upload("First TX");
console.log(`TX 1 uploaded https://gateway.irys.xyz/mutable/${receiptOne.id}`);

```

- Upload an addition to the series as a new transaction, and add a tag named `Root-TX` with the value of the original transaction ID.

```
const tags = [{ name: "Root-TX", value: receiptOne.id }];
const receiptTwo = await irysUploader.upload("Second TX", { tags: tags });
console.log(`TX 2 uploaded https://gateway.irys.xyz/mutable/${receiptOne.id}`);

```

The original URL (`https://gateway.irys.xyz/mutable/:txId`) now resolves to the second transaction in the chain.

ℹ️When building a transaction chain, additions must be made using the same wallet that created the original transaction.
This prevents unauthorized actors from maliciously modifying someone else’s transaction chain.

## [Granularity](#granularity)

Mutable references are based on Irys’s millisecond-accurate timestamps. You can publish multiple sequential updates to a given transaction and be confident the transaction served by the `/mutable/` endpoint will always be the most recent chronological one.

## [Versions](#versions)

While the `https://gateway.irys.xyz/mutable/:txId` endpoint will always resolve to the most recent transaction in a chain, it is possible to directly access any transaction in a chain using the transaction’s ID and a URL in the format `https://gateway.irys.xyz/:id`

You can query a version chain using GraphQL:

```
query getChain {
  transactions(
    tags: [
      {
        name: "Root-TX"
        values: ["WF--VR1ZERvABYy1aNYD3QJ0OAVDSUF8dTlg6zFKveQ"]
      }
    ]
    owners: ["0x591b5ce7ca10a55a9b5d1516ef89693d5b3586b8"]
    order: ASC
  ) {
    edges {
      node {
        id
        timestamp
      }
    }
  }
}

```

## [Use-Cases](#use-cases)

Irys’s mutable references open up new opportunities for builders, including:

- Gaming NFTs: Metadata changes based on in-game actions

- Dynamic NFTs: Images change based on onchain activity

- Software distribution: The latest version is always available via the same link

- Content publishing / social media: Content can be updated at any time and users will always have the most recent version

- Website hosting / dApp front-ends: Websites can be updated at any time without changing the main URL

---

## 17. Onchain Folders

**URL:** https://docs.irys.xyz/build/d/features/onchain-folders

# [Onchain Folders](#onchain-folders)

Onchain folders are powerful way to organize transactions on Irys. Use them to reference onchain data by logical names instead of transaction IDs.

## [Why Use Onchain Folders?](#why-use-onchain-folders)

- **Logical Grouping**: Create organized and readable structures for onchain data.

- **Human-Readable Referencing**: Replace transaction IDs with logical names, improving accessibility.

- **Cross-Ownership Grouping**: Include any transactions on Irys, even if they weren’t created by you.

- **Flexibility**: Add new files to existing folders at any time.

## [How The Irys Gateway Resolves Onchain Folders](#how-the-irys-gateway-resolves-onchain-folders)

Each onchain folder is uniquely identifiable by a manifest ID. To download transactions in an onchain folder, request them from the Irys gateway using a URL formatted as:

`https://gateway.irys.xyz/:manifestId/:pathName`

The gateway then:

- Looks up the manifest by ID.

- Looks in the manifest to see if the path exists.

- Returns the transaction associated with the path if found.

- Returns 404 if not found.

For example, if you have a manifest with ID `8eNpkShMwdbiNBtGuVGBKp8feDZCa21VppX2eDi3eLME` containing the following:

Tx IDPath Name`DTMcqFqwaDukaYxs7iK2fa6CuMtyi7sN93rBGSAa13Ug``foo1.png``5TQU2ETHGRPjJKPoeQkkgMB6zRpK8ptheWF8jdkbtJHR``foo2.png``8nond6kkdYS14QjA5tZNCRDQQrgVNd7gdhx3L4XRJD1b``foo3.png`

`https://gateway.irys.xyz/8eNpkShMwdbiNBtGuVGBKp8feDZCa21VppX2eDi3eLME/foo1.png`

## [Creating Onchain Folders](#creating-onchain-folders)

### [Automatically](#automatically)

When you upload groups of files using the Irys SDK's `uploadFolder()` function or the CLI's `upload-dir` command, an onchain folder for you is automatically created for you. The return value contains the manifest ID, which can be combined with the original file names as above.

### [Manually](#manually)

To manually create an onchain folder:

- Create a JavaScript `Map` object where each entry maps a unique transaction ID to a unique path. (Paths are arbitrary; you can use anything that conforms to valid URL syntax.)

- Create a `Manifest` object by passing the `Map` object to `irys.uploader.generateFolder()`.

- Upload the `Manifest` object to Irys.

```
const createOnchainFolder = async () => {
  const irysUploader = await getIrysUploader();

  // You can map ANY logical name to ANY transaction ID
  const map = new Map();
  map.set("image-1.png", "DTMcqFqwaDukaYxs7iK2fa6CuMtyi7sN93rBGSAa13Ug");
  map.set("image-2.png", "5TQU2ETHGRPjJKPoeQkkgMB6zRpK8ptheWF8jdkbtJHR");
  map.set("image-3.png", "8nond6kkdYS14QjA5tZNCRDQQrgVNd7gdhx3L4XRJD1b");

  const manifest = await irysUploader.uploader.generateFolder({ items: map });
  console.log({ manifest });

  const tags = [
    { name: "Type", value: "manifest" },
    { name: "Content-Type", value: "application/x.irys-manifest+json" },
  ];
  const receipt = await irysUploader.upload(JSON.stringify(manifest), { tags });
  console.log(`Manifest uploaded to https://gateway.irys.xyz/${receipt.id}`);
  console.log(`File 1 available at https://gateway.irys.xyz/${receipt.id}/image-1.png`);
  console.log(`File 2 available at https://gateway.irys.xyz/${receipt.id}/image-2.png`);
  console.log(`File 3 available at https://gateway.irys.xyz/${receipt.id}/image-3.png`);
};

```

## [Mutable Onchain Folders](#mutable-onchain-folders)

Mutable onchain folders let you add new files to an existing folder after it’s created. By using a single, static URL that always points to the most recent version, you can expand an NFT collection, add updated documents, or manage evolving datasets without needing to change the original reference. This approach ensures consistency while allowing dynamic updates over time, with the security that only the original creator can modify the folder's contents.

### [How to Create Mutable Onchain Folders](#how-to-create-mutable-onchain-folders)

**Upload the Initial Folder**: Use the SDK or CLI to upload your initial set of files. This will create a base manifest ID that uniquely identifies the folder.

**Reference Files Using a Mutable URL**: Reference files in this folder using a URL formatted as `https://gateway.irys.xyz/mutable/:manifestId/:fileName`. This URL will always resolve to the most recent version of the folder.

**Upload New Files**: When you need to add new files, upload them **individually** using the SDK or CLI.

**Create a Onchain Folder**: Manually create a new onchain folder that includes both the original files and any new files as outlined above.

**Tag the New Manifest**: Upload the new onchain folder to Irys, tagging it with `Root-TX` equal to the original manifest ID. This links the new onchain folder to the original folder; the "mutable" URL remains consistent.

**Access the Updated Folder**: The URL `https://gateway.irys.xyz/mutable/:manifestId/:fileName` will now point to the latest version of the folder, including all newly added files.

```
import { Uploader } from "@irys/upload";
import { Ethereum } from "@irys/upload-ethereum";
import "dotenv/config";
import fetch from "node-fetch"; 

const getIrysUploader = async () => {
  const irysUploader = await Uploader(Ethereum).withWallet(process.env.PRIVATE_KEY);
  return irysUploader;
};

const downloadOriginalManifest = async (originalManifestId: string) => {
  try { 
    const response = await fetch(`https://gateway.irys.xyz/${originalManifestId}`);
    if (!response.ok) throw new Error("Failed to fetch original manifest");
    return response.json();
  } catch (error) {
    console.error("Error downloading original manifest", error);
    throw error;
  }
};

const appendToManifest = (originalManifest: any, newFiles: Map)  => {
  newFiles.forEach((txId, fileName) => {
    originalManifest.paths[fileName] = { id: txId };
  });
  return originalManifest;
};

const uploadManifest = async (manifest: any, originalManifestId: string): Promise => {
  const irysUploader = await getIrysUploader();

  const manifestTags = [
    { name: "Type", value: "manifest" },
    { name: "Content-Type", value: "application/x.irys-manifest+json" },
    { name: "Root-TX", value: originalManifestId },
  ];

  try {
    const manifestResponse = await irysUploader.upload(JSON.stringify(manifest), { tags: manifestTags });
    console.log(`Manifest uploaded ==> https://gateway.irys.xyz/mutable/${originalManifestId}`);
  } catch (e) {
    console.error("Error uploading manifest", e);
  }
};

const main = async () => {
  try {
    // Your original manifest ID
    const originalManifestId = "8eNpkShMwdbiNBtGuVGBKp8feDZCa21VppX2eDi3eLME";

    // Step 1: Download the original manifest
    const originalManifest = await downloadOriginalManifest(originalManifestId);

    // Step 2: Prepare new files to add to the manifest
    const newFiles = new Map();
    newFiles.set("new-1.png", "4pTiwGwur38s4vyVD8EERxDYgAGDM8kyzEh9c5QPF9Zw");
    newFiles.set("new-2.png", "BieiKJE1Nh6ydCYqxmDjHFGzuG7enRr6NYmKisqSwUQo");

    // Step 3: Append new files to the manifest
    const updatedManifest = appendToManifest(originalManifest, newFiles);

    // Step 4: Upload the updated manifest
    await uploadManifest(updatedManifest, originalManifestId);
  } catch (e) {
    console.error("Error in main execution", e);
  }
};

main();

```

---

## 18. Receipts

**URL:** https://docs.irys.xyz/build/d/features/receipts

# [Receipts](#receipts)

Receipts give you cryptographic proof of the exact time, accurate to the millisecond, that a transaction was posted.

## [Receipts & Timestamps](#receipts--timestamps)

When you upload data to Irys, it is stamped with a millisecond-accurate timestamp before being stored onchain.

Blockchains rely on timestamps to sequence the order of transactions and blocks. Transaction sequencing plays a critical role in blockchain security as it ensures that all transactions are recorded in the correct order, and that order is never changed.

Receipts provide cryptographic proof of a timestamp.

## [Ordering & Streaming](#ordering--streaming)

Ordering and streaming applications process and deliver data in real-time. They're commonly used for messaging, event processing, and data integration. They transfer high data volumes between independent applications while maintaining high performance and scalability. Popular examples include Apache Kafka and RabbitMQ.

## [Why Use Signed Receipts?](#why-use-signed-receipts)

Cryptographically signed receipts open up new development options for builders. For example:

- Sequential ordering of posts, likes and comments for a decentralized social protocol.

- Sequential ordering of data generated by a group messaging protocol.

- Automatically adjudicating music copyright claims.

- Preserving history, ensuring it's not manipulated over time.

- Preserving scientific research using Irys's pay-once, store-forever model.

## [Receipt Permanence](#receipt-permanence)

Upon posting a transaction to Irys, a receipt is immediately returned to the user.

Irys maintains an internal registry of all receipts, [which can be queried whenever a receipt is needed](/build/d/sdk/utils/utils-getReceipt). These receipts are stored in a centralized fashion, which may be sufficient for users comfortable with the trust assumptions of centralized services.

You can also opt to permanently store your receipt on Irys by uploading it using our SDK or CLI.

## [Receipt format](#receipt-format)

Receipts are a JSON object with the following format:

```
{
  id: '1Txlbl5NgEqUbIkDnnunHC0gFx0n8_Y92zAsoX54kI8',
  timestamp: 1676891681110,
  version: '1.0.0',
  public: '...',
  signature: '...',
  deadlineHeight: ...,
  block: ...,
  validatorSignatures: [],
}

```

FieldDescriptionIDTransaction ID (used to download the data)timestampTimestamp (UNIX milliseconds) of when the transaction was createdversionThe version of this JSON file, currently 1.0.0publicPublic key of the bundler node usedsignatureA signed deep hash of the JSON receiptdeadlineHeightThe block number by which the transaction must be finalizedblockDeprecatedvalidatorSignaturesDeprecated

### [Verifying Receipts](#verifying-receipts)

You may need to [verify a receipt](/build/d/sdk/utils/utils-verifyReceipt) at some point after it was issued. For example, if your application’s security depends on the order of transactions, you can then verify every receipt to ensure its order has not been tampered with.

The receipt contains a signature field, which is generated by creating a deep hash of information from the receipt, including transaction ID and timestamp. The receipt is then signed it by Irys.

Using the [Irys SDK you can verify](/build/d/sdk/utils/utils-verifyReceipt) the signature using the using the same values from the receipt along with the supplied public key.

## [Timestamp Generation](#timestamp-generation)

Irys records the precise time of each transaction with a UNIX timestamp in milliseconds. This timestamp is generated by the node that first receives and verifies the transaction.

---

## 19. Supported Tokens

**URL:** https://docs.irys.xyz/build/d/features/supported-tokens

# [Supported Tokens](#supported-tokens)

Iyrs supports most popular tokens for paying for uploads.

## [Mainnet](#mainnet)

On our Mainnet, you can pay for uploads in any of these tokens:

Token / BlockchainTokenParameter ValueNode SupportBrowser SupportAptosAPTaptosyesyesAlgorandALGOalgorandyesnoArbitrumETHarbitrumyesyesAvalanche C-ChainAVAXavalancheyesyesBerachainBERAberayesyesBinance CoinBNBbnbyesyesBobaBOBAbobayesyesBoba-ethETHboba-ethyesyesChainlinkLINKchainlinkyesyesEclipse-ethETHeclipse-ethyesyesEthereumETHethereumyesyesBase EthereumETHbase-ethyesyesLinea EthereumETHlinea-ethyesyesScroll EthereumETHscroll-ethyesyesFantomFTMfantomyesyesIoTeXIoTeXiotexyesyesNearNEARnearyesyesPolygonMATICmaticyesyesSolanaSOLsolanayesyesUSDC (on Ethereum)USDCusdc-ethyesyesUSDC (on Polygon)USDCusdc-polygonyesyesUSDC (on Solana)USDCusdc-solanayesyes

## [Devnet](#devnet)

On devnet, uploads are paid for with free faucet tokens. Data is deleted after ~60 days.

Token / BlockchainTokenParameter ValueIrys SupportWebIrys SupportAptosAPTaptosyesyesAlgorandALGOalgorandyesnoArbitrumETHarbitrumyesyesAvalanche C-ChainAVAXavalancheyesyesBerachain (Bepolia)BERAberayesyesBinance CoinBNBbnbyesyesChainlinkLINKchainlinkyesyesEthereum (Sepolia)ETHethereumyesyesBase Ethereum (Sepolia)ETHbase-ethyesyesLinea Ethereum (Sepolia)ETHlinea-ethyesyesScroll Ethereum (Sepolia)ETHscroll-ethyesyesIoTeXIoTeXiotexyesyesNearNEARnearyesyesPolygon (Amoy)AMOYmaticyesyesSolanaSOLsolanayesyesUSDC (on Ethereum)USDCusdc-ethyesyesUSDC (on Polygon)USDCusdc-polygonyesyesUSDC (on Solana)USDCusdc-solanayesyesEclipse-eth (eclipse faucet)ETHeclipse-ethyesyes

## [Connecting to Irys](#connecting-to-irys)

The Irys SDK reduces dependency bloat by providing dedicated packages for each token. Your import statements and connection code will differ depending on the token used for payment.

The following code is for using ethereum only, we [also have examples covering all of the tokens we support for payment](/build/d/sdk/setup).

```
import { Uploader } from "@irys/upload";
import { Ethereum } from "@irys/upload-ethereum";

const getIrysUploader = async () => {
  const irysUploader = await Uploader(Ethereum).withWallet(process.env.PRIVATE_KEY);
  return irysUploader;
};

```

---

## 20. Tags

**URL:** https://docs.irys.xyz/build/d/features/tags

# [Metadata Tagging](#metadata-tagging)

Irys supports attaching metadata tags to each transaction.

Tags can be used to:

- Categorize transactions, making it easier to [search for and retrieve relevant information](/build/d/graphql)

- Create [mutable data](/build/d/features/mutability)

- Inform web browsers how to render files (e.g. `Content-Type` = `image/png`)

## [Querying](#querying)

Tags are indexed by gateways and are queryable using [GraphQL](/build/d/graphql).

## [Content-Type](#content-type)

Irys automatically infers and sets the appropriate [`Content-Type`](https://developer.mozilla.org/en-US/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types) tag based on the file extension when uploading files and folders. You can also manually set the `Content-Type` tag, doing so will override the default behavior and apply the value you provide.

```
// Your file
const fileToUpload = "./myImage.png";

// Add a custom Content-Type tag
const tags = [{ name: "Content-Type", value: "image/png" }];

try {
	const response = await irys.uploadFile(fileToUpload, { tags: tags });
	console.log(`File uploaded ==> https://gateway.irys.xyz/${response.id}`);
} catch (e) {
	console.log("Error uploading file ", e);
}

```

You can also add tags via the [CLI's](/build/d/storage-cli/installation) `-t` option, followed by a series of name / value pairs

```
irys upload myImage.png \
  -n devnet \
  -t ethereum \
  -w bf20......c9885307 \
  --tags tagName1 tagValue1 tagName2 tagValue2 \
  --provider-url https://rpc.sepolia.dev

```

## [Additional Uses](#additional-uses)

You can add up to 20 tags to each transaction, enabling the construction of semi-relational models within your data.

A popular practice involves creating an `application-id` tag, this tag helps segregate your uploads from others.

```
// Your file
const fileToUpload = "./myNFT.png";

const tags = [{ name: "application-id", value: "NFTs To The Moon" }];

try {
	const response = await irys.uploadFile(fileToUpload, { tags: tags });
	console.log(`File uploaded ==> https://gateway.irys.xyz/${response.id}`);
} catch (e) {
	console.log("Error uploading file ", e);
}

```

---

## 21. Transaction IDs

**URL:** https://docs.irys.xyz/build/d/features/txids

# [Transaction IDs](#transaction-ids)

Transaction IDs uniquely identify transactions on Irys. When you upload data via a [bundler](/learn/network/bundler), you receive a [receipt](/build/d/features/receipts) containing the transaction ID, this serves as a reference for retrieving or verifying that data.

## [Encoding](#encoding)

Transaction IDs are base58 encoded.

ℹ️
Base58 is a binary-to-text encoding scheme that is commonly used in Bitcoin and Solana. It uses an alphabet of 58 characters, which is the same as the Base64 encoding scheme, but omits the characters `0`, `O`, `I`, and `l` to avoid confusion between similar-looking letters and numbers.

## [Downloading Data with Transaction IDs](#downloading-data-with-transaction-ids)

Use your unique transaction ID to download data from our [gateway](/learn/network/gateway) using a URL in the format

`https://gateway.irys.xyz/:transactionId`

**Example**

`https://gateway.irys.xyz/CO9EpX0lekJEfXUOeXncUmMuG8eEp5WJHXl9U9yZUYA`

---

## 22. General Routes

**URL:** https://docs.irys.xyz/build/d/rest-api/general

# [General API](#general-api)

These routes query the Irys Labs [bundler](/learn/network/bundler) for general status information.

---

## 23. Account Routes

**URL:** https://docs.irys.xyz/build/d/rest-api/account

# [Account API](#account-api)

These routes query the Irys Labs [bundler](/learn/network/bundler) for account details, such as retrieving account balances.

---

## 24. Chunk Routes

**URL:** https://docs.irys.xyz/build/d/rest-api/chunks

# [Chunk API](#chunk-api)

These routes are for posting chunks to the Irys Labs [bundler](/learn/network/bundler) and querying for information about posted chunks.

---

## 25. Price Routes

**URL:** https://docs.irys.xyz/build/d/rest-api/price

# [Price API](#price-api)

This route queries the Irys Labs [bundler](/learn/network/bundler) to determine the cost to upload a set number of bytes.

---

## 26. Transaction Routes

**URL:** https://docs.irys.xyz/build/d/rest-api/transactions

# [Transaction API](#transaction-api)

These routes post new transactions to the Irys Labs [bundler](/learn/network/bundler) and also query the bundler for information about transactions.

---

