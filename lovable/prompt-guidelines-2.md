# Lovable Prompting Guide
*A practical specification for writing high-quality prompts that bootstrap an application idea using Lovable.*

---

# 1. Purpose

This document defines **how to write effective prompts for Lovable** when starting a new application.

A strong Lovable prompt should:

- Define the **emotion of the product**
- Provide **design context**
- Describe **behavior and interaction**
- Anchor the design in **references and systems**
- Encourage **creative collaboration**

The goal is to help Lovable generate a **coherent product foundation**, not just isolated UI components.

---

# 2. Core Prompting Philosophy

Lovable works best when prompts are written **like a design brief**, not like a technical command.

### Write prompts like you are briefing a talented design intern.

Your prompt should be:

- **Intent-driven**
- **Emotionally descriptive**
- **Context-aware**
- **System-oriented**
- **Interaction-aware**

Avoid micromanaging layouts.

Focus on **experience and feeling**.

---

# 3. Prompt Structure (Recommended Format)

Use this structure when writing a Lovable bootstrap prompt.

```
Intent
Product Feeling
User Context
Design System
Key Screens / Scenes
Interaction Behavior
References
Constraints
```

Example template:

```
Intent:
Build a productivity app that helps users organize tasks without feeling overwhelmed.

Product Feeling:
Feels like a calm studio in Copenhagen — minimal, warm, intentional, and focused.

User Context:
Busy professionals managing many small tasks during the day.

Design System:
Whitespace-driven layout with soft neutral tones and gentle motion.

Key Scenes:
- Task dashboard
- Quick task capture
- Focus mode

Interaction Behavior:
Completing a task triggers a subtle celebration animation.

References:
Linear, Apple Reminders, Notion task UI.

Constraints:
Minimal distractions. Mobile-first layout.
```

---

# 4. Start With Emotion (Most Important Rule)

Always define **how the product should feel before what it does**.

Example:

Bad:

```
Create a dashboard with task cards and buttons.
```

Good:

```
Create a calm task management interface that feels quiet and intentional.
Large whitespace, gentle animations, and minimal visual clutter.
```

Emotion drives:

- color choices
- typography
- spacing
- interaction design
- motion style

Example emotional anchors:

| Emotion | Keywords |
|------|------|
| Calm | airy, soft gradients, gentle motion |
| Premium | refined, layered depth, elegant spacing |
| Playful | bold colors, oversized shapes, lively motion |
| Technical | monospace fonts, grid layouts, dark UI |
| Editorial | strong typography, large margins |

---

# 5. Think in Scenes, Not Screens

Lovable performs better when prompts describe **moments**, not just UI elements.

Bad:

```
Add a modal window.
```

Good:

```
When a user creates their first task, a modal softly slides up welcoming them and explaining the next step.
```

Scenes describe:

- context
- motion
- purpose
- emotional moment

Examples of scenes:

- onboarding moment
- finishing a task
- encountering an empty state
- recovering from an error
- completing a workflow

---

# 6. Prompt Behavior, Not Just Layout

Design quality improves when interaction is described.

Examples:

```
The button slightly lifts when hovered.
```

```
Cards animate into place when the page loads.
```

```
A success animation appears after saving.
```

Describe:

- hover states
- transitions
- animations
- loading states
- feedback interactions

This creates **delight instead of static UI**.

---

# 7. Design Emotional Moments

Great prompts define **key emotional experiences**.

Examples:

### Onboarding

```
Onboarding should feel like a calm welcome.
Friendly microcopy and simple progress steps.
```

### Success moment

```
Completing a goal triggers a gentle celebration animation.
```

### Empty state

```
Empty state should encourage the user with positive messaging instead of feeling blank.
```

### Error state

```
Errors should feel helpful, not punishing.
Provide a clear next step.
```

These moments strongly affect **user retention and satisfaction**.

---

# 8. Provide Context For Design Consistency

Lovable can maintain system consistency when context is provided.

Example:

```
Use the same card layout as the dashboard but smaller.
```

```
Keep typography consistent with the onboarding screens.
```

Context helps Lovable maintain:

- consistent spacing
- visual hierarchy
- shared components
- coherent UI system

---

# 9. Use Design References

Lovable understands references to well-known products.

Examples:

```
Style the pricing layout similar to Apple's pricing grid.
```

```
Navigation structure similar to Notion.
```

```
Interaction polish similar to Linear.
```

References anchor:

- layout
- motion
- typography
- product tone

---

# 10. Think Systems Before Screens

Define the **design system first**.

Prompt global styles before screens.

Example:

```
Define the global style system:

Typography:
Clean geometric sans-serif.

Color palette:
Soft neutral background with warm accent colors.

Layout:
Whitespace driven with generous spacing.

Motion:
Gentle transitions around 200ms.
```

After defining the system, prompt screens like:

- dashboard
- settings
- onboarding
- analytics

---

# 11. Use Metaphors

Metaphors help Lovable capture the **product vibe**.

Examples:

```
Feels like Apple Notes meets Airbnb.
```

```
Like a digital Moleskine notebook.
```

```
Like a quiet design studio.
```

Metaphors quickly communicate:

- visual style
- interaction feel
- product personality

---

# 12. Give Lovable a Role

You can prompt collaboration.

Example:

```
Act like my product design partner.
Challenge anything that feels cluttered.
```

This improves iteration quality.

---

# 13. Iterate Using Emotion

Instead of adjusting UI mechanically:

Bad:

```
Make buttons bigger.
```

Better:

```
Make the interface feel lighter and more breathable.
```

Emotion-led iteration improves design coherence.

---

# 14. Prompt Examples

### Example 1 — Minimal Productivity App

```
Build a minimal task manager for focused work.

Feeling:
Quiet, calm, and distraction free.

Design:
Whitespace-driven interface with neutral colors.

Interactions:
Tasks gently fade away when completed.

References:
Linear and Apple Reminders.

Goal:
Help users focus on one task at a time.
```

---

### Example 2 — Premium Landing Page

```
Create a cinematic landing page for a premium wellness brand.

Feeling:
Elegant, calm, and luxurious.

Design:
Soft gradients, serif typography, generous spacing.

Sections:
Hero, benefits, testimonials, pricing.

Motion:
Subtle parallax and fade-in animations.

References:
Apple product pages and high-end fashion sites.
```

---

### Example 3 — Developer Tool

```
Design a developer documentation platform.

Feeling:
Technical, efficient, and calm.

Design:
Dark theme with monospace typography.

Interactions:
Keyboard navigation and fast search.

References:
Stripe docs and Vercel documentation.
```

---

# 15. Common Prompt Mistakes

Avoid these mistakes.

### Too literal

Bad:

```
Add a blue button on the left side.
```

---

### No emotional context

Bad:

```
Build a dashboard with charts.
```

---

### Over-specifying layout

Bad:

```
Put three cards in a row and two below.
```

---

### Missing interaction

Bad:

```
Create a modal popup.
```

Good prompts describe **experience, not geometry**.

---

# 16. Prompt Checklist

Before submitting a Lovable prompt, check:

- [ ] Does it define **emotion**?
- [ ] Does it explain **user context**?
- [ ] Does it include **interaction behavior**?
- [ ] Does it reference **design inspiration**?
- [ ] Does it describe **key scenes**?
- [ ] Does it define **global design system**?

If all answers are yes, the prompt is strong.

---

# 17. Golden Rule

The best Lovable prompts **design feelings, not features**.

Software is no longer differentiated only by what it does.

It is differentiated by **how it makes users feel while doing it**.

Design prompts accordingly.