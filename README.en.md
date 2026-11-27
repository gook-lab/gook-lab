<div align="center">

[한국어](./README.md) · **English**

# Seongguk Yoon | Frontend Engineer

### FEYS-LAB
<sub>Frontend · Yoon Seongguk Lab</sub>

### I turn complex products into verifiable systems
### and leave solutions the whole team can reuse.

`React` · `TypeScript` · `Next.js` · `Testing` · `Frontend Architecture`

[Portfolio](https://seonggukyoon-portfolio.vercel.app/) · [Resume](https://app.notion.com/p/Frontend-Engineer-2240958387f480318d17ff5cad933e03) · [Email](mailto:ym0520047@gmail.com)

</div>

---

## 👋 About Me

Hello, I am Seongguk Yoon, a frontend engineer with six years of experience building web products with React and TypeScript.

I have worked on consumer web services, mobile WebViews, operations dashboards, and enterprise products. My responsibilities have ranged from login and identity verification to data-driven result screens and operational workflows. I currently develop a browser-rendering SDK and the web products built on top of it.

When I change a product, I also define how to verify that its behavior remains correct. I turn production incidents into tests and automation, then document the decisions so the same problem is less likely to return.

---

## 🧭 What I Do

- **Product development**: Build consumer web services, WebViews, operations dashboards, and B2B enterprise products with React, Next.js, and TypeScript, including standardized interfaces between WebViews and native apps.
- **State and data flow**: Manage server state with TanStack Query and choose Zustand, Redux, or Jotai according to the scope and lifetime of client state.
- **Components and libraries**: Turn recurring UI and product capabilities into reusable components and npm packages, then share interaction rules with designers and product managers through Storybook.
- **Quality automation**: Convert production failures and regressions into Vitest, Testing Library, and Playwright checks connected to CI.
- **Performance and accessibility**: Measure bundle and rendering costs, optimize loading, fonts, and images, and verify the result with Lighthouse and browser tests.

---

## 🏢 Current Work

### Sonix Health — B2B Enterprise Web

I develop AI-assisted analysis products and operational tools used by healthcare organizations. I helped replace an external viewer dependency with an in-house SDK and now maintain the rendering, decoding, measurement, and package delivery needed by the product.

- Split a **150K-line product frontend** by feature and expanded TypeScript validation coverage
- Maintain **10 CI validation steps** based on real production incidents and regressions
- Designed reusable component-test and Playwright end-to-end structures shared across services
- Designed shared authorization, routing, and middleware patterns adopted by multiple frontend services
- Consolidated technical documentation for **17 services and 276 ADRs** into a shared documentation hub

[Ontact Health](https://www.ontacthealth.com/kr/index.php) · [Sonix Health](https://www.sonixhealth.ai/ko)

---

## 🧸 Selected Projects

<table>
  <tr>
    <td width="33.33%" valign="top">
      <a href="https://feys-arcade.vercel.app"><img src="./assets/projects/feys-arcade.png" alt="FEYS Attic Arcade cover" width="100%" /></a>
      <br /><strong>FEYS Arcade</strong><br />
      <sub>A hub where ten browser games I built run instantly, no install</sub><br />
      <a href="https://feys-arcade.vercel.app">Play</a> · <a href="https://feys-assets.vercel.app">Assets</a>
    </td>
    <td width="33.33%" valign="top">
      <a href="https://github.com/gook-lab/orca-agent-scheduler"><img src="./assets/projects/agent-scheduler.png" alt="Agent Scheduler panel with schedules grouped by terminal" width="100%" /></a>
      <br /><strong>Agent Scheduler</strong><br />
      <sub>An Orca plugin that sends prompts to AI agent terminals at set times</sub><br />
      <a href="https://github.com/gook-lab/orca-agent-scheduler">Code</a> · <a href="https://github.com/gook-lab/orca-agent-scheduler/releases">Releases</a>
    </td>
    <td width="33.33%" valign="top">
      <a href="https://pig-ma.vercel.app"><img src="./assets/projects/pig-ma.png" alt="pig-ma infinite canvas" width="100%" /></a>
      <br /><strong>pig-ma</strong><br />
      <sub>An infinite canvas for shapes, rich text, connectors, and comments</sub><br />
      <a href="https://github.com/gook-lab/pig-ma">Code</a> · <a href="https://pig-ma.vercel.app">Demo</a>
    </td>
  </tr>
</table>

### 🕹️ FEYS Arcade — Ten Browser Games · Shared Asset Hub

[FEYS Attic Arcade](https://feys-arcade.vercel.app) gathers the games I build in one place. It collects each game's deploy status and latest update onto its card and keeps patch notes in Korean and English. The 3D models, sprites, and sounds the games use live in an [asset hub](https://feys-assets.vercel.app), versioned and license-checked as bundles.

| Game | Description | Stack |
| --- | --- | --- |
| [Rift Dungeon](https://rift-dungeon.vercel.app) | A 2.5D pixel beat 'em up built on launches, counters, and combos | Phaser 3 · TypeScript |
| [Lantern Keep](https://lantern-keep.vercel.app) | A 3D tower defense where you fight as a hero and grow towers to guard the lantern | three.js · React · TypeScript |
| [Moonhalo](https://moonhalo-gamma.vercel.app) | A 3D horde survival game where two weapons merge into a new one | three.js · TypeScript |
| [Crypt Survivors](https://crypt-survivors-delta.vercel.app) · [Code](https://github.com/gook-lab/crypt-survivors) | A bullet-heaven roguelite balanced through a renderer-free simulation | PixiJS 8 · JavaScript · Vitest |
| [Water Balloon Arcade](https://water-balloon-arcade-ebon.vercel.app) · [Code](https://github.com/gook-lab/water-balloon-arcade) | A 2D pixel arcade game about trapping rivals with water blasts on a grid | React · JavaScript · Canvas |
| [Dokkaebi Quest](https://dokkaebi-quest.vercel.app) | A martial-arts side-scrolling RPG built on chained skills | Phaser 3 · React · Supabase |
| [Oil Traveler](https://oil-forest.vercel.app) · [Code](https://github.com/gook-lab/oil-traveler) | A first-person walk through any place on the map, painted in oil brushstrokes | three.js · JavaScript |
| [Dotori Isle](https://dotori-isle.vercel.app) | A life sim whose island day follows the real-world clock | React Three Fiber · TypeScript |
| [Voxel Dungeon](https://voxel-dungeon.vercel.app) | A voxel sandbox that leads into isometric dungeon runs | React Three Fiber · TypeScript |
| [Dragon Crypt](https://dungeon-craft-nine.vercel.app) | A dungeon RPG where you choose to defeat or spare each foe | PixiJS · JavaScript |

### 🧰 Libraries & Tools — Components · Canvas · Developer Tools

| Project | Description | Stack |
| --- | --- | --- |
| [modul](https://github.com/gook-lab/modul) | A headless React component library designed to remain extensible by each product | React · TypeScript · Radix UI · Storybook |
| [pig-ma](https://github.com/gook-lab/pig-ma) · [Demo](https://pig-ma.vercel.app) | An infinite-canvas library with shapes, rich text, connectors, and comments | React · Konva · Zustand · Tiptap |
| [Agent Scheduler](https://github.com/gook-lab/orca-agent-scheduler) | An Orca plugin that sends prompts to Claude Code, Codex, or Gemini CLI terminals at set times, waits until the terminal is idle, and records a one-line result | TypeScript · Orca Plugin API |
| [SysPulse](https://github.com/gook-lab/syspulse) | A macOS menu-bar app for viewing AI-session and process resource use, input waits, and worktrees | Swift · SwiftUI · AppKit |

### 🌱 Apps — Everyday Web Apps

| Project | Description | Stack |
| --- | --- | --- |
| [myeongri-seojae](https://github.com/gook-lab/myeongri-seojae) · [Demo](https://saju-blond-six.vercel.app) | A Korean fortune-analysis service for exploring ten-year cycles and yearly changes | React · TypeScript · Tailwind CSS |
| [nihongo](https://github.com/gook-lab/nihongo) · [Demo](https://nihan-go-test.netlify.app/) | A Japanese-learning PWA combining spaced repetition with an AI tutor | React · Firebase · IndexedDB · Gemini |
| [Lunch Picker](https://github.com/gook-lab/lunch-app) · [Demo](https://lunch-app-fawn.vercel.app) | A team lunch app that separates candidate selection from game presentation | React · TypeScript · Firebase · Kakao Maps |
| [Room Simulator](https://github.com/gook-lab/room-simulator) · [Demo](https://roomcast-flame.vercel.app) | A 3D interior planner: draw a 2D floor plan, then walk through it in first person | React · React Three Fiber · Zustand |

See my [portfolio](https://seonggukyoon-portfolio.vercel.app/) for more projects and detailed implementation notes.

---

## 🛠️ Skills

| Category | Technologies |
| --- | --- |
| Language | TypeScript · JavaScript |
| Framework & Library | React · Next.js · Vite · Vue.js |
| State & Data | TanStack Query · Zustand · Redux · Jotai |
| UI | Tailwind CSS · Radix UI · Emotion · Storybook |
| Testing & Monitoring | Vitest · Testing Library · Playwright · Sentry |
| Rendering | WebGL2 · WebCodecs · Canvas · PixiJS |
| Delivery | GitHub Actions · GitLab CI · npm · Nexus · Vercel |

---

## 🔍 How I Work

- Define a concrete comparison point before changing existing behavior.
- Preserve incidents and regressions as tests that protect future changes.
- Turn repeated solutions into documentation and shared tools the team can reuse.
- Discuss requirements, user experience, and technical constraints with product managers and designers, then propose implementable alternatives.

---

<div align="center">

I verify the evidence behind each result and solve complex problems through testable design and engineering.

</div>
