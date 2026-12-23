# NorthReport

A community safety app for Waterloo, Ontario. Residents report hazards by photo, voice or text, Gemini classifies them, and community leaders spot patterns on a dashboard and map.

Automatic 311 filing is simulated. Nothing is sent to the city.

**Built with:** Next.js, TypeScript, Firebase, Auth0, Gemini, ElevenLabs, Mapbox

## Run it locally

Create `.env.local` with:

```env
AUTH0_DOMAIN=
AUTH0_CLIENT_ID=
AUTH0_CLIENT_SECRET=
AUTH0_SECRET=
APP_BASE_URL=http://localhost:3000
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=
GEMINI_API_KEY=
ELEVENLABS_API_KEY=
ELEVENLABS_VOICE_ID=
NEXT_PUBLIC_MAPBOX_TOKEN=
```

Then:

```bash
npm install
npm run seed
npm run dev
```

## Team

[@muhammadbinuc-cpu](https://github.com/muhammadbinuc-cpu), [@abrj7](https://github.com/abrj7), [@murtadhaaltamimiii-web](https://github.com/murtadhaaltamimiii-web)
