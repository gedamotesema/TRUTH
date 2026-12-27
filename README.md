# TRUTH

An interactive, state-driven narrative web experience built with **Next.js 16**, **React 19**, **XState v5**, **Zustand**, **Framer Motion**, and **Tailwind CSS v4**.

## Highlights

- **State-Machine Narrative Flow:** Uses XState v5 (`@xstate/react`) to coordinate story states, scenes, and transitions reliably.
- **Interactive UI & Motion:** Built with Framer Motion animations, a dedicated navigation menu, and contextual glossary tooltips (`GlossaryTooltip.tsx`).
- **Immersive Audio & Visuals:** Synchronized ambient audio playback (`AudioController.tsx`) paired with atmospheric scene artwork in `public/assets/`.
- **Clean Architecture:** Modular component structure with typed React 19 components and Tailwind CSS v4 styling.

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **State Management:** XState v5, Zustand
- **Styling & Motion:** Tailwind CSS v4, Framer Motion, Lucide Icons
- **HTTP:** Axios

## Project Structure

```text
src/
  app/
    layout.tsx
    page.tsx
    globals.css
  components/
    AudioController.tsx
    GlossaryTooltip.tsx
    NarrativeController.tsx
    NavigationMenu.tsx
public/
  assets/
    audio/
    images/
```

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

- `npm run dev`: Start the local development server
- `npm run build`: Build for production
- `npm run start`: Run the production server
- `npm run lint`: Run ESLint checks

See `DEPLOY.md` for deployment notes.
