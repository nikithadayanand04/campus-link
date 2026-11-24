# Campus Link

**A peer-to-peer help network for the RVCE campus.** Students post small errands ("pick up my printout from the xerox shop", "bring a charger to the library"), and other students on the way claim them and earn credits.

> Design Thinking Lab (DTL) project, RV College of Engineering, Bengaluru.

---

## The problem

RVCE's campus is spread out. Getting a printout from the xerox shop, food from the canteen or a forgotten item from a hostel or department can take a 15–20 minute walk between classes, and there is rarely time for it. Often someone else is already heading that way, but students have no easy way to find each other and coordinate. Requests end up scattered across WhatsApp groups and get lost.

## Our solution

Campus Link turns those everyday favours into a simple, trusted marketplace that only verified students can use:

1. **Request.** A student posts a task with a pickup point, a drop point and a deadline, and offers credits for it.
2. **Accept.** Students nearby see open requests and claim the ones on their route.
3. **Deliver and earn.** When the task is done, the credits move to the helper, and the leaderboard rewards the most helpful students.

## Features

- **College-only access.** Sign-up is limited to `@rvce.edu.in` email addresses and requires email verification, with a forgot-password flow.
- **Help requests (bounties).** Choose a pickup and drop point from a list of real campus locations (main gate, departments, library, canteens, xerox shops and others). Set a deadline and a credit reward.
- **Fair credit pricing.** The allowed credit range is worked out from the distance between the two points and how urgent the task is.
- **Task board.** Browse open requests and accept them, with expiry times shown.
- **Pooled deliveries.** Accept up to 3 tasks at once when they follow the same route, so one trip helps several people.
- **Notifications.** An in-app notification bell tells you when your request is accepted or completed. Geolocation is used to show nearby requests.
- **My Requests / My Tasks.** Track what you asked for and what you are delivering.
- **Leaderboard and profile.** Credits, completed tasks and a ranking of the most helpful students.
- **Rule book.** Community rules that every user must accept before using the app.
- **Admin panel.** View users and blacklist accounts that break the rules. Blacklisted users are signed out immediately.
- **24-hour sessions.** Logins expire after 24 hours.
- **Game-style UI.** A pixel-art, block-themed interface with badges, so helping feels like a game.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19 (JSX), React Router 7 |
| Build tool | Vite (rolldown-vite) |
| Styling | Tailwind CSS 4, lucide-react icons |
| Backend | Firebase Authentication and Cloud Firestore (serverless) |
| Analytics | Firebase Analytics |

## Project structure

```
src/
├── main.jsx, App.jsx        # app entry point and routes
├── firebase.js              # Firebase setup (reads keys from .env)
├── context/AuthContext.jsx  # sign-up, login, email verification, 24h session, blacklist check
├── pages/                   # Home, Login, Register, RequestTask, Tasks, MyRequests, MyTasks, Profile, AdminPanel
├── components/              # NavCard, LeaderboardCard, NotificationBell, RuleBookModal, PixelBadge, MapPin, CraftGrid
├── services/                # completeTask, location, notifications
├── data/locations.js        # campus pickup and drop points (coordinates)
└── utils/distance.js        # distance calculation used for credit pricing
```

## Running it locally

**Prerequisites:** Node.js (LTS) and npm, plus a Firebase project of your own with **Email/Password Authentication** and **Cloud Firestore** turned on.

```bash
git clone https://github.com/nikithadayanand04/campus-link.git
cd campus-link
npm install
cp .env.example .env      # then fill in your Firebase web-app keys
npm run dev               # opens at http://localhost:5173
```

Other scripts:

```bash
npm run build     # production build in dist/
npm run preview   # preview the production build
npm run lint      # ESLint
```

### Configuration

All keys are read from `.env`, which git ignores. See [`.env.example`](.env.example):

- `VITE_FIREBASE_*`: the web-app config from Firebase console → Project settings → Your apps.
- `VITE_ADMIN_EMAIL`: the email of the admin account. Create this user in Firebase Authentication. Its password is checked by Firebase and is never stored in the code.

Geolocation and notifications need a secure context, so use `localhost` or HTTPS.

## Team

Built by:

- **Nikitha Dayanand** ([@nikithadayanand04](https://github.com/nikithadayanand04))
- **Nidhi Bhat** ([@NidhiMBhat](https://github.com/NidhiMBhat))
- **Shashwati Rao** ([@shash-2106](https://github.com/shash-2106))
- [@nishachari-here](https://github.com/nishachari-here)

The original team repository is [NidhiMBhat/campus-link](https://github.com/NidhiMBhat/campus-link). This repository is a copy of its `new-ui` version, with the full commit history kept.
