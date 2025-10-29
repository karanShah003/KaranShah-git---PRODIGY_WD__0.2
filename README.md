# KaranShah-git / PRODIGY_WD__0.2

⏱️ Smart Stopwatch Web Application
Overview
A modern, responsive stopwatch web app built with React and TypeScript for my Prodigy internship. 
Features a striking glassmorphism design, accurate lap recording, and a fluid user interface optimized for all devices.

🛠 Tech Stack
React 18.3.1 — UI library.
TypeScript 5.5.3 — Type safety
Vite 5.4.2 — Lightning-fast dev server
Tailwind CSS 3.4.1 — Utility-first styling
Lucide React 0.344.0 — Icon set (Play, Pause, Reset, Clock)
PostCSS / Autoprefixer — Modern CSS processing
@supabase/supabase-js — Backend-ready (future use)

⚙️ Scripts.
text
npm run dev        # Start development server
npm run build      # Production build
npm run preview    # Preview production build
npm run lint       # Run ESLint checks
npm run typecheck  # Verify types, no emit.

📁 Project Structure

text
src/
├── App.tsx         # Main stopwatch component
├── main.tsx        # React entry point
├── index.css       # Tailwind CSS imports
└── vite-env.d.ts   # Vite type definitions
🌟 Features

Start / Pause: Toggle timer with clear visual feedback.
Reset: Instantly clear timer & lap history.
Lap Recording: Capture lap times while running; lap history is scrollable and shows detailed difference, order, and elapsed time.
Time Display: MM:SS.CS with 10ms precision.
Dark gradient background & glassmorphism appearance.
Colorful, animated buttons and smooth transitions.
Responsive UI for all devices.

🔐 Code Quality
TypeScript strict mode enabled for robust type safety.
ESLint and React Hooks rules for maintainable code.
State and refs are properly cleaned-up and type-checked.
Designed with React StrictMode for development reliability.

🎨 Design Focus
Sleek dark theme with gradients ([slate-900]).
Glassmorphism (blurred, semi-transparent panels).<img width="891" height="848" alt="Screenshot 2025-10-27 212911" src="https://github.com/user-attachments/assets/bf59760f-029a-47b1-a1b0-3a472ff732e5" />
<img width="997" height="694" alt="Screenshot 2025-10-27 212858" src="https://github.com/user-attachments/assets/898df592-ea3e-4ac4-af5b-420bbe2c29e7" />
<img width="818" height="804" alt="Screenshot 2025-10-27 212839" src="https://github.com/user-attachments/assets/6d9f5052-d35c-4be8-bf27-bb20e5ec05c3" />


https://github.com/user-attachments/assets/53adfbca-6fe8-418c-a699-6a0de8b35778


Animated color-coded buttons (green, orange, cyan).

Monospace font for precise time display.

Responsive layout to look sharp everywhere.
