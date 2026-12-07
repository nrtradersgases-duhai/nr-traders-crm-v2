# N R Traders CRM

Industrial Gas & Hardware Delivery CRM  
**Next.js + Expo + Supabase** (Free tier)

## One-Click Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/nrtradersgases-duhai/nr-traders-crm-v2)

### After deploy:
1. Create free Supabase project → [supabase.com](https://supabase.com)
2. In Supabase SQL Editor, run the migration from `supabase/migrations/`
3. In Vercel project settings → Environment Variables, add:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
4. Redeploy

You will get a live public link like `https://your-app.vercel.app`

## Local
```bash
pnpm install
supabase start
supabase db reset
pnpm dev
```
