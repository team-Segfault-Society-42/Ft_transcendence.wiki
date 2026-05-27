# Frontend Structure, UI, and i18n

## TL;DR

- The frontend is a React/Vite single page app.
- Styling uses Tailwind CSS v4 through `@tailwindcss/vite`.
- Shared UI components live in `frontend/src/components/ui`.
- Translations live in `frontend/src/i18n`.
- Responsive layout is mainly handled with Tailwind classes in page/components.

## Structure

| Path | Role |
|---|---|
| `frontend/src/pages` | route-level pages |
| `frontend/src/components/layout` | app shell, sidebar, topbar, footer, chat drawer |
| `frontend/src/components/ui` | reusable UI components |
| `frontend/src/components/game` | board, square, player cards, game banners |
| `frontend/src/components/friends` | rows and status display for friends UI |
| `frontend/src/services` | HTTP and socket service helpers |
| `frontend/src/Store` | Zustand stores |
| `frontend/src/i18n` | translation config and JSON files |
| `frontend/src/styles` | shared class maps and Tailwind entry |
| `frontend/src/type` | frontend TypeScript types |
| `frontend/src/lib` | small helpers |

## UI Components

| Component | Real file | Used for |
|---|---|---|
| `Button` | `frontend/src/components/ui/Button.tsx` | common button variants and loading state |
| `Card` | `frontend/src/components/ui/Card.tsx` | repeated content containers |
| `Input` | `frontend/src/components/ui/Input.tsx` | form inputs with optional error |
| `Avatar` | `frontend/src/components/ui/Avatar.tsx` | user avatars |
| `Username` | `frontend/src/components/ui/Username.tsx` | consistent username rendering |
| `EmptyStateCard` | `frontend/src/components/ui/EmptyCard.tsx` | not connected / empty states |
| `LanguageSwitcher` | `frontend/src/components/ui/LanguageSwitcher.tsx` | language selection |
| `Sonner` | `frontend/src/components/ui/Sonner.tsx` | toast system wrapper |

## Styling

| File | Role |
|---|---|
| `frontend/src/styles/index.css` | Tailwind imports, font, theme tokens |
| `frontend/vite.config.ts` | enables `@tailwindcss/vite` |
| `frontend/src/styles/gameChatClasses.ts` | shared class maps for game/chat UI |
| `frontend/src/lib/utils.ts` | class merge helper |

The app uses Tailwind utility classes directly in components. Responsive behavior mostly uses classes like `sm:`, `lg:`, and `xl:`.

## i18n

```mermaid
flowchart LR
    Config["i18n/config.ts"] --> EN["en.json"]
    Config --> FR["fr.json"]
    Config --> ES["es.json"]
    Config --> React["react-i18next"]
    Switcher["LanguageSwitcher.tsx"] --> LocalStorage["localStorage lang"]
    LocalStorage --> Config
```

| Language | File |
|---|---|
| English | `frontend/src/i18n/en.json` |
| French | `frontend/src/i18n/fr.json` |
| Spanish | `frontend/src/i18n/es.json` |

## Responsive Layout

| Area | Real file | Behavior |
|---|---|---|
| Sidebar | `frontend/src/components/layout/Sidebar.tsx` | fixed desktop sidebar, mobile drawer |
| Topbar | `frontend/src/components/layout/Topbar.tsx` | mobile menu button, title, login/profile action |
| Main content | `frontend/src/components/layout/Dashboard.tsx` | scrollable main area |
| Friends page | `frontend/src/pages/Friends.tsx` | single column on small screens, two columns on large screens |
| Play page | `frontend/src/pages/Play.tsx` | single column then two columns |
| Game board | `frontend/src/components/game/Board.tsx` | board and popup areas with shared class map |

## Current Limits

- There is no separate design-system package; components are local.
- Some components still contain long Tailwind class strings directly.
- API types are manually maintained in frontend service/type files.

## Examples

```bash
rg -n "tailwindcss|@tailwindcss/vite" frontend/vite.config.ts frontend/package.json
rg -n "useTranslation|t\\(" frontend/src/pages frontend/src/components
```
