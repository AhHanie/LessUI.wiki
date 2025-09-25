<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Canvas Component API Reference</h1>
<p>The <code>Canvas</code> component is the root container for LessUI layouts. It manages the complete rendering cycle, provides optional menu section background, and handles coordinate space for all child elements. Canvas should typically be created in <code>DoWindowContents</code> with the provided rectangle.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Canvas(
    Rect? rect = null,
    float? x = null,
    float? y = null,
    float? width = null,
    float? height = null,
    SizeMode? widthMode = null,
    SizeMode? heightMode = null,
    Align? alignment = null,
    bool? showBorders = null,
    Color? borderColor = null,
    int? borderThickness = null,
    bool? drawMenuSection = true)
</code></pre>
<h3>Parameters</h3>

Parameter | Type | Default | Description
-- | -- | -- | --
rect | Rect? | null | Rectangle defining canvas bounds
drawMenuSection | bool? | true | Whether to draw menu section background
x | float? | null | X position (overridden by rect)
y | float? | null | Y position (overridden by rect)
width | float? | null | Width (overridden by rect)
height | float? | null | Height (overridden by rect)
widthMode | SizeMode? | null | Width sizing mode
heightMode | SizeMode? | null | Height sizing mode
alignment | Align? | null | Element alignment in Grid layout
showBorders | bool? | null | Whether to show borders
borderColor | Color? | null | Border color
borderThickness | int? | null | Border thickness


<h2>Properties</h2>
<pre><code class="language-csharp">public Rect Rect { get; set; }
public bool DrawMenuSection { get; set; }
</code></pre>
<ul>
<li><strong>Rect</strong>: Canvas bounds rectangle. Setting this updates position and size properties and invalidates layout.</li>
<li><strong>DrawMenuSection</strong>: Controls whether to draw the standard RimWorld menu section background.</li>
</ul>
<h2>Methods</h2>
<pre><code class="language-csharp">public override void Render()
</code></pre>
<ul>
<li><strong>Render()</strong>: Performs complete layout and rendering cycle for canvas and all children</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Canvas</h3>
<pre><code class="language-csharp">public override void DoWindowContents(Rect inRect)
{
    var canvas = new Canvas(rect: inRect);

    canvas.AddChild(new Label("Hello World"));
    canvas.Render();
}</code></pre>
<h3>Canvas without Menu Background</h3>
<pre><code class="language-csharp">var canvas = new Canvas(
    rect: inRect,
    drawMenuSection: false
);
</code></pre>
<h3>Canvas with Layout</h3>
<pre><code class="language-csharp">public override void DoWindowContents(Rect inRect)
{
    var canvas = new Canvas(rect: inRect);
    var stack = new Stack(verticalSpacing: 10f, widthMode: SizeMode.Fill);
    
    stack.AddChild(new Label("Title"))
         .AddChild(new Button("Click Me"));
    
    canvas.AddChild(stack);
    canvas.Render();
}
</code></pre>
<h3>Canvas with Grid</h3>
<pre><code class="language-csharp">public override void DoWindowContents(Rect inRect)
{
    var canvas = new Canvas(rect: inRect);
    var grid = new Grid(columns: 2, rows: 2, columnSpacing: 10f);
    
    grid.AddChild(new Button("A")).AddChild(new Button("B"))
        .AddChild(new Button("C")).AddChild(new Button("D"));
    
    canvas.AddChild(grid);
    canvas.Render();
}
</code></pre>
<h2>Rendering Pipeline</h2>
<p>The Canvas uses a three-phase rendering system:</p>
<ol>
<li><strong>Intrinsic Size Phase</strong> - Calculates natural sizes of all elements</li>
<li><strong>Layout Resolution Phase</strong> - Positions elements within available space</li>
<li><strong>Paint Phase</strong> - Draws menu section background and renders all elements</li>
</ol>
</body></html><!--EndFragment-->
</body>
</html>