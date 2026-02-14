# KodNest Premium Build System

A design system for a serious B2C product. One mind, one voice, no visual drift.

---

## 1. Design Philosophy

- **Calm** — No visual noise. Space and clarity over density.
- **Intentional** — Every element has a purpose. No decoration for its own sake.
- **Coherent** — Same patterns everywhere. Predictable structure and behavior.
- **Confident** — Clear hierarchy, readable type, decisive actions.

**Out of scope:** Flashy, loud, playful, or hackathon-style. No gradients, glassmorphism, neon colors, or animation noise.

---

## 2. Color System

Maximum **four colors** across the entire system.

| Role        | Hex       | Usage                                      |
|------------|-----------|--------------------------------------------|
| Background | `#F7F6F3` | Page and card backgrounds (off-white)      |
| Primary    | `#111111` | Headings, body text, primary UI            |
| Accent     | `#8B0000` | Primary actions, links, key emphasis       |
| Success    | Muted green  | Success states, confirmations, completed   |
| Warning    | Muted amber  | Warnings, in-progress, attention           |

Success and Warning are derived from the same palette (muted, desaturated). No additional hues. Use opacity or border only when a fifth visual state is strictly required; prefer the four colors first.

---

## 3. Typography

### Headings
- **Font:** Serif. Large, confident, generous letter-spacing and line-height.
- **Sizes:** Clear scale (e.g. 2rem, 1.5rem, 1.25rem). No random sizes.
- **Use:** Context headers, section titles. One clear hierarchy level per section.

### Body
- **Font:** Clean sans-serif. No decorative or display fonts.
- **Size:** 16–18px.
- **Line height:** 1.6–1.8.
- **Measure:** Max width 720px for long-form text blocks.

No decorative fonts. No one-off font sizes. Stick to the scale.

---

## 4. Spacing System

**Only these values:** `8px`, `16px`, `24px`, `40px`, `64px`.

- **8px** — Tight in-component spacing (icon to label, small gaps).
- **16px** — Default padding inside cards, between related elements.
- **24px** — Between sections within a panel, form field spacing.
- **40px** — Between major blocks (e.g. context header to workspace).
- **64px** — Page-level vertical rhythm, hero to content.

Never use arbitrary values (e.g. 13px, 27px). Whitespace is part of the design.

---

## 5. Global Layout Structure

Every page follows this order, top to bottom:

1. **Top Bar**
2. **Context Header**
3. **Primary Workspace + Secondary Panel**
4. **Proof Footer**

### 5.1 Top Bar
- **Left:** Project name (text only, no logo clutter).
- **Center:** Progress indicator — “Step X / Y” (e.g. Step 2 / 5).
- **Right:** Status badge — one of: **Not Started** | **In Progress** | **Shipped**. Single, consistent component.

### 5.2 Context Header
- **Headline:** Large serif, one line. Clear purpose.
- **Subtext:** One line. No hype, no marketing copy. Explain what this step does.

### 5.3 Primary Workspace (≈70% width)
- Main product interaction lives here.
- Clean cards, predictable components. No crowding. Use the spacing scale.

### 5.4 Secondary Panel (≈30% width)
- **Step explanation** — Short, scannable.
- **Copyable prompt box** — Monospace or clear font, easy to select and copy.
- **Actions:** Copy, Build in Lovable, It Worked, Error, Add Screenshot. Calm styling; no competing emphasis.
- Same border and padding rules as the rest of the system.

### 5.5 Proof Footer (persistent bottom section)
- **Checklist:** □ UI Built | □ Logic Working | □ Test Passed | □ Deployed.
- Each checkbox requires user proof (e.g. link, screenshot, confirmation). Not decorative — each item is a real gate.

---

## 6. Component Rules

### Buttons
- **Primary:** Solid fill `#8B0000`. White or off-white text. One primary per context when possible.
- **Secondary:** Outlined (border same as accent), transparent background. For alternative actions.
- **Shared:** Same hover effect (e.g. slight darkening or opacity), same border radius on all buttons.

### Inputs
- Clean borders (1px, neutral from the palette). No heavy shadows.
- Clear focus state (e.g. border color or thin outline in accent). Accessible and visible.

### Cards
- Subtle border (1px). No drop shadows. Padding from spacing scale (e.g. 16px or 24px). Background same as page or one step darker if needed (still within the four colors).

### Borders & Radius
- One border radius value for all interactive surfaces (buttons, inputs, cards). Use it consistently.

---

## 7. Interaction Rules

- **Transitions:** 150–200ms, `ease-in-out`. Use for hover, focus, and state changes.
- **No bounce, no parallax, no decorative motion.** Motion supports clarity only.

---

## 8. Error & Empty States

### Errors
- Explain **what went wrong** and **how to fix it**. Never blame the user. Tone: calm, solution-oriented.

### Empty states
- Provide a **next action** (e.g. “Add your first item”, “Paste your prompt”). Never leave the user on a dead screen with no path forward.

---

## 9. Summary

- **Colors:** 4 max. Background, primary text, accent (deep red), success/warning muted.
- **Type:** Serif headlines, sans-serif body, 16–18px, max 720px for text.
- **Space:** 8, 16, 24, 40, 64px only.
- **Layout:** Top Bar → Context Header → Workspace (70%) + Panel (30%) → Proof Footer.
- **Components:** Consistent primary/secondary buttons, clean inputs, subtle cards, one radius, one transition timing.
- **Voice:** Calm, intentional, coherent, confident. One mind designed it.
