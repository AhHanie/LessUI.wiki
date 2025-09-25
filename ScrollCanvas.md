<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ScrollCanvas Component API Reference</h1>
<p>The <code>ScrollCanvas</code> component is a scrollable root container for LessUI layouts. It provides automatic scrolling when content exceeds the available space, with persistent scroll position management and optional scrollbars. Use ScrollCanvas when content might overflow the window bounds.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public ScrollCanvas(
    Rect? rect = null,
    bool? showScrollbars = null,
    StrongBox&lt;Vector2&gt; scrollPositionBox = null,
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
showScrollbars | bool? | true | Whether to display scrollbars
scrollPositionBox | StrongBox<Vector2> | null | Persistent scroll position container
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
<h3>Scroll Management</h3>
<pre><code class="language-csharp">public Rect Rect { get; set; }
public Vector2 ScrollPosition { get; set; }
public StrongBox&lt;Vector2&gt; ScrollPositionBox { get; set; }
</code></pre>
<ul>
<li><strong>Rect</strong>: Canvas bounds rectangle (same as Canvas)</li>
<li><strong>ScrollPosition</strong>: Current scroll offset</li>
<li><strong>ScrollPositionBox</strong>: Persistent scroll position container for maintaining position across renders</li>
</ul>
<h3>Display Options</h3>
<pre><code class="language-csharp">public bool ShowScrollbars { get; set; }
public bool DrawMenuSection { get; set; }
</code></pre>
<ul>
<li><strong>ShowScrollbars</strong>: Controls scrollbar visibility</li>
<li><strong>DrawMenuSection</strong>: Controls menu section background drawing</li>
</ul>
<h3>Content Information</h3>
<pre><code class="language-csharp">public bool ContentOverflows { get; }
</code></pre>
<p>Read-only property indicating if content exceeds the scroll area bounds.</p>
<h2>Methods</h2>
<pre><code class="language-csharp">public Rect GetContentBounds()
public Rect GetContentArea()
</code></pre>
<ul>
<li><strong>GetContentBounds()</strong>: Returns the calculated content bounds rectangle</li>
<li><strong>GetContentArea()</strong>: Returns the scrollable area rectangle (excludes padding)</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Scrollable Content</h3>
<pre><code class="language-csharp">private static StrongBox&lt;Vector2&gt; scrollPos = new StrongBox&lt;Vector2&gt;(Vector2.zero);

public override void DoWindowContents(Rect inRect)
{
    var canvas = new ScrollCanvas(rect: inRect, scrollPositionBox: scrollPos);
    var stack = new Stack(verticalSpacing: 10f);
    
    // Add many items that will overflow
    for (int i = 0; i &lt; 20; i++)
    {
        stack.AddChild(new Label($"Item {i + 1}"));
    }
    
    canvas.AddChild(stack);
    canvas.Render();
}
</code></pre>
<h3>Settings Panel with Scrolling</h3>
<pre><code class="language-csharp">var settingsCanvas = new ScrollCanvas(rect: inRect, scrollPositionBox: settingsScroll);
var settings = new Stack(verticalSpacing: 15f);

settings.AddChild(new Label("Audio Settings"))
        .AddChild(new Slider(volume, 0f, 1f, "Volume"))
        .AddChild(new Label("Graphics Settings"))
        .AddChild(new Dropdown&lt;string&gt;(qualities, selectedQuality))
        .AddChild(new Label("Gameplay Settings"))
        .AddChild(new SliderInt(difficulty, 1, 5, "Difficulty"));

settingsCanvas.AddChild(settings);
settingsCanvas.Render();
</code></pre>
<h3>ScrollCanvas without Menu Background</h3>
<pre><code class="language-csharp">var canvas = new ScrollCanvas(
    rect: inRect,
    scrollPositionBox: scrollPos,
    drawMenuSection: false
);
</code></pre><h2>Content Bounds Calculation</h2>
<p>ScrollCanvas automatically calculates content bounds based on child elements:</p>
<ul>
<li><strong>Width</strong>: Maximum width needed by any child</li>
<li><strong>Height</strong>: Total height of all children (for Stack) or maximum height needed</li>
<li><strong>Overflow detection</strong>: Compares content bounds to available scroll area</li>
</ul></body></html><!--EndFragment-->
</body>
</html>