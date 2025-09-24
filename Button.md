<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Button Component API Reference</h1>
<p>The <code>Button</code> component creates a clickable button with text content. It provides automatic sizing based on text content and supports tooltips, disabled state, and click event handling.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Button(
    string text = null,
    string tooltip = null,
    bool? disabled = null,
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
text | string | null | The text displayed on the button
tooltip | string | null | Tooltip text shown on hover
disabled | bool? | false | Whether the button is disabled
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
<pre><code class="language-csharp">public string Text { get; set; }
</code></pre>
<p>The text displayed on the button. Changing this property will invalidate the layout to recalculate sizing.</p>
<h3>Tooltip</h3>
<pre><code class="language-csharp">public string Tooltip { get; set; }
</code></pre>
<p>Tooltip text shown when hovering over the button.</p>
<h3>State Properties</h3>
<pre><code class="language-csharp">public bool Disabled { get; set; }
public bool IsEmpty { get; }
public bool Clicked { get; set; }
</code></pre>
<ul>
<li><strong>Disabled</strong>: When <code>true</code>, the button cannot be clicked and appears disabled</li>
<li><strong>IsEmpty</strong>: Read-only property that returns <code>true</code> if the text is null or whitespace</li>
<li><strong>Clicked</strong>: Returns <code>true</code> for one frame when the button is clicked, then automatically resets to <code>false</code></li>
</ul>
<h2>Sizing Behavior</h2>
<p>The Button component automatically calculates its intrinsic size based on its text content:</p>
<ul>
<li><strong>With Text</strong>: Width = text width + 20px padding, Height = text height + 10px padding (minimum 30px)</li>
<li><strong>Empty Button</strong>: Width = 60px, Height = 30px</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Button</h3>
<pre><code class="language-csharp">var saveButton = new Button("Save");

// Check for clicks after rendering
canvas.Render();
if (saveButton.Clicked)
{
    // Handle save action
    SaveGame();
}
</code></pre>
<h3>Button with Tooltip</h3>
<pre><code class="language-csharp">var deleteButton = new Button(
    text: "Delete",
    tooltip: "Permanently delete this item"
);
</code></pre>
<h3>Disabled Button</h3>
<pre><code class="language-csharp">var submitButton = new Button(
    text: "Submit",
    disabled: !IsFormValid()
);
</code></pre>
<h3>Full-Width Button</h3>
<pre><code class="language-csharp">var okButton = new Button(
    text: "OK",
    widthMode: SizeMode.Fill
);
</code></pre>
<h3>Button with Custom Styling</h3>
<pre><code class="language-csharp">var styledButton = new Button(
    text: "Custom",
    showBorders: true,
    borderColor: Color.red,
    borderThickness: 2
);
</code></pre>
<!--EndFragment-->
</body>
</html>