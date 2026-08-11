# Next.js Starter Boilerplate

A Next.js 15 starter boilerplate with shadcn/ui, TanStack Query, Tailwind CSS v4, and TypeScript — ready to clone and go.

## Stack

- **Next.js 15** (App Router)
- **React 19**
- **TypeScript**
- **Tailwind CSS v4**
- **shadcn/ui** (full component library pre-installed)
- **TanStack Query v5** for data fetching
- **next-themes** for dark mode
- **Sonner** for toast notifications
- **React Hook Form + Zod** for forms
- **Lucide React** for icons

## Getting Started

```bash
# Install dependencies
npm install
# or
bun install

# Run development server
npm run dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
src/
  app/
    globals.css       # Design system CSS variables
    layout.tsx        # Root layout (providers, metadata)
    page.tsx          # Home page
    not-found.tsx     # 404 page
  components/
    providers.tsx     # Client-side providers (QueryClient, Toaster, etc.)
    NavLink.tsx       # Next.js Link with active-state helpers
    ui/               # shadcn/ui components
  hooks/
    use-mobile.tsx
    use-toast.ts
  lib/
    utils.ts          # cn() helper
```

## Adding New Pages

Create `src/app/your-page/page.tsx` — Next.js App Router handles routing automatically.

## Adding shadcn Components

```bash
npx shadcn@latest add <component>
```

Components land in `src/components/ui/`.

## Dark Mode

Wrap anything in `className="dark"` or use `next-themes` `useTheme()` hook. The `ThemeProvider` is already wired up in `src/components/providers.tsx`.

## Environment Variables

Create `.env.local` for local secrets:

```env
NEXT_PUBLIC_API_URL=https://api.example.com
```
