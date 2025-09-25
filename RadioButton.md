<html>
<body>
<!--StartFragment--><html><head></head><body><h1>RadioButton Component API Reference</h1>
<p>The <code>RadioButton</code> component creates a circular radio button with optional label text for single-selection scenarios. It provides two-way data binding through <code>StrongBox&lt;bool&gt;</code>, supports disabled state, and includes click event tracking. Radio buttons are typically used in groups where only one option can be selected at a time.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public RadioButton(
    string label = null,
    StrongBox&lt;bool&gt; selected = null,
    bool? disabled = null,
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
label | string | null | The text displayed next to the radio button
selected | StrongBox<bool> | null | Data binding container for selection state
disabled | bool? | false | Whether the radio button is disabled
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
<pre><code class="language-csharp">public StrongBox&lt;bool&gt; Selected { get; set; }
</code></pre>
<p>The data binding container that holds the radio button's selection state. Changes to this value are automatically reflected in the UI, and user interactions automatically update this value.</p>
<h3>Label Content</h3>
<pre><code class="language-csharp">public string Label { get; set; }
public bool IsEmpty { get; }
</code></pre>
<ul>
<li><strong>Label</strong>: The text displayed next to the radio button. Changing this property invalidates layout to recalculate sizing.</li>
<li><strong>IsEmpty</strong>: Read-only property that returns <code>true</code> if the label is null or whitespace.</li>
</ul>
<h3>State Properties</h3>
<pre><code class="language-csharp">public bool Disabled { get; set; }
public bool Clicked { get; set; }
</code></pre>
<ul>
<li><strong>Disabled</strong>: When <code>true</code>, the radio button cannot be clicked and appears disabled</li>
<li><strong>Clicked</strong>: Returns <code>true</code> for one frame when the radio button is clicked, then automatically resets to <code>false</code></li>
</ul>
<h3>Interaction</h3>
<pre><code class="language-csharp">public string Tooltip { get; set; }
</code></pre>
<p>Tooltip text shown when hovering over the radio button.</p>
<h2>Sizing Behavior</h2>
<p>The RadioButton component automatically calculates its intrinsic size based on its label:</p>
<ul>
<li><strong>With Label</strong>: Width = 24px (radio button) + 6px (spacing) + text width, Height = max(24px, line height)</li>
<li><strong>Without Label</strong>: Width = 24px, Height = line height</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic Radio Button Group</h3>
<pre><code class="language-csharp">// Radio button groups require coordination - only one can be selected
private static StrongBox&lt;bool&gt; option1Selected = new StrongBox&lt;bool&gt;(true);
private static StrongBox&lt;bool&gt; option2Selected = new StrongBox&lt;bool&gt;(false);
private static StrongBox&lt;bool&gt; option3Selected = new StrongBox&lt;bool&gt;(false);

public override void DoWindowContents(Rect inRect)
{
    var canvas = new Canvas(rect: inRect);
    var stack = new Stack(verticalSpacing: 5f, widthMode: SizeMode.Fill);
    
    var radio1 = new RadioButton("Option 1", option1Selected);
    var radio2 = new RadioButton("Option 2", option2Selected);
    var radio3 = new RadioButton("Option 3", option3Selected);
    
    stack.AddChild(new Label("Choose one option:"))
         .AddChild(radio1)
         .AddChild(radio2)
         .AddChild(radio3);
    
    canvas.AddChild(stack);
    canvas.Render();
    
    // Handle mutual exclusion manually
    if (radio1.Clicked &amp;&amp; !option1Selected.Value)
    {
        option1Selected.Value = true;
        option2Selected.Value = false;
        option3Selected.Value = false;
    }
    else if (radio2.Clicked &amp;&amp; !option2Selected.Value)
    {
        option1Selected.Value = false;
        option2Selected.Value = true;
        option3Selected.Value = false;
    }
    else if (radio3.Clicked &amp;&amp; !option3Selected.Value)
    {
        option1Selected.Value = false;
        option2Selected.Value = false;
        option3Selected.Value = true;
    }
}
</code></pre>
<h3>Disabled Radio Buttons</h3>
<pre><code class="language-csharp">var advancedOption = new RadioButton(
    "Advanced Mode",
    advancedModeSelected,
    disabled: !IsAdvancedModeUnlocked(),
    tooltip: IsAdvancedModeUnlocked() ? 
        "Advanced configuration options" : 
        "Complete tutorial to unlock advanced mode"
);
</code></pre>
<h3>Radio Button with Conditional Visibility</h3>
<pre><code class="language-csharp">public override void DoWindowContents(Rect inRect)
{
    var canvas = new Canvas(rect: inRect);
    var stack = new Stack(verticalSpacing: 5f, widthMode: SizeMode.Fill);
    
    stack.AddChild(new Label("Network Mode:"))
         .AddChild(new RadioButton("Single Player", singlePlayerSelected))
         .AddChild(new RadioButton("Local Network", localNetworkSelected));
    
    // Only show internet option if feature is enabled
    if (IsInternetPlayEnabled())
    {
        stack.AddChild(new RadioButton("Internet Play", internetPlaySelected,
            tooltip: "Requires stable internet connection"));
    }

    canvas.AddChild(stack);
    canvas.Render();

    HandleNetworkModeSelection();
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>