# Post-Onboarding Dashboard — Intent-Based Routing

---

## Overview

After completing onboarding, users are routed to a product dashboard tailored to their **role** and **selected product**. The goal is to eliminate the "now what?" moment and immediately surface the most relevant experience for each user type.

---

## Routing Logic

```
finishOnboarding()
    ├── role = window.selectedRole         (from Step 2)
    ├── productId = getSelectedProduct()   (from Step 4)
    └── buildDashboard(role, productId)
            ├── role === "Product Manager"  → buildPMContent()
            └── role === other              → buildDevContent()
```

**Product → Dashboard section mapping:**

| Product selected | Sidebar active item | Topbar breadcrumb |
|-----------------|---------------------|-------------------|
| Chat & Messaging | Messaging | Features / Chat & Messaging (PM) |
| Voice & Video Calling | Calls | Features / Voice & Video Calling (PM) |
| AI Agent | AI Agents | Features / AI Agent (PM) |
| Bring Your Own Agent | AI Agents | Features / Bring Your Own Agent (PM) |
| Any (Dev role) | Product section | Get Started / Integrate |

---

## Sidebar Structure

Matches the CometChat production dashboard exactly.

```
cometchat

GENERAL
  □ Overview
  □ User & Groups ▾

PRODUCTS
  □ [Selected Product] ▾
      ├── Get Started / Integrate     ← active for Developers
      ├── Logs
      ├── Features                    ← active for Product Managers
      ├── Moderation ↗
      ├── Analytics & Insights ↗
      └── Settings

─────────────────────────
[A] App Name
    App ID (monospace)
```

**App ID** in the sidebar bottom matches the generated credential shown in the dev dashboard credentials card.

---

## Topbar

| Element | Value |
|---------|-------|
| Breadcrumb (left) | `Features / [Product Name]` (PM) or `Get Started / Integrate` (Dev) |
| Get Help | Opens support |
| Bookmark icon | Save for later |
| App Credentials | Opens credentials panel |
| Documentation | Opens docs |

---

## Product Manager Dashboard

**Routing intent:** PMs are not developers. They should see product value, feature breadth, and a path to involve their team — not API keys or npm commands.

### Layout

```
┌────────────────────────────────────────────────────────┐
│  HERO BANNER (gradient, product name, description)     │
├──────────────────────────────────┬─────────────────────┤
│  Live Demo Preview               │  Getting Started     │
│  ─────────────────────           │  Checklist           │
│  [Simulated product UI]          │  ─────────────────── │
│  [Explore Full Demo →]           │  ✓ Account Created   │
│                                  │  ✓ Role Selected     │
│  Feature Cards (2×2)             │  ✓ App Created       │
│  ─────────────────────           │  ○ Watch Demo        │
│  [Feature 1] [Feature 2]         │  ○ Schedule a Call   │
│  [Feature 3] [Feature 4]         │  ○ Invite Your Team  │
│                                  │  Progress: 50%       │
│                                  ├─────────────────────┤
│                                  │  Talk to a Product   │
│                                  │  Expert              │
│                                  │  [Schedule a Demo    │
│                                  │   Call]              │
├──────────────────────────────────┴─────────────────────┤
│  Know About the Feature                                 │
│  ─────────────────────────────────────────────────────  │
│  [📖 Docs]   [🎬 Video Tutorial]   [🗺️ Guide]           │
└────────────────────────────────────────────────────────┘
```

### Getting Started Checklist

| # | Item | Default state |
|---|------|---------------|
| 1 | Account Created | ✓ Done |
| 2 | Role Selected | ✓ Done |
| 3 | App Created | ✓ Done |
| 4 | Watch Product Demo | ○ Pending |
| 5 | Schedule a Demo Call | ○ Pending |
| 6 | Invite Your Team | ○ Pending |

Progress bar starts at 50% (3/6 items completed).

---

## Developer Dashboard

**Routing intent:** Developers need credentials and the fastest path to sending a first message. Show the App ID, Auth Key, Region, and npm install command immediately.

### Layout

```
┌────────────────────────────────────────────────────────┐
│  HERO BANNER (dark, "Your app is live 🚀")             │
├──────────────────────────────────┬─────────────────────┤
│  App Credentials                 │  Setup Checklist    │
│  ─────────────────────           │  ─────────────────── │
│  App ID:   cc_XXXXXXXX [Copy]    │  ✓ App Created      │
│  Auth Key: xxxxxxxx…  [Copy]     │  ○ Install SDK      │
│  Region:   US/EU/IN              │  ○ Initialize       │
│                                  │  ○ Create User      │
│  Install SDK                     │  ○ Send Message     │
│  ─────────────────────           │  Progress: 20%      │
│  $ npm install @cometchat/...    │                     │
│  [Copy]                          ├─────────────────────┤
│                                  │  Need Integration   │
│  Feature Cards (2×2)             │  Help?              │
│                                  │  [Schedule a Dev    │
│                                  │   Call]             │
├──────────────────────────────────┴─────────────────────┤
│  Know About the Feature                                 │
│  ─────────────────────────────────────────────────────  │
│  [📖 Docs]   [🎬 Video Tutorial]   [🗺️ Guide]           │
└────────────────────────────────────────────────────────┘
```

### Setup Checklist

| # | Item | Default state |
|---|------|---------------|
| 1 | App Created | ✓ Done |
| 2 | Install SDK | ○ Pending |
| 3 | Initialize CometChat | ○ Pending |
| 4 | Create First User | ○ Pending |
| 5 | Send Test Message | ○ Pending |

Progress bar starts at 20% (1/5 items completed).

---

## Schedule a Call — Lead Capture

Present on both PM and Dev dashboards in the right panel.

| State | CTA text | Button style |
|-------|----------|--------------|
| Default | "Schedule a Demo Call" / "Schedule a Dev Call" | Purple, enabled |
| After click | "✓ Call in 1 hr" | Green, disabled |

**On click:**
1. Button immediately disables and updates text to `✓ Call in 1 hr`
2. Toast notification slides up from the bottom:
   > *"📞 Call scheduled! Our team will reach you within 1 hour."*
3. Toast auto-dismisses after 4.5 seconds
4. Button remains disabled (re-enabled server-side after 1 hour in production)

**Production implementation note:** On click, POST a lead event to CRM. Re-enable the button via a server-side TTL of 3,600,000ms.

---

## Know About the Feature Section

Full-width section below the main grid on all dashboard views.

Three resource cards, content personalised per product:

| Card | Icon | Tag | Content |
|------|------|-----|---------|
| Documentation | 📖 | Docs (blue) | API reference, integration guides, SDK docs |
| Video Tutorial | 🎬 | Video (amber) | Product walkthrough video |
| UI Kit / Guide | 🗺️ | Guide (green) | Pre-built components or best-practice guide |

**Content is product-specific** — Chat, Voice, AI Agent, and BYOA each have unique titles and descriptions for all three cards.

---

## Live Demo Previews (per product)

| Product | Preview type | Contents |
|---------|-------------|----------|
| Chat & Messaging | Mini chat UI | Simulated conversation with typing indicator |
| Voice & Video | Dark call screen | Avatar, duration counter, mic/end/camera buttons |
| AI Agent | Mini chat UI | AI bot handling an order status query |
| Bring Your Own Agent | Status card | Webhook connected, routing active, awaiting messages |
