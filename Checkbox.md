<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Checkbox Component API Reference</h1>
<p>The <code>Checkbox</code> component creates a clickable checkbox with optional label text. It provides two-way data binding through <code>StrongBox&lt;bool&gt;</code> and supports tooltips and automatic sizing based on label content.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Checkbox(
    string label = null,
    StrongBox&lt;bool&gt; isChecked = null,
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
label | string | null | The text displayed next to the checkbox
isChecked | StrongBox<bool> | null | Data binding container for checkbox state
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
<pre><code class="language-csharp">public StrongBox&lt;bool&gt; Checked { get; set; }
</code></pre>
<p>The data binding container that holds the checkbox's checked state. Changes to this value are automatically reflected in the UI, and user interactions automatically update this value.</p>
<h3>Label Content</h3>
<pre><code class="language-csharp">public string Label { get; set; }
</code></pre>
<p>The text displayed next to the checkbox. Changing this property will invalidate the layout to recalculate sizing. Can be null or empty for a checkbox without a label.</p>
<h3>Tooltip</h3>
<pre><code class="language-csharp">public string Tooltip { get; set; }
</code></pre>
<p>Tooltip text shown when hovering over the checkbox.</p>
<h3>State Properties</h3>
<pre><code class="language-csharp">public bool IsEmpty { get; }
</code></pre>
<p>Read-only property that returns <code>true</code> if the label is null or whitespace.</p>
<h2>Sizing Behavior</h2>
<p>The Checkbox component automatically calculates its intrinsic size based on its label:</p>
<ul>
<li><strong>With Label</strong>: Width = 24px (checkbox) + 4px (spacing) + text width, Height = 24px</li>
<li><strong>Without Label</strong>: Width = 24px, Height = 24px</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Checkbox with Data Binding</h3>
<pre><code class="language-csharp">// Create a data binding variable (typically static for persistence)
private static StrongBox&lt;bool&gt; enableMusic = new StrongBox&lt;bool&gt;(true);

// Create checkbox
var musicCheckbox = new Checkbox(
    label: "Enable Music",
    isChecked: enableMusic
);

// The checkbox automatically syncs with enableMusic.Value
// No need to manually handle state changes
</code></pre>
<h3>Checkbox without Label</h3>
<pre><code class="language-csharp">private static StrongBox&lt;bool&gt; agreeToTerms = new StrongBox&lt;bool&gt;(false);

var agreeCheckbox = new Checkbox(isChecked: agreeToTerms);
</code></pre>
<h3>Checkbox with Tooltip</h3>
<pre><code class="language-csharp">private static StrongBox&lt;bool&gt; debugMode = new StrongBox&lt;bool&gt;(false);

var debugCheckbox = new Checkbox(
    label: "Debug Mode",
    isChecked: debugMode,
    tooltip: "Enable debug logging and developer tools"
);
</code></pre></body></html><!--EndFragment-->
</body>
</html>