<html>
<body>
<!--StartFragment--><html><head></head><body><h1>IntRangeSlider Component API Reference</h1>
<p>The <code>IntRangeSlider</code> component creates a dual-handle slider for selecting a range of integer values (minimum and maximum). It provides two-way data binding through <code>StrongBox&lt;IntRange&gt;</code> and is optimized specifically for whole number ranges, making it ideal for counts, levels, ages, or any discrete numeric ranges.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public IntRangeSlider(
    int? min = null,
    int? max = null,
    StrongBox&lt;IntRange&gt; range = null,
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
min | int? | 0 | Minimum allowed value for the range
max | int? | 100 | Maximum allowed value for the range
range | StrongBox<IntRange> | null | Data binding container for the selected range
tooltip | string | null | Tooltip text shown on hover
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
<h3>Range Configuration</h3>
<pre><code class="language-csharp">public int Min { get; set; }
public int Max { get; set; }
public StrongBox&lt;IntRange&gt; Range { get; set; }
</code></pre>
<ul>
<li><strong>Min/Max</strong>: The allowed bounds for the range slider</li>
<li><strong>Range</strong>: Data binding container for the selected IntRange</li>
</ul>
<h3>Value Access</h3>
<pre><code class="language-csharp">public IntRange RangeValue { get; }
public int LowerValue { get; set; }
public int UpperValue { get; set; }
public int RangeSpan { get; }
public int TotalRange { get; }
public bool IsValidRange { get; }
</code></pre>
<ul>
<li><strong>RangeValue</strong>: Read-only access to the current IntRange value</li>
<li><strong>LowerValue/UpperValue</strong>: Direct access to individual range bounds with validation</li>
<li><strong>RangeSpan</strong>: The difference between upper and lower values</li>
<li><strong>TotalRange</strong>: The total possible range (Max - Min)</li>
<li><strong>IsValidRange</strong>: True if LowerValue ≤ UpperValue</li>
</ul>
<h3>Display Properties</h3>
<pre><code class="language-csharp">public string Tooltip { get; set; }
</code></pre>
<ul>
<li><strong>Tooltip</strong>: Hover tooltip text</li>
</ul>
<h2>Sizing Behavior</h2>
<p>The IntRangeSlider component has fixed sizing requirements:</p>
<ul>
<li><strong>Intrinsic Size</strong>: 200px width × 31px height</li>
<li><strong>Height</strong>: Always 31px to accommodate the dual-handle slider interface</li>
<li><strong>Width</strong>: Respects sizing modes but defaults to 200px minimum</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Integer Range Slider</h3>
<pre><code class="language-csharp">// Create a data binding variable
private static StrongBox&lt;IntRange&gt; levelRange = 
    new StrongBox&lt;IntRange&gt;(new IntRange(1, 10));

// Create range slider
var levelSlider = new IntRangeSlider(
    min: 1,
    max: 50,
    range: levelRange,
    tooltip: "Select character level range"
);

// The slider automatically syncs with levelRange.Value
// levelRange.Value.min and .max contain the selected bounds
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>