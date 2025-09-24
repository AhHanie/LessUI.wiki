# LessUI Quick Start Guide

Welcome to LessUI! This library makes creating UI for RimWorld mods much easier by providing a clean, component-based approach to building interfaces.

## Installation

1. Download LessUI from the Steam Workshop or GitHub
2. Enable it as a dependency in your mod
3. Add `using LessUI;` to your C# files

## Core Concepts

### UIElements

Everything in LessUI is a `UIElement` - buttons, labels, containers, etc. Elements can contain child elements to create complex layouts.

### Size Modes

- `SizeMode.Fixed` - Use exact width/height values
- `SizeMode.Content` - Size based on content (text, children, etc.)  
- `SizeMode.Fill` - Fill available space

### Layout Containers

- `Canvas` - Root container with optional menu background
- `Stack` - Vertical layout
- `Row` - Horizontal layout  
- `Grid` - Grid layout
- `ScrollCanvas` - Scrollable canvas container

## Basic Example

Here's a simple window with some basic elements:

```csharp
using LessUI;
using UnityEngine;
using Verse;

public class MyWindow : Window
{
    // Data binding variables
    private static StrongBox<string> playerName = new StrongBox<string>("John");
    private static StrongBox<bool> enableSound = new StrongBox<bool>(true);
    
    public override Vector2 InitialSize => new Vector2(400, 300);
    
    public override void DoWindowContents(Rect inRect)
    {
        // Create canvas with parent rect
        var canvas = new Canvas(rect: inRect, drawMenuSection: true);
        
        // Create a vertical stack for layout
        var mainStack = new Stack(
            verticalSpacing: 10f,
            widthMode: SizeMode.Fill,
            heightMode: SizeMode.Fill
        );
        
        // Add a title label
        var titleLabel = new Label(
            text: "Welcome to LessUI!",
            widthMode: SizeMode.Fill
        );
        
        // Add a text entry field
        var nameField = new TextEntry(
            text: playerName,
            label: "Player Name:",
            widthMode: SizeMode.Fill
        );
        
        // Add a checkbox
        var soundCheckbox = new Checkbox(
            label: "Enable Sound",
            isChecked: enableSound
        );
        
        // Add a button
        var myButton = new Button(
            text: "Click Me!",
            widthMode: SizeMode.Fill
        );
        
        // Method chaining to add all elements
        mainStack.AddChild(titleLabel)
                 .AddChild(nameField)
                 .AddChild(soundCheckbox)
                 .AddChild(myButton);
        
        // Add stack to canvas and render
        canvas.AddChild(mainStack);
        canvas.Render();
        
        // Handle events after rendering
        if (myButton.Clicked)
        {
            Messages.Message($"Hello {playerName.Value}! Sound: {enableSound.Value}", 
                           MessageTypeDefOf.NeutralEvent);
        }
    }
}
```

## Working with Input Controls

LessUI provides many input controls that use `StrongBox<T>` for two-way data binding. These are typically declared as static variables for persistence:

```csharp
public class MySettingsWindow : Window
{
    private static StrongBox<string> playerName = new StrongBox<string>("John");
    private static StrongBox<int> playerAge = new StrongBox<int>(25);
    private static StrongBox<bool> enableSound = new StrongBox<bool>(true);
    
    public override void DoWindowContents(Rect inRect)
    {
        var canvas = new Canvas(rect: inRect);
        var stack = new Stack(widthMode: SizeMode.Fill, verticalSpacing: 10f);
        
        // Create input controls - they automatically sync with the StrongBox values
        stack.AddChild(new TextEntry(
            text: playerName,
            label: "Player Name:",
            widthMode: SizeMode.Fill))
        .AddChild(new SliderInt(
            value: playerAge,
            min: 18,
            max: 100,
            label: "Age: " + playerAge.Value,
            widthMode: SizeMode.Fill))
        .AddChild(new Checkbox(
            label: "Enable Sound",
            isChecked: enableSound));
        
        canvas.AddChild(stack);
        canvas.Render();
        
        // The values are automatically synchronized!
        // playerName.Value contains the current text
        // playerAge.Value contains the current slider value
        // enableSound.Value contains the checkbox state
    }
}
```

## Creating Layouts

### Grid Layout

```csharp
public override void DoWindowContents(Rect inRect)
{
    var canvas = new Canvas(rect: inRect);
    
    var grid = new Grid(
        columns: 2,
        rows: 3,
        widthMode: SizeMode.Fill,
        heightMode: SizeMode.Content,
        padding: 5f,
        columnSpacing: 10f,
        rowSpacing: 5f
    );

    // Method chaining to add elements
    grid.AddChild(new Label("Label 1:", alignment: Align.MiddleLeft))
        .AddChild(new Button("Button 1"))
        .AddChild(new Label("Label 2:", alignment: Align.MiddleLeft))
        .AddChild(new Button("Button 2"))
        .AddChild(new Empty()) // Empty cell
        .AddChild(new Button("Button 3"));
    
    canvas.AddChild(grid);
    canvas.Render();
}
```

### Horizontal Row

```csharp
var buttonRow = new Row(
    horizontalSpacing: 10f,
    widthMode: SizeMode.Fill
);

var saveButton = new Button("Save", widthMode: SizeMode.Fill);
var cancelButton = new Button("Cancel", widthMode: SizeMode.Fill);

buttonRow.AddChild(saveButton)
         .AddChild(cancelButton);
```

### Scrollable Content

```csharp

private static StrongBox<Vector2> scrollPosition = new StrongBox<Vector2>(Vector2.zero);

public override void DoWindowContents(Rect inRect)
{
    var canvas = new ScrollCanvas(
        rect: inRect,
        scrollPositionBox: scrollPosition,
        showScrollbars: true
    );

    var stack = new Stack(
        verticalSpacing: 10f,
        widthMode: SizeMode.Fill,
        heightMode: SizeMode.Content
    );

    // Add many items
    for (int i = 0; i < 20; i++)
    {
        stack.AddChild(new Label($"Item {i + 1}", widthMode: SizeMode.Fill));
    }
    
    canvas.AddChild(stack);
    canvas.Render();
}
```

## Complete Example: Settings Window

Here's a more complete example showing a settings window:

```csharp
public class SettingsWindow : Window
{
    // Static data binding variables
    private static StrongBox<Vector2> scrollPosition = new StrongBox<Vector2>(Vector2.zero);
    private static StrongBox<string> playerName = new StrongBox<string>("Player");
    private static StrongBox<int> difficulty = new StrongBox<int>(2);
    private static StrongBox<bool> enableMusic = new StrongBox<bool>(true);
    private static StrongBox<bool> enableSfx = new StrongBox<bool>(true);
    
    public override Vector2 InitialSize => new Vector2(500, 400);
    
    public override void DoWindowContents(Rect inRect)
    {
        // Create scrollable canvas
        var canvas = new ScrollCanvas(
            rect: inRect,
            scrollPositionBox: scrollPosition
        );
        
        var mainStack = new Stack(
            verticalSpacing: 15f,
            widthMode: SizeMode.Fill,
            heightMode: SizeMode.Content
        );
        
        // Create a grid for organized layout
        var settingsGrid = new Grid(
            columns: 2,
            rows: 6,
            widthMode: SizeMode.Fill,
            heightMode: SizeMode.Content,
            padding: 5f,
            columnSpacing: 10f,
            rowSpacing: 10f
        );
        
        // Title
        var titleLabel = new Label(
            text: "Game Settings",
            widthMode: SizeMode.Fill
        );
        
        // Settings controls using method chaining
        settingsGrid.AddChild(new Label("Player Name:", alignment: Align.MiddleLeft))
                   .AddChild(new TextEntry(text: playerName, widthMode: SizeMode.Fill))
                   .AddChild(new Label("Difficulty Level:", alignment: Align.MiddleLeft))
                   .AddChild(new SliderInt(
                       value: difficulty,
                       min: 1,
                       max: 5,
                       label: difficulty.Value.ToString(),
                       widthMode: SizeMode.Fill))
                   .AddChild(new Label("Enable Music:", alignment: Align.MiddleLeft))
                   .AddChild(new Checkbox(isChecked: enableMusic, alignment: Align.MiddleLeft))
                   .AddChild(new Label("Enable Sound Effects:", alignment: Align.MiddleLeft))
                   .AddChild(new Checkbox(isChecked: enableSfx, alignment: Align.MiddleLeft))
                   .AddChild(new Empty()) // Empty cell
                   .AddChild(new Empty()); // Empty cell
        
        // Buttons row
        var buttonRow = new Row(
            horizontalSpacing: 10f,
            widthMode: SizeMode.Fill
        );
        
        var saveButton = new Button("Save", widthMode: SizeMode.Fill);
        var cancelButton = new Button("Cancel", widthMode: SizeMode.Fill);
        
        buttonRow.AddChild(saveButton)
                 .AddChild(cancelButton);
        
        // Add everything to main stack
        mainStack.AddChild(titleLabel)
                 .AddChild(settingsGrid)
                 .AddChild(buttonRow);
        
        // Add to canvas and render
        canvas.AddChild(mainStack);
        canvas.Render();
        
        // Handle events after rendering
        if (saveButton.Clicked)
        {
            SaveSettings();
            Close();
        }
        
        if (cancelButton.Clicked)
        {
            Close();
        }
    }
    
    private void SaveSettings()
    {
        // Save your settings using the bound values
        Log.Message($"Saving: Name={playerName.Value}, Difficulty={difficulty.Value}");
        // ... save to mod settings
    }
}
```

## Key Tips

1. **Create Canvas in DoWindowContents** - Always create your Canvas/ScrollCanvas directly in the draw method with the parent rect
2. **Method chaining is your friend** - Use `.AddChild().AddChild()` chaining for cleaner code
3. **Set appropriate SizeModes** - Use `Fill` to expand, `Content` to fit content, `Fixed` for exact sizes
4. **Use layout containers** - Stack, Row, and Grid make positioning much easier
5. **Render before event handling** - Always call `canvas.Render()` before checking element states
6. **Handle events after Render()** - Check properties like `Button.Clicked`, `TextEntry.Changed`, etc. after rendering
7. **ScrollCanvas for long content** - Use ScrollCanvas instead of Canvas when content might overflow

Happy coding with LessUI!