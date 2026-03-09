# TMC Studio

Post and carousel generator for Islamic content creators.

## Setup

### 1. Environment Variables

Copy `.env.example` to `.env` and fill in your keys:

```
ANTHROPIC_API_KEY=sk-ant-...
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
```

### 2. Deploy to Vercel

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) and import the GitHub repo
3. Add the environment variables in Vercel dashboard → Settings → Environment Variables:
   - `ANTHROPIC_API_KEY`
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
4. Deploy

### 3. Custom Domain

1. In Vercel dashboard → Settings → Domains
2. Add your domain
3. Update your DNS records as instructed by Vercel

### 4. Local Development

```bash
npm install -g vercel
vercel dev
```

## Project Structure

```
├── public/
│   └── index.html          # Frontend (HTML/CSS/JS)
├── api/
│   ├── generate.js          # Serverless: single post generation
│   └── generate-carousel.js # Serverless: carousel generation
├── package.json
├── vercel.json              # Vercel routing config
├── .env.example             # Environment variable template
└── README.md
```
