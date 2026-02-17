# 🃏 Play House

> Card games, your way. Pink & purple. House of cards vibes.

---

## Tech Stack
- **Frontend:** React.js
- **Backend:** Node.js (coming soon)
- **Mobile:** Flutter (later)
- **Version control:** Git + GitHub

---

## Setting Up GitHub + VSCode (Step by Step)

### 1. Create the GitHub repo
1. Go to [github.com](https://github.com) → click **"New"** (top left, green button)
2. Name it something like `playhouse` or `play-house`
3. Set it to **Public** or **Private** (your call)
4. ✅ Check **"Add a README file"**
5. Click **"Create repository"**

---

### 2. Clone it to your computer
You'll need [Git](https://git-scm.com/downloads) installed. Then:

```bash
# In your terminal (or VSCode's integrated terminal):
git clone https://github.com/YOUR_USERNAME/playhouse.git

# Move into the folder
cd playhouse
```

Or in VSCode: open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) → type **"Git: Clone"** → paste your repo URL.

---

### 3. Set up the React project
```bash
# Inside the playhouse folder:
npx create-react-app .
# or with Vite (faster/recommended):
npm create vite@latest . -- --template react
npm install
```

Drop `PlayHouse.jsx` into `src/` and import it in `src/App.jsx`:
```jsx
import PlayHouse from './PlayHouse';
export default function App() { return <PlayHouse />; }
```

Run it:
```bash
npm run dev
```

---

### 4. Commit & push from VSCode

#### Option A — VSCode GUI (easiest)
1. Click the **Source Control** icon in the left sidebar (looks like a branch)
2. You'll see changed files listed under "Changes"
3. Hover a file → click **+** to stage it (or click **+** next to "Changes" to stage all)
4. Type a commit message in the box at the top (e.g. `"initial commit: game selection screen"`)
5. Click the **✓ Commit** button (or `Ctrl+Enter`)
6. Click **Sync Changes** (or the **↑ Push** button) to push to GitHub

#### Option B — terminal
```bash
git add .
git commit -m "initial commit: game selection screen"
git push origin main
```

---

### 5. Recommended VSCode extensions
- **GitLens** — see who changed what, inline blame, etc.
- **GitHub Pull Requests** — manage PRs from inside VSCode
- **ESLint** + **Prettier** — keep your code clean

---

## Planned Features
- [ ] Dutch card game (full game logic)
- [ ] Accounts + login system
- [ ] Custom card skins (upload your own photos)
- [ ] AI moderation for uploaded images
- [ ] Online matchmaking + ELO ranked system
- [ ] Customizable themes (pink/purple default)
- [ ] House of cards falling animation on loss 🏚️
- [ ] Flutter mobile app

---

## File Structure (target)
```
playhouse/
├── client/          # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── screens/
│   │   ├── games/
│   │   │   └── dutch/
│   │   └── App.jsx
├── server/          # Node.js backend
│   ├── routes/
│   ├── models/
│   └── index.js
└── README.md
```
