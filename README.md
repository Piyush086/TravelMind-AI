# TravelMind AI — Sysquare assessment
React/Vite client, Express API, MongoDB Atlas and an OpenAI-compatible LLM. The model selects relevant FAQ IDs by meaning, then synthesizes an answer using the selected answers. The catalog is fetched anew on every request, so admin edits are immediately available. This is LLM-based retrieval, not vector embeddings. The 100 initial entries are general editorial guidance, not live travel data. No booking or live search is implemented. Age analytics count questions, not unique people. Most retrieved questions counts FAQ references, not exact user queries. Chat turns are independent.

## Local setup (Node 20+)
1. Create a MongoDB Atlas database user and cluster. Configure network access for your machine. Copy its connection URI, including database name `travelmind` and URL-encoded password.
2. Obtain a funded API key from an OpenAI-compatible provider supporting JSON object responses. ChatGPT subscription does not include API credits.
3. In `server`, copy `.env.example` to `.env`, set URI, API key, strong random JWT secret and private admin invite code. Set model and base URL if using another provider. Run `npm install` then `npm start`. Initial startup seeds 100 FAQs once.
4. In a second terminal, enter `client`, copy `.env.example` to `.env`, run `npm install` then `npm run dev`.
5. Open http://localhost:5173 and http://localhost:5173/admin. Create admin account using private invite code.

## Deploy
Push this directory to your own GitHub repository (never commit .env). On Render create a Node web service from the repo, root directory `server`, build command `npm install`, start command `npm start`. Set all server environment variables except PORT (Render supplies it). Allow the service's outbound network access in Atlas. Check the service URL plus `/health` returns ok.
On Vercel import the same repo, root directory `client`, framework Vite, build `npm run build`, output `dist`. Set `VITE_API_URL` to the Render HTTPS origin (no trailing slash). Deploy. Set Render `CLIENT_ORIGIN` to the exact Vercel HTTPS origin and redeploy backend. Agent URL is the Vercel root; admin URL is the same origin plus `/admin`. Both are separately accessible routes. Verify direct navigation and refresh.
Create a dedicated reviewer admin account and share credentials privately, not API keys or signup code. Keep usage limits on your provider and remove test data/credentials when appropriate.

## Acceptance tests (perform before submission)
- Health endpoint works; initial admin knowledge count is 100.
- Ask: Plan a budget-friendly three-day Jaipur trip with accommodation. Verify combined answer and relevant sources.
- Ask: What is the live room availability at an unnamed hotel tonight? Verify uncertainty rather than invented availability.
- Admin: add `What is the TravelMind demo shuttle code?` with answer `The fictional demo shuttle code is TM-482.` Ask agent the question; verify answer and count 101. Edit to TM-483, verify, then delete and verify count 100.
- Select age 18–24 and ask a question. Refresh admin; verify age count, topics and logs.
- Verify incorrect login rejected, sign-out works, and unauthenticated `/api/faqs` returns 401.
- Test mobile layout and both deployed URLs in an incognito browser.

## Recording outline
Show agent URL, select age, ask combined travel question, show sources and unknown handling. Open admin URL, sign in, show statistics and knowledge list, add a demo question, return to agent and ask it, then show updated count. Do not expose secrets. Share complete AI conversation from the beginning as requested, after checking it contains no credentials.

## Limitations
No live travel data, no booking actions, no conversational memory across requests. Full catalog sent to LLM for selection; suitable for small knowledge bases, not unlimited scale. Public chat is rate-limited but production use needs stronger abuse controls, privacy retention and monitoring. Deployment and external API/database integration must be verified with actual credentials.
