# Business Process Management Dashboard

![Business Process Management dashboard preview](Demo%20Image/BPM.png)

A responsive dashboard interface for a Business Process Management (BPM) product. The current application is a front-end prototype: dashboard figures and activity are sample data, and there is no connected API, database, or authentication service.

## Contents

- [Project overview](#project-overview)
- [Technology](#technology)
- [Project structure](#project-structure)
- [Implemented functionality](#implemented-functionality)
- [Routes and navigation](#routes-and-navigation)
- [Getting started](#getting-started)
- [Available checks](#available-checks)
- [Build and deployment](#build-and-deployment)
- [Current limitations](#current-limitations)

## Project overview

The application currently provides one dashboard screen with:

- Summary cards for active processes, completion rate, average process time, and active users.
- A recent-process list with status labels.
- A system-alert list with severity indicators.
- A collapsible sidebar with expandable navigation groups.
- A user-profile dropdown and light/dark theme support.

The dashboard data and profile are hard-coded examples and should not be treated as live operational information.

## Technology

- **Next.js 13** using the App Router and React 18.
- **TypeScript** with strict type checking.
- **Tailwind CSS** with CSS-variable-based theme colors.
- **Radix UI** primitives and locally maintained shadcn-style components.
- **next-themes** for theme selection.
- **Lucide React** for icons.
- **Recharts** and other UI dependencies are available for future screens.

## Project structure

```text
app/
  globals.css             Global styles, theme variables, and Tailwind layers
  layout.tsx              Root HTML layout, navigation, theme provider, and toaster
  page.tsx                Dashboard page
components/
  dashboard/              Metric, process, and alert display components
  navigation.tsx           Sidebar and navigation interactions
  navigation/              Sidebar header and user profile
  theme-provider.tsx       next-themes wrapper
  ui/                      Shared UI primitives
config/
  navigation.ts            Sidebar labels, icons, and destination paths
hooks/
  use-toast.ts             Toast state and actions
lib/
  utils.ts                 Shared class-name merging helper
Demo Image/
  BPM.png                 Dashboard preview image
```

Configuration is kept at the repository root:

- `next.config.js` configures static export and unoptimized images.
- `tailwind.config.ts` defines theme colors and Tailwind content paths.
- `postcss.config.js` enables Tailwind CSS and Autoprefixer.
- `tsconfig.json` enables strict TypeScript and the `@/*` import alias.
- `components.json` configures component-generation aliases and styling.
- `.eslintrc.json` extends Next.js Core Web Vitals lint rules.

## Implemented functionality

### Dashboard

The route `/` is implemented in `app/page.tsx`. It renders summary metrics and sample process and alert entries. Reusable cards and list components are kept under `components/dashboard/`.

### Navigation

`components/navigation.tsx` renders the sidebar. Its menu labels, icons, and destination paths are defined in `config/navigation.ts`. Menu groups can expand, and the sidebar can collapse.

### Themes and shared UI

The root layout wraps the application in `ThemeProvider` and renders the shared notification toaster. Theme colors are CSS variables in `app/globals.css`, with Tailwind utilities configured to use those variables. Shared controls and display primitives live in `components/ui/`.

## Routes and navigation

| Route | Status |
| --- | --- |
| `/` | Implemented dashboard |
| `/process-design` and its submenu paths | Not implemented |
| `/analytics` and its submenu paths | Not implemented |
| `/integration` and its submenu paths | Not implemented |
| `/settings` | Not implemented |
| `/team` | Not implemented |
| `/support` | Not implemented |

Navigation entries are currently a visual outline of planned sections. Their destination pages have not yet been added, so following those links leads to a not-found page.

## Getting started

Install dependencies from the lockfile and start the development server:

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in a browser.

## Available checks

```bash
npm run lint
npx tsc --noEmit
npm run build
```

There is currently no automated test script or test suite configured in `package.json`.

## Build and deployment

The Next.js configuration sets `output: 'export'`. A production build generates a static site in `out/`:

```bash
npm run build
```

Deploy the contents of `out/` to a static web host. The site does not require a Node.js server at runtime. The `npm start` script is present in `package.json`, but static-export deployments should be served by a static host.

## Current limitations

- Dashboard metrics, processes, alerts, and profile details are local sample content.
- There is no API integration, persistence, authentication, or authorization.
- Sidebar routes other than `/` do not have corresponding pages yet.
- Logout is a placeholder interaction and does not end a real session.
- No automated unit, integration, or end-to-end tests are configured.
