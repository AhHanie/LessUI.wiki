<html>
<body>
<!--StartFragment--><html><head></head><body><h1>FloatRangeSlider Component API Reference</h1>
<p>The <code>FloatRangeSlider</code> component creates a dual-handle slider for selecting a range of float values (minimum and maximum). It provides two-way data binding through <code>StrongBox&lt;FloatRange&gt;</code>, supports value formatting, gap enforcement between handles, and customizable styling options.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public FloatRangeSlider(
    float? min = null,
    float? max = null,
    StrongBox&lt;FloatRange&gt; range = null,
    string labelKey = null,
    string tooltip = null,
    ToStringStyle? valueStyle = null,
    float? gap = null,
    GameFont? sliderLabelFont = null,
    Color? sliderLabelColor = null,
    float? roundTo = null,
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
min | float? | 0f | Minimum allowed value for the range
max | float? | 100f | Maximum allowed value for the range
range | StrongBox<FloatRange> | null | Data binding container for the selected range
labelKey | string | null | Label text displayed with the slider
tooltip | string | null | Tooltip text shown on hover
valueStyle | ToStringStyle? | FloatTwo | Format style for displaying values
gap | float? | 0f | Minimum gap required between min and max values
sliderLabelFont | GameFont? | Small | Font size for the slider labels
sliderLabelColor | Color? | null | Color for the slider labels
roundTo | float? | 0f | Value to round selections to (0 = no rounding)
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
<pre><code class="language-csharp">public float Min { get; set; }
public float Max { get; set; }
public StrongBox&lt;FloatRange&gt; Range { get; set; }
public float Gap { get; set; }
public float RoundTo { get; set; }
</code></pre>
<ul>
<li><strong>Min/Max</strong>: The allowed bounds for the range slider</li>
<li><strong>Range</strong>: Data binding container for the selected FloatRange</li>
<li><strong>Gap</strong>: Minimum separation required between the lower and upper values</li>
<li><strong>RoundTo</strong>: Snap values to this increment (0 disables rounding)</li>
</ul>
<h3>Value Access</h3>
<pre><code class="language-csharp">public FloatRange RangeValue { get; }
public float LowerValue { get; set; }
public float UpperValue { get; set; }
public float RangeSpan { get; }
public float TotalRange { get; }
public bool IsValidRange { get; }
</code></pre>
<ul>
<li><strong>RangeValue</strong>: Read-only access to the current FloatRange value</li>
<li><strong>LowerValue/UpperValue</strong>: Direct access to individual range bounds with validation</li>
<li><strong>RangeSpan</strong>: The difference between upper and lower values</li>
<li><strong>TotalRange</strong>: The total possible range (Max - Min)</li>
<li><strong>IsValidRange</strong>: True if LowerValue ≤ UpperValue</li>
</ul>
<h3>Display Properties</h3>
<pre><code class="language-csharp">public string LabelKey { get; set; }
public string Tooltip { get; set; }
public ToStringStyle ValueStyle { get; set; }
public GameFont SliderLabelFont { get; set; }
public Color? SliderLabelColor { get; set; }
</code></pre>
<ul>
<li><strong>LabelKey</strong>: Text label shown with the slider</li>
<li><strong>Tooltip</strong>: Hover tooltip text</li>
<li><strong>ValueStyle</strong>: Formatting style for displayed values (FloatOne, FloatTwo, etc.)</li>
<li><strong>SliderLabelFont</strong>: Font size for labels (Tiny, Small, Medium)</li>
<li><strong>SliderLabelColor</strong>: Color for label text</li>
</ul>
<h2>Sizing Behavior</h2>
<p>The FloatRangeSlider component has fixed sizing requirements:</p>
<ul>
<li><strong>Intrinsic Size</strong>: 200px width × 31px height</li>
<li><strong>Height</strong>: Always 31px to accommodate the dual-handle slider interface</li>
<li><strong>Width</strong>: Respects sizing modes but defaults to 200px minimum</li>
</ul>
<h2>ToStringStyle Options</h2>
<p>Common <code>ToStringStyle</code> values for value formatting:</p>
<ul>
<li><code>ToStringStyle.FloatOne</code> - One decimal place (e.g., "1.5")</li>
<li><code>ToStringStyle.FloatTwo</code> - Two decimal places (e.g., "1.50")</li>
<li><code>ToStringStyle.FloatThree</code> - Three decimal places (e.g., "1.500")</li>
<li><code>ToStringStyle.Integer</code> - Whole numbers only (e.g., "2")</li>
<li><code>ToStringStyle.Percent</code> - Percentage format (e.g., "75%")</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Range Slider</h3>
<pre><code class="language-csharp">// Create a data binding variable
private static StrongBox&lt;FloatRange&gt; temperatureRange = 
    new StrongBox&lt;FloatRange&gt;(new FloatRange(-10f, 35f));

// Create range slider
var tempSlider = new FloatRangeSlider(
    min: -50f,
    max: 50f,
    range: temperatureRange,
    labelKey: "Temperature Range (°C)",
    valueStyle: ToStringStyle.FloatOne
);

// The slider automatically syncs with temperatureRange.Value
// temperatureRange.Value.min and .max contain the selected bounds
</code></pre>
<h3>Price Range Selector</h3>
<pre><code class="language-csharp">private static StrongBox&lt;FloatRange&gt; priceRange = 
    new StrongBox&lt;FloatRange&gt;(new FloatRange(10f, 100f));

var priceSlider = new FloatRangeSlider(
    min: 0f,
    max: 500f,
    range: priceRange,
    labelKey: "Price Range",
    valueStyle: ToStringStyle.FloatTwo,
    tooltip: "Select minimum and maximum price range",
    gap: 5f // Ensure at least $5 difference between min and max
);
</code></pre>
<h3>Percentage Range with Custom Styling</h3>
<pre><code class="language-csharp">private static StrongBox&lt;FloatRange&gt; damageRange = 
    new StrongBox&lt;FloatRange&gt;(new FloatRange(0.5f, 1.5f));

var damageSlider = new FloatRangeSlider(
    min: 0f,
    max: 2f,
    range: damageRange,
    labelKey: "Damage Multiplier Range",
    valueStyle: ToStringStyle.Percent,
    sliderLabelFont: GameFont.Medium,
    sliderLabelColor: Color.yellow,
    roundTo: 0.1f, // Round to nearest 0.1
    widthMode: SizeMode.Fill
);
</code></pre>
<h3>Age Range Selector</h3>
<pre><code class="language-csharp">private static StrongBox&lt;FloatRange&gt; ageRange = 
    new StrongBox&lt;FloatRange&gt;(new FloatRange(18f, 65f));

var ageSlider = new FloatRangeSlider(
    min: 0f,
    max: 120f,
    range: ageRange,
    labelKey: "Age Range",
    valueStyle: ToStringStyle.Integer,
    gap: 1f, // At least 1 year difference
    tooltip: "Select minimum and maximum age"
);
</code></pre>
<h3>Precise Value Control</h3>
<pre><code class="language-csharp">private static StrongBox&lt;FloatRange&gt; precisionRange = 
    new StrongBox&lt;FloatRange&gt;(new FloatRange(1.25f, 3.75f));

var preciseSlider = new FloatRangeSlider(
    min: 0f,
    max: 5f,
    range: precisionRange,
    labelKey: "Precision Range",
    valueStyle: ToStringStyle.FloatThree,
    roundTo: 0.25f, // Snap to quarter increments
    gap: 0.5f, // Minimum half-unit separation
    tooltip: "Values snap to 0.25 increments"
);

// Programmatic range adjustment
public void SetRangeFromPercentages(float minPercent, float maxPercent)
{
    var slider = preciseSlider; // Your slider instance
    float totalRange = slider.Max - slider.Min;
    slider.LowerValue = slider.Min + (totalRange * minPercent);
    slider.UpperValue = slider.Min + (totalRange * maxPercent);
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>