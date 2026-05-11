# Copilot Instructions for Mona Mayhem

## Project Overview

**Mona Mayhem** is a retro arcade-themed workshop project for learning GitHub Copilot. It's an Astro application that compares GitHub contribution graphs of two users, built with TypeScript and Node.js.

This is a **template/workshop** — the starting point is deliberately minimal. The main page and API routes are scaffolded but not fully implemented.

## Build, Test & Lint Commands

### Development & Building

```bash
npm run dev       # Start local dev server (http://localhost:3000)
npm run build     # Production build
npm run preview   # Preview production build locally
npm run astro     # Direct Astro CLI access for advanced commands
```

**No test or lint tools are configured.** This is intentional for the workshop context.

## Architecture

### Tech Stack
- **Framework:** Astro v5 (SSR with Node.js adapter)
- **Runtime:** Node.js
- **Language:** TypeScript (strict mode)
- **Styling:** CSS
- **API:** GitHub's public contribution graph data

### Key Patterns

**File-Based Routing**
- Pages live in `src/pages/` following Astro's file-based routing convention
- Dynamic routes use `[param]` syntax (e.g., `[username].ts` for API parameters)
- The main entry point is `src/pages/index.astro`

**API Routes**
- API endpoints are in `src/pages/api/` 
- Use `APIRoute` type from Astro
- Currently, the contributions endpoint (`src/pages/api/contributions/[username].ts`) is marked as TODO — it needs to fetch GitHub's contribution data
- Set `prerender = false` on server-only routes

**Server Rendering**
- Astro is configured for server mode (`output: 'server'`)
- This allows dynamic SSR; files can't be statically prerendered by default unless explicitly marked

### Project Structure

```
src/
├── pages/
│   ├── index.astro           # Main landing page (scaffold)
│   └── api/
│       └── contributions/
│           └── [username].ts # API endpoint for GitHub contribution data (TODO)
```

The `docs/` folder contains language-specific documentation (HTML, CSS), and `workshop/` contains the multi-part learning guide.

## Key Conventions

1. **Astro Frontmatter**
   - Server-side code in the `---` frontmatter block at the top of `.astro` files
   - HTML template below
   
2. **TypeScript Types**
   - Use `APIRoute` for endpoint handlers
   - Strict mode enabled; type all parameters

3. **Dynamic Route Parameters**
   - Access via the `params` object in API handlers: `({ params }) => { params.username }`
   - File naming: `[paramName].ts` for dynamic segments

4. **Workshop Context**
   - This repo is designed for learning Copilot workflows
   - Some features are intentionally left incomplete (TODOs) for you to implement with Copilot's help
   - Two parallel workshop tracks: VS Code and CLI

## Important Notes

- The project uses ES modules (`"type": "module"` in package.json)
- No testing framework, linting, or formatting tools are pre-configured; add them as needed for your work
- GitHub's contribution API endpoint format: `https://github.com/{username}.contribs` (reference in code)
