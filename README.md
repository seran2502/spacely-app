# Spacely

Warehouse space seeker app: an interactive, responsive web showcase of the Spacely mobile app design. This is a UI/UX portfolio concept, not a production app. All names, prices, photos and messages are sample data; nothing is sent, charged or verified.

The browser opens straight into the app. On phones it fills the screen; on tablets, laptops and desktops it sits centred at its original phone proportions, and only the content inside the app scrolls.

## What you can do

- Splash animation, Welcome, Log in, Sign up and social log-in buttons (simulated)
- Forgot password: choose email or text, 6-digit code with a working number pad, new password
- Home with categories, sizes and nearby spaces; guest mode with no personal details
- Search with typed queries ("warehouse ambattur 1500"), live suggestions, results, sort, no-results help
- Filters sheet with live result count; applied filters shown as removable chips
- Space details with photos that slide sideways, save with undo, enquiry form with validation, enquiry success
- Visit requests, visit details, change and cancel visit
- Activity (Saved, Enquiries, Visits), Notifications grouped by day with read state
- Account and log out; guests are asked to log in only when they save, enquire or ask for a visit

118 screens are included.

## The design

Both apps have one design: orange, cream and cocoa, as in the Figma file. White text on orange buttons, round signs in the badges and flat drawings in the same three colours. Earlier designs are in the Git history.

Add `?screen=S-027` to the address to open one screen.

### Where it lives

- `src/design/`: the look. `theme.css` has the colours, buttons, badges and spacing, `drawings.json` the drawings, icons and logo, `icons.js` puts them in place.
- `src/skin/`: the screens. `data/screens.json` has every screen, `render.js` draws them, `engine.js` runs them (taps, typing, going back), `routes.js` links them, `parts.js` has the home pages, cards and dashboard.
- `src/flow/`: how the apps behave. `store.js` keeps what a person does on this device, `seeker.js` and `partner.js` put it into the drawn screens (saved spaces, enquiries, visits, chats; listings, visits, payments), `account.js` has log in, codes and passwords, `search.js` the filters and sorting, `chat.js` the chats, `dom.js` small helpers with the calendar and the number boxes, `flow.js` the way back and the photo slider, `spaces.js` the words and photos of each space, `results.js` the pages for each kind of space.
- `public/photos/`, `public/fonts/`: photos and fonts.

`src/design`, `src/flow` and `src/skin` are the same in both apps, except for `src/skin/data/screens.json`. Change both when you change one.

## Run it

Requires Node.js 20.19 or newer.

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # type-checks, then builds to dist/
npm run preview   # serves the production build
```

Add `?debug` to the address to expose `window.__spacely` for automated tests.

## Deploy to Vercel

1. Create a GitHub repository named `spacely-app` and push this folder to it.
2. In Vercel choose Add New > Project, import the repository and keep the detected Vite settings (build `npm run build`, output `dist`).
3. Deploy. `vercel.json` sends every path to `index.html` and caches the hashed assets.

Or from this folder: `npx vercel --prod`.

## Optional setting

`VITE_PARTNER_APP_URL`: the address of your deployed Spacely Partner app. When it is set, "Have space to share?" in Account opens it. Copy `.env.example` to `.env.local` locally, or add the variable in Vercel under Project Settings > Environment Variables.

## How it is built

- React 19, Vite and TypeScript. No other runtime dependencies.
- `src/App.tsx` and `src/hooks/useViewportFit.ts`: the responsive shell. The 393 px wide design is scaled to fit; on short screens the app gets shorter instead of tiny. Safe areas and dynamic viewport height are respected.
- `src/components/AppStage.tsx`: the app screen and the outgoing screen used for transitions.
- `src/hooks/useBrowserBack.ts`: the browser and Android back button go back inside the app.

## Limits

- Log in and social log-in open a sample account. Codes are not sent; the code of the sample is 407293 and any other one is wrong.
- What a person does is kept in the browser (local storage) and is still there after reloading. Deleting the account, or clearing the site data, starts again. The two apps are not connected: an enquiry sent in Spacely does not arrive in Spacely Partner. The sample plays on Monday 21 December 2026.
- There is no payment, booking checkout or in-app chat, because the designs have none. Calls, WhatsApp, maps, uploads and sharing show a short message instead.
- Photos are samples, not real listings.
