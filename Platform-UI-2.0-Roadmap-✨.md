## PlatformUI website

- [ ] Preserve current documentation as `/docs/{version number}` in an attempt to preserve older SEO traffic

## Design Tokens

- [ ] Refactor our current sass-map-based variables to leverage CSS Custom Properties and Design Tokens for easy user configuration. 
    - [CSS Tokenizer](https://github.com/csstools/tokenizer), [companion article](https://bootcamp.uxdesign.cc/simple-design-tokens-with-css-custom-properties-7ab69b71d8ad), Stephanie Eckles [videos](https://vimeo.com/showcase/9736696) (password: 9jS@daGsS?Ws) and [a11y color tokens](https://www.npmjs.com/package/a11y-color-tokens) (first video, :30-:45). 
    - Light and Dark themes can be considered post the move to design tokens
    - How does this simplify our current approach to high-contrast mode?
- [ ] What are we dropping/keeping in our token file (what we're currently writing to `:root`
- [ ] Naming convention discussion/determination
    - Buttons
    - Backgrounds

### Design Tokens example

These are based on Stephanie's a11y tokens, anything else we can generate to `:root` from Platform UI itself.

```
module.exports = [
  {
    name: "primary",
    color: "#003f70"
  },
  {
    name: "secondary",
    color: "#91b9dc"
  },
  {
    name: "button-primary",
    color: "#3f7bad"
  },
  {
    name: "button-secondary",
    color: "#e58967"
  },
  {
    name: "message-success",
    color: "green",
    backgroundColor: "#d4edda",
    borderColor: "limegreen"
  },
  {
    name: "message-error",
    color: "tomato",
    backgroundColor: "#ffe5e0"
  },
  {
    name: "message-warning",
    color: "#866657",
    backgroundColor: "#ffeeba"
  },
  {
    name: "message-info",
    color: "#3f7bad",
    backgroundColor: "#E5F5FF"
  },
  {
    name: "text",
    color: "#333333"
  },
  {
    name: "link",
    color: "dodgerblue"
  }
];
```

## Concepts

- [ ] Accessibility - How far do we want to go? @mrtrimble 
    - If we go down this road, consider established [ARIA patterns](https://www.w3.org/WAI/ARIA/apg/patterns/) during the re-write
    - The [Disclosure pattern](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) is very similar to our loose interpretation of the accordion pattern. Group discussion here.

## Global considerations

- [ ] Animations/micro-interactions
- [ ] Defensive CSS
- [ ] Remove all underscores related to BEM 
- [ ] `> * + * { margin-block-start: 1.5rem`

## Components
### Accordions
### Blockquotes
### Buttons
### Cards
### Drawers
### Figures
### Images
### Info Box
### Lists
### Loaders
### Messages
### Modals

- [ ] Rewrite using the `dialog` element
- [ ] Launchpad examples using color, headers, appended messages...

### Pills
### Tables
### Tabs
### Tooltips
## Forms
## Layout
## Menus
## Typography
## Utilities 
### Backgrounds
### Borders

- [ ] [CSS logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Logical_Properties)

### Cursor
### Display
### Width
### Effects
### Overflows
### Positioning
### Rotating
### Readers
### Spacers

- [ ] Rewrite to encompass [CSS logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Logical_Properties)

### Transitions
### Truncate with Ellipsis
### Z-Index