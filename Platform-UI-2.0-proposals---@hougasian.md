# TL;R 😂

## Getting started
### Starter templates

- The `basic` example is broken? 

### Third parties

- Re-visit normalize.css; there are so many other options available in modern css

## Colors

Configurable values!

- Leverage CSS Custom Properties instead of sass-maps
- Open up the existing color palette to a wider array of colors.
- Expanding alpha colors to their lightness counterparts - same color representation, just not alpha
- Give the user a way to set their own colors and download a custom build of Platform UI
- Ability for the user to set roles for existing colors (not wanting to subsume bootstraps primary, secondary, etc. )
  - main
  - button
  - background
  - menu

## Components
### Accordions

- Drop the header background color on hover and active
- Website: Document nested accordions

### Blockquotes

- Website: examples in launchpad

### Buttons

- Should the default button hover color be salmon? 😱
- Button group should accomplish something different - other than spacing. Spacing alone is a waste of a `div`
- Website: Add `button--{ color }` examples to `button--secondary`
- Website: Button gallery

### Cards

- Remove `card__header` and `card__content` on the default card. 
- Do we need `card__content` on image cards?
- build in some of the defaults Stephanie Eckles used

### Loaders

- Should the default color be navy? 
- `light` and `dark` modifiers

### Messages

- Didn't `data-header=""` change? Didn't we document it?

### Modals

- Drop `background-color` on the modal header.
- Website: examples
  - coloring
  - opacity?  
  - appending messages

## Forms
### Toggle

- Looks weird. Needs to be tightened up
- Should blue be the default coloring for toggle and switch?

## Layout
### Flexbox

- Responsive modifiers discussion 😀

## Menus

- Website: examples

## Typography
### Paragraph

- 1rem is too much bottom margin for a `<p>` tag

## Utilities 
### Screen Readers

 - re-name this

### Spacers

- CSS Logical Properties

## Other considerations

- Leverage `:has()` where possible?
- Launchpad examples using `subgrid`
- `accent-color`?
- Our usage of `!important` has caused problems at times - review our entire usage