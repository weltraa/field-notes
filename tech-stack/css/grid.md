## CSS Grid

```css
.container {
  /* Enables grid layout. */
  display: grid;

  /**
   *  Sets the number of columns and the width of each column.
   *
   *  You can mix different units together, such as percentages, pixels
   *  and ems. Each fr unit takes up one share of the remaining space.
   *
   *  1fr 3fr         The first column takes up 1/4 of the remaining space
   *                  and the second one takes up 3/4.
   *  repeat(3, 1fr)  Creates three columns of equal width.
   */
  grid-template-columns: value;

  /**
   *  Sets the number of rows and the height of each row.
   */
  grid-template-rows: value;

  /**
   *  The shorthand property `grid-template` combines grid-template-rows
   *  and grid-template-columns, separated by a slash.
   */
  grid-template: rows / columns;
}

.child-container {
  /**
   *  Sets the grid line at which the item starts.
   *
   *  When grid-column-start is used alone, the item spans one column
   *  by default.
   */
  grid-column-start: value;

  /**
   *  Sets the grid line at which the item ends.
   *
   *  Both grid-column-start and grid-column-end accept negative values
   *  to count lines from the end of the explicit grid.
   */
  grid-column-end: value;

  /**
   *  The shorthand property `grid-column` combines grid-column-start
   *  and grid-column-end, separated by a slash.
   *
   *  2 / 5       The item starts at line 2 and ends at line 5.
   *  2 / span 3  The item starts at line 2 and spans 3 columns.
   *  2 / -1      The item starts at line 2 and ends at the last line.
   *
   *  The `span` keyword lets you specify how many columns the item
   *  spans. This number must be a positive integer.
   */
  grid-column: start / end;

  /**
   *  grid-row-start and grid-row-end work much like grid-column-start
   *  and grid-column-end except along the vertical axis.
   */
  grid-row-start: value;
  grid-row-end: value;

  /**
   *  The shorthand property `grid-row` combines grid-row-start and
   *  grid-row-end.
   */
  grid-row: start / end;

  /**
   *  The shorthand property `grid-area` lets you set the start and end
   *  lines for both rows and columns.
   *
   *  You can overlap items by placing them in the same grid cells.
   */
  grid-area: row-start / column-start / row-end / column-end;

  /**
   *  Controls the order in which children of a grid container are
   *  automatically placed.
   *
   *  By default, all items have an order of 0. You can give an item
   *  a positive or negative integer to change its order.
   *
   *  Items with lower values are placed first. Items with the same
   *  value are placed in the order they appear in the source code.
   */
  order: integer;
}
```
