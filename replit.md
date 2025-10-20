# TravelDiary - AI-Powered Travel Photo Journal

## Overview
TravelDiary is a web application that transforms travel photos into beautiful, organized trip diaries. It uses AI to automatically generate captions, maps routes using GPS metadata, and creates engaging travel stories from your journeys.

## Current Features (MVP)
- **Photo Upload**: Drag-and-drop interface for uploading multiple travel photos
- **AI Caption Generation**: OpenAI Vision API analyzes each photo and generates contextual captions
- **Interactive Maps**: Automatic route visualization using GPS EXIF data from photos
- **Trip Organization**: Photos organized by trips with timeline and location views
- **AI Storytelling**: Generates narrative travel stories from photo collections
- **Beautiful UI**: Travel-focused design with smooth animations and responsive layout
- **Dark Mode**: Full theme support with light/dark mode toggle
- **Photo Gallery**: Masonry grid layout with lightbox view

## Tech Stack
- **Frontend**: React, TypeScript, Tailwind CSS, Shadcn UI
- **Backend**: Express.js, Node.js
- **AI**: OpenAI GPT-5 Vision API for image analysis and story generation
- **Maps**: Leaflet.js for interactive route visualization
- **Storage**: In-memory storage (MemStorage)
- **State Management**: TanStack Query (React Query)

## Project Structure
```
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── navbar.tsx - Navigation header with branding
│   │   │   ├── theme-provider.tsx - Dark/light mode context
│   │   │   ├── theme-toggle.tsx - Theme switcher button
│   │   │   └── ui/ - Shadcn UI components
│   │   ├── pages/
│   │   │   ├── home.tsx - Trip gallery homepage
│   │   │   ├── new-trip.tsx - Trip creation with photo upload
│   │   │   ├── trip-detail.tsx - Trip view with map, photos, AI story
│   │   │   └── not-found.tsx - 404 page
│   │   ├── App.tsx - Main app with routes
│   │   └── index.css - Design system tokens
├── server/
│   ├── routes.ts - API endpoints
│   ├── storage.ts - In-memory data storage
│   └── openai.ts - OpenAI integration for AI features
├── shared/
│   └── schema.ts - Shared TypeScript types and schemas
└── design_guidelines.md - Visual design specifications
```

## API Endpoints
- `GET /api/trips` - Get all trips with photo counts and metadata
- `GET /api/trips/:id` - Get single trip with all photos
- `POST /api/trips` - Create new trip with photos (triggers AI processing)
- `POST /api/trips/:id/regenerate-story` - Regenerate AI story for a trip

## Data Models
### Trip
- id, name, description
- coverPhotoId - Featured photo for trip card
- aiStory - AI-generated narrative

### Photo
- id, tripId, filename, url
- caption - AI-generated description
- dateTaken - Unix timestamp from EXIF
- latitude, longitude - GPS coordinates from EXIF
- uploadOrder - For chronological sorting

## AI Features
1. **Caption Generation**: Each photo is analyzed by GPT-5 Vision to generate descriptive, contextual captions
2. **Story Generation**: Collection of photos is processed to create a cohesive travel narrative
3. **Location Recognition**: AI identifies landmarks and locations in photos

## Design Highlights
- **Color Palette**: Deep travel blue primary (#2563EB), warm sunset orange accent
- **Typography**: Inter for UI, Playfair Display for trip titles/stories
- **Interactions**: Subtle hover elevations, smooth transitions
- **Layout**: Masonry photo grids, glass-morphism navbar, gradient overlays on hero images
- **Empty States**: Elegant illustrations and helpful CTAs

## Environment Variables
- `OPENAI_API_KEY` - Required for AI caption and story generation
- `SESSION_SECRET` - Session management (auto-configured)

## Recent Changes
- Initial MVP implementation with complete frontend and backend
- Integrated OpenAI GPT-5 for image analysis and story generation
- Added Leaflet maps for route visualization
- Implemented photo upload with EXIF metadata extraction
- Created responsive design with dark mode support

## User Preferences
- Focus on visual excellence and polished UI
- Travel-centric aesthetic with photo-first layouts
- Smooth, delightful interactions throughout
- Accessible and responsive design
