# FlipBook — Project Context for AI Agents

## Project purpose
A lightweight browser-based flipbook built with plain HTML, CSS and JavaScript. GitHub Pages is the intended deployment target.

## Product decisions and verdicts
These are the decisions explicitly established in the conversation. Treat them as requirements unless the user changes them.

1. Technology: vanilla HTML, CSS and JavaScript. Do not introduce a framework or build system without asking.
2. Layout: show an open book with exactly two pages side by side.
3. Navigation unit: each flip advances or reverses one complete spread (two pages).
4. Scroll: scrolling down moves forward; scrolling up moves backward.
5. Animation: use a 3D page-turn animation.
6. Direct navigation: large previous/next arrow buttons on the left and right sides of the book.
7. Secondary navigation: previous/next controls in the bottom toolbar.
8. Zoom: zoom-in, zoom-out and reset-to-100% controls; clamp zoom between 50% and 200%.
9. Keyboard: left/right and up/down arrows navigate; plus and minus zoom; zero resets zoom.
10. Touch: vertical swipe navigates between spreads.
11. Responsive: support desktop and mobile layouts.
12. Dependencies: no third-party JavaScript or CSS dependencies.
13. Sample content: current book content is placeholder/demo content and should be replaceable with real page data and images.
14. Handoff: keep context.md updated with decisions, implementation status and important technical notes for future AI agents.

## Repository state
- Repository: https://github.com/nunoandraderocha/FlipBook
- Initial state when inspected: empty repository.
- Files added: index.html, context.md and README.md (README creation attempted after context).
- index.html was committed successfully in the initial commit.

## Current implementation in index.html
- Full-screen dark viewer background.
- Two-page spread with cream paper styling and central gutter.
- 3D turning-page overlay, with forward and backward direction handling.
- Side arrows and toolbar arrows.
- Zoom controls (50%–200%) and percentage display.
- Wheel navigation with a lock to avoid multiple flips during one animation.
- Keyboard navigation and zoom shortcuts.
- Vertical touch-swipe navigation.
- Responsive CSS and reduced-motion preference support.
- Demo page data is held in the pages array in the script.
- Optional image support via a page object's image and imageAlt fields.
- Page title and text are escaped before insertion into HTML.

## Interaction model
- A spread is calculated from page indices spread * 2 and spread * 2 + 1.
- Forward flip reveals the next pair of pages.
- Backward flip reveals the previous pair.
- The page-turn animation is locked while running.
- At animation end, spread state is updated and the static left/right pages are re-rendered.
- Counter displays current spread and total spread count, not individual page number.

## Known limitations and validation
- Repository write was completed, but browser-based visual/functional testing has not yet been performed.
- Verify page-turn animation in Chrome, Firefox and Safari, especially backward turn and mobile rendering.
- Wheel listener is document-wide and prevents normal page scrolling. This is intentional for the full-screen viewer, but may need scoping if surrounding content is added.
- Touch navigation currently uses vertical swipes.
- Zoom scales the book visually. At high zoom, content can extend outside the viewport; panning/dragging is not implemented.
- Placeholder content is hard-coded in JavaScript. Loading book data from JSON may be considered later, but no JSON schema or persistence requirement has been agreed in this project conversation.
- No test runner or automated tests have been added.

## Suggested next steps
1. Enable GitHub Pages for the repository using the root of the default branch, if not already enabled.
2. Open the deployed page and validate controls and animations on desktop and mobile.
3. Fix animation or responsive issues found during testing.
4. Decide future page-content format (inline JSON, separate JSON file, or user-managed content) before implementing a content editor.
5. Keep this document synchronized with future decisions and implementation changes.

## Working rules for future AI agents
- Preserve the two-page spread model.
- Do not silently change established navigation or zoom behaviour.
- Avoid dependencies unless there is a clear requirement and the user agrees.
- Do not claim tests or deployment succeeded unless they were actually run and verified.
- Update this file when implementing new features or changing decisions.
