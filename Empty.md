<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Empty Component API Reference</h1>
<p>The <code>Empty</code> component is an invisible spacer element that occupies space in layouts without rendering any visible content. It's primarily used for creating spacing, padding, placeholder cells in grids, or maintaining layout structure where no visible element is needed.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Empty(
    float? x = null,
    float? y = null,
    float? width = null,
    float? height = null,
    SizeMode? widthMode = null,
    SizeMode? heightMode = null,
    Align? alignment = null,
    bool? showBorders = null,
    Color? borderColor = null,
    int? borderThickness = null)
</code></pre>
<h3>Parameters</h3>

Parameter | Type | Default | Description
-- | -- | -- | --
x | float? | null | X position
y | float? | null | Y position
width | float? | null | Fixed width
height | float? | null | Fixed height
widthMode | SizeMode? | null | Width sizing mode
heightMode | SizeMode? | null | Height sizing mode
alignment | Align? | null | Element alignment in Grid layout
showBorders | bool? | null | Whether to show borders (useful for debugging)
borderColor | Color? | null | Border color
borderThickness | int? | null | Border thickness


<h2>Sizing Behavior</h2>
<p>The Empty component has simple sizing behavior:</p>
<ul>
<li><strong>Intrinsic Size</strong>: 10px × 10px by default</li>
<li><strong>Supports all SizeModes</strong>: Fixed, Content, and Fill work as expected</li>
<li><strong>Invisible Content</strong>: Takes up space but renders nothing (unless borders are enabled)</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Spacer</h3>
<pre><code class="language-csharp">// Create a 20px vertical spacer
var spacer = new Empty(height: 20f);

var stack = new Stack(verticalSpacing: 0f);
stack.AddChild(new Label("First Item"))
     .AddChild(spacer)  // 20px gap
     .AddChild(new Label("Second Item"));
</code></pre>
<h3>Grid Placeholder Cells</h3>
<pre><code class="language-csharp">// Create a 2x3 grid with some empty cells
var grid = new Grid(columns: 2, rows: 3);

grid.AddChild(new Label("Item 1"))
    .AddChild(new Label("Item 2"))
    .AddChild(new Empty())  // Empty cell
    .AddChild(new Label("Item 3"))
    .AddChild(new Label("Item 4"))
    .AddChild(new Empty()); // Another empty cell
</code></pre></body></html><!--EndFragment-->
</body>
</html>