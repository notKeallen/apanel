# Strike Markets admin panel

The panel that staff of **Strike Markets** use to follow accounts, trades and challenges.

Built by **Nemanja Maslaković** (team lead and software architect) and a small team.

**The source code is private.** I am glad to walk you through it on a call: [nemanja-maslakovic.vercel.app](https://nemanja-maslakovic.vercel.app)

**Stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Clerk

## What it does

- **Accounts and challenges.** Staff open an account and see its trades, its positions and its challenge, and which rule ended it and when.
- **Trade corrections.** A trade can be corrected or removed, and the history stays consistent.
- **Roles.** Support, admin and owner see and do different things. The backend decides who is staff, never the browser.
- **Audit log.** Every action by staff is written down, with the state before and after it.
- **One login.** The panel uses the same sign-in as the site, and the admin key never reaches the browser.

## The rest of the platform

- [Backend](https://github.com/notKeallen/polymarketback)
- [Web app](https://github.com/notKeallen/polymarketfront)
