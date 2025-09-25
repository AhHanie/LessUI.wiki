<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SliderInt Component API Reference</h1>
<p>The <code>SliderInt</code> component creates a horizontal slider for selecting integer values within a specified range. It provides two-way data binding through <code>StrongBox&lt;int&gt;</code>, automatically handles integer rounding, and includes optional label display and change tracking.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public SliderInt(
    StrongBox&lt;int&gt; value = null,
    int? min = null,
    int? max = null,
    string label = null,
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
value | StrongBox<int> | null | Data binding container for slider value
min | int? | 0 | Minimum slider value
max | int? | 100 | Maximum slider value
label | string | null | Optional label text displayed above slider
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
<h3>Data Binding</h3>
<pre><code class="language-csharp">public StrongBox&lt;int&gt; Value { get; set; }
public int ActualValue { get; }
</code></pre>
<ul>
<li><strong>Value</strong>: Data binding container for the slider value</li>
<li><strong>ActualValue</strong>: Read-only access to the current integer value</li>
</ul>
<h3>Range Configuration</h3>
<pre><code class="language-csharp">public int Min { get; set; }
public int Max { get; set; }
public int Range { get; }
</code></pre>
<ul>
<li><strong>Min/Max</strong>: Slider bounds (changing may clamp current value)</li>
<li><strong>Range</strong>: Read-only total range (Max - Min)</li>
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
<h3>Basic Integer Slider</h3>
<pre><code class="language-csharp">private static StrongBox&lt;int&gt; playerLevel = new StrongBox&lt;int&gt;(1);

var levelSlider = new SliderInt(
    value: playerLevel,
    min: 1,
    max: 50,
    label: "Player Level"
);
</code></pre>
<h3>Age Selector</h3>
<pre><code class="language-csharp">private static StrongBox&lt;int&gt; characterAge = new StrongBox&lt;int&gt;(25);

var ageSlider = new SliderInt(
    value: characterAge,
    min: 18,
    max: 80,
    label: "Age"
);
</code></pre>
<h3>Full-Width Slider</h3>
<pre><code class="language-csharp">var quantitySlider = new SliderInt(
    value: itemQuantity,
    min: 0,
    max: 1000,
    label: "Quantity",
    widthMode: SizeMode.Fill
);
</code></pre>
<h3>Slider with Change Detection</h3>
<pre><code class="language-csharp">var skillSlider = new SliderInt(
    value: skillPoints,
    min: 0,
    max: 20,
    label: "Skill Points"
);

// After rendering, check for changes
if (skillSlider.Changed)
{
    Log.Message($"Skill points changed to {skillPoints.Value}");
}
</code></pre>
<h3>Percentage-Style Integer Slider</h3>
<pre><code class="language-csharp">var chanceSlider = new SliderInt(
    value: successChance,
    min: 0,
    max: 100,
    label: "Success Chance (%)"
);
</code></pre></body></html><!--EndFragment-->
</body>
</html>