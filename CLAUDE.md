CLAUDE.md — Zoo It App Rules
App Overview
Zoo It is a cute, minimal checklist app. Users add tasks, check them off, and unlock animal emoticons every 10 completed tasks. The unlocked animals display at the top of the page as a growing collection.

Core Features
Add tasks — text input + button to add items to the list
Check off tasks — checkbox/tick to mark complete (with satisfying visual feedback)
Remove tasks — delete button on each item (only on hover, keep UI clean)
Unlock animals — every 10 cumulative completed tasks unlocks the next animal emoticon
Animal display bar — top of page shows unlocked animals; locked ones shown as subtle placeholders (e.g., grey silhouette or ? bubble)
Progress indicator — show progress toward next unlock (e.g., "3/10 until next animal!")
Persistent state — save tasks and unlock progress to localStorage so nothing is lost on refresh
Animal Unlock Sequence
9 custom animal images from brand_assets/. One unlocked every 10 completed tasks:

1. brand_assets/chick.png (10 tasks)
2. brand_assets/duck.png (20 tasks)
3. brand_assets/bird.png (30 tasks)
4. brand_assets/mouse.png (40 tasks)
5. brand_assets/monkey.png (50 tasks)
6. brand_assets/fox.png (60 tasks)
7. brand_assets/koala.png (70 tasks)
8. brand_assets/cow.png (80 tasks)
9. brand_assets/panda.png (90 tasks)

All images are PNGs with transparency. Display them at ~48px size in the animal bar.
When an animal is unlocked, play a brief celebration animation (bounce + scale). Locked animals show as a soft grey circle with ?.

Color Palette (Exact Values — No Substitutions)
Teal: #5BBFB5 (primary actions, checkboxes, progress bar fill)
Pink: #F2A7B3 (accents, hover states, unlock celebrations, delete button)
Cream: #FFF8F0 (page background)
Dark text: #3D3D3D (body text, task items)
Light border/muted: #E8E0D8 (input borders, dividers, subtle UI)
White: #FFFFFF (card/surface background)
Do NOT use any Tailwind default palette colors. Only use these defined values.

Typography
Headings / App title: 'Fredoka One' or 'Baloo 2' from Google Fonts — rounded, friendly, cute
Body / Task text: 'Nunito' or 'Quicksand' from Google Fonts — clean, rounded sans-serif
Heading tracking: -0.02em
Body line-height: 1.6
Task text size: 16px minimum for readability
Design Personality
Cute but not childish — think Notion meets Tamagotchi
Rounded corners everywhere: border-radius: 12px on cards, 8px on buttons, full on checkboxes
Soft, color-tinted shadows: use teal or pink at low opacity (e.g., 0 4px 16px rgba(91,191,181,0.12))
No hard black borders — use the muted #E8E0D8 for all borders
Generous whitespace — let elements breathe
Max content width: 480px, centered on page
Layout (Top to Bottom)
Header — app name "Zoo It" + small tagline ("check it off, collect them all!")
Animal bar — horizontally scrollable or wrapping row of animal slots
Progress bar — thin, rounded bar showing X/10 toward next unlock, with label
Input area — text input + "Add" button, side by side
Task list — vertical list of tasks, each with checkbox + text + delete icon
Empty state — when no tasks exist, show a friendly message ("Add your first task! 🌱")
Interaction Details
Adding a task: press Enter or click Add. Clear input after adding. Do not allow empty tasks.
Checking a task: checkbox animates (scale pop). Task text gets a strikethrough with reduced opacity. Completed count increments. Check if unlock threshold reached.
Unchecking a task: allowed. Completed count decrements. Animals already unlocked stay unlocked (no taking back!).
Removing a task: if the task was completed, completed count decrements. Smooth fade-out animation on removal.
Unlock moment: when completed count crosses a multiple of 10, the newly unlocked animal bounces in with a brief confetti-like sparkle or pop. Show a small toast: "You unlocked 🐣!"
Animations
Only animate transform and opacity — never transition-all
Checkbox check: transform: scale(1.2) then back to 1, 150ms ease-out
Task add: slide down + fade in, 200ms
Task remove: fade out + slide up, 200ms
Animal unlock: transform: scale(0) → scale(1.15) → scale(1), 400ms spring easing
Progress bar: smooth width transition, 300ms ease
Interactive States
Every clickable element must have hover, focus-visible, and active states
Add button hover: darken teal slightly + lift shadow
Delete icon: hidden by default, visible on task row hover, pink on hover
Checkbox focus: teal outline ring
Technical Rules
Single index.html, all styles inline unless user says otherwise
Tailwind CSS via CDN: <script src="https://cdn.tailwindcss.com"></script>
Configure Tailwind with custom colors in a tailwind.config script block — do not use arbitrary values everywhere
Google Fonts loaded via <link> in <head>
All state in localStorage — keys: zooitTasks, zooitCompletedCount
No frameworks, no build tools — vanilla HTML/CSS/JS
Mobile-first responsive — works beautifully on phone screens
localStorage Schema

{
  "zooitTasks": [
    { "id": "uuid", "text": "Buy groceries", "completed": false }
  ],
  "zooitCompletedCount": 14
}
completedCount is cumulative and only goes up (even if tasks are deleted). This ensures animals stay unlocked permanently.

Hard Rules
Do NOT add features not listed here
Do NOT use default Tailwind blue/indigo/slate as any color
Do NOT use transition-all
Do NOT skip the animal unlock animation
Do NOT allow unlocked animals to be re-locked
Do NOT forget localStorage persistence
Keep it simple — one page, no routing, no backend
Always serve via node serve.mjs on localhost before screenshotting
Screenshot and compare at least twice before calling it done
