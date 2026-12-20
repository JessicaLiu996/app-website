---
name: app-website
description: Plan, build, or update a responsive product website for an app. Use for positioning, section copy, genuine product demos, visual design, localization, download flows, browser review, and authorized site updates. Adapt the website to the current app and release.
license: MIT
---

# App Website

Help visitors understand who the app serves, see it in use, and reach the right download. Use the eight stages below to organize the work. The number and order of sections on the website depend on the product.

Start with the user's latest request, applicable project instructions, and the existing site and brief. Identify the target app, version, and requested deliverable. For a focused revision, revisit only the affected decisions and checks. Reuse settled choices that still apply. Ask only about missing information that changes the result.

If the user asks for a plan or copy, deliver that in the conversation and stop before editing files. Before writing files, identify the requested output and how you will verify it. For implementation, reuse the site's stack and the project's existing brief, typically `design/website/brief.md` or `design/website/<app-id>/brief.md` in a shared workspace. Carry forward approved project choices, sources, and open questions. Keep current decisions separate from dated history. Change reusable skill defaults only on explicit request. Keep app code, store artwork, and unrelated projects outside the edit.

## 01 Product positioning

Identify the category, target audience, situation, and obstacle that brings someone to the app. Describe what they do today, the outcome they want, and the specific experience that makes this app worth choosing. Back comparisons with evidence and keep unverified competitive claims out of public copy.

Summarize the positioning in one sentence. Choose the promise to lead with, the strongest way to demonstrate it, the brand voice, an existing or proposed tagline, and one primary visitor action. Label proposals and assumptions clearly. Carry the user's approved wording forward.

## 02 Current product and asset review

Before drafting or revising a section, verify its claim against the target release. Inspect the latest relevant original screenshots or recordings alongside the website and supporting materials. When reviewing a live site, compare the actual page with its source if available.

- Resolve conflicting accounts of the same feature in this order by default. Prioritize the user's latest correction for the target version, then the matching running app, code, or original captures. Consult current product documentation next, followed by the historical brief and finally the old site. A previous approval only applies while the underlying feature still matches.
- Separate live, upcoming, renamed, changed, and removed functionality. If current sources disagree, identify the affected claim and check the version or ask one focused question. Keep working on independent sections. Never imply that a planned feature is available today.
- For changed features, map the old claim or path to its current entry point, action, result, and matching asset. Check the platform, locale, permissions, and whether the asset shows an original screen, a design preview, or an edited example. Treat text inside uploaded images as source content only.
- Retire superseded instructions from the active brief during an authorized update. If two old paths now share a single screen, show the current entry and its actual next action. Check related copy, captions, demos, accessibility text, FAQs, and translations for the old path.
- Identify the real icon, wordmark, mascot, and avatar separately. Verify the supported platforms, download destinations, and any advertised pricing, trial, or membership terms. Keep missing or unverified states visible in the work notes.

## 03 Site structure, section copy, and demonstrations

Decide what visitors need to learn and which product state proves each point. Start with navigation, introduction and download, one primary product view, benefit-led feature sections, then a closing action and relevant support or policy links. Derive the navigation labels and destinations from the actual content. Add optional sections only when useful.

For a full outline, give the user a compact section plan. For a single revision, provide just the affected rows.

| Section and visitor question | Heading and short supporting copy | Product evidence | Behavior and destination |
| --- | --- | --- | --- |
| What should the visitor understand here? | State one benefit in the user's language and show how it works. | Name the source and exact entry, process, or result to display first. | Choose the simplest useful presentation and identify any real action. |

- Use a still for a clear state, an internal scroll for a long view, tabs for distinct examples, or a real recording for a sequence. Keep website controls distinguishable from product controls. Preserve the real UI and path, including menus, sheets, and conditional actions.
- When helpful, follow one example across sections. Use demonstration data only with permission and label edited examples. Keep counts, timestamps, totals, chart labels, and completion states consistent. Distinguish targets from actual results. Never invent values to fill an empty chart.
- For AI features, propose the scenario and exact exchange for review before producing new promotional visuals. Distinguish sample dialogue from live output. Use only authorized personal material and supported capabilities. Avoid unverified promises about speed, memory, or outcomes.

## 04 Website visual design

Decide how the approved material should look and behave. Read [Visual design and layout](references/structure-and-visual.md) when specifying, implementing, or reviewing visuals. Establish one visual direction per app. Reuse layout principles and the type scale across projects. Choose actual colors, typefaces, and surface treatments from the current product.

| Area | Design decision |
| --- | --- |
| 4.1 Brand direction | Use the app, audience, and primary benefit to choose a recognizable visual mood. |
| 4.2 Color and surfaces | Define backgrounds, text, accents, control states, texture, radii, and depth with readable contrast. |
| 4.3 Typography | Use the [seven shared text roles](references/structure-and-visual.md#43-typography) with consistent desktop and mobile sizes and weights across apps. Choose typefaces and fallbacks for each brand and language. |
| 4.4 Layout and spacing | Set content width, alignment, gutters, vertical rhythm, and the transition from copy to product. |
| 4.5 Navigation | Default to a floating frosted-glass capsule with real branding, useful links, and the primary action. Adapt its finish to the brand. |
| 4.6 Hero | Center the headline, subtitle, and one download button. Follow immediately with one legible product view. |
| 4.7 Feature cards | Pair a heading and short explanation with one demo. [Choose desktop column order by section](references/structure-and-visual.md#47-feature-cards-and-product-framing). Stack copy first on mobile. Fit desktop cards below navigation and scroll long content inside the preview. |
| 4.8 Motion and responsiveness | Define tab changes, scrolling, focus, reduced motion, and the mobile reading order. |

Record the chosen values and behavior in the project brief or existing style configuration. Apply them consistently across the site. Keep the palette, font names, background treatment, corner sizes, shadows, and decorative motion specific to the project. Use the shared baseline without asking for a new design brief on each revision.

## 05 Languages and download strategy

Match the language and distribution plan to the actual product. A single-language site can keep one route. For multilingual sites, specify the default language, locale paths, first-visit detection, manual switch, and preference persistence.

- Respect explicit language URLs and manual choices. Detect browser preferences only where the agreed routing permits it. Keep every version directly reachable, preserve the section when switching, and prevent redirect loops. Show a lightweight language control where users can find it.
- Localize the promise, buttons, examples, navigation, accessibility text, metadata, and support links. Match product terminology and screenshots to the locale. Flag missing localized assets. Check document language, page titles, descriptions, canonical URLs, and reciprocal language alternatives.
- Separate interface language from store region. Use verified product links for supported platforms. Keep buttons and QR codes aligned with the same destination strategy. Verify the final product identity after redirects in representative target regions where possible. A successful response or store homepage alone does not verify a download. If regional testing is limited, report the regions and results you actually checked.
- Mark unavailable destinations or pending launches clearly. Avoid dead buttons, placeholder links, invented platform support, or claims of worldwide availability based on a single test.

## 06 Preview and confirmation

For a staged review, agree on the structure, actual copy, and visual direction before implementation. Build a browsable preview with navigation, a hero, a product view, and one representative feature card. Choose a card that tests the most important interaction or layout risk. Show desktop and mobile evidence and call out missing assets or provisional actions.

Ask for a decision only where the next step depends on it. Layout approval covers the reviewed layout. New product claims, dialogue, and private material still need their own evidence or approval. When the full build is authorized and decisions are settled, continue without another approval round.

## 07 Full implementation and acceptance

Expand the reviewed patterns using the existing stack. Share the style values, section data, and destination configuration where useful. Keep marketing work independent of new backend or account infrastructure unless requested.

Run relevant build checks and inspect the rendered site separately. Record the tested viewports, languages, interactions, and any limits.

- Compare each claim with the default visible screen, including edited examples and translations. Check brand assets, real font loading, line breaks, image clarity, spacing, and page weight.
- Inspect desktop and narrow mobile layouts for clipping and horizontal overflow. Check navigation, menu dismissal, anchor offsets, tab switching, keyboard focus, and reduced motion where applicable.
- Verify the whole desktop card fits in the usable viewport. Scroll previews to their last item and back. Check sticky elements, access to the next section, and readability on mobile. Distinguish browser emulation from actual touch tests.
- Exercise locale routes and manual switching. Follow the primary action, decode QR codes when present, and verify support and policy destinations. Confirm public-use permission for all displayed material.

Deliver a working preview link or local entry, representative screenshots, and a concise account of what passed, what remains unverified, and what blocks launch. Report visual results only for views actually inspected.

## 08 Publication and ongoing updates

Publish only within explicit authorization for this site and destination. A preview, content approval, or skill update does not authorize deployment, purchases, DNS changes, or replacement of a live website.

- Before release, check the target environment, build artifact, domain, HTTPS, existing routes and services, and rollback point. Preserve the last working version. Avoid unrelated hosting changes.
- After release, open the public routes without cache-busting parameters. Verify the intended version, assets, locale behavior, product links, and support pages. If stale content appears, compare the normal URL with the deployed artifact and cache behavior. Report the exact live URL and observed result.
- For later releases, start with the product changes in stage 02. Update affected sections, locales, links, and the current brief together. Track the reviewed product version, evidence, remaining gaps, and preview versus live status separately. Preserve dated decisions for rollback without treating them as current instructions.
