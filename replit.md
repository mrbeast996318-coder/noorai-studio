# AI Studio — Pakistan Eid Content Creator

AI Studio is a viral content creation app for Pakistani users — generates Eid posters, captions, thumbnails, DPs, and invitation cards using AI.

## Run & Operate

- `pnpm --filter @workspace/ai-studio run dev` — run the Expo mobile app
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- Required env: `OPENAI_API_KEY` — OpenAI key for AI generation features

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Mobile: Expo (React Native) with expo-router
- API: Express 5
- AI: OpenAI GPT for captions/invitations, DALL-E for images
- Persistence: AsyncStorage (local), no database needed
- Build: esbuild (CJS bundle for server)

## Where things live

- `artifacts/ai-studio/` — Expo mobile app
  - `app/(tabs)/` — Tab screens (Home, Templates, History, Premium)
  - `app/poster.tsx` — AI Poster Generator
  - `app/caption.tsx` — AI Caption Generator
  - `app/thumbnail.tsx` — AI Thumbnail Maker
  - `app/dp.tsx` — AI DP Maker
  - `app/invitation.tsx` — AI Invitation Card
  - `context/AppContext.tsx` — App state, history, templates
  - `constants/colors.ts` — Islamic luxury green/gold theme
- `artifacts/api-server/src/routes/ai.ts` — AI API routes

## Architecture decisions

- Frontend-only persistence with AsyncStorage — no database needed for v1
- Backend proxies all OpenAI calls — API key stays server-side
- Graceful fallback when API key is not configured (returns sample content)
- Islamic luxury theme: deep green (#050E05) + gold (#D4AF37) palette
- All 6 AI tools accessible from Home tab with direct deep-linking from templates

## Product

- AI Poster Generator: Eid Mubarak, Bakra Sale, Islamic quotes, business banners, WhatsApp status
- AI Caption Generator: Urdu, Roman Urdu, English captions + viral hashtags
- AI Thumbnail Maker: YouTube, TikTok, Facebook Reel covers
- AI DP Maker: Profile picture frames with Eid/Islamic themes
- AI Invitation Card: Eid dawat, wedding, aqeeqa, birthday cards
- 12 built-in trending templates for Pakistani audience
- History tab saves all generated content locally
- Premium tab with subscription plans + watch-ad-for-HD flow

## User preferences

- Target audience: Pakistani mobile users (Android)
- Language support: Urdu, Roman Urdu, English, Mixed
- Theme: Green Islamic luxury with gold accents — no purple gradients
- Framework: React Native (Expo), not Flutter

## Gotchas

- Set OPENAI_API_KEY in Replit Secrets for AI to work — without it, app uses built-in fallback responses
- App is dark-mode only (userInterfaceStyle: "dark" in app.json)
- Expo Go QR code available in the URL bar for physical device testing
- Tab bar uses blur on iOS, solid color on Android/Web

## Pointers

- See the `pnpm-workspace` skill for workspace structure
- AI routes live in `artifacts/api-server/src/routes/ai.ts`
- Templates defined in `artifacts/ai-studio/context/AppContext.tsx`
