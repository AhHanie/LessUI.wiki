<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Slider Component API Reference</h1>
<p>The <code>Slider</code> component creates a horizontal slider for selecting float values within a specified range. It provides two-way data binding through <code>StrongBox&lt;float&gt;</code>, supports value rounding, and includes optional label display and change tracking.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Slider(
    StrongBox&lt;float&gt; value = null,
    float? min = null,
    float? max = null,
    string label = null,
    string tooltip = null,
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
value | StrongBox<float> | null | Data binding container for slider value
min | float? | 0f | Minimum slider value
max | float? | 100f | Maximum slider value
label | string | null | Optional label text displayed above slider
tooltip | string | null | Tooltip text shown on hover
roundTo | float? | -1f | Value rounding increment (-1 disables rounding)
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
<h3>Data Binding</h3>
<pre><code class="language-csharp">public StrongBox&lt;float&gt; Value { get; set; }
public float ActualValue { get; }
</code></pre>
<ul>
<li><strong>Value</strong>: Data binding container for the slider value</li>
<li><strong>ActualValue</strong>: Read-only access to the current float value</li>
</ul>
<h3>Range Configuration</h3>
<pre><code class="language-csharp">public float Min { get; set; }
public float Max { get; set; }
public float Range { get; }
public float RoundTo { get; set; }
</code></pre>
<ul>
<li><strong>Min/Max</strong>: Slider bounds (changing may clamp current value)</li>
<li><strong>Range</strong>: Read-only total range (Max - Min)</li>
<li><strong>RoundTo</strong>: Rounding increment (0 = no rounding)</li>
</ul>
<h3>Display Properties</h3>
<pre><code class="language-csharp">public string Label { get; set; }
public string Tooltip { get; set; }
public bool IsEmpty { get; }
</code></pre>
<ul>
<li><strong>Label</strong>: Optional text displayed above slider (invalidates layout when changed)</li>
<li><strong>Tooltip</strong>: Hover tooltip text</li>
<li><strong>IsEmpty</strong>: True if label is null or whitespace</li>
</ul>
<h3>State Properties</h3>
<pre><code class="language-csharp">public bool Changed { get; set; }
public float Percentage { get; }
</code></pre>
<ul>
<li><strong>Changed</strong>: True for one frame when value changes, then resets to false</li>
<li><strong>Percentage</strong>: Current value as percentage (0.0 to 1.0) within the range</li>
</ul>
<h2>Methods</h2>
<pre><code class="language-csharp">public void SetToPercentage(float percentage)
</code></pre>
<ul>
<li><strong>SetToPercentage</strong>: Sets value based on percentage of range (0.0 to 1.0)</li>
</ul>
<h2>Sizing Behavior</h2>
<ul>
<li><strong>Without Label</strong>: 120px width × 22px height</li>
<li><strong>With Label</strong>: max(120px, label width) × (label height + 22px)</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Slider</h3>
<pre><code class="language-csharp">private static StrongBox&lt;float&gt; volume = new StrongBox&lt;float&gt;(0.5f);

var volumeSlider = new Slider(
    value: volume,
    min: 0f,
    max: 1f,
    label: "Volume"
);
</code></pre>
<h3>Slider with Range and Rounding</h3>
<pre><code class="language-csharp">private static StrongBox&lt;float&gt; temperature = new StrongBox&lt;float&gt;(20f);

var tempSlider = new Slider(
    value: temperature,
    min: -50f,
    max: 50f,
    roundTo: 0.5f,
    label: "Temperature (°C)"
);
</code></pre>
<h3>Full-Width Slider</h3>
<pre><code class="language-csharp">var speedSlider = new Slider(
    value: gameSpeed,
    min: 0.1f,
    max: 5f,
    label: "Game Speed",
    widthMode: SizeMode.Fill
);
</code></pre>
<h3>Slider with Change Detection</h3>
<pre><code class="language-csharp">var difficultySlider = new Slider(
    value: difficulty,
    min: 0.5f,
    max: 3f,
    label: "Difficulty"
);

// After rendering, check for changes
if (difficultySlider.Changed)
{
    Log.Message($"Difficulty changed to {difficulty.Value}");
}
</code></pre>
<h3>Percentage-Based Slider</h3>
<pre><code class="language-csharp">var chanceSlider = new Slider(
    value: spawnChance,
    min: 0f,
    max: 100f,
    label: "Spawn Chance (%)",
    roundTo: 1f
);
</code></pre>
<h3>Precise Value Slider</h3>
<pre><code class="language-csharp">var precisionSlider = new Slider(
    value: multiplier,
    min: 0.1f,
    max: 10f,
    roundTo: 0.01f,
    tooltip: "Fine-tuned multiplier value"
);
</code></pre></body></html><!--EndFragment-->
</body>
</html>