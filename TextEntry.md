<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TextEntry Component API Reference</h1>
<p>The <code>TextEntry</code> component creates single-line or multi-line text input fields with two-way data binding through <code>StrongBox&lt;string&gt;</code>. It supports character limits, change detection, and automatic sizing based on line count.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public TextEntry(
    StrongBox&lt;string&gt; text = null,
    string label = null,
    string tooltip = null,
    int? lineCount = null,
    int? maxLength = null,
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
text | StrongBox<string> | null | Data binding container for text content
label | string | null | Optional label text displayed above field
tooltip | string | null | Tooltip text shown on hover
lineCount | int? | 1 | Number of text lines (1 = single-line, >1 = multi-line)
maxLength | int? | null | Maximum character limit (null = no limit)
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
<pre><code class="language-csharp">public StrongBox&lt;string&gt; Text { get; set; }
</code></pre>
<p>The data binding container for the text content. Changes are automatically synchronized between the UI and this value.</p>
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
<h3>Input Configuration</h3>
<pre><code class="language-csharp">public int LineCount { get; set; }
public int? MaxLength { get; set; }
public bool IsMultiLine { get; }
</code></pre>
<ul>
<li><strong>LineCount</strong>: Number of text lines (minimum 1, invalidates layout when changed)</li>
<li><strong>MaxLength</strong>: Character limit (null for no limit)</li>
<li><strong>IsMultiLine</strong>: Read-only property, true when LineCount &gt; 1</li>
</ul>
<h3>State Properties</h3>
<pre><code class="language-csharp">public bool Changed { get; set; }
</code></pre>
<p>True for one frame when text content changes, then resets to false.</p>
<p>Returns the computed rectangle for the text entry field.</p>
<h2>Sizing Behavior</h2>
<ul>
<li><strong>Without Label</strong>: 150px width × (line height × line count)</li>
<li><strong>With Label</strong>: max(150px, label width) × (label height + line height × line count)</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Text Input</h3>
<pre><code class="language-csharp">private static StrongBox&lt;string&gt; playerName = new StrongBox&lt;string&gt;("Player");

var nameField = new TextEntry(
    text: playerName,
    label: "Player Name"
);
</code></pre>
<h3>Multi-line Text Area</h3>
<pre><code class="language-csharp">private static StrongBox&lt;string&gt; description = new StrongBox&lt;string&gt;("");

var descField = new TextEntry(
    text: description,
    label: "Description",
    lineCount: 4
);
</code></pre>
<h3>Text Field with Character Limit</h3>
<pre><code class="language-csharp">var titleField = new TextEntry(
    text: itemTitle,
    label: "Item Title",
    maxLength: 50
);
</code></pre>
<h3>Full-Width Text Input</h3>
<pre><code class="language-csharp">var searchField = new TextEntry(
    text: searchQuery,
    label: "Search",
    widthMode: SizeMode.Fill
);
</code></pre></body></html><!--EndFragment-->
</body>
</html>