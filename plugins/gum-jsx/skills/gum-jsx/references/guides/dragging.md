# Dragging

Open this example in Studio and drag the grid. The entire vector follows
your pointer. Now grab the red point. Only the tip moves. In **Params**,
watch which pair of inputs changes.

Both gestures update an [Interact](../elements/layout.md#Interact).
Each updater receives a pair of numbers and the starting parameter values,
and returns just the parameters to change.

## Pan the view

Give the canvas a `drag` updater. The pair is the total displacement since
you pressed down, measured in the coordinates used to position children.
On this [Plot](../elements/plotting.md#Plot), moving one tenth of the data
area to the right and down gives `[1, -0.6]`. The axes span ten units
horizontally and six vertically, and y increases upwards.

```jsx
drag={([dx, dy]) => ({ cx: cx - dx, cy: cy - dy })}
```

Subtracting the displacement moves the center of the view to the left
and up, so the drawing moves right and down. The limits, captured `cx`
and `cy`, and pointer scale all come from the start of the gesture.
You can also write the updater outside `render` and use its second argument.

```jsx
const pan = ([dx, dy], start) => ({
  cx: start.cx - dx,
  cy: start.cy - dy,
})
```

Reversing a limit or flipping an axis changes the sign automatically.
Plot margins and axis labels are outside the drag area.

## Move a point

Give a positioned child a `handle`. Its updater receives the new position
of the child's anchor, in the same units as `pos`. The red point uses
`handle={["x", "y"]}`, shorthand for `handle={([x, y]) => ({ x, y })}`.
Grabbing the edge of the point preserves the offset from its center.

Handles take priority over canvas drags. If you start on the grid and
cross the red point, you keep panning until you release.

## Turn a view

For a camera, you might want one full turn per canvas width. A
[Group](../elements/layout.md#Group) measures movement in fractions of
its width and height, with right and down positive. A quarter-width
drag to the right adds 90 degrees at any preview scale.

```jsx
<Group drag={([dx], start) => ({ angle: start.angle + 360 * dx })}>
  {view}
</Group>
```

The [draggable globe](../gallery/maps.md#globe_drag) uses both directions
to turn and tilt a map. This also works around a [Graph](../elements/graph.md#Graph)
with a custom projection. Put `drag` on the enclosing Group because the
projection only maps data to the screen.

## Example

```jsx
// Drag the grid to pan the view. Drag the red point to change the vector.
return (
  <Interact
    params={{
      cx: { value: 0, min: -2, max: 2, step: 0.01 },
      cy: { value: 0, min: -1, max: 1, step: 0.01 },
      x: { value: 2, min: -2.5, max: 2.5, step: 0.01 },
      y: { value: 1, min: -1.5, max: 1.5, step: 0.01 },
    }}
    render={({ cx, cy, x, y }) => (
      <Plot
        xlim={[cx - 5, cx + 5]} ylim={[cy - 3, cy + 3]} grid
        drag={([dx, dy]) => ({ cx: cx - dx, cy: cy - dy })}
      >
        <Line from={[0, 0]} to={[x, y]} stroke={blue} stroke-width={px(4)} />
        <Circle pos={[0, 0]} width={px(10)} fill={slate} stroke={none} />
        <Circle
          pos={[x, y]} handle={["x", "y"]}
          width={px(22)} fill={red} stroke={white} stroke-width={px(2)}
        />
      </Plot>
    )}
  />
)
```
