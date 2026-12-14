# English Voice Assistant for Kids

An interactive, voice-based English learning assistant for children. Kids speak, the app transcribes their speech, gives friendly feedback with GPT-4o, and answers back in a natural voice with ElevenLabs.

## How It Works

1. The child records their voice with the record button
2. Speech is transcribed to text with OpenAI Whisper
3. GPT-4o returns child-friendly feedback and a reply; any text can also be translated to English
4. The reply is read aloud with ElevenLabs text-to-speech
5. Each conversation and its feedback is saved to the user's history

## Features

- Speech-to-text and text-to-speech conversation loop
- Child-friendly feedback from GPT-4o
- Translation to English
- User accounts with NextAuth (register / login, hashed passwords with bcrypt)
- Speech history stored in MongoDB via Prisma

## Tech Stack

Next.js 15 · React · Tailwind CSS · NextAuth · Prisma · MongoDB · OpenAI API · ElevenLabs API

## API Routes

| Route | Purpose |
|---|---|
| `/api/transcribe` | Speech → text |
| `/api/getChatGPTFeedBack` | Feedback and reply from GPT-4o |
| `/api/translateToEnglish` | Translate text to English |
| `/api/elevenlabs` | Text → speech |
| `/api/saveSpeech` | Save a conversation |
| `/api/register`, `/api/auth/*` | Authentication |

## Getting Started

```bash
git clone https://github.com/Muhammedersln/english-voice-assistant-React.git
cd english-voice-assistant-React
npm install
```

Create a `.env` file:

```
DATABASE_URL=your_mongodb_url
OPENAI_API_KEY=your_key
ELEVENLABS_API_KEY=your_key
NEXTAUTH_SECRET=your_secret
```

```bash
npm run dev
```
