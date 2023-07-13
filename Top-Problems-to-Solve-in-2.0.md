# Document migration paths wherever needed; 1.x 👉 2.x


1. Block Layout Improvements
    - Allow a `block` to also be a `block-container`
      - Currently, this will not work and requires extra markup
2. Blocks spacing
    - Change the class names up to allow spacing to be added to a block container
    - Utilize `css gap` to space blocks rather than calculate width and add spacing
3. Infobox z-index issues
   - Implement `<dialog>` using `#toplayer` for Infobox - would eliminate z-index problems
4. Responsive margin and padding utilities
   - https://github.com/ritterim/platform-ui/issues/675
5. Checkbox and radios to Mr. Trimble's grid method
6. For the ratio utility, change to use `aspect-ratio`.
7. Remove `!important` everywhere
8. Remove all instances using codepoints for icon placement
   - document things like bulleted list methods (how to use icons as bullets) 