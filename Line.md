<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Line Component API Reference</h1>
<p>The <code>Line</code> component renders horizontal or vertical lines for visual separation, decoration, or layout organization. It supports configurable thickness, color, and positioning within its bounds.</p>
<h2>LineType Enum</h2>
<pre><code class="language-csharp">public enum LineType
{
    Horizontal,  // Draws a horizontal line
    Vertical     // Draws a vertical line
}
</code></pre>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Line(
    LineType? lineType = null,
    float? thickness = null,
    Color? color = null,
    string tooltip = null,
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
lineType | LineType? | Horizontal | Whether to draw horizontal or vertical line
thickness | float? | 1f | Line thickness in pixels (minimum 0.1f)
color | Color? | Color.white | Line color
tooltip | string | null | Tooltip text shown on hover
x | float? | null | X position
y | float? | null | Y position
width | float? | null | Fixed width
height | float? | null | Fixed height
widthMode | SizeMode? | null | Width sizing mode
heightMode | SizeMode? | null | Height sizing mode
alignment | Align? | null | Element alignment in Grid layout
showBorders | bool? | null | Whether to show borders (for debugging)
borderColor | Color? | null | Border color
borderThickness | int? | null | Border thickness


<h2>Properties</h2>
<pre><code class="language-csharp">public LineType LineType { get; set; }
public float Thickness { get; set; }
public Color Color { get; set; }
public string Tooltip { get; set; }
</code></pre>
<ul>
<li><strong>LineType</strong>: Horizontal or Vertical orientation. Changing this invalidates layout.</li>
<li><strong>Thickness</strong>: Line thickness in pixels (minimum 0.1f). Changing this invalidates layout.</li>
<li><strong>Color</strong>: Line color for rendering.</li>
<li><strong>Tooltip</strong>: Text shown when hovering over the line.</li>
</ul>
<h2>Sizing Behavior</h2>
<p>Line sizing depends on orientation and sizing mode:</p>
<ul>
<li><strong>Horizontal Lines</strong>: Intrinsic width = 100px, height = thickness</li>
<li><strong>Vertical Lines</strong>: Intrinsic width = thickness, height = 100px</li>
<li><strong>With SizeMode.Fill</strong>: Expands to fill available space in the appropriate dimension</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Horizontal Divider</h3>
<pre><code class="language-csharp">var divider = new Line();  // Default horizontal line

var stack = new Stack(verticalSpacing: 10f);
stack.AddChild(new Label("Section 1"))
     .AddChild(divider)
     .AddChild(new Label("Section 2"));
</code></pre>
<h3>Vertical Separator</h3>
<pre><code class="language-csharp">var separator = new Line(LineType.Vertical, thickness: 2f, color: Color.gray);

var row = new Row(horizontalSpacing: 10f);
row.AddChild(new Button("Left"))
   .AddChild(separator)
   .AddChild(new Button("Right"));
</code></pre>
<h3>Colored Thick Line</h3>
<pre><code class="language-csharp">var header = new Line(
    thickness: 3f,
    color: Color.yellow,
    widthMode: SizeMode.Fill
);
</code></pre>
<h3>Full-Width Divider</h3>
<pre><code class="language-csharp">var fullDivider = new Line(widthMode: SizeMode.Fill);
</code></pre>
<h3>Grid with Line Separators</h3>
<pre><code class="language-csharp">var grid = new Grid(columns: 3, rows: 3);

grid.AddChild(new Label("A")).AddChild(new Line(LineType.Vertical)).AddChild(new Label("B"))
    .AddChild(new Line()).AddChild(new Empty()).AddChild(new Line())  
    .AddChild(new Label("C")).AddChild(new Line(LineType.Vertical)).AddChild(new Label("D"));
</code></pre></body></html><!--EndFragment-->
</body>
</html>