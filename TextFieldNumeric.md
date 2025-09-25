<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TextFieldNumeric Component API Reference</h1>
<p>The <code>TextFieldNumeric&lt;T&gt;</code> component creates a text input field specifically designed for numeric values. It provides two-way data binding through <code>StrongBox&lt;T&gt;</code>, automatic validation, min/max bounds enforcement, and supports int, float, and double types.</p>
<h2>Generic Type Parameter</h2>
<pre><code class="language-csharp">public class TextFieldNumeric&lt;T&gt; : UIElement where T : struct
</code></pre>
<p>Supported types: <code>int</code>, <code>float</code>, <code>double</code>. The component automatically handles type conversion and validation.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public TextFieldNumeric(
    StrongBox&lt;T&gt; value = null,
    T? min = null,
    T? max = null,
    string buffer = null,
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
value | StrongBox<T> | null | Data binding container for numeric value
min | T? | 0 (varies by type) | Minimum allowed value
max | T? | 1000000000 (varies by type) | Maximum allowed value
buffer | string | null | Text buffer for input field
label | string | null | Optional label text displayed above field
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
<pre><code class="language-csharp">public StrongBox&lt;T&gt; Value { get; set; }
public string Buffer { get; set; }
</code></pre>
<ul>
<li><strong>Value</strong>: Data binding container for the numeric value with automatic validation</li>
<li><strong>Buffer</strong>: Text buffer used internally for input handling</li>
</ul>
<h3>Range Configuration</h3>
<pre><code class="language-csharp">public T Min { get; set; }
public T Max { get; set; }
</code></pre>
<p>Minimum and maximum allowed values. Input is automatically clamped to these bounds.</p>
<h3>Display Properties</h3>
<pre><code class="language-csharp">public string Label { get; set; }
public string Tooltip { get; set; }
public bool IsEmpty { get; }
</code></pre>
<ul>
<li><strong>Label</strong>: Optional text displayed above the input field (invalidates layout when changed)</li>
<li><strong>Tooltip</strong>: Hover tooltip text</li>
<li><strong>IsEmpty</strong>: True if label is null or whitespace</li>
</ul>
<h3>State Properties</h3>
<pre><code class="language-csharp">public bool Changed { get; set; }
</code></pre>
<p>True for one frame when the numeric value changes, then resets to false.</p>
<p>Returns the computed rectangle for the numeric text field.</p>
<h2>Sizing Behavior</h2>
<ul>
<li><strong>Without Label</strong>: 120px width × line height</li>
<li><strong>With Label</strong>: max(120px, label width) × (label height + line height)</li>
</ul>
<h2>Default Min/Max Values</h2>
<ul>
<li><strong>int</strong>: Min = 0, Max = 1,000,000,000</li>
<li><strong>float</strong>: Min = 0f, Max = 1,000,000,000f</li>
<li><strong>double</strong>: Min = 0.0, Max = 1,000,000,000.0</li>
</ul>
<h2>Usage Examples</h2>
<h3>Integer Input Field</h3>
<pre><code class="language-csharp">private static StrongBox&lt;int&gt; playerLevel = new StrongBox&lt;int&gt;(1);

var levelField = new TextFieldNumeric&lt;int&gt;(
    value: playerLevel,
    min: 1,
    max: 100,
    label: "Player Level"
);
</code></pre>
<h3>Float Input with Decimals</h3>
<pre><code class="language-csharp">private static StrongBox&lt;float&gt; multiplier = new StrongBox&lt;float&gt;(1.0f);

var multiplierField = new TextFieldNumeric&lt;float&gt;(
    value: multiplier,
    min: 0.1f,
    max: 10.0f,
    label: "Damage Multiplier"
);
</code></pre>
<h3>Full-Width Numeric Field</h3>
<pre><code class="language-csharp">var priceField = new TextFieldNumeric&lt;float&gt;(
    value: itemPrice,
    min: 0f,
    max: 9999.99f,
    label: "Price",
    widthMode: SizeMode.Fill
);
</code></pre></body></html><!--EndFragment-->
</body>
</html>