# Built-in Library (`import cellforge as cf`)

CellForge ships a built-in Python library that's always available in every
notebook — no `pip install` required. One import gives you charts, diagrams,
widgets, UI elements, and live progress bars.

```python
import cellforge as cf
```

---

## Charts

All charts render as lightweight SVG inline in cell outputs. They work in
the notebook, in HTML export, and in PDF export.

### Common parameters

| Param | Type | Description |
|---|---|---|
| `title` | `str` | Chart title (optional) |
| `scale` | `float` | Size multiplier. `1.0` = default width, `2.0` = double, `0.5` = half. No upper cap. |
| `color` | `str` | Single hex color for all elements (e.g. `"#ff79c6"`) |
| `colors` | `list[str]` | Per-element hex colors (e.g. `["#ff0000", "#00ff00"]`) |

Default base widths per chart type (at `scale=1.0`):

| Chart | Base width |
|---|---|
| `cf.bar()` | 30% |
| `cf.line()` | 100% |
| `cf.pie()` | 50% |
| `cf.hbar()` | 50% |

### Bar Chart

<img width="904" height="404" alt="Bar" src="https://github.com/user-attachments/assets/cbb4cd9f-c41b-45a8-8f96-5be07017e518" />

```python
# Simple
cf.bar([42, 78, 55, 91], labels=["Mon", "Tue", "Wed", "Thu"], title="Commits")

# Custom colors
cf.bar([120, 85, 200], labels=["Q1", "Q2", "Q3"],
       colors=["#ff5555", "#ffb86c", "#50fa7b"], title="Revenue")

# Single color + bigger
cf.bar([10, 30, 50], color="#bd93f9", title="Big", scale=2)
```

### Line Chart
<img width="902" height="583" alt="Line" src="https://github.com/user-attachments/assets/b6c54460-9909-4734-9d44-d07cdd0313fe" />

```python
# Basic
cf.line([3, 7, 4, 9, 5], labels=["Mon", "Tue", "Wed", "Thu", "Fri"],
        color="#ff79c6", title="Trend")

# Many points — show_every reduces clutter AND compresses spacing
values = [round(1/(1+0.1*i), 3) for i in range(30)]
cf.line(values, title="Loss (30 epochs)", show_every=5, color="#50fa7b")
```

**`show_every`** (default `1`): Show value labels and full dots every N
points. Intermediate points become tiny faded dots. The SVG also compresses
horizontally so there's no wasted space.

### Pie Chart
<img width="903" height="438" alt="Pie" src="https://github.com/user-attachments/assets/4c49fab3-c468-4bd6-b6f2-741566ca21c0" />

```python
cf.pie([45, 30, 15, 10],
       labels=["Python", "Rust", "TS", "Other"],
       title="Languages")

# Custom colors
cf.pie([60, 25, 15],
       labels=["Pass", "Warn", "Fail"],
       colors=["#16a34a", "#d97706", "#dc2626"])
```

### Horizontal Bar
<img width="897" height="394" alt="Horizontal" src="https://github.com/user-attachments/assets/5d095d3e-641f-4f93-af19-e052b521bdf0" />

```python
cf.hbar([94, 87, 72, 91],
        labels=["Accuracy", "Precision", "Recall", "F1"],
        title="Model metrics")
```

---

## Diagrams

Pure SVG diagrams generated in Python — no JavaScript dependency.
Works in PDF export (unlike Mermaid which is client-side only).

### Flow Diagram
<img width="903" height="499" alt="Flow" src="https://github.com/user-attachments/assets/5395a010-06e2-4804-8878-da7e22e74fc6" />

```python
cf.diagram([
    ("Start", "Process"),
    ("Process", "Decision"),
    ("Decision", "End", "yes"),
    ("Decision", "Process", "no"),
], kind="flow", title="My flow")
```

Edges are tuples: `(from, to)` or `(from, to, label)`.

### Sequence Diagram
<img width="903" height="664" alt="Sequence" src="https://github.com/user-attachments/assets/c5530c2e-12c4-4112-bf72-7f79cd8f232c" />

```python
cf.diagram([
    ("User", "Server", "GET /api"),
    ("Server", "DB", "SELECT"),
    ("DB", "Server", "rows"),
    ("Server", "User", "200 OK"),
], kind="sequence", title="API call")
```

Return arrows (right→left) are automatically dashed.

### Mermaid (advanced)
<img width="880" height="556" alt="Mermaid" src="https://github.com/user-attachments/assets/fcfb1006-b74c-49f5-9a53-cfe5e184c408" />

For complex diagrams (class diagrams, state machines, Gantt charts),
Mermaid is also available:

```python
cf.mermaid("""
graph TD
    A --> B --> C
    B --> D
""", scale=0.5)
```

> **Note**: Mermaid renders client-side via mermaid.js. In PDF export, the
> source code is shown instead of the rendered diagram. Use `cf.diagram()`
> for diagrams that must appear in PDF.

---

## Interactive Widgets

Widgets render as interactive controls in the notebook. Each widget has a
`.value` property that reflects the current user selection.

### Slider
![VERT_2026-04-12 22-34-46](https://github.com/user-attachments/assets/fdbe5ae8-4492-4301-8e15-53e071d7ce25)

```python
lr = cf.slider("Learning rate", min=1, max=100, step=1, value=42)
lr  # display the slider

# Later, read the value:
print(lr.value)  # → 42 (or whatever the user dragged to)
```

### Dropdown
![VERT_2026-04-12 22-34-46](https://github.com/user-attachments/assets/02c61ae5-ac69-4b54-af14-a12b314af4c4)

```python
opt = cf.dropdown("Optimizer", options=["Adam", "SGD", "AdamW"])
opt

print(opt.value)  # → "Adam"
```

### Text Input
![VERT_2026-04-12 22-37-55](https://github.com/user-attachments/assets/047805df-1c39-40ee-815b-00d9f6996825)

```python
name = cf.text("Run name", value="experiment-1")
name

print(name.value)  # → "run-001" (or edited text)
```

### Button
![VERT_2026-04-12 22-38-50](https://github.com/user-attachments/assets/e551fd63-711e-4966-a04c-2e306de8e9ec)

```python
go = cf.button("Start training")
go

# In a later cell:
if go.value:
    print("Button was clicked!")
```

Button `.value` is `None` initially, becomes `True` after click.

---

## UI Elements

### Stat Tile
<img width="882" height="685" alt="kpi" src="https://github.com/user-attachments/assets/9c946a40-cbce-48e5-8a73-ec0d1f4d4a1a" />

Display a KPI metric with optional delta and caption.

```python
cf.stat("Accuracy", "94.2%", delta="+1.3%", caption="vs. last epoch")
cf.stat("Loss", "0.023", delta="-12%")
cf.stat("Users", "1,247", caption="peak today")
```

- Positive delta renders green, negative renders red.

### Callout Box
<img width="873" height="847" alt="callout" src="https://github.com/user-attachments/assets/7ff9a541-c077-4f34-bfa2-7ebab0679485" />

Colored info/warning/error/success boxes.

```python
cf.callout("No pip install needed.", kind="info")
cf.callout("Training complete!", kind="success", title="Done")
cf.callout("GPU above 90%.", kind="warning", title="Alert")
cf.callout("Connection lost.", kind="error", title="Error")
```

### Progress Bar (static)
<img width="883" height="172" alt="prog" src="https://github.com/user-attachments/assets/5ec97ead-7c82-42db-876e-944b1408966d" />

```python
cf.progress(73, 100, label="Epoch 73/100")
cf.progress(45, 100, color="#ff79c6")  # custom color
```

---

## Live Progress
![VERT_2026-04-12 22-43-30](https://github.com/user-attachments/assets/3c0959de-7fdb-4a9d-9e4e-29a341e4c1eb)

### `cf.track()` — like tqdm

Wraps any iterable with a self-updating progress bar.

```python
for i in cf.track(range(30), label="Training"):
    time.sleep(0.03)
print("Done!")
```

The progress bar updates in-place (no new lines). When the loop
finishes, it shows 100%.

### `cf.Progress` — manual control
![VERT_2026-04-12 22-43-30](https://github.com/user-attachments/assets/94117ebc-1470-402b-bb9e-5a2247b6c0d9)

```python
p = cf.Progress(total=100, label="Downloading")
p.show()

for i in range(100):
    p.update(i + 1)
    time.sleep(0.01)

p.done(label="Complete!")
```

Methods:
- `.show()` — initial display (call once)
- `.update(value)` — update value in-place
- `.update(value, label="new label")` — update value and label
- `.done()` — fill to 100%
- `.done(label="Done!")` — fill and change label

---

## Full API Reference

| Function | Default scale | Parameters |
|---|---|---|
| `cf.bar(values)` | 30% | `labels, color, colors, title, scale` |
| `cf.line(values)` | 100% | `labels, color, title, scale, show_every` |
| `cf.pie(values)` | 50% | `labels, colors, title, scale` |
| `cf.hbar(values)` | 50% | `labels, color, colors, title, scale` |
| `cf.diagram(edges)` | 60% | `kind` ("flow"/"sequence"), `title, scale` |
| `cf.mermaid(source)` | 100% | `scale` |
| `cf.slider(label)` | — | `min, max, step, value` |
| `cf.button(label)` | — | `.value` = `True` on click |
| `cf.text(label)` | — | `value` |
| `cf.dropdown(label)` | — | `options, value` |
| `cf.stat(label, value)` | — | `delta, caption` |
| `cf.callout(text)` | — | `kind`, `title` |
| `cf.progress(value, max)` | — | `label, color` |
| `cf.track(iterable)` | — | `label, total` |
| `cf.Progress(total)` | — | `.show(), .update(n), .done()` |
