# TimeScope

A countdown dashboard for deadlines and milestones. TimeScope puts the closest deadlines first and shows how far each event has progressed from creation to its due time.

[Open TimeScope](https://timescope-jagratahuja.vercel.app/)

## What it does

- Create up to ten named countdowns with a date, optional time and color.
- See remaining time update every second and see when a deadline expires.
- Rename or recolor an event before it expires. You can delete an event at any time. An event's deadline is fixed after creation.
- Restore countdowns after a reload in the same browser.

## Implementation

Next.js App Router and React render the dashboard with TypeScript and Tailwind CSS. [The event hook](hooks/use-events.ts) loads, sorts and saves events in browser storage. [The countdown hook](hooks/use-countdown.ts) updates each card once a second. [The time helpers](lib/timescope.ts) calculate expiry and the percentage elapsed between creation and the deadline.

## Run locally

Use Node.js 20.9 or later and pnpm. Run these commands from the repository root.

```bash
pnpm install --frozen-lockfile
pnpm dev
```

Open `http://localhost:3000`. Choose **Add Event** or, on an empty dashboard, **Add Your First Event**. If you omit the time, the app uses 23:59:59 on the chosen date in your browser's local time zone. Run `pnpm build` for a production build.

## Status and limitations

The current version is a working personal dashboard. Events belong to one browser profile and are removed when its site data is cleared. The app has no account sync or notifications. Editable deadlines and import/export would be useful extensions.

## Author and license

Jagrat Ahuja. The UI uses third-party component primitives and Lucide icons. [MIT license](LICENSE).
