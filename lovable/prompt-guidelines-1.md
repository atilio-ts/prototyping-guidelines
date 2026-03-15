# Lovable Prompt Specification
## How to Write High-Quality Prompts to Bootstrap an Application Idea

This document defines the structure and principles for writing prompts that generate high-quality applications using Lovable.

Lovable works best when prompts describe **intent, emotion, and systems**, not just UI elements or technical instructions.

The goal of a Lovable prompt is to behave like a **creative product brief**, guiding the system to produce an application that is technically coherent, visually consistent, and emotionally intentional.

---

# 1. Core Philosophy

## 1.1 Start With Emotion, Not Features

Every Lovable prompt should begin by defining **how the product should feel**.

Instead of describing buttons or layouts first, describe the emotional energy of the product.

Example:

> Feels like a calm studio in Copenhagen. Minimal, intentional, and warm. Every interaction feels thoughtful and quiet.

Emotion determines:

- typography
- spacing
- motion
- interaction design
- color palette

Emotion is the **foundation of the design system**.

---

## 1.2 Design Feelings, Not Interfaces

Good prompts describe **user moments**, not just UI elements.

Instead of:

> Add a button that completes the task

Describe:

> When a user completes a task, the interface celebrates with a subtle confetti animation and fades into focus mode.

This allows Lovable to design:

- motion
- transitions
- feedback
- emotional response

---

## 1.3 Think in Scenes, Not Screens

Avoid listing static UI pages.

Instead describe **flows and interactions**.

Example:

Bad:

- Dashboard
- Settings
- Profile

Better:

> The dashboard welcomes the user with a calm overview of their progress. Cards animate gently into place and the most important task is highlighted.

---

## 1.4 Prompt Behavior, Not Just State

Lovable understands **interaction dynamics**.

Good prompts describe:

- hover behavior
- animations
- transitions
- feedback

Example:

> The primary button should gently pulse on hover and compress slightly when clicked.

> Modals should slide upward with a spring animation.

These instructions create **delightful interactions**, not just functional interfaces.

---

# 2. Structure of a High-Quality Lovable Prompt

A good prompt should contain the following sections.

---

# 2.1 Mission Statement

Define the core purpose of the product.

Structure:

```
I want to build a [type of app] that helps [target audience] achieve [goal].

The product should feel [emotional adjectives] and express
[core emotional values].
```

Example:

```
I want to build a productivity platform that helps startup founders manage their daily focus and goals.

The product should feel calm, focused, and quietly confident.
```

---

# 2.2 Emotional Thesis

Define the emotional direction of the product.

Example:

```
Feels like a quiet creative studio.
Minimal, intentional, and thoughtful.
The interface should reduce anxiety and create focus.
```

Emotion will influence:

- layout density
- typography
- motion
- color

---

# 2.3 Target Audience

Define 2–3 specific user groups.

Example:

- Startup founders managing multiple projects
- Indie hackers building SaaS products
- Designers who want simple task management

---

# 2.4 Core Product Features

Describe **key functionality and flows**.

Each feature should include:

- what it does
- why it exists
- how it should feel

Example:

### Dashboard
A clean overview of the user's active projects and tasks.

The layout should feel spacious and calm, prioritizing the most important work.

### Task Manager
Users can create tasks and group them into projects.

Completing a task should trigger a soft success animation.

### Focus Mode
A distraction-free view showing only the current task.

The interface fades away unnecessary elements.

---

# 2.5 Screens and Pages

Describe major sections of the application.

Example:

- Homepage
- Dashboard
- Project View
- Settings
- Profile

Focus on **user experience**, not technical implementation.

---

# 2.6 Design System

Define the global visual rules.

Lovable performs best when **global styles are defined before screens**.

---

## Typography

Define a hierarchy.

Example:

```
H1 — Large bold heading
H2 — Section title
H3 — Subsection
Body — Standard reading text
Caption — Small helper text
```

Typography should match emotional tone.

Examples:

Calm:
- Soft sans-serif
- High line-height
- Spacious layout

Premium:
- Serif headings
- Geometric sans body

Technical:
- Monospace accents

---

## Color System

Define a palette.

Example:

```
Primary: #6C63FF
Accent: #FFB86B
Background: #F7F7FB
Surface: #FFFFFF
Text: #1A1A1A
```

Explain emotional purpose.

Example:

> A soft lavender primary creates calm focus while warm accents add subtle energy.

---

## Layout and Spacing

Use an **8pt grid system**.

Spacing influences emotional tone.

Examples:

Calm products:
- large whitespace
- slow visual rhythm

Productivity tools:
- tighter spacing
- higher density

---

## Motion and Interactions

Motion should be subtle and meaningful.

Examples:

- Hover states
- Focus transitions
- Success feedback

Recommended timing:

```
Micro interactions: 150–200ms
Transitions: 200–300ms
```

Motion should feel **natural and supportive**, never distracting.

---

# 3. Writing Better Prompts

## 3.1 Use Emotional Keywords

Words that influence style:

- tactile
- editorial
- cinematic
- confident
- joyful
- calm
- futuristic
- premium
- minimal

---

## 3.2 Use Design References

Reference strong design systems.

Examples:

- Apple style typography
- Notion layout structure
- Linear interaction patterns

This helps Lovable anchor design decisions.

---

## 3.3 Use Metaphors

Metaphors communicate tone effectively.

Examples:

- "Feels like Apple Notes meets Airbnb"
- "Like a digital Moleskine notebook"

---

## 3.4 Give Lovable a Role

Prompts work better when Lovable has a role.

Example:

```
Act as a thoughtful product designer and engineer.
Challenge design decisions if they feel inconsistent.
```

---

# 4. Emotional UX Principles

Modern products should optimize for **emotional experience**, not just efficiency.

Key principles:

### Kindness

Interfaces should support users rather than pressure them.

Examples:

- Friendly empty states
- Helpful error messages
- Undo actions

---

### Forgiveness

Allow users to recover from mistakes.

Example:

- Undo actions
- Confirmation prompts

---

### Encouragement

Celebrate progress.

Example:

- subtle success animations
- supportive microcopy

---

### Calmness

Avoid overwhelming users.

Example:

- gentle notifications
- clean layouts

---

# 5. Example Prompt Template

```
💡 Lovable App Prompt: [Project Name]

Mission:
I want to build a [type of app] that helps [audience] achieve [goal].

Emotion:
The product should feel [adjectives].

Target Audience:
- User type 1
- User type 2

Core Features:
- Dashboard
- Feature 2
- Feature 3

Design System:
Typography
Colors
Spacing
Motion

Pages:
- Homepage
- Dashboard
- Feature page

Optional AI Features:
Describe any AI assistant or automation.

Technical Stack:
Frontend: React + TypeScript
UI: shadcn/ui + Tailwind
Backend: Lovable Cloud
Auth: Email or Google OAuth
```

---

# 6. Prompt Writing Checklist

Before using a Lovable prompt, confirm:

- Emotion defined before features
- Target audience clearly stated
- Core flows described
- Global design system defined
- Motion and interactions included
- UX moments described
- Tone and microcopy considered

---

# 7. Final Principle

The best Lovable prompts are **creative briefs**, not instructions.

Instead of telling the system **what components to build**, explain:

- what the product does
- how users should feel
- how the system should behave

Great software is not just functional.

It is **emotionally intelligent**.