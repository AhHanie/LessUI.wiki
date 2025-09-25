<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Row Component API Reference</h1>
<p>The <code>Row</code> component arranges child elements horizontally in a single row with configurable spacing between elements. It automatically sizes itself based on child content and provides flexible horizontal layout capabilities.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Row(
    float? horizontalSpacing = null,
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
<pre><code class="language-csharp">public Row(
    List&lt;UIElement&gt; children,
    // ... same parameters as above
)
</code></pre>
<h3>Parameters</h3>

Parameter | Type | Default | Description
-- | -- | -- | --
horizontalSpacing | float? | 2f | Space between child elements
children | List<UIElement> | null | Optional initial child elements
x | float? | null | X position
y | float? | null | Y position
width | float? | null | Fixed width
height | float? | null | Fixed height
widthMode | SizeMode? | null | Width sizing mode
heightMode | SizeMode? | null | Height sizing mode
alignment | Align? | null | Element alignment in Grid layout
showBorders | bool? | null | Whether to show borders
borderColor | Color? | null | Border color
borderThickness | int? | null | Border thickness


<h2>Properties</h2>
<pre><code class="language-csharp">public float HorizontalSpacing { get; set; }
</code></pre>
<p>Space between child elements in pixels. Changing this value invalidates the layout.</p>
<h2>Sizing Behavior</h2>
<ul>
<li><strong>Width</strong>: Sum of all child widths + spacing between them</li>
<li><strong>Height</strong>: Maximum height of all child elements</li>
<li><strong>Empty Row</strong>: 0px width × 0px height</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Button Row</h3>
<pre><code class="language-csharp">var buttonRow = new Row(horizontalSpacing: 10f);

buttonRow.AddChild(new Button("OK"))
         .AddChild(new Button("Cancel"))
         .AddChild(new Button("Apply"));
</code></pre>
<h3>Row with Constructor Children</h3>
<pre><code class="language-csharp">var quickRow = new Row(
    new List&lt;UIElement&gt; {
        new Button("Save"),
        new Button("Load"),
        new Button("Exit")
    },
    horizontalSpacing: 5f
);
</code></pre>
<h3>Full-Width Row</h3>
<pre><code class="language-csharp">var toolbarRow = new Row(
    horizontalSpacing: 8f,
    widthMode: SizeMode.Fill
);

toolbarRow.AddChild(new ButtonImage(newIcon))
          .AddChild(new ButtonImage(openIcon))
          .AddChild(new ButtonImage(saveIcon));
</code></pre>
<h3>Spaced Button Layout</h3>
<pre><code class="language-csharp">var spacedRow = new Row(horizontalSpacing: 20f);

spacedRow.AddChild(new Button("Previous"))
         .AddChild(new Button("Next"));
</code></pre>
<h2>Layout Behavior</h2>
<h3>Child Positioning</h3>
<ul>
<li>Children are placed left-to-right in the order they were added</li>
<li>Each child's Y position is set to the row's Y position</li>
<li>Each child's X position is calculated as: previous child's right edge + spacing</li>
</ul>
<h3>Spacing Calculation</h3>
<ul>
<li>No spacing before the first child</li>
<li><code>HorizontalSpacing</code> pixels between each subsequent child</li>
<li>Total width = sum of child widths + (spacing × (child count - 1))</li>
</ul>
<h3>Height Determination</h3>
<ul>
<li>Row height equals the tallest child element</li>
<li>All children are positioned at the same Y coordinate (top-aligned within the row)</li>
<li>Use child element <code>alignment</code> property if different vertical positioning is needed</li>
</ul></body></html><!--EndFragment-->
</body>
</html>