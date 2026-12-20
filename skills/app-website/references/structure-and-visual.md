# Visual design and layout

Use this reference for stage 04. Stage 03 selects the message and the actual product state. Here, decide what visitors see first, how they explore the evidence, and how the same content reads on a smaller screen.

## 4.1 Brand direction

Inspect the app icon, wordmark, current screens, and approved brand materials alongside the audience and product promise. Choose two or three qualities and translate them into visible decisions. For example, a quiet reading experience may call for generous margins and restrained movement. A detail-heavy editor may benefit from a larger crop of the active tool.

Keep original identity assets intact. When the wordmark font is unknown, use the supplied wordmark. Avoid generating approximate logos or borrowing another app's identity. Share verified assets with store marketing where useful, but compose the web page for its own viewport and interactions.

When using a new reference, inspect its current page and identify the specific pattern worth adopting. Earlier references include [Doubao](https://www.doubao.com/download/desktop) for floating navigation, [WorkBuddy](https://www.workbuddy.cn/) for the introduction-to-product sequence, and [flomo](https://flomoapp.com/) for concise benefit copy. These sites can change. Use only patterns that fit the current app.

## 4.2 Color and surfaces

Define the page, card, primary and secondary text, action, focus, and selected-state colors from the current brand. Choose solid, textured, translucent, or gradient surfaces to support the product. Decide the radius, borders, and shadow strength together. Check contrast over the real background, including content passing under a sticky header.

Keep app screenshots and meaningful chart colors intact. Place ambient effects behind the product. Keep fades away from controls and important results. Use one primary action treatment and a clear hierarchy for secondary actions.

## 4.3 Typography

Use these seven roles as the default across apps. Apply the same sizes and weights wherever a role appears. Sizes are in CSS pixels. Equivalent rem values are fine. Preserve browser zoom.

| Text role | Desktop | Mobile | Weight |
| --- | ---: | ---: | ---: |
| Hero title | 48 | 34 | 600 |
| Hero subtitle | 16 | 15 | 400 |
| Feature card title | 32 | 24 | 600 |
| Feature card body | 16 | 15 | 400 |
| Navigation text | 14 | 14 | 500 |
| Download button | 16 | 14 | 600 |
| Supporting text | 13 | 12 | 400 |

- Choose licensed typefaces for the brand and languages. Default to one text family with fallbacks for each script. Verify that the required weights are available. Size the original wordmark or verified brand face separately. Preserve the product's typography in screenshots and interactive demos.
- Start with line heights near 1.2 for headings and 1.6 for body copy. Choose breakpoints to fit the layout. Intermediate sizes may interpolate within each row's range. For a different typeface or language, adjust line height, text width, and wrapping first. Avoid shrinking a single heading to fit. Keep supporting text legible.
- Define the scale in the project's CSS or style configuration. At mockup review and final QA, wait for fonts to load on desktop and mobile. Verify the rendered fonts, sizes, and weights. Check line breaks, numerals, punctuation, and readability in each language. Keep any confirmed exceptions local to that project.

## 4.4 Layout and spacing

Set a readable maximum width, page gutters, column gap, card padding, and space between sections. Align repeated content edges. Group related elements more closely than separate sections. Keep enough room for the primary product view to begin in the first desktop viewport. Avoid assigning every section a full viewport height.

Centralize the agreed values in existing styles. A project brief can record the palette, type roles, layout widths, spacing, card surfaces, navigation behavior, and responsive changes in a short table. Keep the rationale for any deliberate exceptions.

## 4.5 Floating navigation

Start with a centered sticky capsule separated from the viewport edges. Use a subtle translucent background and backdrop blur where legible. Provide an opaque fallback when blur is unavailable or the surface gets too busy. Put the real icon and wordmark at the start, a few relevant anchors in the middle, and the main action at the end.

Keep hover and active treatments restrained, with clear keyboard focus. Account for the header when jumping to an anchor. On narrow screens, collapse secondary links before the name or action clips. Keep the menu dismissible, preserve access to language switching when present, and check long names and zoom.

## 4.6 Hero and product view

Center the headline, short subtitle, and a single primary button on one vertical axis on desktop and mobile. Center the button itself and the text and icon inside it. Keep the group compact. Omit decorative labels above the title by default. Put secondary platform choices and optional QR codes in a selector or lower download area.

Place one main product view immediately below. Use the full interface for orientation or a faithful crop when a control would otherwise be illegible. Preserve context around the action. Use a sharper source when needed. Never merge different screens into an invented product state. Keep the critical area visible without scrolling through unrelated content.

## 4.7 Feature cards and product framing

Default to one large rounded card per benefit. Pair a heading and a short explanation with the matching product view. Avoid decorative numbering or repetitive badges.

On desktop, keep copy on the left across related cards when aligned headings help visitors scan or compare. To introduce a new topic or draw attention to a demonstration, the product view can lead on selected cards. Decide per section within each project. Alternation is optional, with no fixed starting point, frequency, or odd/even rule.

When swapping columns, keep each element's width, text hierarchy, alignment, background treatment, padding, and corner radius consistent. Preserve the logical order of heading, explanation, and demo in the markup. Check adjacent cards together, including keyboard focus and the copy-first mobile layout.

Size the whole desktop card to fit below the sticky header with room above and below. Subtract navigation, outer margins, card padding, and any demo controls from the available height before sizing the visual. Preserve its aspect ratio and readable UI. If a complete device would be too small, use a focused crop or internal scrolling. Avoid forced `100vh`, a stretched device, or large empty frames around a short example.

A phone frame is optional. When used, keep the entire frame in view at the showcase position. Fix status bars, navigation, and floating controls only when the product does. A static screenshot should look like an illustration of the app. Use separate, working website controls for switching examples.

## 4.8 Motion and responsive behavior

Stack copy above the product on mobile. Let the card grow naturally. Fit the preview to the available width and height while keeping text readable. Preserve the same reading order across screen sizes.

Give a scrollable preview a discoverable edge or scrollbar. Support wheel, touch, and keyboard input, keep the last item reachable, and let the visitor continue scrolling the page. Make interactive tabs keyboard accessible, communicate the selected state, and keep focus predictable. Use motion only to show a change or explain a feature. Honor reduced motion and keep essential information available without autoplay.

Review a desktop and narrow mobile rendering with real content. Check what a visitor reads first, whether the promised action or result is visible immediately, and whether the visitor can move on without getting stuck.
