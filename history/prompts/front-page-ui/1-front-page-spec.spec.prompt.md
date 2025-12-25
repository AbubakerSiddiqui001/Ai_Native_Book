---
id: 1
title: Front Page Spec
stage: spec
date: 2025-12-19
surface: agent
model: Claude Sonnet 4.5
feature: front-page-ui
branch: 5-front-page-ui
user: user
command: /sp.specify
labels: ["specification", "ui", "ux", "frontend", "docusaurus"]
links:
  spec: specs/5-front-page-ui/spec.md
  ticket: null
  adr: null
  pr: null
files:
 - specs/5-front-page-ui/spec.md
 - specs/5-front-page-ui/checklists/requirements.md
tests:
 - spec validates against requirements checklist
 - all functional requirements defined
 - success criteria are measurable
---

## Prompt

Update the front page UI with strict non-breaking constraints. Preserve all existing global behavior.

### GLOBAL CONSTRAINTS (VERY IMPORTANT)

* **Do NOT remove or modify**:

  * Dark mode / Light mode toggle
  * Theme switching behavior
  * Existing logo (no change in image, size, or placement)
  * Header navigation structure
* All existing functionality must remain intact.
* Only update the sections explicitly listed below.

---

### RESPONSIVENESS (MANDATORY)

* The entire UI must be **fully responsive**.
* Ensure proper layout and readability on:

  * Desktop / Laptop
  * Tablet
  * Mobile devices
* Hero section behavior:

  * Desktop: text on left, robot image on right
  * Tablet: stacked layout with balanced spacing
  * Mobile: text first, image below; no overflow or clipping
* Buttons, sidebar, and navigation must remain usable and visually consistent across all screen sizes.

---

### ANIMATIONS (MANDATORY, CLEAN & PROFESSIONAL)

* Add **smooth, modern animations** without affecting performance.
* Animation guidelines:

  * Use **subtle fade-in + slide-up** animations for sections on scroll.
  * Hero text should animate in sequence (title → subtitle → button).
  * Robot image should have a **gentle entrance animation** (fade-in or slight scale).
  * Buttons should have **soft hover animations** (scale / glow / opacity).
  * Sidebar and navigation items should use **light hover and active-state animations**.
* Animations must:

  * Feel natural and non-distracting
  * Respect reduced-motion preferences if available
  * Work correctly in both **dark and light modes**
* Avoid excessive or flashy animations.

---

### HERO SECTION

* Set hero section height to **100vh (full laptop screen height)**.
* Background color: **light black / very dark gray** (theme-aware).
* Layout:

  * **Left side:** text content
  * **Right side:** robot image (PNG/WebP, **no background**, image only)
* Text styling:

  * All hero text color: **white**
  * Replace existing hero title with:
    **"Physical AI & Humanoid Robotics"**
  * Subtitle below it:
    **"Comprehensive Course on ROS 2, Simulation, NVIDIA Isaac, and Vision-Language-Action Models"**
* Add a **rounded glass-morphism button** below the text:

  * Text: **"Discover Article"**
  * Text color: **black**
  * Style: light grey glass-morphism (blur, transparency, subtle border)
  * Action: navigate / scroll to **"ROS 2 Fundamentals"**
* Apply **glass-morphism UI style** (light grey) to:

  * Buttons
  * Sidebar items
  * Navigation UI elements
* Ensure glass styling works correctly in **both dark and light modes**.

---

### MODULES SECTION

* Replace old content placement with **four modules only**, keeping the same card/grid layout as before.
* Display the following modules:

  1. ROS 2 Fundamentals
  2. Advanced Simulation
  3. NVIDIA Isaac Platform
  4. Vision-Language-Action Models
* Only update text and visuals; **do not change layout logic**.
* Background color: **light grey** (theme-aware).
* Cards must wrap and stack cleanly on smaller screens.
* Apply **hover + entrance animations** to module cards.

---

### FOOTER

* Keep footer UI **unchanged**.
* Replace the Resources list with:
  **Resources**

  * ROS 2 Documentation
  * NVIDIA Isaac
  * Gazebo Simulation

---

### FINAL RULES

* Do not refactor unrelated files.
* Do not change routing, theme provider, or config files unrelated to UI.
* No regressions allowed.
* Apply minimal, precise changes only where specified.

## Response snapshot

Successfully created the complete specification for updating the front page UI with strict non-breaking constraints. The specification includes:
- User Story 1: Enhanced Front Page Experience (P1) - covering responsive design, animations, and hero section
- User Story 2: Module Discovery (P2) - covering the four modules section with hover animations
- User Story 3: Navigation and Accessibility (P3) - ensuring existing functionality remains intact
- 12 functional requirements (FR-001 to FR-012)
- 8 key entities definition
- 10 success criteria (SC-001 to SC-010)
- Acceptance scenarios for each user story
- Quality checklist validation

## Outcome

- ✅ Impact: Complete specification created for front page UI update with non-breaking constraints
- 🧪 Tests: All requirements validated against quality checklist
- 📁 Files: Created spec.md and requirements checklist in 5-front-page-ui feature directory
- 🔁 Next prompts: Ready for planning phase with /sp.plan
- 🧠 Reflection: Successfully followed SDD approach with proper artifact creation

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS - all requirements met
- Prompt variant (if applicable): Standard specification creation
- Next experiment (smallest change to try): Begin implementation planning with /sp.plan