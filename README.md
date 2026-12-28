# Rastro: Astro Research Companion

A web app for astrophysics research. Search arXiv and NASA ADS from one place, group papers into research spaces, read and annotate PDFs, and get short AI summaries of abstracts.

Built with **Next.js 15**, **TypeScript**, **Supabase** (Postgres, Auth, Storage) and **Google OAuth**, and deployed on **Vercel**.

![A research space with two brown dwarf papers and the paper details panel open](docs/screenshots/research-space.webp)

## A quick tour

### 1. Sign in with Google

Google OAuth, handled by Supabase Auth.

![Login page with a Continue with Google button](docs/screenshots/login.webp)

### 2. Search for papers

Choose the sources (arXiv, ADS or both) and how many results you want.

![Search box with source and result count menus open](docs/screenshots/search.webp)

### 3. Review the results

Each result shows its authors, abstract, year and citation count. LaTeX in abstracts is rendered with KaTeX.

![Search results showing five papers](docs/screenshots/search-results.webp)

### 4. Save papers to a research space

Select the papers you want, then create a new space or add them to an existing one.

![Two papers selected, with buttons to create a space or add to an existing one](docs/screenshots/select-papers.webp)

### 5. Read the PDF

Open papers without leaving the app, and add sticky notes and text annotations.

![An arXiv paper open in the PDF viewer](docs/screenshots/pdf-viewer.webp)

## Skills demonstrated

### Google OAuth

- Sign-in with Google through Supabase Auth, using the OAuth authorization code flow
- A [callback route](app/auth/callback/route.ts) that exchanges the code for a session stored in cookies, with an error page for failed sign-ins
- An [auth gate](components/AuthGate.tsx) that listens for session changes and sends signed-out users to the login page
- Redirect URLs set up for both local development and production

### Supabase and PostgreSQL

- A relational schema managed with [SQL migrations](supabase/migrations)
- **Row Level Security** on every table, so users can only access their own research spaces, papers and notes
- A shared cache of AI summaries, so the same paper isn't summarized twice
- Storage for PDFs, organized by user
- `pgvector` embeddings with an HNSW index and a SQL similarity search function

### Full-stack development

- **API integration:** arXiv, NASA ADS, Semantic Scholar (citation counts) and OpenAI
- **Backend:** Next.js route handlers, with Zod validation on search requests
- **Frontend:** React 19, TanStack Query and Tailwind CSS, with grid and canvas views of each space
- **Deployment:** production builds on Vercel, with environment variables kept out of the repo

## How it fits together

```mermaid
flowchart LR
    U[Browser] -->|Sign in| A[Supabase Auth]
    A <-->|OAuth| G[Google]
    U -->|Research spaces| D[(Supabase Postgres<br/>Row Level Security)]
    U --> N[Next.js API routes]
    N --> S[arXiv, ADS,<br/>Semantic Scholar]
    N --> O[OpenAI]
    N -->|Summary cache| D
```

## Run it locally

You'll need Node.js 20 or later, [pnpm](https://pnpm.io), a [Supabase](https://supabase.com) project, a Google OAuth client and an OpenAI API key. An [ADS API token](https://ui.adsabs.harvard.edu/user/settings/token) is only needed for ADS search.

1. **Clone and install**

   ```bash
   git clone https://github.com/mariofabelo/astro-companion.git
   cd astro-companion
   pnpm install
   ```

2. **Create a `.env.local` file**

   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
   OPENAI_API_KEY=your_openai_key
   ADS_API_TOKEN=your_ads_token
   ```

3. **Set up the database**

   Run the files in [`supabase/migrations`](supabase/migrations) in order in the Supabase SQL editor. To store PDFs from ADS links, also create a private storage bucket named `pdfs`, with policies that let users read and write their own folder.

4. **Set up Google sign-in**

   - In Google Cloud, create an OAuth client and add `https://your-project.supabase.co/auth/v1/callback` as an authorized redirect URI.
   - In Supabase, enable the Google provider under **Authentication** and enter the client ID and secret.
   - In Supabase's **URL Configuration**, add `http://localhost:3000/**` to the redirect URLs. For a deployed site, add its address too and set it as the Site URL.

5. **Start the app**

   ```bash
   pnpm dev
   ```

   Then open [http://localhost:3000](http://localhost:3000).

## In progress

- **Chat with papers:** the PDF parsing, embedding and vector search routes are written, but aren't connected to the main interface yet.
- **Notes editor:** the rich text editor works, but notes aren't saved yet.
