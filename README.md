# SkinStrict AI

SkinStrict AI is an interactive profile and image-analysis experience that collects a user's name and location, accepts a camera or uploaded image, submits it for AI analysis, and presents demographic attribute rankings.

**Live site:** [SkinStrict AI](https://skinstrict-ai.vercel.app/)

## Project Overview & Screenshot

The guided interface includes profile validation, browser-local profile storage, camera and file-upload flows, animated processing states, and API-driven demographic analysis with race, age, and gender selections.

<img width="1882" height="885" alt="skinstrict" src="https://github.com/user-attachments/assets/ce24d2e7-c517-4f51-b4af-437f49304c73" />

<!-- Screenshot/GIF placeholder: Add an image or GIF here in a future update. -->

## Tech Stack

- **Framework:** Next.js 16
- **Frontend:** React 19, Tailwind CSS 4, GSAP
- **Testing:** Vitest
- **Language:** TypeScript
- **Node.js:** 20.9+ recommended
- **TypeScript version:** 5.9

## Prerequisites

- Node.js 20.9 or newer
- npm
- Access to the configured Skinstric phase-one and phase-two API endpoints

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/lawsonguilbeau/skinstrict-ai.git
   cd skinstrict-ai
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Optionally copy the endpoint overrides:

   ```bash
   cp .env.example .env.local
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open `http://localhost:3000`.

## Available Scripts

```bash
npm run dev
npm run build
npm run start
npm run lint
npm run typecheck
npm run test
```
