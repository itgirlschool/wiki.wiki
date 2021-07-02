
## Naming and Positioning Items by Grid Areas

Like grid line names, grid areas can also be named with the `grid-template-areas` property. Names can then be referenced to position grid items.

`grid-template-areas:   "header header"
                        "content sidebar"
                        "footer footer";grid-template-rows:    150px 1fr 100px;grid-template-columns: 1fr 200px;`

Sets of names should be surrounded in single or double quotes, and each name separated by a whitespace.

Each set of names defines a row, and each name defines a column.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f97127f0-f82b-4485-9080-f659890350d1/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210702%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210702T122303Z&X-Amz-Expires=86400&X-Amz-Signature=e5ecb416458b4b587a733080a8edac1fb67535e1902d3de312dbb516615f2e50&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

`grid-row-start:    header;grid-row-end:      header;grid-column-start: header;grid-column-end:   header;`

Grid area names can be referenced by the same properties to position grid items: `grid-row-start`, `grid-row-end`, `grid-column-start`, and `grid-column-end`.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/acea73fe-2400-4130-96c0-17d1199acbb1/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210702%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210702T122329Z&X-Amz-Expires=86400&X-Amz-Signature=0ddca721fcf94738fc574d438dda95d783bd8812a11b2382f7fb245777c87eeb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

`grid-row:    footer;grid-column: footer;`

The `grid-row` and `grid-column` shorthand properties can also reference grid area names.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/02e49482-06fc-4478-9fd6-49657b980a02/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210702%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210702T122435Z&X-Amz-Expires=86400&X-Amz-Signature=2567fbe8b9385865932cf7dd8de3ac441eb47afe86c5c97fb090c7e8798ce92b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

`grid-area: sidebar;`

The `grid-area` shorthand property can also be used to reference grid area names.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/9491cd29-e461-4365-a27f-88a261a01a71/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210702%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210702T122719Z&X-Amz-Expires=86400&X-Amz-Signature=e6ee4429ef389dfbbb3c8a3e998f32d2305b59cece0a231c51210e47c3470a29&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

### Implicit Grid

An implicit grid is created when a grid needs to position items outside of the explicit grid because there isn’t enough space for items in the explicitly defined tracks or you decide to position something outside of the explicit grid. Those items are then auto-placed in the implicit grid.

The implicit grid can be defined using the `grid-auto-rows`, `grid-auto-columns`, and `grid-auto-flow` properties.

`grid-template-rows:    70px;`

`grid-template-columns: repeat(2, 1fr);`

`grid-auto-rows:        140px;`

In this example we’ve only defined one row track, therefore grid items 1 and 2 are `70px` tall.

A second row track was auto-created to make room for items 3 and 4. `grid-auto-rows` defines the row track sizes in the implicit grid, which is reflected by the the `140px` heights of items 3 and 4.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c78e3547-e2ae-42a6-a9d4-1f1192cf33f0/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210702%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210702T122801Z&X-Amz-Expires=86400&X-Amz-Signature=77f3ca0c5559acffc8d75871e170deb06be68ef35aa21e2cac315d227eda7ef7&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

`grid-auto-flow: row`

The default flow (direction) of a grid is `row`.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2026043e-af92-431c-aebd-4475ff2b07db/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210702%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210702T122829Z&X-Amz-Expires=86400&X-Amz-Signature=12813d46f751462e77b252d736c03a18e0cd5122ac3bd449c98dbfe7c9686a50&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

`grid-auto-flow: column`

A grid’s flow can be changed to `column`.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6d45416f-bfe9-4b4a-a7f3-57b089418173/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210702%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210702T122852Z&X-Amz-Expires=86400&X-Amz-Signature=7bb1c63df8fa01acb6d816dbd98ce976bd46ff1ce42c0bd5961ac11aed58a312&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

`grid-template-columns: 30px 60px;grid-auto-flow:        column;grid-auto-columns:     1fr;`

In this example, we’ve only defined the sizes of the first two column tracks—item 1 is `30px` wide and item 2, `60px`.

Column tracks are auto-created in the implicit grid to make room for items 3, 4 and 5; and track sizes are defined by `grid-auto-columns`.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/7e9a487a-043b-43af-bba6-e6e8ab699c46/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210702%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210702T122911Z&X-Amz-Expires=86400&X-Amz-Signature=9e6a4904616d74e2603d1a785df819b50d19acdcd7dd3fbaac6eacf53e53872b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

## **Implicitly Named Grid Areas**

Grid lines can generally be named whatever you’d like, but assigning names ending in -start and -end comes with added benefits—they implicitly create named grid areas, which can be referenced for positioning.

`grid-template-rows:    [outer-start] 1fr [inner-start] 1fr [inner-end] 1fr [outer-end];`

`grid-template-columns: [outer-start] 1fr [inner-start] 1fr [inner-end] 1fr [outer-end];`

In this example, both rows and columns have `inner-start` and `inner-end` lines, which implicitly assigns the grid area’s name as `inner`.

`grid-area: inner`

Grid items can then be positioned by the grid area name as opposed to line names.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/49b85f59-5b93-4b50-83b5-6be2ac9c4924/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210702%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210702T122930Z&X-Amz-Expires=86400&X-Amz-Signature=883e28534824ed7801d058a2f51681bd62f3fc607d857804b24ea61778d8f39d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
