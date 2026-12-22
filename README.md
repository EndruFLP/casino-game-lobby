# EndruBet

Lobby de cazino fictiv, construit cu React, TypeScript și Vite. Aplicația nu este terminată: arată structura unui lobby real și câteva interacțiuni mock.

## Ce face acum

- Afișează un catalog de jocuri încărcat din API, cu imagine, nume și provider.
- Are secțiunile Casino, Sports și Live Casino. Catalogul cu jocuri este activ pe Casino.
- Include sidebar cu navigare vizuală, căutare și categorii de slots. Unele butoane sunt încă decorative.
- Are portofel mock cu mai multe crypto, plus ferestre pentru Withdraw și Deposit.
- Afișează notificări, le marchează ca citite și deschide detaliul într-un modal.
- Are un timer real pentru Claim Bonus.
- Layout-ul se adaptează pe desktop, mobil portrait și mobil landscape. Pe ecrane înguste, meniul se deschide peste catalog.

## Capturi

### Desktop

![EndruBet pe desktop](docs/screenshots/desktop.png)

### Mobil portrait

![EndruBet pe mobil portrait](docs/screenshots/mobile-portrait.png)

![Meniul lateral pe mobil portrait](docs/screenshots/mobile-portrait-menu.png)

### Mobil landscape

![EndruBet pe mobil landscape](docs/screenshots/mobile-landscape.png)

## Pornire

```bash
npm install
npm run dev
```

Deschide `http://localhost:5173/`.

În development, jocurile vin prin proxy-ul din `vite.config.ts`. Fără acest proxy, browserul blochează cererea către API.

## Ce urmează

Căutare, favorite, pagina unui joc, filtre și persistență în `localStorage`.
