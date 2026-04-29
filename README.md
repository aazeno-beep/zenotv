# Marketing Site with AI Assistant

An interactive marketing site featuring an AI-powered product assistant. Built with TanStack Start and deployed on Netlify.

## Tech Stack

- **Framework:** TanStack Start (React 19, TanStack Router v1)
- **Build:** Vite 7
- **Styling:** Tailwind CSS 4
- **AI:** TanStack AI with multi-provider support (Anthropic, OpenAI, Gemini, Ollama)
- **Language:** TypeScript 5.7 (strict mode)
- **Deployment:** Netlify

## Getting Started

### Prerequisites

- Node.js v22+
- A package manager (`npm`, `pnpm`, or `yarn`)

### Install dependencies

```bash
npm install
```

### Environment Variables

Create a `.env` file at the project root. Provide at least one AI provider key:

```
ANTHROPIC_API_KEY=your_key_here
# or
OPENAI_API_KEY=your_key_here
# or
GEMINI_API_KEY=your_key_here
# or
OLLAMA_BASE_URL=http://localhost:11434
```

### Run locally

```bash
npm run dev
```

The app will be available at [http://localhost:3000](http://localhost:3000) (or port 8888 via the Netlify CLI).

### Build for production

```bash
npm run build
```

## Deployment

This project is configured for deployment on Netlify. The `netlify.toml` file defines the build command and publish directory. Push to your connected Git repository to trigger an automatic deploy.

Live site: **https://vocal-quokka-2ad640.netlify.app**
