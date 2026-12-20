# App Website

**Agent Skill · App Website Development**

Build a product website around your real app.

Use current screenshots and product facts to plan the page, choose a visual direction, and build a responsive site in your existing stack.

## See the approach

[![HowDay website showcase with its original product interface](docs/assets/howday-preview.jpg)](https://howdayapp.com/)

[Visit HowDay](https://howdayapp.com/) · [Read the showcase notes](examples/howday.md)

HowDay is Jessica's existing app website and a reference for the approach. The screenshot preserves the original Chinese interface. It illustrates the layout and does not benchmark a new build.

## Eight-stage workflow

Use the whole workflow for a new site or revisit the stages affected by a product update. The stages guide the work. Each app gets its own page structure, copy, colors, and fonts.

| Stage | What you get |
| --- | --- |
| 01 · Positioning | A clear audience, problem, product advantage, and primary action |
| 02 · Product review | A check of current screens, changed features, and outdated assets |
| 03 · Content plan | An ordered outline with headings, supporting copy, and a matching demo for each section |
| 04 · Visual design | Brand direction, color, typography, spacing, navigation, hero, feature cards, and responsive motion |
| 05 · Languages and downloads | Locale and storefront choices, localized assets, and verified download paths |
| 06 · Preview | A browsable hero and one representative feature card for desktop and mobile review |
| 07 · Build and acceptance | A working site, browser evidence, and a list of remaining gaps |
| 08 · Launch and updates | An authorized deployment with live checks, or a handoff for later publication |

For example, if your latest release combines two screens, the skill checks the new entry point before reusing an older demo. It also checks related copy, translations, and help text.

## Quick start

Install with the [Skills CLI](https://github.com/vercel-labs/skills), using its supported Node.js version.

```bash
npx skills add JessicaLiu996/app-website --skill app-website
```

Choose your agent and open the website project. Include your app name, current screenshots, supported features, and download link in a request like this.

```text
Use $app-website to prepare a website for my app.
Use the product assets and feature notes in this project.
Check the current product screens and propose the page copy and design.
After I approve the plan, build the hero and one feature section for
desktop and mobile review. Keep the current stack and leave the site unpublished.
```

The first response should identify the intended visitor, outline each section with its matching product screen, and flag missing material.

The installable package is [`skills/app-website/`](skills/app-website/). You can also copy that entire directory into your agent's configured skill directory, then reload skills or start a new session. This package was prepared and checked in Codex. Other clients have not been behaviorally tested.

## What to provide

| Input | Why it matters |
| --- | --- |
| App name, icon, wordmark, and brand assets | Keep the website recognizable and accurate |
| Current screenshots or screen recordings | Show the product as it actually works |
| Confirmed features and intended audience | Write claims the product can support |
| Real download and support destinations | Give visitors working next steps |
| Existing website source, if available | Reuse your stack and avoid rebuilding unnecessarily |

## Requirements and limitations

The agent needs access to the website source, your approved assets, and a browser for visual verification. Build tools depend on the existing project.

The scope covers the product website. Preserve the real app interface and use verified product claims. Backend development and store artwork are separate tasks. Publishing a site requires explicit authorization.

## Inside the skill

- [`SKILL.md`](skills/app-website/SKILL.md) covers all eight stages.
- [Structure and visual reference](skills/app-website/references/structure-and-visual.md) details the shared type scale and brand-specific design decisions.

Created by [Jessica](https://github.com/JessicaLiu996). HowDay branding and product screenshots remain associated with HowDay.

## License

Skill instructions and source code are available under the [MIT License](LICENSE).
HowDay branding and product screenshots are excluded from this code license and remain associated with HowDay.
