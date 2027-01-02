<p align="center">
  <img src="assets/profile-banner.svg" alt="Gautham R Vanjre — Full Stack AI Engineer. Web applications, voice AI agents, and blockchain." width="100%" />
</p>

<h1 align="center">Gautham R Vanjre</h1>
<h3 align="center">Full Stack AI Engineer</h3>

<p align="center">
  Nearly three years of experience building web applications.<br />
  Now focused on voice AI agents and applications that turn conversations into actions.
</p>

<p align="center">
  <a href="https://gautham-vanjre.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-2563EB?style=flat-square" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/gautham-r-vanjre-72b858228/"><img src="https://img.shields.io/badge/LinkedIn-1E40AF?style=flat-square" alt="LinkedIn" /></a>
  <a href="mailto:vanjregautham@gmail.com"><img src="https://img.shields.io/badge/Email-334155?style=flat-square" alt="Email Gautham" /></a>
  <a href="https://gautham10.hashnode.dev/"><img src="https://img.shields.io/badge/Technical_Writing-334155?style=flat-square" alt="Technical writing on Hashnode" /></a>
</p>

## Current focus

- **Completed:** Doc Care, a voice-powered appointment booking application that connects conversation, tools, and saved bookings.
- **Learning:** AI agents, tool calling, agentic workflows, and Docker.
- **Exploring:** Generative AI applications and blockchain integrations.

## Featured work

### Doc Care · Voice AI appointment agent

A completed patient-facing hackathon project that moves from a spoken request to a saved appointment. Patients find available slots by voice, review the details, and explicitly approve the booking on screen.

- Agora Conversational AI with Murf Falcon text-to-speech.
- Tool calls for doctor lookup, availability, and appointment selection.
- Server-side booking persistence with explicit approval and retry safeguards.

**Built with:** Next.js · TypeScript · Agora · Murf · Supabase Postgres

[Explore Doc Care →](https://github.com/GauthamRVanjre/doctor-appointment-booking)

<sub>Completed hackathon project using fictional appointments; no real clinic calendar integration.</sub>

### Ask PDF · Document Q&A with page citations

Upload text-based PDFs, ask questions across them, and jump directly to the cited page in the built-in viewer.

- PDF.js extracts text in the browser and preserves physical page numbers. Supabase Edge Functions chunk the text, generate Gemini embeddings, and retrieve relevant passages from Postgres with pgvector.
- Gemini answers from the retrieved passages. The backend validates citations against the source text and can ask for clarification or decline when evidence is insufficient.
- A 20-case staging eval suite across three PDFs checks answer grounding, citation accuracy, clarification, and abstention through automated checks and human review.

**Built with:** React · TypeScript · Vite · PDF.js · Supabase Edge Functions · Postgres/pgvector · Gemini

[Source code →](https://github.com/GauthamRVanjre/pdf-chat/tree/development) · [Staging eval report →](https://github.com/GauthamRVanjre/pdf-chat/blob/development/evals/staging-baseline.md) · [Production URL →](https://pdf-chat-taupe.vercel.app/)

<sub>Ask PDF is pending release on the production URL.</sub>

### Paper Companion · AI research paper guides

A reading companion for people working through their first AI papers. The library includes 10 curated guides with plain-English reading cards, worked examples, paper-specific glossaries, and short comprehension quizzes. Each card links back to the relevant section of the original paper.

The static site validates its prepared JSON guides at build time and serves them without live LLM calls.

**Built with:** React · TypeScript · Tailwind CSS · Vite

[Source code →](https://github.com/GauthamRVanjre/research-paper-website) · [Live demo →](https://research-paper-website-theta.vercel.app/)

### DecentraFiverr · Decentralized freelance marketplace

A completed blockchain project connecting a React application with Solidity escrow contracts and IPFS storage. Clients fund jobs in ETH, freelancers submit deliverables, and clients release payment through the contract.

- Wallet connection and contract interactions with RainbowKit, wagmi, and viem.
- Job requirements and deliverables stored through IPFS and Pinata.
- Chainlink ETH/USD price feeds and a Sepolia testnet deployment.

**Built with:** React · TypeScript · Solidity · Tailwind CSS · IPFS · Chainlink

[Explore DecentraFiverr →](https://github.com/GauthamRVanjre/Decentralized-Fiverr)

### Brew Haven · Coffee ordering dApp

A coffee-ordering application on Ethereum Sepolia. Visitors connect a wallet, choose items, and pay with test ETH. Each purchase records the buyer, items, amount, and timestamp on-chain.

- Menu and shopping cart connected to a Solidity smart contract.
- Wallet connection with RainbowKit and contract interactions through wagmi and viem.
- A Sippers page displaying purchase history read from the contract.

**Built with:** React · TypeScript · Solidity · Hardhat · RainbowKit · wagmi · viem

[Explore Brew Haven →](https://github.com/GauthamRVanjre/Coffee-dapp) · [Demo →](https://coffee-dapp-ten.vercel.app/)

<sub>Ethereum Sepolia testnet demonstration; uses test ETH.</sub>

## More recent projects

| Project | What I built | Stack |
| :--- | :--- | :--- |
| [**AI Thumbnail Generator**](https://github.com/GauthamRVanjre/Thumbnail-generator) | A Python backend for concurrent thumbnail generation in multiple styles, with job status tracking and image uploads. | Python · OpenAI · SQLModel · ImageKit |

## Technologies

<p>
  <img src="https://img.shields.io/badge/TypeScript-1E40AF?style=flat-square" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-1E40AF?style=flat-square" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-0F172A?style=flat-square" alt="Next.js" />
  <img src="https://img.shields.io/badge/Node.js-334155?style=flat-square" alt="Node.js" />
  <img src="https://img.shields.io/badge/Python-334155?style=flat-square" alt="Python" />
  <img src="https://img.shields.io/badge/Solidity-334155?style=flat-square" alt="Solidity" />
</p>

| Area | Technologies |
| :--- | :--- |
| Web & mobile | React, Next.js, React Native, TypeScript, Tailwind CSS |
| Backend & data | Node.js, Express, Python, Prisma, MongoDB, Supabase, SQLite |
| AI applications | Agora Conversational AI, Murf, Gemini, Inngest AgentKit, OpenAI, Hugging Face |
| Blockchain | Solidity, wagmi, viem, RainbowKit, IPFS, Chainlink |

## Earlier work

- [**The Crown Society**](https://github.com/GauthamRVanjre/crown-app) — A freelance client application with authentication, search, and customer data management.
- [**AI NFT Minting Dapp**](https://github.com/GauthamRVanjre/AI-NFT-Minting-dapp) — Generate images from prompts and mint them as NFTs.

## GitHub activity

<p align="center">
  <a href="https://github.com/GauthamRVanjre">
    <img src="https://github-readme-stats.vercel.app/api?username=GauthamRVanjre&amp;show_icons=true&amp;hide_border=true&amp;bg_color=0F172A&amp;title_color=93C5FD&amp;icon_color=60A5FA&amp;text_color=CBD5E1" alt="Gautham's GitHub statistics" width="495" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/GauthamRVanjre">
    <img src="https://streak-stats.demolab.com/?user=GauthamRVanjre&amp;hide_border=true&amp;background=0F172A&amp;ring=60A5FA&amp;fire=60A5FA&amp;currStreakNum=F8FAFC&amp;sideNums=F8FAFC&amp;currStreakLabel=93C5FD&amp;sideLabels=CBD5E1&amp;dates=94A3B8" alt="Total contributions, current contribution streak, and longest streak" width="495" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/GauthamRVanjre">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=GauthamRVanjre&amp;layout=compact&amp;hide_border=true&amp;bg_color=0F172A&amp;title_color=93C5FD&amp;text_color=CBD5E1" alt="Most used languages across Gautham's GitHub repositories" width="400" />
  </a>
</p>

## Connect

Interested in full-stack applications, voice AI, or blockchain? Reach me at [vanjregautham@gmail.com](mailto:vanjregautham@gmail.com).

[Portfolio](https://gautham-vanjre.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/gautham-r-vanjre-72b858228/) · [Hashnode](https://gautham10.hashnode.dev/)
