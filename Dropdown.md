<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dropdown Component API Reference</h1>
<p>The <code>Dropdown&lt;T&gt;</code> component creates a generic dropdown/combobox control that displays a button showing the selected item and opens a floating menu when clicked. It provides two-way data binding through <code>StrongBox&lt;T&gt;</code>, supports custom display text formatting, and works with any data type.</p>
<h2>Generic Type Parameter</h2>
<pre><code class="language-csharp">public class Dropdown&lt;T&gt; : UIElement
</code></pre>
<p>The <code>T</code> type parameter can be any type - strings, enums, custom classes, etc. The dropdown will work with any collection of items of type <code>T</code>.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Dropdown(
    List&lt;T&gt; items = null,
    StrongBox&lt;T&gt; selectedItem = null,
    Func&lt;T, string&gt; displayTextFunc = null,
    string tooltip = null,
    string placeholder = null,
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
items | List<T> | null | The list of items to display in the dropdown
selectedItem | StrongBox<T> | null | Data binding container for the selected item
displayTextFunc | Func<T, string> | null | Function to convert items to display text (uses ToString() if null)
tooltip | string | null | Tooltip text shown on hover
placeholder | string | null | Text shown when no item is selected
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
<h3>Data Management</h3>
<pre><code class="language-csharp">public List&lt;T&gt; Items { get; set; }
public T SelectedItem { get; set; }
public Func&lt;T, string&gt; DisplayTextFunc { get; set; }
</code></pre>
<ul>
<li><strong>Items</strong>: The list of available items. Setting this invalidates layout and clears selection if current item is not in the new list.</li>
<li><strong>SelectedItem</strong>: The currently selected item. Can only be set to an item that exists in the Items list or default(T).</li>
<li><strong>DisplayTextFunc</strong>: Function that converts items to display strings. Defaults to <code>item =&gt; item?.ToString() ?? ""</code>.</li>
</ul>
<h3>Display Properties</h3>
<pre><code class="language-csharp">public string Tooltip { get; set; }
public string Placeholder { get; set; }
public string SelectedDisplayText { get; }
public bool HasSelection { get; }
</code></pre>
<ul>
<li><strong>Tooltip</strong>: Tooltip text shown when hovering over the dropdown</li>
<li><strong>Placeholder</strong>: Text shown when no item is selected (defaults to "Select..." if empty)</li>
<li><strong>SelectedDisplayText</strong>: Read-only property that returns the display text for the current selection or placeholder</li>
<li><strong>HasSelection</strong>: Read-only property that returns true if an item is currently selected</li>
</ul>
<h2>Methods</h2>
<h3>Selection Management</h3>
<pre><code class="language-csharp">public void ClearSelection()
public void SelectFirst()
public void SelectLast()
public int GetSelectedIndex()
public void SelectByIndex(int index)
</code></pre>
<ul>
<li><strong>ClearSelection()</strong>: Sets selected item to default(T)</li>
<li><strong>SelectFirst()</strong>: Selects the first item in the list (if any items exist)</li>
<li><strong>SelectLast()</strong>: Selects the last item in the list (if any items exist)</li>
<li><strong>GetSelectedIndex()</strong>: Returns the index of the selected item, or -1 if no selection</li>
<li><strong>SelectByIndex(int index)</strong>: Selects the item at the specified index (bounds-checked)</li>
</ul>
<h2>Sizing Behavior</h2>
<p>The Dropdown component automatically calculates its intrinsic size based on its content:</p>
<ul>
<li><strong>Width</strong>: Maximum of 150px or the longest item text + 30px padding</li>
<li><strong>Height</strong>: 30px (standard button height)</li>
<li><strong>Dynamic Sizing</strong>: Width adjusts based on the longest display text among all items</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic String Dropdown</h3>
<pre><code class="language-csharp">// Create a data binding variable
private static StrongBox&lt;string&gt; selectedDifficulty = new StrongBox&lt;string&gt;("Normal");

// Create items list
var difficultyLevels = new List&lt;string&gt; { "Easy", "Normal", "Hard", "Extreme" };

// Create dropdown
var difficultyDropdown = new Dropdown&lt;string&gt;(
    items: difficultyLevels,
    selectedItem: selectedDifficulty,
    placeholder: "Select Difficulty"
);

// The dropdown automatically syncs with selectedDifficulty.Value
</code></pre>
<h3>Enum Dropdown</h3>
<pre><code class="language-csharp">public enum GameMode { Story, Survival, Creative, Debug }

private static StrongBox&lt;GameMode&gt; selectedMode = new StrongBox&lt;GameMode&gt;(GameMode.Story);

// Get all enum values
var gameModes = Enum.GetValues(typeof(GameMode)).Cast&lt;GameMode&gt;().ToList();

var modeDropdown = new Dropdown&lt;GameMode&gt;(
    items: gameModes,
    selectedItem: selectedMode,
    displayTextFunc: mode =&gt; mode.ToString().Replace("_", " "), // Clean up enum names
    tooltip: "Select the game mode"
);
</code></pre>
<h3>Custom Object Dropdown</h3>
<pre><code class="language-csharp">public class Weapon
{
    public string Name { get; set; }
    public int Damage { get; set; }
    public string Type { get; set; }
    public override string ToString() { $"{Name} ({Type})" }
}

private static StrongBox&lt;Weapon&gt; selectedWeapon = new StrongBox&lt;Weapon&gt;(null);

var weapons = new List&lt;Weapon&gt;
{
    new Weapon { Name = "Sword", Damage = 10, Type = "Melee" },
    new Weapon { Name = "Bow", Damage = 8, Type = "Ranged" },
    new Weapon { Name = "Staff", Damage = 12, Type = "Magic" }
};

var weaponDropdown = new Dropdown&lt;Weapon&gt;(
    items: weapons,
    selectedItem: selectedWeapon,
    displayTextFunc: weapon =&gt; $"{weapon.Name} - {weapon.Damage} damage",
    placeholder: "Choose Weapon",
    widthMode: SizeMode.Fill
);
</code></pre>
<h3>Dropdown with Custom Display Logic</h3>
<pre><code class="language-csharp">public class SkillLevel
{
    public string Skill { get; set; }
    public int Level { get; set; }
    public bool IsPassion { get; set; }
}

private static StrongBox&lt;SkillLevel&gt; selectedSkill = new StrongBox&lt;SkillLevel&gt;(null);

var skills = GetCharacterSkills(); // Your method to get skills

var skillDropdown = new Dropdown&lt;SkillLevel&gt;(
    items: skills,
    selectedItem: selectedSkill,
    displayTextFunc: skill =&gt; 
    {
        var passionIcon = skill.IsPassion ? "★" : "";
        return $"{skill.Skill} {skill.Level} {passionIcon}";
    },
    placeholder: "Select Skill"
);
</code></pre></body></html><!--EndFragment-->
</body>
</html>