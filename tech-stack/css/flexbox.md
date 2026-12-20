## CSS Flexbox

```css
.container {
  /* Enables flexbox layout. */
  display: flex;

  /**
   *  Sets the container's main axis direction.
   *
   *  row:            Items are placed the same as the text direction.
   *  row-reverse:    Items are placed opposite to the text direction.
   *  column:         Items are placed top to bottom.
   *  column-reverse: Items are placed bottom  to top.
   */

  /**
   *  Aligns items along the main axis.
   *
   *  flex-start:    Items align to the start of the container.
   *  flex-end:      Items align to the end of the container.
   *  center
   *  space-between: Items display with equal spacing between them.
   *  space-around:  Items display with equal spacing around them.
   */
  justify-content: value;


  /**
   * Aligns items along the cross axis.
   *
   * flex-start:  Items align to the start of the cross axis.
   * flex-end:    Items align to the end of the cross axis.
   * center
   * baseline:    Items align along their text baselines.
   * stretch:     Items stretch to fill the available cross-axis space
   *              if their cross-axis size is automatic.
   */
  align-items: value;

  /**
   * Determines the spacing between lines.
   *
   * flex-start:    Lines are packed at the top of the container.
   * flex-end:      Lines are packed at the bottom of the container.
   * center:        Lines are packed at the vertical center of the container.
   * space-between: Lines display with equal spacing between them.
   * space-around:  Lines display with equal spacing around them.
   * stretch:       Lines are stretched to fit the container.
   */

  /**
   *  Controls whether the flex container is single-line or multi-line, and the 
   *  direction of the cross-axis.
   *  nowrap: Every item is fit to a single line.
   *  wrap: Items wrap around to additional lines.
   *  wrap-reverse: Items wrap around to additional lines in reverse.
   *
   * The two properties flex-direction and flex-wrap are used so often together
   * that the shorthand property `flex-flow` was created to combine them.
   */
  flex-wrap: value;
}

.child-container {
  /**
   *  Controls the order in which children of a flex container appear within it.
   */
  order: integer;

  /**
   * Accepts the same values as align-items and its value for the specific item.
   */
  align-self: value;
}
```
