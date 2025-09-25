<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Label Component API Reference</h1>
<p>The <code>Label</code> component displays text content with automatic sizing, word wrapping, and tooltip support. It provides intelligent text layout that adapts to available space and supports both single-line and multi-line text display with configurable wrapping behavior.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Label(
    string text = null,
    float? maxWidth = null,
    bool? wordWrap = null,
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
text | string | null | The text content to display
maxWidth | float? | null | Maximum width for text wrapping (overrides default behavior)
wordWrap | bool? | true | Whether to enable word wrapping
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
<h3>Text Content</h3>
<pre><code class="language-csharp">public string Content { get; set; }
public string Text { get; set; }
public bool IsEmpty { get; }
</code></pre>
<ul>
<li><strong>Content/Text</strong>: The displayed text content. Both properties refer to the same value. Setting either invalidates layout for size recalculation.</li>
<li><strong>IsEmpty</strong>: Read-only property that returns <code>true</code> if the text is null or whitespace.</li>
</ul>
<h3>Text Layout</h3>
<pre><code class="language-csharp">public bool WordWrap { get; set; }
public float? MaxWidth { get; set; }
</code></pre>
<ul>
<li><strong>WordWrap</strong>: Controls whether text wraps to multiple lines. Changing this invalidates layout.</li>
<li><strong>MaxWidth</strong>: Explicit maximum width for text. When set, text will wrap within this constraint.</li>
</ul>
<h3>Interaction</h3>
<pre><code class="language-csharp">public string Tooltip { get; set; }
</code></pre>
<ul>
<li><strong>Tooltip</strong>: Text shown when hovering over the label.</li>
</ul>
<h2>Sizing Behavior</h2>
<p>The Label component uses intelligent sizing based on its content and configuration:</p>
<h3>Intrinsic Size Calculation</h3>
<ul>
<li><strong>Empty Label</strong>: 1px width × line height</li>
<li><strong>With MaxWidth + WordWrap</strong>: Width = MaxWidth, Height = calculated wrapped height</li>
<li><strong>WordWrap without MaxWidth</strong>:
<ul>
<li>If text fits in 300px: Width = actual text width, Height = line height</li>
<li>If text exceeds 300px: Width = 300px, Height = calculated wrapped height</li>
</ul>
</li>
<li><strong>No WordWrap</strong>: Width = actual text width, Height = line height</li>
</ul>
<h3>Resolved Size with Word Wrapping</h3>
<p>When using <code>SizeMode.Fill</code> or <code>SizeMode.Fixed</code> with word wrapping enabled, the label recalculates height based on the resolved width to ensure proper text flow.</p>
<h2>Usage Examples</h2>
<h3>Basic Text Label</h3>
<pre><code class="language-csharp">var titleLabel = new Label("Welcome to LessUI!");

// Simple label with default behavior - auto-sizes to fit text
</code></pre>
<h3>Label with Word Wrapping</h3>
<pre><code class="language-csharp">var descriptionLabel = new Label(
    text: "This is a longer description that will automatically wrap to multiple lines when the text becomes too long to fit on a single line.",
    wordWrap: true,
    widthMode: SizeMode.Fill
);

// Text will wrap within the available width
</code></pre>
<h3>Label with Fixed Width</h3>
<pre><code class="language-csharp">var constrainedLabel = new Label(
    text: "This text will wrap within the specified maximum width constraint.",
    maxWidth: 200f,
    wordWrap: true
);

// Text wraps at exactly 200 pixels wide
</code></pre>
<h3>Single Line Label (No Wrapping)</h3>
<pre><code class="language-csharp">var singleLineLabel = new Label(
    text: "This text will never wrap to multiple lines",
    wordWrap: false,
    widthMode: SizeMode.Fill
);

// Text stays on one line, may be clipped if too wide
</code></pre>
<h3>Label with Tooltip</h3>
<pre><code class="language-csharp">var helpLabel = new Label(
    text: "Settings",
    tooltip: "Configure application preferences and options"
);

// Hover to see additional information
</code></pre></body></html><!--EndFragment-->
</body>
</html>