# LessUI

**A UI library for RimWorld that makes creating interfaces simple and enjoyable.**

LessUI transforms the complex world of RimWorld UI development into an intuitive, component-based system. Stop wrestling with manual positioning and complicated widget hierarchies. Start building beautiful, responsive interfaces with clean, readable code.

## Why LessUI?

- **Component-Based** - Build UIs with reusable, composable elements
- **Smart Layouts** - Automatic positioning with Stack, Row, and Grid containers  
- **Data Binding** - Two-way synchronization with `StrongBox<T>` 
- **Responsive** - Flexible sizing modes (Fixed, Content, Fill)
- **Rich Controls** - Buttons, sliders, text fields, dropdowns, color pickers, and more

## From This...

```csharp
// Traditional RimWorld UI - lots of manual positioning
Rect buttonRect = new Rect(10f, 50f, 100f, 30f);
if (Widgets.ButtonText(buttonRect, "Click Me")) {
    // handle click
}
Rect labelRect = new Rect(10f, 10f, 200f, 25f);
Widgets.Label(labelRect, "Enter name:");
Rect textRect = new Rect(10f, 90f, 200f, 25f);
playerName = Widgets.TextField(textRect, playerName);
```

## ...To This!

```csharp
// LessUI - clean, declarative, and responsive
var canvas = new Canvas(rect: inRect);
var stack = new Stack(widthMode: SizeMode.Fill, verticalSpacing: 10f);

var button = new Button("Click Me", widthMode: SizeMode.Fill);

stack.AddChild(new Label("Enter name:", widthMode: SizeMode.Fill))
     .AddChild(new TextEntry(text: playerName, widthMode: SizeMode.Fill))  
     .AddChild(button);

canvas.AddChild(stack);
canvas.Render();

if (button.Clicked) {
    // handle click
}
```

## Perfect For

- **Mod Settings Windows** - Clean, organized configuration interfaces
- **Dialog Windows** - User input forms and confirmations  
- **Complex UI Layouts** - Multi-section interfaces with consistent spacing
- **Responsive Design** - UIs that adapt to different window sizes

## Getting Started

Ready to simplify your RimWorld UI development?

**[Quick Start Guide](https://github.com/AhHanie/LessUI/wiki/Quick-Start)** - Get up and running in 5 minutes

**[Example Mod](https://github.com/AhHanie/Infusion-2/blob/main/source/ModSettingsWindow.cs)** - Infusion 2 is currently using LessUI. Check out its source code.

## Installation

1. **Subscribe** to LessUI on the Steam Workshop
2. **Add as dependency** in your mod's About.xml
3. **Import** with `using LessUI;` in your C# files
4. **Start building!** 