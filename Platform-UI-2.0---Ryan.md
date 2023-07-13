## TL;DR

### Ryan's Wishlist Items
- Accessibility built-in (where applicable)
- Animations & micro-interactions
- Configurable (Tokens / Custom Properties)
- Defensive CSS
- Inline SVG icons instead of icon font
- Grid Layouts
- Fluid Typography
- Theming (Dark Mode / Light Mode / High Contrast Dark / High Contrast Light)
- Vite all the things!

## Full Thoughts & Considerations

### Accessibility built-in where applicable
- Accessible component design patterns, examples:
  - [Accordions](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/)
  - [Buttons](https://www.w3.org/WAI/ARIA/apg/patterns/button/)
  - [Messages](https://www.w3.org/WAI/ARIA/apg/patterns/alert/)
  - [Tabs](https://www.w3.org/WAI/ARIA/apg/patterns/tabpanel/)
  - [Tooltips](https://www.w3.org/WAI/ARIA/apg/patterns/tooltip/)
- Color contrasts
- Defined States
  - Focus
  - Hover
  - Active
  - etc...
- Reduced motion on animations
- Semantic markup
- [Styling on semantic selectors](https://benmyers.dev/blog/semantic-selectors/)
- Theming
    - Light Mode & High Contrast Light Mode
    - Dark mode & High Contrast Dark Mode
    - System Theme Compatible
    - Users should be able to have a choice in what themes to use

### Animations
- Meaningful interactions
  - Opening & closing modals, drawers, accordions
  - Displaying & hiding messages
  - Loaders & Skeletons

### Configurable
- Meaningful naming for custom properties
  - Example: `--primary-color` `--secondary-color`
- Design Token implementation
  - JSON file for configuring custom properties
  - Design tokens are becoming more of a standard approach to configuring design systems
  - Should encourage for package installation over CDN
    - Promote Customization
    - CDN still available as secondary option

### [Defensive CSS](https://defensivecss.dev/)
- Design components to withstand various implementations
- Component design testing

### Inline SVG instead of icon fonts
- Have smaller foot print as you do not need to load entire font file
- Can be animated
- More control over stylings
- Rendered in browser, so can't fail to load
- Slightly more difficult to implement, though we could build a Vue component make easier

### Grid Layouts
- Alongside Flex layouts, we should consider implementing standard Grid based layouts
- Figure out what types of layouts we implement in Platform and base layouts off most common patterns

### [Fluid Typography](https://utopia.fyi/)
- Automatically adjusts to various viewports

### Vite & other build processes
- Faster and more modern approaches to building packages
- Sass & PostCSS implementations
  - [Lightning CSS](https://lightningcss.dev/) also seems interesting

### Other thoughts:
- Cascade Layers!
- More modern CSS Reset!

## Components

### Cards
  - Style for content
  - Do not need things like `.card__header`

### Buttons
  - Do not need color variations
  - Possible variations:
    - Primary Button - call to actions, confirmations
    - Secondary Button - secondary actions
    - Cancel Button - dismissing, closing
    - Icon Button - buttons with icons (though ideally could be any of the above)
  - Size scaling with font size

### Disclosure
  - New Component, similar to Accordion
  - [Accessible Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/)

### Infobox 
- Kill with 🔥 (an opinion)

### Messages
- Remove `data-` attribute for heading
- Style on what types of elements are included in message
  - `<header><h2>Message Header</h2></header>`
  - `<p>Message content</p>`

### Modals
  - Implement with [Dialog](https://caniuse.com/dialog) element
    - Supports `open` attribute

### Tables
  - Implement a new type of Table component with expandable rows, this is a common pattern we use currently in Platform with rows of accordions - could be it's own thing

### Forms
  - Checkboxes should be boxes
  - Do not use icons for checkboxes / radios, opt for `clip-path` or `accent-color`
  - Defined enabled/disabled states based on `disabled` and `aria-disabled` styling rather than toggling classes
  - State stylings for error / success on form elements
    - Maybe implement a `data-error` / `data-success` attribute?
  - Consistent Required Field component (add to any form element)

## Utilities
### Stack Utility / mixin
  - `> * + * { margin-block-start: 1.5rem; }`

### Padding and Margin
- Use Logical Properties, example:
  - `margin-block` `margin-block-start` `margin-block-end`
  - `margin-inline` `margin-inline-start` `margin-inline-end`

## Platform UI Website
- ASTRO!!! 🚀🚀🚀