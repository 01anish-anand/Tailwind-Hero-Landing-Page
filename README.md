# Tailwind Hero Landing Page — Project Workspace

A structured Hero Landing Page built strictly with **Tailwind CSS CDN** and zero custom CSS, demonstrating Tailwind positioning utilities (`sticky`, `relative`, `absolute`, `fixed`), layering (`z-index`), shadows, and spacing.

## Folder Structure

```text
tailwind-hero-landing-page/
├── index.html
├── README.md
└── assets/
    └── images/
        ├── dashboard-preview.png
        ├── avatar-1.svg
        ├── avatar-2.svg
        └── avatar-3.svg
```

## Implemented Requirements

- **Sticky Navbar (`sticky top-0 z-50`)**: Left logo (`✦ Project`), right navigation links (`Product`, `Solutions`, `Resources`, `Pricing`, `Log in`), and primary CTA (`Get AI free.`).
- **Hero Section**: Gradient background transitioning from light orange (`from-orange-50`) to white (`to-white`), centered headline (`Write, plan, share.` / `With AI at your side.`), and descriptive subtext.
- **Call-To-Action Buttons**: Horizontal layout built with `relative` and `absolute` positioning (`Get AI free →` and `Request a demo`).
- **Dashboard Preview & Floating Cards**:
  - Parent `relative` container with centered `absolute` main dashboard image (`z-10`).
  - Three `absolute` floating cards (`z-20`, `shadow-lg`):
    1. **Tasks Card** (`📋` + `"12 tasks completed today"`)
    2. **Project Status Card** (`✓` + `"On Track"`)
    3. **Team Activity Card** (User avatars + `"+5 online"`)
- **Fixed Chat Widget**: Bottom-right chat button using `fixed bottom-6 right-6 z-50`.

## How to Run

Open `index.html` directly in any modern web browser (internet access is required to load the Tailwind CSS CDN).
