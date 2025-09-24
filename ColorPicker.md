<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ColorPicker Component API Reference</h1>
<p>The <code>ColorPicker</code> component creates a button-style color selector that displays the currently selected color and opens a color picker window when clicked. It provides two-way data binding through <code>StrongBox&lt;Color&gt;</code> and supports multiple color picker modes including HSV wheel, palette selection, temperature bar, and combined interfaces.</p>
<h2>ColorPickerMode Enum</h2>
<pre><code class="language-csharp">public enum ColorPickerMode
{
    HSVWheel,    // HSV color wheel with brightness slider
    Palette,     // Grid of predefined colors
    Temperature, // Color temperature bar
    Combined     // All modes combined in one window
}
</code></pre>
<h2>Constructor</h2>
<pre><code class="language-csharp">public ColorPicker(
    Color? color = null,
    StrongBox&lt;Color&gt; colorBox = null,
    ColorPickerMode? mode = null,
    string buttonText = null,
    List&lt;Color&gt; paletteColors = null,
    bool? showColorSwatch = null,
    float? swatchSize = null,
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
color | Color? | Color.white | Initial color value
colorBox | StrongBox<Color> | null | Data binding container for color state
mode | ColorPickerMode? | Combined | Color picker interface mode
buttonText | string | "Select Color" | Text displayed on the button
paletteColors | List<Color> | null | Custom palette colors (uses default if null)
showColorSwatch | bool? | true | Whether to show color preview swatch
swatchSize | float? | 20f | Size of the color preview swatch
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
<pre><code class="language-csharp">public Color Color { get; set; }
public StrongBox&lt;Color&gt; ColorBox { get; set; }
</code></pre>
<ul>
<li><strong>Color</strong>: Direct access to the color value. Changes invalidate layout for UI updates.</li>
<li><strong>ColorBox</strong>: The data binding container that holds the color state. Changes are automatically reflected in the UI, and user interactions automatically update this value.</li>
</ul>
<h3>Picker Configuration</h3>
<pre><code class="language-csharp">public ColorPickerMode Mode { get; set; }
public List&lt;Color&gt; PaletteColors { get; set; }
</code></pre>
<ul>
<li><strong>Mode</strong>: The color picker interface mode (HSVWheel, Palette, Temperature, or Combined)</li>
<li><strong>PaletteColors</strong>: Custom colors for palette mode. If null, uses a default palette with common colors.</li>
</ul>
<h3>Button Appearance</h3>
<pre><code class="language-csharp">public string ButtonText { get; set; }
public bool ShowColorSwatch { get; set; }
public float SwatchSize { get; set; }
</code></pre>
<ul>
<li><strong>ButtonText</strong>: Text displayed on the button. Changing this property invalidates layout.</li>
<li><strong>ShowColorSwatch</strong>: Whether to display a color preview square on the button</li>
<li><strong>SwatchSize</strong>: Size of the color preview square in pixels (minimum 10px)</li>
</ul>
<h3>Tooltip</h3>
<pre><code class="language-csharp">public string Tooltip { get; set; }
</code></pre>
<p>Tooltip text shown when hovering over the color picker button.</p>
<h2>Methods</h2>
<pre><code class="language-csharp">public void SetMode(ColorPickerMode mode)
public void SetPalette(List&lt;Color&gt; colors)
</code></pre>
<ul>
<li><strong>SetMode</strong>: Changes the color picker mode</li>
<li><strong>SetPalette</strong>: Sets custom palette colors</li>
</ul>
<h2>Sizing Behavior</h2>
<p>The ColorPicker component automatically calculates its intrinsic size based on its button text and swatch:</p>
<ul>
<li><strong>With Swatch</strong>: Width = text width + swatch size + 36px padding, Height = max(text height + 10px, swatch size + 10px, 30px minimum)</li>
<li><strong>Without Swatch</strong>: Width = text width + 20px padding, Height = text height + 10px (minimum 30px)</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Color Picker</h3>
<pre><code class="language-csharp">// Create a data binding variable
private static StrongBox&lt;Color&gt; selectedColor = new StrongBox&lt;Color&gt;(Color.white);

// Create color picker
var colorPicker = new ColorPicker(
    colorBox: selectedColor,
    buttonText: "Choose Color"
);

// The color picker automatically syncs with selectedColor.Value
// selectedColor.Value contains the currently selected color
</code></pre>
<h3>Color Picker with Custom Palette</h3>
<pre><code class="language-csharp">private static StrongBox&lt;Color&gt; themeColor = new StrongBox&lt;Color&gt;(Color.blue);

var customColors = new List&lt;Color&gt;
{
    Color.red, Color.green, Color.blue,
    Color.yellow, Color.cyan, Color.magenta,
    new Color(1f, 0.5f, 0f), // Orange
    new Color(0.5f, 0f, 0.5f) // Purple
};

var paletteColorPicker = new ColorPicker(
    colorBox: themeColor,
    mode: ColorPickerMode.Palette,
    paletteColors: customColors,
    buttonText: "Theme Color",
    tooltip: "Select a theme color from the palette"
);
</code></pre>
<h3>HSV Wheel Color Picker</h3>
<pre><code class="language-csharp">private static StrongBox&lt;Color&gt; preciseColor = new StrongBox&lt;Color&gt;(Color.white);

var hsvColorPicker = new ColorPicker(
    colorBox: preciseColor,
    mode: ColorPickerMode.HSVWheel,
    buttonText: "Precise Color",
    showColorSwatch: true,
    swatchSize: 24f
);
</code></pre>
<h3>Temperature-Based Color Picker</h3>
<pre><code class="language-csharp">private static StrongBox&lt;Color&gt; lightColor = new StrongBox&lt;Color&gt;(Color.white);

var temperaturePicker = new ColorPicker(
    colorBox: lightColor,
    mode: ColorPickerMode.Temperature,
    buttonText: "Light Temperature",
    tooltip: "Select color temperature for lighting"
);
</code></pre>
<h3>Color Picker without Swatch</h3>
<pre><code class="language-csharp">private static StrongBox&lt;Color&gt; backgroundColor = new StrongBox&lt;Color&gt;(Color.gray);

var backgroundPicker = new ColorPicker(
    colorBox: backgroundColor,
    buttonText: "Background Color",
    showColorSwatch: false,
    widthMode: SizeMode.Fill
);
</code></pre></body></html><!--EndFragment-->
</body>
</html>