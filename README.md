# Videx

Transform videos into structured, interactive how-to guides with AI-powered transcription and smart step extraction.

## Overview

Videx is an intelligent video processing platform that automatically converts video content into scannable, actionable documentation. It extracts key moments, generates transcripts, and creates step-by-step guides complete with screenshots and video clips.

### Key Features

- **Multi-source support** - Process videos from file uploads, YouTube, Loom, S3, or CloudFront
- **AI-powered transcription** - Convert speech to text using OpenAI Whisper or Groq
- **Smart step extraction** - Automatically identify key moments and generate step descriptions
- **Visual documentation** - Extract frames and 6-second video clips at each step
- **Async processing** - Background job processing with webhook notifications
- **Step merging** - Combine consecutive steps into single consolidated steps

## Architecture

The project consists of two main applications:

```
videx/
├── videx-client/    # Next.js 15 frontend
└── videx-server/    # Express.js backend
```

### Tech Stack

| Component | Technologies |
|-----------|-------------|
| Frontend | Next.js 15, React 19, Tailwind CSS, Radix UI, TanStack Query |
| Backend | Express.js, TypeScript, Node.js clustering |
| AI/ML | OpenAI (GPT-4, Whisper), Groq (Llama, Mixtral) |
| Video Processing | FFmpeg, Sharp |
| Database | Supabase (PostgreSQL) |
| Storage | S3, CloudFront |

## Getting Started

### Prerequisites

- Node.js 18+
- FFmpeg installed on your system
- Supabase account
- OpenAI API key and/or Groq API key

### Environment Variables

#### Client (`videx-client/.env.local`)

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
NEXT_PUBLIC_API_URL=http://localhost:3001
```

#### Server (`videx-server/.env`)

```env
PORT=3001
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
OPENAI_API_KEY=your_openai_api_key
GROQ_API_KEY=your_groq_api_key
```

### Installation

1. Clone the repository:
```bash
git clone https://github.com/your-username/videx.git
cd videx
```

2. Install client dependencies:
```bash
cd videx-client
npm install
```

3. Install server dependencies:
```bash
cd ../videx-server
npm install
```

### Running Locally

Start the server:
```bash
cd videx-server
npm run dev
```

Start the client (in a separate terminal):
```bash
cd videx-client
npm run dev
```

The client will be available at `http://localhost:3000` and the server at `http://localhost:3001`.

## API Reference

All endpoints require Bearer token authentication:

```typescript
headers: {
  Authorization: `Bearer ${API_KEY}`
}
```

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/with-file` | Process uploaded video file |
| `POST` | `/api/v1/with-url` | Process single video URL |
| `POST` | `/api/v1/with-multi-urls` | Process multiple video URLs |
| `GET` | `/api/v1/job/:jobId` | Check job status and results |
| `GET` | `/api/v1/get-all-jobs` | List recent jobs |
| `POST` | `/api/v1/merge-steps` | Merge consecutive steps |

### Example: Process a Video URL

```typescript
const response = await fetch('/api/v1/with-url', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${API_KEY}`
  },
  body: JSON.stringify({
    url: 'https://www.youtube.com/watch?v=example',
    preferredNumberOfSteps: 'auto',
    preferredLanguage: 'english',
    preferredTonality: 'professional',
    callbackUrl: 'https://your-domain.com/webhook'
  })
});

const { jobId } = await response.json();
```

### Example: Check Job Status

```typescript
const response = await fetch(`/api/v1/job/${jobId}`, {
  headers: {
    'Authorization': `Bearer ${API_KEY}`
  }
});

const job = await response.json();
// job.status: 'pending' | 'processing' | 'completed' | 'failed'
// job.result: contains steps, transcript, and media paths when completed
```

## Processing Pipeline

1. **Input** - Accept video via upload or URL (YouTube, Loom, S3, CloudFront)
2. **Audio Extraction** - Separate audio track using FFmpeg
3. **Transcription** - Convert speech to text with timestamps
4. **AI Analysis** - Generate step-by-step guide with titles and descriptions
5. **Media Extraction** - Capture frames and video clips at key moments
6. **Output** - Return structured documentation with visual assets

## Configuration

### Video Limits

- Maximum file size: 100MB
- Maximum duration: 30 minutes
- Supported formats: MP4, MOV, MKV, WebM, AVI

### AI Models

- **OpenAI**: GPT-4 for step generation, Whisper for transcription
- **Groq**: Llama 3.2 90B for step generation, Whisper for transcription

## License

MIT
