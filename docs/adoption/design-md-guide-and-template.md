# Guía y plantilla de `DESIGN.md` por producto

> **Autoridad normativa:** [`anclora-governance/standards/DESIGN_ADOPTION_STANDARD.md`](../../../anclora-governance/standards/DESIGN_ADOPTION_STANDARD.md) (decisión `D-2026-0075`, aprobada el 2026-12-31).
> **Caso de referencia inicial:** `anclora-impulso/DESIGN.md` (commit `c08ed0f`, piloto Stitch cerrado con `PASS_WITH_GAPS`).
> **Alcance:** Esta guía sirve para cualquier producto Anclora sin imponer los colores, tipografía ni layouts específicos de Impulso.

---

## 1. Principios de autoría

1. **Referenciar tokens compartidos, no duplicarlos:** citar `src/tokens/core.css`, `src/tokens/semantic.css` y `src/themes/product.css`.
2. **Documentar excepciones locales:** cualquier desviación respecto al Design System (ej. tipografía `DM Sans` en Impulso o canvas cálido en modo claro) debe justificarse y etiquetarse.
3. **Alinear con el código real:** `DESIGN.md` refleja el estado efectivo del producto + su objetivo accesible; nunca inventar tokens inexistentes.
4. **Legible para humanos y herramientas IA (incl. Stitch):** usar tablas claras de color, contraste verificado, jerarquía de encabezados, breakpoints y estados ARIA.

---

## 2. Plantilla mínima de `DESIGN.md`

```markdown
# DESIGN.md — <Nombre del producto>

> **Document status:** Draft | Active (YYYY-MM-DD)
> **Canonical parent:** `anclora-design-system` (`src/tokens/core.css`, `src/tokens/semantic.css`, `src/themes/product.css`).
> **Product scope:** `<repo>` (<framework>, <Tailwind version from package.json + lockfile>, <UI libs>).
> **Adoption state in DS inventory:** `<NOT_ADOPTED | PARTIAL | SUBSTANTIAL>` (`docs/adoption/ecosystem-adoption.inventory.json`).

## 1. Visual Identity & Brand Principles
- Product purpose, voice (ES-first, ES/EN), zero-emoji rule, iconography (`lucide-react`, official `BrandLogo`).

## 2. Inheritance vs Product-Specific Tokens
| Layer | Inherited from `anclora-design-system` | Product Actual Implementation | Notes / Status |
| --- | --- | --- | --- |

## 3. Color Palette & Dual-Theme Contrast
- Core brand accent, canvas, raised surface, primary/secondary text, focus ring, destructive, status badges.
- Document verified WCAG 2.2 AA contrast ratios (≥4.5:1 normal text, ≥3:1 large text & UI boundaries).

## 4. Typography
- Display, UI body, eyebrow/overline, KPI tabular numerals, monospace.

## 5. Spacing, Grid & Layout
- Base unit, shell (sidebar/topbar/mobile nav), content padding, main screen grids.

## 6. Border Radius, Elevation & Motion
- Card/button/input/badge radii, dark vs light elevation, `prefers-reduced-motion` support.

## 7. Core Components
- Navigation, header, primary workspace cards, forms, empty/loading/error states.

## 8. Interactive States
- Default, hover, active, focus-visible, disabled, selected, error, `aria-pressed`, `aria-current="page"`.

## 9. Responsive Behavior
- Mobile (`375×812` / `390×844`), Tablet (`768×1024`), Desktop (`1440×900`+), adapted to actual breakpoints.

## 10. Accessibility Requirements (WCAG 2.2 AA)
- Single `<h1>`, heading hierarchy, `<label htmlFor>`, keyboard + `Escape` focus return, ≥44px touch targets, non-color cues.
```

---

## 3. Lista de comprobación de adopción (por producto)

- [ ] `ecosystem-adoption.inventory.json` refleja stack y versión de Tailwind reales.
- [ ] `DESIGN.md` generado o actualizado sin duplicar tokens canónicos.
- [ ] Discrepancias entre código y DS clasificadas (`Conforme`, `Corregido`, `Desviación justificada`, `Pendiente de decisión`).
- [ ] Propuesta Stitch (cuando aplique) generada solo con datos sintéticos; HTML **no** copiado directamente a producción.
- [ ] Activos oficiales (`BrandLogo`, iconos Lucide) y atributos ARIA (`aria-current="page"`, `aria-pressed`, `label[for]`) verificados.
- [ ] Matriz runtime ejecutada en claro/oscuro × desktop/tablet/móvil sin overflow horizontal ni errores JS propios.
- [ ] Script reproducible de QA runtime versionado en el repositorio del producto (referencia: `anclora-impulso/scripts/runtime-dashboard-qa.mjs`).
- [ ] Propuestas transversales (si aparecen) escaladas a Governance/DS sin mutar repositorios compartidos sin decisión.
