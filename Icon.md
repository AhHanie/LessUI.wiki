# Icon

The `Icon` component displays a Texture2D image with support for scaling, color tinting, and automatic sizing. It's ideal for rendering icons, sprites, and other static images in your UI.

## Constructor

```csharp
public Icon(
    Texture2D texture = null,
    float? scale = null,
    Color? color = null,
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
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| texture | Texture2D | null | The texture to display |
| scale | float? | 1.0 | Scaling factor for the texture |
| color | Color? | Color.white | Tint color applied to the texture |
| tooltip | string | null | Tooltip text shown on hover |
| x | float? | null | X position |
| y | float? | null | Y position |
| width | float? | null | Fixed width |
| height | float? | null | Fixed height |
| widthMode | SizeMode? | null | Width sizing mode |
| heightMode | SizeMode? | null | Height sizing mode |
| alignment | Align? | null | Element alignment in Grid layout |
| showBorders | bool? | null | Whether to show borders (useful for debugging) |
| borderColor | Color? | null | Border color |
| borderThickness | int? | null | Border thickness in pixels |

## Properties

**Texture Management:**
- `Texture`: The Texture2D to render (invalidates layout when changed)
- `IsEmpty`: Returns true if texture is null

**Visual Styling:**
- `Scale`: Scaling factor applied to the texture (invalidates layout when changed)
- `Color`: Tint color applied when rendering (does not invalidate layout)

**Interaction:**
- `Tooltip`: Hover text display

## Sizing Behavior

**Intrinsic Size Calculation:**
- With texture: Width = texture.width × scale, Height = texture.height × scale
- Empty state (no texture): 32px × 32px

**Size Modes:**
The Icon respects standard LessUI sizing modes:
- `SizeMode.Content`: Uses intrinsic size (texture dimensions × scale)
- `SizeMode.Fixed`: Uses specified width/height, or intrinsic size if not set
- `SizeMode.Fill`: Fills available space from parent container

## Usage Examples

### Basic Icon

Display a texture at its natural size:

```csharp
var icon = new Icon(texture: ContentFinder<Texture2D>.Get("UI/Icons/MyIcon"));
```

### Scaled Icon

Display a texture at 1.5× scale:

```csharp
var largeIcon = new Icon(
    texture: ContentFinder<Texture2D>.Get("UI/Icons/MyIcon"),
    scale: 1.5f
);
```

### Fixed Size Icon

Display an icon with specific dimensions:

```csharp
var fixedIcon = new Icon(
    texture: ContentFinder<Texture2D>.Get("UI/Icons/MyIcon"),
    width: 64f,
    height: 64f,
    widthMode: SizeMode.Fixed,
    heightMode: SizeMode.Fixed
);
```

### Tinted Icon

Apply a color tint to an icon:

```csharp
var redIcon = new Icon(
    texture: ContentFinder<Texture2D>.Get("UI/Icons/MyIcon"),
    color: Color.red
);
```

### Icon with Tooltip

Display an icon with hover information:

```csharp
var infoIcon = new Icon(
    texture: TexButton.Info,
    tooltip: "Click for more information",
    scale: 0.75f
);
```

### Fill Available Space

Create an icon that fills its container:

```csharp
var backgroundIcon = new Icon(
    texture: ContentFinder<Texture2D>.Get("UI/Backgrounds/Pattern"),
    widthMode: SizeMode.Fill,
    heightMode: SizeMode.Fill
);
```

### Centered Icon in Grid

Position an icon in the center of a grid cell:

```csharp
var grid = new Grid(columns: 3, rows: 2, cellWidth: 80f, cellHeight: 80f);

var centeredIcon = new Icon(
    texture: ContentFinder<Texture2D>.Get("UI/Icons/Star"),
    alignment: Align.MiddleCenter
);

grid.AddChild(centeredIcon);
```

### Icon in a Stack Layout

Combine icons with other components:

```csharp
var stack = new Stack(verticalSpacing: 5f);

stack.AddChild(new Label("Status:"));
stack.AddChild(new Icon(
    texture: ContentFinder<Texture2D>.Get("UI/Icons/CheckMark"),
    color: Color.green,
    scale: 0.8f
));
stack.AddChild(new Label("Operation completed successfully"));
```

### Dynamic Icon Updates

Change the icon texture at runtime:

```csharp
var statusIcon = new Icon(
    texture: ContentFinder<Texture2D>.Get("UI/Icons/Inactive")
);

// Later, update the icon
if (systemActive)
{
    statusIcon.Texture = ContentFinder<Texture2D>.Get("UI/Icons/Active");
    statusIcon.Color = Color.green;
}
```

### Icon with Debug Borders

Enable borders to visualize the icon's computed rect:

```csharp
var debugIcon = new Icon(
    texture: ContentFinder<Texture2D>.Get("UI/Icons/MyIcon"),
    showBorders: true,
    borderColor: Color.yellow
);
```

## Notes

- The Icon component uses `Widgets.DrawTextureFitted()` for rendering, which maintains aspect ratio
- Color changes do not trigger layout invalidation (performance optimization)
- Scale and Texture changes invalidate layout to recalculate intrinsic size
- Empty icons (null texture) render nothing but still occupy 32×32 pixels
- Tooltips appear automatically when hovering over the icon's computed rect
