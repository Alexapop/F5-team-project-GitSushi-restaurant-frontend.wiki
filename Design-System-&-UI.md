1. # Design System

1. The visual identity *"GitSushi — Developer Gastronomy"* is defined once in `src/style.css` and reused everywhere. The design tokens are declared inside Tailwind's `@theme` block, so each one automatically becomes a utility class (`bg-primary`, `text-on-surface`...).

1. > In Tailwind v4, **only variables declared inside `@theme` generate utility classes**. Plain variables in `:root` can still be used with `var(--name)` in regular CSS, but they do not create classes.

1. ## Color palette

1. | Token | Value | Usage | Example class |
1. |---|---|---|---|
1. | `primary` | `#d6381d` | Main actions, brand coral | `bg-primary`, `text-primary` |
1. | `on-primary` | `#ffffff` | Text on primary | `text-on-primary` |
1. | `primary-container` | `#fff0eb` | Soft highlights | `bg-primary-container` |
1. | `secondary` | `#07956a` | Completed / success states | `text-secondary` |
1. | `tertiary` | `#0384c6` | Technical / informative details | `text-tertiary` |
1. | `error` | `#dc2626` | Errors and destructive actions | `bg-error` |
1. | `background` / `surface` | `#d3d3d3` | Page background | `bg-surface` |
1. | `surface-container` | `#ffffff` | Cards and panels | `bg-surface-container` |
1. | `on-surface` | `#191919` | Main text | `text-on-surface` |
1. | `on-surface-variant` | `#666a73` | Secondary text | `text-on-surface-variant` |
1. | `outline` / `outline-variant` | `#d1d5db` / `#e5e7eb` | Borders and dividers | `border-outline` |

1. > The application uses a single light theme (no dark mode).

1. ## Typography & icons

1. | Resource | Usage |
1. |---|---|
1. | **Inter** | Body text and headings |
1. | **JetBrains Mono** | "Code" labels, eyebrows and badges (programming identity) |
1. | **Material Symbols Outlined** | Icons (e.g. admin section cards) |

1. All loaded from Google Fonts in `index.html`.

1. | Element | Desktop | Tablet / mobile (< 1024px) |
1. |---|---|---|
1. | `h1` | 48px / 800 | 32px |
1. | `h2` | 32px / 700 | 24px |
1. | `h3` | 20px / 600 | 20px |

1. ## Spacing and radius

1. | Spacing | Value | | Radius | Value |
1. |---|---|---|---|---|
1. | `--space-2xs` | 0.25rem | | `--radius-sm` | 0.25rem |
1. | `--space-xs` | 0.5rem | | `--radius-default` | 0.5rem |
1. | `--space-sm` | 0.75rem | | `--radius-md` | 0.75rem |
1. | `--space-md` | 1rem | | `--radius-lg` | 1rem |
1. | `--space-lg` | 1.5rem | | `--radius-xl` | 1.5rem |
1. | `--space-xl` | 2rem | | `--radius-full` | 9999px |

1. Main container: `.page-container`, max width `1200px` with a `1.25rem` gutter.

1. ## Base component classes

1. | Class | Purpose |
1. |---|---|
1. | `.card` | White panel with border and large radius |
1. | `.btn-primary` | Main call to action (coral) |
1. | `.btn-secondary` | Secondary action (outlined) |
1. | `.label-code` | Monospace label |
1. | `.label-eyebrow` | Small uppercase monospace heading |
1. | `.label-badge` | Small monospace badge |

1. ## Tailwind inside components

1. Components use **BEM classes in the template** and apply Tailwind utilities to them in a scoped style block with `@apply`, referencing the global tokens:

1. ```vue
1. <template>
1.   <main class="delivery-view">
1.     <h1 class="delivery-view__title">Resumen de reparto</h1>
1.   </main>
1. </template>

1. <style scoped>
1. @reference "../style.css";

1. .delivery-view {
1.   @apply mx-auto flex w-full max-w-6xl flex-col gap-6 px-4 py-8 sm:px-6;
1. }
1. </style>
1. ```

1. ---

1. # Naming Conventions

1. * **Components:** `PascalCase`, descriptive and in English (`CartSummary.vue`, `PaymentSelector.vue`). Views end with `View`; global layout components start with `The` (`TheHeader.vue`, `TheFooter.vue`).
1. * **Composables:** `use` + purpose (`useProducts.js`, `usePagination.js`).
1. * **Stores:** resource name (`cart.js` → `useCartStore`).
1. * **Services:** resource + `.service.js` (`orders.service.js`).
1. * **Tests:** same name as the file + `.test.js`, next to it.
1. * **Constants:** `UPPER_SNAKE_CASE`, frozen with `Object.freeze` (`ROLES`, `DINE_IN_PAYMENT_METHODS`).
1. * **Custom CSS classes:** **BEM** — `block__element--modifier`, where the block matches the component name in kebab-case (`cart-summary`, `cart-summary__line`, `cart-summary__line-price-original`).
1. * **Tailwind tokens:** semantic names only (`bg-primary`, `text-on-surface`); no hard-coded colors.
1. * **UI text:** in **Spanish** (real restaurant in Spain). Code identifiers in English.

1. ---