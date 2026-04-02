<architecture_decisions>

## Record of Significant Decisions
| Date | Decision | Rationale | Impact | Status |
| 2026-04-01 | Inline SVG icons (no external icon library) | Lucide Icons recommended but no CDN/npm available; inline SVGs ensure zero external dependency, full offline support, and consistent stroke style | All icon usage across 5 pages uses inline SVG with aria-hidden | ✅ Active |
| 2026-04-01 | Shared footer HTML duplicated across pages | Static site with no templating engine; footer repeated in each HTML file for self-contained pages | Reviewer/SEO agent should note this for future templating consideration | ✅ Active |
| 2026-04-01 | CSS @import for reset.css inside main.css | Keeps reset scoped to the stylesheet chain; single `<link>` tag in HTML | All pages link only main.css | ✅ Active |
|---|---|---|---|---|
| 2026-04-01 | Initial Team Provisioning | Setup of APD environment for MentalHealth website project | Global | ✅ Active |
| 2026-04-01 | Frontend-only architecture (no backend) | The project is a static informational website (Home, Services, About, Contact, Blog) — no dynamic data, authentication, or API required | Eliminates backend-dev and tester agents; simplifies delivery pipeline | ✅ Active |
| 2026-04-01 | Five-agent team: architect, web-designer, frontend-dev, seo-specialist, reviewer | Covers the full design-to-delivery pipeline for a professional static website with SEO and accessibility requirements | All phases covered without over-engineering | ✅ Active |
| 2026-04-01 | Design-first workflow | Web designer produces design system doc before any code is written, ensuring visual consistency across all pages | Prevents rework and ensures calming aesthetic is defined upfront | ✅ Active |
| 2026-04-01 | Color palette: Sage Blue (#4A7FA5) + Sage Green (#5A8A72) + Warm Sand accent | Chosen for calm, trust, and professionalism; all combinations verified WCAG 2.1 AA compliant | Defines all interactive, background, and text color tokens | ✅ Active |
| 2026-04-01 | Typography: Lora (headings) + Inter (body) from Google Fonts | Lora serif conveys warmth/authority; Inter ensures readability; both widely available with web-safe fallbacks | All heading and body text tokens defined | ✅ Active |
| 2026-04-01 | 8px base spacing grid | Consistent visual rhythm across all components and sections | All spacing tokens are multiples of 8px | ✅ Active |
| 2026-04-01 | Mobile-first responsive approach with 6 breakpoints (375px–1440px) | Ensures accessibility on all devices; base styles target mobile, enhancements layer up | All layout and typography scales defined per breakpoint | ✅ Active |
| 2026-04-01 | Lucide Icons (outline style) recommended | Consistent 1.5px stroke, rounded caps; matches calm aesthetic; MIT licensed | Icon style and size scale defined in design system | ✅ Active |

### Design Patterns
- Design-first: visual system documented before implementation begins
- Sequential phase handoffs: Design → Implementation → SEO → Review → Delivery
- Reviewer can fix minor issues directly; escalates major issues to architect

</architecture_decisions>
