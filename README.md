# EndruBet

A fictional casino lobby built with React, TypeScript, and Vite. The app is not finished: it shows the structure of a real lobby and a few mock interactions.

## What it does now

- Loads a game catalog from an API and shows each game's image, name, and provider.
- Has Casino, Sports, and Live Casino sections. The game catalog is active on Casino.
- Includes a sidebar with visual navigation, search, and slot categories. Some buttons are still decorative.
- Has a mock wallet with several cryptocurrencies, plus Withdraw and Deposit windows.
- Shows notifications, marks them as read, and opens the details in a modal.
- Has a real countdown timer for Claim Bonus.
- Adapts the layout for desktop, mobile portrait, and mobile landscape. On narrow screens, the menu opens over the catalog.

## Screenshots

### Desktop

![EndruBet on desktop](docs/screenshots/desktop.png)

### Mobile portrait

![EndruBet on mobile portrait](docs/screenshots/mobile-portrait.png)

![Sidebar menu on mobile portrait](docs/screenshots/mobile-portrait-menu.png)

### Mobile landscape

![EndruBet on mobile landscape](docs/screenshots/mobile-landscape.png)

## Getting started

```bash
npm install
npm run dev
```

Open `http://localhost:5173/`.

In development, games are loaded through the proxy in `vite.config.ts`. Without that proxy, the browser blocks the API request.

## Coming next

Search, favorites, a game details page, filters, and `localStorage` persistence.
