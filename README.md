# KHORAM TV AI CHAT

Android-first, iOS-ready AI chat application built with React + TypeScript + Capacitor and the Glisse Liquid Glass component library.

## Architecture

The supplied Glisse skill documentation is included under `docs/glisse-skill/`. The project installs Glisse from npm; the archive contains the usage documentation, not a copy of Glisse package internals.


- **Mobile UI:** React 19, Vite, TypeScript, Glisse, responsive CSS.
- **Native shell:** Capacitor 8 for Android and iOS. Glisse is a React web component library, not a React Native widget library, so Capacitor hosts the original Glisse UI in a native WebView.
- **Local history:** IndexedDB via LocalForage. Conversations, image attachments, theme and language preferences remain on the device.
- **Chat:** streaming Gemini REST `streamGenerateContent?alt=sse` through a Cloudflare Worker. Gemini credentials stay in Worker secrets.
- **Images:** non-English prompts are translated by Gemini, then sent to Cloudflare Workers AI FLUX.1 Schnell. The generated base64 image is rendered inline.
- **Key rotation:** the Worker rotates through configured Gemini keys, cools down keys returning 429/403/quota errors, and stores the active index and cooldown timestamps in Cloudflare KV.

The UI starts in Persian and dark mode. The interface language can be switched to English; individual messages use automatic Persian/Arabic RTL versus English LTR direction detection.

## Important security notice

Credentials pasted into a chat, source file, screenshot, issue tracker or APK must be considered exposed. **Revoke the Gemini keys and Cloudflare token that were pasted into the request, then create replacements.** This project intentionally does not copy those values into source code, `.env`, or the Android app.

A mobile APK is extractable. Do not put Gemini API keys or Cloudflare API tokens in a client-side `config.js`, `.env` value compiled by Vite, or any bundled asset. The Worker is the only component that receives those provider secrets. The mobile app only receives `VITE_API_BASE_URL`.

The Worker is a backend reference implementation, not a complete public multi-tenant identity system. Before exposing it to the public internet, add user authentication, request quotas/rate limits, abuse monitoring, and an allowlist for the app's production origins. Do not rely on CORS as authentication.

## Prerequisites

- Node.js 22 or later
- npm
- Android Studio with an Android SDK installed
- A Cloudflare account with Workers, Workers AI, and KV enabled
- A Gemini API project with access to `gemini-3.5-flash-lite`

## 1. Configure and run the Cloudflare Worker

From the project directory:

```bash
cd worker
npm install
npx wrangler login
```

Create a KV namespace and copy the returned namespace ID into `worker/wrangler.toml`:

```bash
npx wrangler kv namespace create khoram-tv-ai-key-state
npx wrangler kv namespace create khoram-tv-ai-key-state-preview --preview
```

Set the namespace `id` and `preview_id` values in `wrangler.toml`. Then add **freshly generated** provider credentials as Worker secrets:

```bash
npx wrangler secret put GEMINI_API_KEYS
npx wrangler secret put CLOUDFLARE_API_TOKEN
npx wrangler secret put CLOUDFLARE_ACCOUNT_ID
```

For `GEMINI_API_KEYS`, paste a JSON array, for example:

```json
["NEW_GEMINI_KEY_ONE", "NEW_GEMINI_KEY_TWO"]
```

The Cloudflare token must include the `Workers AI - Read` and `Workers AI - Edit` permissions required by the Execute AI model REST endpoint. The account ID is not a secret, but it is configured as a Worker secret here for simpler environment handling.

For local development, copy `worker/.dev.vars.example` to `worker/.dev.vars`, replace the placeholders, and run:

```bash
npx wrangler dev
```

Do not commit `.dev.vars`.

Deploy the Worker:

```bash
npx wrangler deploy
```

Note the deployed Worker URL, such as `https://khoram-tv-ai-chat-api.<your-subdomain>.workers.dev`.

### Gemini key-rotation note

Google documents Gemini rate limits as **per project, not per API key**. Multiple keys belonging to the same Google Cloud project share that project's limits, so rotating keys from one project does not bypass a project quota. Rotation is still useful for independently scoped projects, revoked/invalid keys, or different permission failures. Check the live quota on Google AI Studio before adding extra keys.

## 2. Configure and run the app

From the project root:

```bash
npm install
cp .env.example .env.local
```

Edit `.env.local` and set your Worker URL:

```env
VITE_API_BASE_URL=https://YOUR-WORKER.workers.dev
```

Run the web development app:

```bash
npm run dev
```

The local Vite server prints its address (normally `http://localhost:5173`). For an Android emulator or physical device, the configured API URL must be reachable from the device. Do not use `localhost` for a Worker running on your development computer from a physical phone; use your computer's LAN IP and make sure the Worker dev server listens on `0.0.0.0`, or deploy the Worker and use its HTTPS URL.


## Build an Android APK using GitHub Actions (no Windows/PC required)

The repository includes `.github/workflows/android-apk.yml`. From the GitHub mobile app or browser:

1. Create a **private** GitHub repository.
2. Upload the contents of this project ZIP to the repository (upload the files inside `khoram-tv-ai-chat`, not the enclosing folder). Make sure the `.github/workflows/android-apk.yml` file is included.
3. Open **Settings → Secrets and variables → Actions → New repository secret**. Add `VITE_API_BASE_URL` with the HTTPS URL of your deployed Cloudflare Worker. Do not add Gemini or Cloudflare provider keys to GitHub; keep those as Cloudflare Worker secrets.
4. Open the repository's **Actions** tab, choose **Build Android APK**, press **Run workflow**, and wait for the run to finish.
5. Open the successful workflow run, scroll to **Artifacts**, and download `khoram-tv-ai-chat-debug-apk`. Extract it on Android and install `app-debug.apk`.

This workflow creates a **debug APK for personal testing**, not a signed Play Store release. GitHub Actions builds it in the cloud, so a Windows computer is not needed. The first build may take several minutes.

If the Worker has not been deployed yet, the app can build but chat/image requests will not work until `VITE_API_BASE_URL` points to a reachable Worker URL.

## 3. Add Android and run on a device

The first time only:

```bash
npx cap add android
```

Build the web bundle and sync it into the native Android project:

```bash
npm run build
npx cap sync android
```

Open Android Studio:

```bash
npx cap open android
```

Select a device or emulator and press **Run**. You can also use:

```bash
npx cap run android
```

Whenever you change app code, run `npm run build && npx cap sync android` before rebuilding the native app.

## 4. Build a signed release APK

In Android Studio:

1. Open the `android/` project.
2. Select **Build → Generate Signed Bundle / APK…**.
3. Choose **APK** (or Android App Bundle for Play Store delivery).
4. Create or select your release keystore. Keep the keystore and passwords private and back them up securely.
5. Choose the `release` build variant and complete the signing wizard.

The command-line release build is:

```bash
cd android
./gradlew assembleRelease
```

On Windows PowerShell:

```powershell
cd android
.\gradlew.bat assembleRelease
```

The unsigned/signed output location depends on your signing configuration; the usual output directory is:

```text
android/app/build/outputs/apk/release/
```

Configure release signing in Android Studio or in the Android Gradle signing config. Never commit keystore files or passwords.

## 5. iOS build (optional)

On macOS with Xcode installed:

```bash
npm install @capacitor/ios
npx cap add ios
npm run build
npx cap sync ios
npx cap open ios
```

## Features implemented

- Animated branded splash screen and Glisse liquid-glass controls/surfaces.
- Dark mode default and light mode toggle.
- Persian/English UI; per-message direction detection.
- Conversation drawer with new chat, local history, title generation, rename, delete and search.
- Streaming Gemini responses, typing state, stop and regenerate.
- Copy/share actions, Markdown/GFM, syntax-highlighted code blocks with copy.
- Optional image attachment, encoded as Gemini `inlineData`.
- Image generation button and `/image <prompt>` command; Gemini translation for non-Latin prompts; inline FLUX result with Save and Share.
- Settings for theme, language, model status, clear history and about.
- Request cancellation, timeouts, friendly offline states and API error handling.

## Configuration

Client-safe configuration is in `src/config.ts` (Worker base URL, persona and request limits). The single Gemini model identifier is in `worker/src/config.ts` as `GEMINI_MODEL`. Provider credentials are configured only as Cloudflare Worker secrets.

## Notes on free-tier use and privacy

The app pins `gemini-3.5-flash-lite`, which Google's current model page lists as a stable multimodal model with free-tier input/output pricing. Free-tier usage is subject to project-specific limits and Google's current terms; Google's pricing page notes that content submitted on the Free Tier may be used to improve its products. The app includes this reminder in Settings. Do not send sensitive or confidential content using a free-tier project.

The FLUX.1 Schnell model is run through Cloudflare Workers AI. Image generation can have separate account-level availability, throughput, and billing requirements; verify your Cloudflare account's current Workers AI access before deployment.
