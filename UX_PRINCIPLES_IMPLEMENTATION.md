# BIO COMMUNITY — UX Principles Implementation Addendum

This addendum applies the 19 requested principles selectively to the existing two-video website. Principles are not forced where they would add complexity or misleading UI.

| Principle | Website application |
|---|---|
| 1. Scroll snap | Horizontal snap is reserved for featured video rows where useful; the main Video Library remains a complete-card single-column list on mobile. |
| 2. Jakob’s law | Familiar header navigation, standard video cards, breadcrumbs, native video controls and recognizable share actions are retained. |
| 3. Object constancy | Logo, header, footer, typography, colour tokens and component styling remain consistent across pages. |
| 4. Labor illusion | No fake activity, artificial progress or decorative “work” indicators are introduced. |
| 5. Poka-yoke | Navigation state is explicit; mobile menu locks background scrolling while open; links use descriptive destinations. No destructive workflow exists that needs a confirmation step. |
| 6. Hover delay | Card lift/hover feedback has a short delay to reduce accidental activation while pointer-scanning. Touch and keyboard interactions remain immediate. |
| 7. Goal gradient | Not forced: this is an educational content site, not a multi-step task or completion funnel. Video progress remains under the native player’s control. |
| 8. Spatial model | Dedicated video pages include breadcrumbs and a clear route back to the video library. |
| 9. Tesler’s law | Complexity stays in the implementation; visitors get direct video cards, clear descriptions and standard player controls rather than extra configuration. |
| 10. Sticky headers | Existing sticky header gains a restrained scrolled state and remains consistent across pages. |
| 11. Feedforward | Video library copy and “Open video page” actions explain what happens before a visitor selects a card. |
| 12. Fling | Mobile video rows use native momentum scrolling; no custom gesture code is added. |
| 13. Spinner delay | Loading indicator appears only if the video data request takes longer than 280ms, avoiding a flash on fast connections. |
| 14. Common region | Related share controls are visually grouped; video information stays grouped in its aside. |
| 15. Recognition | Categories, breadcrumb labels, visible action names and consistent navigation reduce recall demands. |
| 16. Signifiers | Links have clear text, cards expose a play marker, buttons have visible focus states, and active navigation is underlined. |
| 17. Proximity | Titles, categories, descriptions and their actions remain grouped within each card; share controls sit beside the official description. |
| 18. Postel’s law | Sharing prefers native share, then clipboard, then a manual copy fallback; failures are reported without breaking the page. |
| 19. Aesthetic-usability effect | Existing BIO COMMUNITY forest-green/cream identity is preserved with restrained motion, consistent spacing and reduced visual noise. |

## Deliberate non-additions

- No site-wide mandatory vertical scroll snapping: it can interfere with normal reading and accessibility.
- No fake progress bars, completion streaks, rewards or labor indicators.
- No hover-only functionality; hover is supplementary and touch/keyboard remain supported.
- No custom swipe recognizer; native horizontal scrolling provides fling behavior.
- No confirmation dialog for ordinary navigation or sharing because there is no destructive action to protect.

## QA status

Source-level changes are included in this package. Automated syntax and structural checks are run during packaging. Actual device testing, live social-preview validation and published-site performance measurements still require deployment and real devices.
