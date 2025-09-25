<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Stack Component API Reference</h1>
<p>The <code>Stack</code> component arranges child elements vertically in a single column with configurable spacing between elements. It automatically sizes itself based on child content and provides flexible vertical layout capabilities.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Stack(
    float? verticalSpacing = null,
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
<pre><code class="language-csharp">public Stack(
    List&lt;UIElement&gt; children,
    // ... same parameters as above
)
</code></pre>
<h3>Parameters</h3>

Parameter | Type | Default | Description
-- | -- | -- | --
verticalSpacing | float? | 2f | Space between child elements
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
<pre><code class="language-csharp">public float VerticalSpacing { get; set; }
</code></pre>
<p>Space between child elements in pixels. Changing this value invalidates the layout.</p>
<h2>Sizing Behavior</h2>
<ul>
<li><strong>Width</strong>: Maximum width of all child elements</li>
<li><strong>Height</strong>: Sum of all child heights + spacing between them</li>
<li><strong>Empty Stack</strong>: 0px width × 0px height</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Vertical Stack</h3>
<pre><code class="language-csharp">var stack = new Stack(verticalSpacing: 10f);

stack.AddChild(new Label("Title"))
     .AddChild(new Button("Start Game"))
     .AddChild(new Button("Settings"));
</code></pre>
<h3>Stack with Constructor Children</h3>
<pre><code class="language-csharp">var menuStack = new Stack(
    new List&lt;UIElement&gt; {
        new Label("Main Menu"),
        new Button("New Game"),
        new Button("Load Game"),
        new Button("Exit")
    },
    verticalSpacing: 8f
);
</code></pre>
<h3>Full-Height Stack</h3>
<pre><code class="language-csharp">var sidebarStack = new Stack(
    verticalSpacing: 5f,
    heightMode: SizeMode.Fill
);

sidebarStack.AddChild(new Button("Option 1"))
            .AddChild(new Button("Option 2"))
            .AddChild(new Button("Option 3"));
</code></pre>
<h3>Stack with Separators</h3>
<pre><code class="language-csharp">var separatedStack = new Stack(verticalSpacing: 0f);

separatedStack.AddChild(new Button("Item 1"))
              .AddChild(new Line(widthMode: SizeMode.Fill))
              .AddChild(new Button("Item 2"))
              .AddChild(new Line(widthMode: SizeMode.Fill))
              .AddChild(new Button("Item 3"));
</code></pre>
<h2>Layout Behavior</h2>
<h3>Child Positioning</h3>
<ul>
<li>Children are placed top-to-bottom in the order they were added</li>
<li>Each child's X position is set to the stack's X position</li>
<li>Each child's Y position is calculated as: previous child's bottom edge + spacing</li>
</ul>
<h3>Spacing Calculation</h3>
<ul>
<li>No spacing before the first child</li>
<li><code>VerticalSpacing</code> pixels between each subsequent child</li>
<li>Total height = sum of child heights + (spacing × (child count - 1))</li>
</ul>
<h3>Width Determination</h3>
<ul>
<li>Stack width equals the widest child element</li>
<li>All children are positioned at the same X coordinate (left-aligned within the stack)</li>
</ul></body></html><!--EndFragment-->
</body>
</html>