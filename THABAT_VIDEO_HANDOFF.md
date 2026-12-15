# Handoff: Thabat Quote Builder onboarding videos

Paste everything below into a new Claude Code session that has **both** repos attached:
`mostafa1231/mostafa_nasser` (OpenMontage, the video toolkit) and `mostafa1231/thabat-quote-builder` (the app).

---

## Goal

Produce two Arabic (RTL) onboarding videos for the Thabat Quote Builder, an internal web app where Thabat Aviation sales agents build branded PDF quotes.

1. **Agent video** (do this first, ~3.5 min, 16:9 MP4 1080p).
2. **Manager/admin video** (~2 min), same look, after the agent video is approved.

The full creative brief (scenes, captions, on-screen text, brand, exact UI terms) is a Claude Doc:
https://claude.ai/artifact/DfdgL3CKTVYQwGHzMDhcjM. Read it first; it is the source of truth for content.

## Decisions already made by the user

- **No voiceover.** Narration is on-screen Arabic captions only. ElevenLabs voice may be added later (the user has an account; ask for the key through the secure credential form, never in chat).
- **Format:** 16:9 only. No 9:16 cut, because the UI is too dense. The WhatsApp scene can show a phone-sized viewport inside the frame.
- **Scene 10 (AI paste) is cut.** The Anthropic key is not live in production.
- **Recommended, waiting for the user's yes:**
  - Composition runtime: **HyperFrames**. It is installed, and HTML/CSS handles Arabic RTL with the Tajawal font. The alternatives are Remotion (needs `npm install` in `remotion-composer/`) and ffmpeg (weak Arabic text; rejected).
  - Music: a calm royalty-free track from **Pixabay Music**, which is configured. The alternative is no music.

## Hard rules

- **Never issue a quote on production** (https://thabat-quote-builder.vercel.app). Every issue consumes a real number that can never be reused, and issued quotes can't be deleted.
- Record only on a **local demo copy** with fake data. No real client data.
- In OpenMontage, follow `AGENT_GUIDE.md`, using pipeline `screen-demo` in `real_capture` mode. Read each stage director in `skills/pipelines/screen-demo/` before that stage, and stop at each human-approval gate.
  - Project id: `thabat-onboarding-agent`, playbook `clean-professional`.
  - Run Python with `PYTHONPATH=.` from the repo root.
  - Run `pip install -r requirements.txt` first (the `websockets` module was missing).

## Local demo environment (in thabat-quote-builder)

```bash
(nohup dockerd > /tmp/dockerd.log 2>&1 &) ; sleep 5
npm ci
npx supabase start        # then write .env.local from `npx supabase status`
npx supabase db reset     # migrations + seed (library, settings, demo users)
npm run seed:images
CHROME_EXECUTABLE_PATH=/opt/pw-browsers/chromium npm run dev
```

**Demo logins** (local only): `agent@thabat.test`, `manager@thabat.test`, `admin@thabat.test`. The password is `ThabatLocal-2026`.

- `.env.local` needs `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL` (the local Postgres from `supabase status`) and `NEXT_PUBLIC_SITE_URL=http://localhost:3000`. Check `.env.example`.
- Numbers on a fresh local DB start at **THB-26-01000**; client numbers start at **THB-C-01240**.
- `tests/e2e/*.mjs` already drive every flow with Playwright: hotel, package, flights, issue, revision -R2, and users. Reuse their selectors for the scripted recordings. Playwright is loaded via `createRequire`; Chromium is at `/opt/pw-browsers/chromium`.
- Record at 1920×1080. Type at a readable pace, and trim or speed up dead time in the edit.

## Brand

- Colours:
  - navy #0b2e40
  - navy-2 #1f4a5f
  - gold #c6a46c
  - gold-soft #e9dcc4
  - ok #2e7d5b
  - bad #b04a3a
- Fonts: Tajawal for Arabic, Arimo for Latin and numbers. All text is RTL.
- Logo: the same Thabat logo used in the PDF. It is in the app's public assets; or ask the user for a high-res file.
- Feel: calm, clear, professional. Gold highlight or zoom on the element being explained.

## Agent video scenes (from the brief doc)

1. Intro
2. Login + «حسابي»
3. Quote list
4. Hotel quote
5. Package
6. Flights
7. «قبل الإصدار» checks + «إصدار PDF», with the THB-26-01000-R2 number breakdown
8. Quote page: download, copy link, WhatsApp, statuses (أُرسل / مؤكد / خسارة)
9. Revisions: تعديل العرض / نسخ كعرض جديد / إعادة إصدار
10. ~~AI paste~~ (cut)
11. Outro

## Deliverables

Write everything to `projects/<id>/renders/` in the OpenMontage repo:

- `final.mp4` (16:9, 1080p)
- an SRT of the on-screen captions
- short per-scene clips (optional)

Send the files to the user when they are done.
