# Onboarding Flow — Step-by-Step Documentation

---

## Entry Points

### Landing Page
- Hero with product value proposition
- Primary CTA: "Get Started Free" → Sign Up
- Secondary: Log in link for returning users
- Live demo cards (Chat + AI Agent preview) visible below the fold

### Sign Up Screen
**Fields:**
- Work Email *(required)*
- Password *(required)*
- Sign up with Google / GitHub SSO

**Design notes:**
- Full Name is intentionally removed from Sign Up — collected in Step 1 of onboarding where it feels more contextual and personal
- Email is carried forward to Step 1 automatically

---

## Onboarding Stepper

A persistent, sticky header appears on all 4 onboarding steps.

**Structure:**
- Row 1: CometChat logo (left) + user avatar (right)
- Row 2 (centered): Step counter label + motivational message + 4-node progress track

**Node states:**
| State | Visual |
|-------|--------|
| Upcoming | Grey circle with step number |
| Active | Purple-tinted circle with pulse animation |
| Completed | Solid purple circle with ✓ checkmark |

**Connector states:**
- Upcoming: grey line
- Completed: purple line

**Motivational copy per step:**
| Step | Message |
|------|---------|
| 1 | Just 4 quick steps ✨ |
| 2 | Off to a great start! 🎯 |
| 3 | Almost there — just 1 more step 🚀 |
| 4 | Final step — your app launches next! ⚡ |

---

## Step 1 — Personal Details

**Purpose:** Collect identity information to personalise the experience.

**Fields:**
| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Email | Text (readonly) | — | Pre-filled from sign-up |
| Full Name | Text | ✓ | Collected here, not on sign-up screen |
| Password | Password (toggle) | ✓ | Min 6 characters |
| Phone No | Tel | Optional | Prefix: 🇮🇳 +91 |
| Country | Select | ✓ | Triggers silent region detection |

**Silent region detection:**
Country selection silently maps to a server region (US / EU / IN). No banner or confirmation is shown to the user — infrastructure decision is automated.

**CTA unlock rule:** Full Name (non-empty) + Password (≥ 6 chars) + Country selected

---

## Step 2 — Role Selection

**Purpose:** Personalise the onboarding path and post-onboarding dashboard routing.

**Options (2×2 grid):**
| Role | Icon | Description |
|------|------|-------------|
| Product Manager | 📊 | Routed to feature-first dashboard |
| Frontend Developer | 🖥️ | Routed to SDK quickstart dashboard |
| Backend Developer | ⚙️ | Routed to SDK quickstart dashboard |
| Other | ✨ | Routed to feature-first dashboard (default) |

**Design notes:**
- Cards use a radio-ring indicator (top-center)
- No free-text — keeping cognitive load low
- Role is stored as `window.selectedRole` for dashboard routing

**CTA unlock rule:** Any role card selected

---

## Step 3 — Goals

**Purpose:** Understand user intent to tailor Step 4 copy and dashboard content.

**Options (vertical list):**
| Option | Description | Use case |
|--------|-------------|----------|
| Building | Integrating chat into an app right now | Active developer/PM |
| Evaluating | Comparing options for a team | Decision maker, procurement |
| Exploring | Just looking around for now | Curious / early research |

**Design notes:**
- Labels are direct verbs ("Building", not "I'm building") — reduces prefix clutter
- Selected purpose is stored and drives Step 4 heading, subtitle, field label, placeholder, and CTA text

**CTA unlock rule:** Any goal card selected

---

## Step 4 — Launch App (Merged: App Name + Product)

**Purpose:** Name the application and choose a starting product.

### Dynamic copy by purpose

| Purpose | Heading | Subtitle | Field label | CTA |
|---------|---------|----------|-------------|-----|
| Building | "Great — let's get your app ready for integration" | "Give it a name that reflects what you're building." | Application Name | Launch My App → |
| Evaluating | "We'll spin up a test environment for evaluation" | "Give your evaluation project a name to get started." | Project Name | Set Up Test Environment → |
| Exploring | "Let's set up a sample workspace for you" | "Choose a name for your sandbox — you can rename it later." | Application Name | Create My Workspace → |

### App Name field
- Single text input
- No Industry dropdown (removed to reduce cognitive load)
- Placeholder reflects selected purpose

### Product selection (2×2 grid per category)

**Real-Time Communication:**
| Product | Description |
|---------|-------------|
| Chat & Messaging | Real-time 1:1 & group conversations |
| Voice & Video Calling | In-app calling & conferencing |

**AI Agent Platform:**
| Product | Description |
|---------|-------------|
| AI Agent | Full stack AI Agents for your app |
| Bring Your Own Agent | Integrate an existing AI agent |

**CTA unlock rule:** App name (non-empty) AND at least one product card selected

---

## CTA Validation Summary

| Step | CTA | Disabled until… |
|------|-----|-----------------|
| Step 1 | Continue | Full Name + Password (≥6) + Country |
| Step 2 | Continue | Any role selected |
| Step 3 | Continue | Any goal selected |
| Step 4 | Launch / Create / Set Up | App name + any product selected |

**Visual treatment:**
- Disabled: `background: #F3F4F6`, `color: #9CA3AF`, `cursor: not-allowed`
- Enabled: `background: #0F0F0F`, `color: #fff`
- Transition: instant on field change — no debounce needed

---

## Navigation

- **Forward:** CTA button (enabled only when validated)
- **Back:** "← Back" text link on steps 2, 3, 4
- **Stepper nodes:** Visual only — not clickable (prevents skipping required fields)
