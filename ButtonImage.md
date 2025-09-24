<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ButtonImage Component API Reference</h1>
<p>The <code>ButtonImage</code> component creates a clickable button with an image texture. It provides automatic sizing based on the texture dimensions and supports tooltips, disabled state, and click event handling.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public ButtonImage(
    Texture2D texture = null,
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
texture | Texture2D | null | The image texture displayed on the button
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
<h3>Texture Content</h3>
<pre><code class="language-csharp">public Texture2D Texture { get; set; }
</code></pre>
<p>The image texture displayed on the button. Changing this property will invalidate the layout to recalculate sizing based on the new texture dimensions.</p>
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
<li><strong>IsEmpty</strong>: Read-only property that returns <code>true</code> if the texture is null</li>
<li><strong>Clicked</strong>: Returns <code>true</code> for one frame when the button is clicked, then automatically resets to <code>false</code></li>
</ul>
<h2>Sizing Behavior</h2>
<p>The ButtonImage component automatically calculates its intrinsic size based on its texture:</p>
<ul>
<li><strong>With Texture</strong>: Width = texture.width, Height = texture.height</li>
<li><strong>Empty Button</strong>: Width = 32px, Height = 32px</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Image Button</h3>
<pre><code class="language-csharp">var iconTexture = ContentFinder&lt;Texture2D&gt;.Get("UI/Icons/MyIcon");
var iconButton = new ButtonImage(iconTexture);

// Check for clicks after rendering
canvas.Render();
if (iconButton.Clicked)
{
    // Handle click action
    PerformAction();
}
</code></pre>
<h3>Image Button with Tooltip</h3>
<pre><code class="language-csharp">var settingsIcon = ContentFinder&lt;Texture2D&gt;.Get("UI/Buttons/Settings");
var settingsButton = new ButtonImage(
    texture: settingsIcon,
    tooltip: "Open Settings"
);
</code></pre>
<h3>Disabled Image Button</h3>
<pre><code class="language-csharp">var saveIcon = ContentFinder&lt;Texture2D&gt;.Get("UI/Buttons/Save");
var saveButton = new ButtonImage(
    texture: saveIcon,
    disabled: !CanSave(),
    tooltip: CanSave() ? "Save Game" : "Cannot save at this time"
);
</code></pre>
<h3>Scaled Image Button</h3>
<pre><code class="language-csharp">var largeIcon = ContentFinder&lt;Texture2D&gt;.Get("UI/Icons/BigIcon");
var scaledButton = new ButtonImage(
    texture: largeIcon,
    width: 64f,
    height: 64f,
    widthMode: SizeMode.Fixed,
    heightMode: SizeMode.Fixed
);
</code></pre>
<h3>Image Button with Custom Styling</h3>
<pre><code class="language-csharp">var styledButton = new ButtonImage(
    texture: myTexture,
    showBorders: true,
    borderColor: Color.yellow,
    borderThickness: 2,
    tooltip: "Custom styled button"
);
</code></pre>
<h3>Grid of Image Buttons</h3>
<pre><code class="language-csharp">var buttonGrid = new Grid(columns: 3, rows: 2);
var icons = new[] {
    "UI/Icons/Icon1", "UI/Icons/Icon2", "UI/Icons/Icon3",
    "UI/Icons/Icon4", "UI/Icons/Icon5", "UI/Icons/Icon6"
};

foreach (var iconPath in icons)
{
    var texture = ContentFinder&lt;Texture2D&gt;.Get(iconPath);
    var button = new ButtonImage(
        texture: texture,
        tooltip: $"Action: {iconPath}"
    );
    buttonGrid.AddChild(button);
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>