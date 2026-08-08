# AGENTS.md - PEAR (Peer Education & Academic Resources)

## 📌 Project Overview
PEAR is a safe, privacy-first peer-to-peer student learning and resource-sharing platform designed for school and college students (CBSE, ICSE, State Boards, DU, VTU, IIT/NIT, etc.). The platform allows students to share notes, ask and answer academic questions, connect with study peers, and collaborate in moderated study rooms.

---

## 🛠️ Technology Stack
- **Framework**: React 19 + TypeScript (Vite 6)
- **Styling**: Tailwind CSS v4 (`@tailwindcss/vite`), Lucide React Icons (`lucide-react`), Framer Motion (`motion`)
- **AI Integration**: Google Gen AI SDK (`@google/genai` v2.4.0) for server-side & client-side Gemini capabilities
- **Type Checking**: TypeScript 5.8 (`tsc --noEmit`)
- **Build Tool**: Vite 6

---

## 📂 Codebase Directory Structure
```
pear/
├── .env.example              # Environment variables template
├── metadata.json             # App metadata & capabilities
├── package.json              # Dependencies and scripts
├── tsconfig.json             # TypeScript config
├── vite.config.ts            # Vite configuration with Tailwind CSS plugin
├── public/ & assets/         # Static assets
└── src/
    ├── main.tsx              # Application entrypoint
    ├── App.tsx               # Root component & main tab navigation
    ├── index.css             # Base styles & Tailwind directives
    ├── types.ts              # Domain interfaces & TypeScript types
    ├── components/           # UI Component Tree
    │   ├── Auth/             # Login, Sign Up, & Auth screens
    │   ├── Common/           # Reusable UI (Toast, Badges, Modals)
    │   ├── Home/             # Dashboard screen & feeds
    │   ├── Navigation.tsx    # Header & Bottom Navigation Bar
    │   ├── Notes/            # Note listing, upload modal, & detail view
    │   ├── Onboarding.tsx    # First-time user onboarding carousel
    │   ├── Peers/            # Peer discovery & study request modals
    │   ├── Profile/          # Student profile & settings management
    │   ├── Questions/        # Q&A board, ask question, & answer views
    │   ├── Safety/           # Safety Center, Report, and Block modals
    │   ├── Search/           # Global search screen
    │   ├── Splash.tsx        # App loading splash screen
    │   └── StudyRoom/        # Moderated P2P study rooms & real-time chat
    ├── context/              # React Context Providers
    │   └── AppContext.tsx    # Global application state (Auth, Notes, Questions, Peers, Safety)
    ├── data/                 # Sample & Mock Data
    │   └── mockData.ts       # Initial mock notes, questions, and peers
    └── services/             # Core Services & Business Logic
        └── moderationService.ts # Automated safety & moderation rules (regex & AI checks)
```

---

## 🚀 Key Commands

### Development
```bash
# Install dependencies
npm install

# Start local dev server (port 3000)
npm run dev
```

### Verification & Linting
```bash
# Type check TypeScript codebase
npm run lint
```

### Production Build
```bash
# Build production bundle
npm run build

# Preview build output
npm run preview
```

---

## 🔒 Safety & Privacy Principles (Crucial for PEAR)

PEAR enforces strict safety protocols to protect student users:
1. **Privacy-First Handles**: Users interact via privacy-safe handles (e.g., `Student #4821`), never exposing full real names or contact info publicly.
2. **Text Moderation Service (`src/services/moderationService.ts`)**:
   - Phone numbers & email addresses are automatically stripped (`[CONTACT REMOVED FOR PRIVACY]`).
   - Social media links (Instagram, Telegram, WhatsApp, Discord) are flagged.
   - Non-academic/romantic advances and profanity are blocked.
3. **Safety Center & Moderation**: Any new messaging or content-sharing features MUST integrate safety checks with `checkTextSafety()` from `moderationService.ts`.

---

## 📐 Coding Guidelines & Patterns

### 1. TypeScript Rules
- Maintain strict typing; avoid using `any` or loose casting.
- Define all model schema updates in [`src/types.ts`](file:///c:/Users/chira/Downloads/pear/src/types.ts).
- Always verify changes by running `npm run lint` (`tsc --noEmit`).

### 2. State Management
- Global state is managed via [`AppContext.tsx`](file:///c:/Users/chira/Downloads/pear/src/context/AppContext.tsx).
- When adding new state entities (e.g., bookmarks, filters, chat rooms), expose getter/setter methods in `AppContext`.

### 3. Component Architecture
- Use functional components with `React.FC`.
- Place sub-components inside their respective domain folders in `src/components/`.
- Use Lucide icons for UI icons (`lucide-react`).

### 4. UI & Styling
- Tailwind CSS v4 utility classes.
- Ensure mobile-first responsive design (usable on screens from 320px to 4K).
- Maintain PEAR's vibrant emerald green / teal brand color scheme (`bg-emerald-600`, `text-emerald-600`, `hover:bg-emerald-700`).

---

## 🧪 Verification Workflow for Agents
Before concluding any task:
1. Run `npm run lint` to ensure zero TypeScript errors.
2. Verify UI components render cleanly without broken imports or undefined props.
3. Ensure no personal safety or privacy rules are violated.
