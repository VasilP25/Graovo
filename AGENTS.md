# Project Guidelines

## Project Overview

This project is a website for a folklore dance ensemble.

The website should look modern, elegant, cultural, and energetic. It should combine clean contemporary UI with Bulgarian folklore-inspired visual elements.

## Tech Stack

Use the following technologies:

* Next.js
* TypeScript
* Tailwind CSS
* NeonDB
* Drizzle ORM

## Project Structure

Keep reusable code organized in dedicated folders.

Use a structure similar to:

```txt
src/
  app/
  features/
    components/
    hooks/
    lib/
    types/
    utils/
  db/
    schema.ts
    index.ts
```

Components, hooks, logic, utilities, and types should be separated into reusable files and imported where needed.

Avoid putting too much logic directly inside pages.

## TypeScript Rules

* Avoid using `any`.
* Prefer strict and explicit types.
* Use interfaces or type aliases for props, database entities, and API responses.
* Use Drizzle inferred types where possible.
* Do not ignore TypeScript errors.
* Avoid unsafe casts unless absolutely necessary.

## Database Rules

Use NeonDB with Drizzle ORM.

When fetching data from the database:

* Filter data directly in the database query.
* Do not fetch all records and filter them in JavaScript.
* Use `where`, `limit`, `orderBy`, and selected columns when appropriate.
* Fetch only the fields needed for the current UI.
* Keep database logic separated from UI components.
* Database URL is in .env.local file 

Bad example:

```ts
const events = await db.select().from(eventsTable)
const upcoming = events.filter(event => event.date > new Date())
```

Good example:

```ts
const upcomingEvents = await db
  .select()
  .from(eventsTable)
  .where(gt(eventsTable.date, new Date()))
  .orderBy(eventsTable.date)
```

## UI Design Direction

The design should be inspired by Bulgarian folklore, traditional costumes, embroidery, dance, music, and stage performance.

Use:

* rich red
* gold
* deep green
* royal blue
* white
* warm neutral backgrounds

Avoid:

* muted colors
* dusty colors
* washed-out palettes
* gray-heavy interfaces
* generic corporate UI
* overly dark layouts

The website should feel festive, professional, warm, and culturally authentic.

## Styling Rules

Use Tailwind CSS for styling.

* Prefer reusable Tailwind component patterns.
* Keep layouts responsive.
* Design mobile-first.
* Use consistent spacing, typography, border radius, and shadows.
* Use subtle folk ornament accents where appropriate.
* Do not overuse decorative elements.

## Component Rules

Create small reusable components.

Examples:

* `Navbar`
* `Footer`
* `HeroSection`
* `EventCard`
* `GalleryGrid`
* `DanceGroupCard`
* `ContactSection`
* `SectionTitle`

Components should receive typed props and should not contain unnecessary database logic.

## Content Sections

The website may include:

* Home page
* About the ensemble
* History
* Repertoire
* Gallery
* Upcoming events
* News
* Contact page

## Code Quality

* Keep files clean and readable.
* Use meaningful names.
* Avoid duplicated code.
* Prefer server components when possible.
* Use client components only when interactivity is needed.
* Keep business logic outside JSX when possible.
* Follow Next.js best practices.
