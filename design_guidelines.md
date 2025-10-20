# Travel Photo Diary App - Design Guidelines

## Design Approach
**Reference-Based Approach** inspired by Instagram's photo-first layouts, Airbnb's travel-centric design, and Google Photos' organizational clarity. This experience-focused app prioritizes visual storytelling and emotional engagement through travel memories.

## Core Design Elements

### A. Color Palette

**Light Mode:**
- Primary: 215 75% 45% (Deep travel blue - trust and adventure)
- Secondary: 25 85% 55% (Warm sunset orange - wanderlust)
- Background: 0 0% 98% (Soft white)
- Surface: 0 0% 100% (Pure white cards)
- Text Primary: 220 20% 15%
- Text Secondary: 220 15% 45%

**Dark Mode:**
- Primary: 215 70% 55%
- Secondary: 25 80% 60%
- Background: 220 20% 8%
- Surface: 220 18% 12%
- Text Primary: 0 0% 95%
- Text Secondary: 0 0% 70%

### B. Typography
- **Primary Font:** Inter (Google Fonts) - clean, modern sans-serif for UI
- **Display Font:** Playfair Display (Google Fonts) - elegant serif for trip titles and storytelling
- **Sizes:** text-sm (12px), text-base (14px), text-lg (16px), text-xl (20px), text-2xl (24px), text-4xl (36px), text-5xl (48px)

### C. Layout System
**Spacing Units:** Consistently use Tailwind units of 2, 4, 6, 8, 12, 16, 20, 24, 32 (p-2, m-4, gap-6, etc.)
**Containers:** max-w-7xl for full layouts, max-w-4xl for content, max-w-prose for text

### D. Component Library

**Navigation:**
- Fixed top navbar with glass-morphism effect (backdrop-blur-lg bg-white/80 dark:bg-slate-900/80)
- Logo + "Upload Photos" primary CTA + user avatar
- Clean, minimal design keeping focus on content

**Photo Upload Zone:**
- Large drag-and-drop area with dashed border and upload icon
- Multi-file selection support
- Preview thumbnails in masonry grid after selection
- Progress indicators during upload and AI processing

**Trip Cards (Home/Dashboard):**
- Large rectangular cards with hero image from trip
- Overlay gradient at bottom for trip title and metadata
- Display: trip name, date range, location count, photo count
- Hover: subtle scale transform and shadow increase

**Photo Gallery:**
- Masonry grid layout (2-3 columns responsive) like Pinterest
- Each photo shows thumbnail with AI caption on hover overlay
- Click to open full-screen lightbox with map marker and full caption

**Interactive Map:**
- Full-width map section using Leaflet or Mapbox
- Custom photo markers at each GPS location
- Route line connecting photos chronologically in accent color
- Click marker to preview photo and caption
- Zoom controls and layer toggle (satellite/street view)

**Timeline View:**
- Vertical timeline with date markers on left
- Photos grouped by day on right
- Connecting line visualization showing journey progression

**AI Story Section:**
- Dedicated card with serif typography for AI-generated narrative
- Background with subtle texture or travel-themed pattern
- "Regenerate Story" button for alternative narratives

**Trip Detail Page Layout:**
1. Hero: Large cover image from trip (h-96) with title overlay
2. Stats Bar: Duration, countries/cities, photos, distance (if available)
3. Two-Column: Left (60%) = Interactive map, Right (40%) = Photo scroll
4. AI Story: Full-width section with generous padding and elegant typography
5. Photo Grid: Masonry layout with all trip photos

### E. Visual Effects
- **Photo Transitions:** Subtle fade-in on scroll using Intersection Observer
- **Card Interactions:** Gentle hover lift (translate-y-1) with shadow enhancement
- **Map Animations:** Smooth zoom and pan, route drawing animation on page load
- **Loading States:** Skeleton screens for photo grids, shimmer effect during AI processing

## Images

**Hero Section (Homepage):**
Large hero image (h-screen) showcasing travel photography - dramatic landscape or iconic travel moment. Overlay with centered heading "Your Journeys, Beautifully Told" and upload CTA button with backdrop blur.

**Trip Cards:**
Each card uses the most visually striking photo from that trip as background with dark overlay gradient.

**Empty States:**
Illustrative graphics for "No trips yet" - compass icon or airplane trail illustration.

**Map Markers:**
Small circular photo thumbnails as custom map pins instead of standard markers.

## Key Interactions
- Smooth scroll behavior throughout
- Photo lightbox with keyboard navigation (arrow keys, ESC to close)
- Infinite scroll for photo grids on long trips
- Pull-to-refresh on mobile for trip list
- Swipe gestures for photo navigation in mobile view