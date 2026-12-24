# Networks elements

<a id="Cluster"></a>

## Cluster

| Property | Default | Meaning |
|---|---|---|
| `children` | — | Member nodes and optional **Edge** declarations |
| `title` | — | String, number, or element header placed at the top-start of the cluster |
| `padding` | `em(0.9)` | Space around member nodes inside the cluster frame |
| `border-width` | `px(1)` | Inside border thickness |
| `border-color` | `"theme:border"` | Cluster border paint |
| `border-radius` | `em(0.5)` | Rounded corner radius, as in **Box** |
| `background` | — | Cluster background paint |

Place **Cluster** directly inside [Flow](networks.md#Flow). Its frame spans the ranks
occupied by its members. Flow reserves room for the widest row of members,
internal labels, title, padding and border. Font and paint props inherit to
members. For a graph with its own layout and ID scope, use a nested Flow.

Style the generated header with `title-*` scoped props such as `title-color`,
`title-font-size`, `title-background`, `title-padding`, and
`title-border-radius`. Member nodes remain directly addressable by
[Edge](networks.md#Edge) connections from inside or outside the cluster.

<a id="Cluster-example"></a>

### Example

```jsx
// Horizontal flow across two clustered stages with a feedback edge.
<Box font-size={px(16)} padding={em(1)}>
  <Flow direction="h" gap={em(1)} rank-gap={em(2.4)} stroke={slate} stroke-width={px(1.6)}>
    <Cluster
      title="Consensus" title-color={blue}
      border-color={blue} background="#f4f8ff"
    >
      <Node id="leader" border-color={blue} background={white}>Leader</Node>
      <Node id="quorum" border-color={blue} background={white}>Quorum</Node>
    </Cluster>
    <Cluster
      title="Storage" title-color={green}
      border-color={green} background="#f3fbf6"
    >
      <Node id="wal" border-color={green} background={white}>Memtable</Node>
      <Node id="sst" border-color={green} background={white}>SSTables</Node>
    </Cluster>
    <Edge start="leader" end="quorum" label="replicate" />
    <Edge start="quorum" end="leader" stroke-dasharray={[px(4), px(3)]} label="ack" />
    <Edge start="leader" end="wal" />
    <Edge start="wal" end="sst" label="flush" />
  </Flow>
</Box>
```

---

<a id="Edge"></a>

## Edge

| Property | Default | Meaning |
|---|---|---|
| `start` / `end` | Required | Element IDs, or elements with IDs |
| `start-side` / `end-side` | Automatic | `"top"`, `"right"`, `"bottom"`, or `"left"` in each node's local frame |
| `start-loc` / `end-loc` | `0.5` in Network, distributed in Flow | Position along the chosen side, from zero to one |
| `points` | `[]` | Intermediate points in **Network** |
| `space` | `"data"` | In **Network**, `"local"` makes numeric waypoints fractional layout lengths |
| `curve` | `true` in Network unless radius is set, `false` in Flow | Smooth route with endpoint tangents normal to the node boundaries |
| `radius` | `0` in Network, `em(0.5)` in Flow | Rounded polyline corners in px/em/fractional lengths |
| `gap` | `0` in Network, `px(2)` in Flow | Distance from each boundary to the arrow endpoint |
| `label` | — | Measured string, number, or element badge placed along the route |
| `side` | Automatic | Preferred outer bypass side in **Flow**: `"top"`, `"right"`, `"bottom"`, or `"left"` |
| `start-head` / `end-head` | `false` / `true` | Arrowheads at the respective endpoints |
| `head-size` | `px(9)` | Arrowhead length |

A connection rendered with [Arrow](geometry.md#Arrow)'s shaft, heads, and paint options.
It must be a direct child of [Network](networks.md#Network) or [Flow](networks.md#Flow) (including
inside a [Cluster](networks.md#Cluster)), where `start` and `end` resolve
against the completed placements of identified elements, whether [Node](networks.md#Node)
or anything else. Passing an element uses its ID; it does not add that element to
the diagram. Style an optional `label` badge with `label-*` scoped props such as
`label-color`, `label-background`, `label-border-color`, and `label-border-radius`.

Flow distributes ports along the facing sides and routes long connections
through outer lanes. Choose a lane with `side` across the direction of flow.
Flow reserves space between ranks for measured labels and extra space beside
a rank for loops. Edge labels inherit the edge style in both layouts.

<a id="Edge-manual-routing-in-network"></a>

### Manual routing in Network

Automatic sides face the other node, or the nearest intermediate waypoint when
one is provided. Side names are local to each node, so a rotated node's `"top"`
rotates with its frame. Locations run left-to-right for top/bottom and top-to-bottom
for left/right. Near a rounded corner, the attachment follows the visible ellipse.
`gap` moves the endpoint outward along the boundary's normal.

The default curve leaves and enters the boundaries perpendicularly. `curve={false}`
connects the endpoints and waypoints with straight segments. Setting `radius`
selects a rounded polyline and adds short outward segments at its endpoints;
an explicit `curve` takes precedence. **Edge** inherits Arrow's `tension`,
`head-width`, `head-open`, `head-curve`, `head-barb`, and scoped head paint options.

In Network, an edge with equal start/end IDs draws a self loop from the right
side to the top by default. Use side/location overrides and waypoints to choose another
route. Ordinary routes do not perform obstacle avoidance.

Numeric waypoints use Network's data mapping, including axis reversal. px/em
waypoints stay in network-local pixels. The endpoints always come from the
placed node boundaries, regardless of the waypoint coordinate space.

<a id="Edge-example"></a>

### Example

```jsx
// Curved, rounded, and self-loop routes share Arrow's head styling.
<Box font-size={px(18)} padding={em(1)}>
  <Network aspect={1.5} xlim={[-0.6, 3.4]} ylim={[-0.6, 2.2]} stroke-width={px(2)}>
    <Edge start="a" end="b" stroke={blue} start-head head-open head-size={px(12)} />
    <Edge
      start="a" end="b" start-side="top" end-side="top"
      points={[[0, 1.8], [2.8, 1.8]]}
      radius={em(0.5)} gap={px(3)} stroke={red} head-size={px(12)}
    />
    <Edge
      start="loop" end="loop" stroke={blue} head-curve={0.7}
      points={[[1.9, 0.1], [1.8, 0.5], [1.5, 0.5]]}
    />
    <Node id="a" pos={[0, 1]} background={white}>
      Start
    </Node>
    <Node id="b" pos={[2.8, 1]} background={white}>
      Finish
    </Node>
    <Node id="loop" pos={[1.4, 0]} background={white}>
      Retry
    </Node>
  </Network>
</Box>
```

---

<a id="Flow"></a>

## Flow

| Property | Default | Meaning |
|---|---|---|
| `children` | — | Identified elements, [Cluster](networks.md#Cluster) groups and [Edge](networks.md#Edge) connections |
| `direction` | `"vertical"` | Progress vertically (`"v"`) or horizontally (`"horizontal"`, `"h"`) |
| `reverse` | `false` | Progress from bottom to top or right to left |
| `gap` | `em(1.25)` | Minimum space between siblings across the flow |
| `rank-gap` | `em(2.4)` | Minimum space between ranks along the flow |
| `channel-gap` | `em(1.8)` | Space between outer routes |
| `edge-radius` | `em(0.5)` | Corner radius for routed edges |
| `edge-gap` | `px(2)` | Distance between node outlines and arrow endpoints |
| `edge-curve` | `false` | Draw splines through the route |
| `align` | `"start"` | Position the diagram inside a larger allocation |
| `padding`, `background`, `border-*`, `clip` | As in **Box** | Decorate the outer frame |

**Flow** lays out a directed graph. Give each node an `id` and connect the IDs
with edges. [Node](networks.md#Node) provides a simple framed label. A card, a formula,
a chart or a nested Flow can serve as a node too.

Flow measures the nodes at their natural sizes and assigns them to ranks
from their connections. Set `rank` on a Node to choose its level explicitly.
A feedback edge keeps its authored direction and arrowhead. Reversing the
flow reverses the order of the ranks.

Each cluster reserves a band across the ranks its members occupy. Titles
and edge labels participate in sizing. Parallel labels have separate slots
between ranks. A long edge travels around the outside of the diagram. Use
`side="left"` or `"right"` for a vertical flow, or `"top"` or `"bottom"`
for a horizontal flow, to choose a bypass. Routes can cross one another.

Use `edge-*` props for shared defaults. For instance, `edge-radius={0}`
makes sharp turns while `border-radius` controls the outer frame. Each edge
can override the defaults with its own `radius`, `head-size`, `stroke` and
other arrow options.

Fractional `gap` and `channel-gap` use the established inner dimension across
the flow. Fractional `rank-gap` uses the dimension along it. With natural
dimensions, use px or em lengths. Set `fit` on the Flow to shrink the entire
diagram to fit an offer.

A nested Flow has its own ID scope. Its `id` identifies the whole diagram in
the enclosing Flow or [Network](networks.md#Network). Use Network when you want
explicit positions or intermediate edge points.

<a id="Flow-example"></a>

### Example

```jsx
// Automatic ranking, a titled cluster, a measured edge label, and an outer skip corridor.
<Box font-size={px(17)} padding={em(1)}>
  <Flow direction="v" gap={em(1.1)} rank-gap={em(2.1)} stroke={slate} stroke-width={px(1.75)}>
    <Node id="input" border-color={blue} background={white}>
      Input tokens
    </Node>
    <Cluster
      id="block" title="Transformer block"
      title-color={blue} border-color={blue} background="#f5f9ff"
    >
      <Node id="attn" border-color={blue} background={white}>
        Self-attention
      </Node>
      <Node id="ffn" border-color={green} background={white}>
        Feed-forward
      </Node>
    </Cluster>
    <Node id="output" border-color={slate} background={white}>
      Logits
    </Node>
    <Edge start="input" end="attn" label="embed" />
    <Edge start="attn" end="ffn" />
    <Edge start="ffn" end="output" />
    <Edge
      start="input" end="output" side="right"
      stroke={blue} stroke-dasharray={[px(5), px(4)]} label="residual"
    />
  </Flow>
</Box>
```

---

<a id="Network"></a>

## Network

| Property | Default | Meaning |
|---|---|---|
| `children` | — | Identified elements, direct **Edge** children, and ordinary graph content |
| `coord` | Inferred | `[xmin, ymin, xmax, ymax]` shorthand for both limits |
| `xlim` / `ylim` | Inferred | Directed data limits, as in **Graph** |
| `flip-x` / `flip-y` | `false` / `true` | Horizontal reversal and Cartesian y-up mapping |
| `padding` | `0.2` | Fraction of each inferred span added on either side |
| `clip` | `false` | Clip painting to the network canvas |
| `drag` | — | [Interact](layout.md#Interact) updater for displacement in network coordinates |

**Network** lays out and places its nodes before connecting them with
[Edge](networks.md#Edge). Any element with an `id` is a node: a [Node](networks.md#Node) label,
a [Circle](geometry.md#Circle), an image, a stack, or a whole nested Network. Give each
one a unique `id`, and use that ID in an edge's `start` and `end`. Edges may
appear before their nodes in the source. Source order remains paint order; put
edges first to paint them behind nodes.

In an [Interact](layout.md#Interact), give a positioned node a `handle` and set
fixed network limits. Dragging the node reroutes the edges, as in
[network routing](../gallery/networks.md#network_drag).

Edges meet the visible outline of boxes, frames, rectangles, squares, circles,
and ellipses, including rounded corners. Every other element connects at the
rectangle of its allocation. A [TitleFrame](text.md#TitleFrame)'s outline spans its
overhanging title, so an edge from above meets a centered title. All elements with
`pos` default to a centered anchor. Set `anchor="start"` to position an element
by its top-left corner.

See [Positioning](../guides/positioning.md) for anchor values and the
distinction between data positions and local layout lengths.

Node positions use data coordinates. Fonts, frame padding, borders, and arrowheads
use ordinary px/em/fractional layout lengths. Changing the canvas size moves the
nodes while their labels retain their font size; an explicit node width can wrap
its label. Edges attach to the resulting frame after that wrapping finishes.

Sizing and coordinate options follow [Graph](graph.md#Graph): a natural network is
480×320, finite offers establish the canvas, and an aspect derives a missing axis.
Inference includes the numeric Cartesian components of each child's `pos`,
intermediate edge points, and graphable marks. Positions accept `[x, y]` or
`{x, y}`; tagged lengths stay local and do not contribute to limits.
Inferred padding is a fraction of the data span, so it does not reserve a measured
margin for every label. Use explicit limits or surrounding **Box** padding when
you need a particular margin. Use explicit limits for nodes inside nested layouts.

Nodes can be inside **Box**, **Rotate**, stacks, or other ordinary layout
elements. Network finds their completed connection boundaries through the
placement tree, including all offsets and transforms. See
[Connections through layout](../gallery/networks.md#network_connections).
An identified container stays transparent, so edges can reach both a group and
the identified elements inside it. Each nested Network has its own ID scope: its
own `id` makes it a single node of the outer network, while its members stay
private. Duplicate IDs within one scope and unknown edge endpoints are errors.

Ordinary children work as they do in Graph. Clipping hides paint while retaining
overflow and the nodes' connection geometry. Network connects the positions you
provide; it does not automatically arrange nodes or avoid intervening obstacles.

<a id="Network-example"></a>

### Example

```jsx
// A small workflow with content-sized nodes and a wrapped label.
<Box min-width={em(17)} font-size={px(18)} padding={em(1)}>
  <Network aspect={1.8} xlim={[-0.6, 3.4]} ylim={[-0.45, 1.55]} stroke={blue} stroke-width={px(2)}>
    <Edge start="source" end="parse" />
    <Edge start="parse" end="output" />
    <Edge start="parse" end="errors" />
    <Edge start="errors" end="source" start-side="left" end-side="bottom" />
    <Node id="source" pos={[0, 1]} border-color={blue} background={white}>
      Source
    </Node>
    <Node id="parse" pos={[1.4, 1]} width={em(7)} border-color={blue} background={white}>
      Build syntax tree
    </Node>
    <Node id="output" pos={[2.8, 1]} border-color={blue} background={white}>
      Output
    </Node>
    <Node id="errors" pos={[1.4, 0]} border-color={red} color={red} background={white}>
      Report errors
    </Node>
  </Network>
</Box>
```

---

<a id="Node"></a>

## Node

| Property | Default | Meaning |
|---|---|---|
| `id` | — | Nonempty identifier used by edges, as on any other element |
| `rank` | Automatic | Nonnegative integer level in [Flow](networks.md#Flow) |
| `pos` | `[0, 0]` | Position in the parent coordinate system |
| `anchor` | `"center"` | Point of the allocated node placed at `pos` |
| `width` | Content-sized | Measure the label; a length sets a wrapping width |
| `children` | — | Text, inline content, or one existing layout element |
| `padding` | `em(0.6)` | Space between the label and inside border |
| `border-width` | `px(1)` | Border thickness inside the frame |
| `border-radius` | `em(0.3)` | Corner radius, including **Box** side/corner forms |
| `align` | `"center"` | Align the label within the frame |
| `text-justify` | `"start"` | start, center, end, or a fraction from 0 to 1 for lines inside a generated label |
| `background` | `none` | Frame background paint |
| `clip` | `false` | Clip content inside the frame's border |

A compact [TextFrame](text.md#TextFrame) with a centered placement anchor: the
conventional labeled node. Any element with an `id` can be a node, so **Node** adds
convenient defaults rather than a special capability. Other frame and style
options follow [Box](layout.md#Box). Text retains its
font size and reflows when given an explicit width. Existing element children,
including math and text stacks, keep their ordinary layout behavior.
`text-*` props configure the generated [Text](text.md#Text) label through prefix
piping: `text-justify` sets `justify`, and `text-font-size` sets `font-size`.

The `id` is optional for a standalone node, and required to reference it from an
[Edge](networks.md#Edge). IDs must be unique within the enclosing [Network](networks.md#Network)
or [Flow](networks.md#Flow). Flow determines positions from edges. Nodes with the
same explicit rank share a row or column. Empty ranks use no space.
In Network, `pos` contains Cartesian data coordinates; in **Group** it contains local lengths.
When wrapping a Node in **Rotate** or another container, put `pos` and `anchor`
on the wrapper to position the whole result.

Connections meet the outer frame, including padding and the inside border.
Label ink and the inner `content` rectangle do not determine attachment points.
Rounded corners use the same radii for drawing and attachment. A frame with
`border-radius={[0.5, 0.5]}` has an elliptical outline.

<a id="Node-example"></a>

### Example

```jsx
// Compact, wrapping, and elliptical nodes retain the same text size.
<HStack wrap gap={em(1)} align="center" font-size={px(18)}>
  <Node border-color={blue}>
    Ready
  </Node>
  <Node width={em(9)} border-color={blue}>
    A longer label wraps inside its frame
  </Node>
  <Node width={em(6)} height={em(4)} border-radius={[0.5, 0.5]} border-color={red}>
    Done
  </Node>
</HStack>
```
