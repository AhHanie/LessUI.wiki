<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Grid Component API Reference</h1>
<p>The <code>Grid</code> component arranges child elements in a rectangular grid layout with configurable columns, rows, spacing, and cell sizing. It automatically positions children in grid cells and supports both content-based and explicit cell sizing.</p>
<h2>Constructor</h2>
<pre><code class="language-csharp">public Grid(
    int columns = 1,
    int rows = 0,
    float? cellWidth = null,
    float? cellHeight = null,
    float? columnSpacing = null,
    float? rowSpacing = null,
    float? padding = null,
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
<pre><code class="language-csharp">public Grid(
    List&lt;UIElement&gt; children,
    // ... same parameters as above
)
</code></pre>
<h3>Parameters</h3>

Parameter | Type | Default | Description
-- | -- | -- | --
columns | int | 1 | Number of columns in the grid
rows | int | 0 | Number of rows (0 = auto-calculate from children)
cellWidth | float? | null | Fixed cell width (null = auto-size from content)
cellHeight | float? | null | Fixed cell height (null = auto-size from content)
columnSpacing | float? | 0f | Spacing between columns
rowSpacing | float? | 0f | Spacing between rows
padding | float? | 0f | Padding around the entire grid
children | List<UIElement> | null | Optional initial child elements


<h2>Properties</h2>
<h3>Grid Configuration</h3>
<pre><code class="language-csharp">public int Columns { get; set; }
public int Rows { get; set; }
public float CellWidth { get; set; }
public float CellHeight { get; set; }
</code></pre>
<ul>
<li><strong>Columns</strong>: Number of grid columns</li>
<li><strong>Rows</strong>: Number of grid rows (0 = auto-calculate)</li>
<li><strong>CellWidth/CellHeight</strong>: Fixed cell dimensions (setting these enables explicit cell sizing)</li>
</ul>
<h3>Spacing Properties</h3>
<pre><code class="language-csharp">public float ColumnSpacing { get; set; }
public float RowSpacing { get; set; }
public float Padding { get; set; }
</code></pre>
<p>All spacing properties invalidate layout when changed.</p>
<h3>Grid Information</h3>
<pre><code class="language-csharp">public int MaxCapacity { get; }
public int AvailableCells { get; }
public bool IsFull { get; }
public int ActualRows { get; }
</code></pre>
<ul>
<li><strong>MaxCapacity</strong>: Total cells (returns -1 if Rows = 0)</li>
<li><strong>AvailableCells</strong>: Remaining empty cells (-1 if unlimited)</li>
<li><strong>IsFull</strong>: True when all cells are occupied</li>
<li><strong>ActualRows</strong>: Calculated number of rows based on content</li>
</ul>
<h2>Methods</h2>
<h3>Child Management</h3>
<pre><code class="language-csharp">public UIElement GetChildAt(int column, int row)
public void InsertChildAt(UIElement child, int column, int row)
public (int column, int row) GetPositionOfChild(UIElement child)
</code></pre>
<ul>
<li><strong>GetChildAt</strong>: Retrieves child at specific grid position</li>
<li><strong>InsertChildAt</strong>: Places child at specific grid position</li>
<li><strong>GetPositionOfChild</strong>: Gets grid coordinates of a child element</li>
</ul>
<h2>Usage Examples</h2>
<h3>Basic 2x2 Grid</h3>
<pre><code class="language-csharp">var grid = new Grid(columns: 2, rows: 2);

grid.AddChild(new Button("A"))
    .AddChild(new Button("B"))
    .AddChild(new Button("C"))
    .AddChild(new Button("D"));
</code></pre>
<h3>Form Layout Grid</h3>
<pre><code class="language-csharp">var form = new Grid(columns: 2, rows: 3, columnSpacing: 10f, rowSpacing: 5f);

form.AddChild(new Label("Name:"))
    .AddChild(new TextEntry(playerName))
    .AddChild(new Label("Age:"))
    .AddChild(new SliderInt(playerAge, 18, 80))
    .AddChild(new Label("Email:"))
    .AddChild(new TextEntry(playerEmail));
</code></pre>
<h3>Fixed Cell Size Grid</h3>
<pre><code class="language-csharp">var buttonGrid = new Grid(
    columns: 3,
    rows: 2,
    cellWidth: 80f,
    cellHeight: 30f,
    columnSpacing: 5f
);
</code></pre>
<h3>Auto-Sizing Grid</h3>
<pre><code class="language-csharp">var autoGrid = new Grid(columns: 2, columnSpacing: 15f);

autoGrid.AddChild(new Button("Short"))
        .AddChild(new Button("Much Longer Button"));
// Cell sizes automatically adjust to content
</code></pre>
<h3>Grid with Padding</h3>
<pre><code class="language-csharp">var paddedGrid = new Grid(
    columns: 2,
    rows: 2,
    padding: 10f,
    columnSpacing: 5f,
    rowSpacing: 5f
);
</code></pre>
<h3>Fill Mode Grid</h3>
<pre><code class="language-csharp">var fillGrid = new Grid(
    columns: 2,
    rows: 2,
    widthMode: SizeMode.Fill,
    heightMode: SizeMode.Fill
);
// Cells expand to fill available space
</code></pre>
<h3>Specific Cell Placement</h3>
<pre><code class="language-csharp">var grid = new Grid(columns: 3, rows: 3);

grid.InsertChildAt(new Button("Center"), 1, 1);
grid.InsertChildAt(new Button("Corner"), 0, 0);
grid.InsertChildAt(new Button("Bottom"), 2, 2);
</code></pre>
<h3>Grid with Alignment</h3>
<pre><code class="language-csharp">var alignedGrid = new Grid(columns: 2, rows: 2, cellWidth: 100f, cellHeight: 50f);

alignedGrid.AddChild(new Button("TL", alignment: Align.UpperLeft))
          .AddChild(new Button("TR", alignment: Align.UpperRight))
          .AddChild(new Button("BL", alignment: Align.LowerLeft))
          .AddChild(new Button("BR", alignment: Align.LowerRight));
</code></pre>
<h2>Layout Behavior</h2>
<h3>Cell Sizing</h3>
<ul>
<li><strong>Explicit sizing</strong>: Set <code>CellWidth</code>/<code>CellHeight</code> for uniform cells</li>
<li><strong>Content-based</strong>: Leave null to auto-size based on largest child in each dimension</li>
</ul>
<h3>Row Calculation</h3>
<ul>
<li><strong>Fixed rows</strong>: Set <code>Rows</code> to specific number</li>
<li><strong>Auto rows</strong>: Leave <code>Rows = 0</code> to calculate from child count and columns</li>
</ul>
<h3>Fill Mode Behavior</h3>
<ul>
<li><strong>Width Fill</strong>: Recalculates <code>CellWidth</code> to fill available width</li>
<li><strong>Height Fill</strong>: Recalculates <code>CellHeight</code> to fill available height (requires fixed <code>Rows</code>)</li>
</ul></body></html><!--EndFragment-->
</body>
</html>