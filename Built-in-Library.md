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
| `color` | `str` | Single hex color for the chart. Accepted by `bar`, `line`, `hbar`. `pie` takes `colors` only. |
| `colors` | `list[str]` | Per-element hex colors (e.g. `["#ff0000", "#00ff00"]`). Accepted by `bar`, `pie`, `hbar`. `line` takes `color` only. |

The full per-function signature lives in the [Full API Reference](#full-api-reference) at the bottom — when in doubt, check there.

Default base widths per chart type (at `scale=1.0`):

| Chart | Base width |
|---|---|
| `cf.bar()` | 30% |
| `cf.line()` | 100% |
| `cf.pie()` | 50% |
| `cf.hbar()` | 50% |

### Bar Chart

```python
# Simple
cf.bar([42, 78, 55, 91], labels=["Mon", "Tue", "Wed", "Thu"], title="Commits")
```
<img width="931" height="339" alt="bar" src="https://github.com/user-attachments/assets/ba4e4dfd-e4da-43cd-a5d6-6cfb8086e354" />

```python
# Custom colors
cf.bar([120, 85, 200], labels=["Q1", "Q2", "Q3"],
       colors=["#ff5555", "#ffb86c", "#50fa7b"], title="Revenue")
```
<img width="925" height="464" alt="bar1" src="https://github.com/user-attachments/assets/dd3c029f-3f7c-4034-8fe8-a68b81e8541b" />

```python
# Single color + bigger
cf.bar([10, 30, 50], color="#bd93f9", title="Big", scale=2)
```
<img width="929" height="785" alt="bar2" src="https://github.com/user-attachments/assets/9b908e7e-a971-4f98-be04-fbe77ce2ea99" />

### Line Chart

```python
# Basic
cf.line([3, 7, 4, 9, 5], labels=["Mon", "Tue", "Wed", "Thu", "Fri"],
        color="#ff79c6", title="Trend")
```
<img width="922" height="645" alt="li" src="https://github.com/user-attachments/assets/8a9542ea-3381-4c9f-bace-7b11eb28097a" />

```python
# Many points — show_every reduces clutter AND compresses spacing
values = [round(1/(1+0.1*i), 3) for i in range(30)]
cf.line(values, title="Loss (30 epochs)", show_every=5, color="#50fa7b")
```
<img width="931" height="383" alt="line" src="https://github.com/user-attachments/assets/59a2d01a-acac-405d-abbd-49c51e053d0f" />

**`show_every`** (default `1`): Show value labels and full dots every N
points. Intermediate points become tiny faded dots. The SVG also compresses
horizontally so there's no wasted space.

### Pie Chart

```python
cf.pie([45, 30, 15, 10],
       labels=["Python", "Rust", "TS", "Other"],
       title="Languages")
```
<img width="924" height="410" alt="pie" src="https://github.com/user-attachments/assets/c1a8e921-ee93-43d9-a129-fe1d30ae8a13" />

```python
# Custom colors
cf.pie([60, 25, 15],
       labels=["Pass", "Warn", "Fail"],
       colors=["#16a34a", "#d97706", "#dc2626"])
```
<img width="928" height="426" alt="pi" src="https://github.com/user-attachments/assets/fc01ef3f-fcf9-4026-ad7b-5ad4f38a52f0" />

### Horizontal Bar

```python
cf.hbar([94, 87, 72, 91],
        labels=["Accuracy", "Precision", "Recall", "F1"],
        title="Model metrics")
```
<img width="931" height="368" alt="hor" src="https://github.com/user-attachments/assets/851bc091-0a2e-4e4d-afc0-54167c83259a" />

---

## Diagrams

Pure SVG diagrams generated in Python — no JavaScript dependency.
Works in PDF export (unlike Mermaid which is client-side only).

### Flow Diagram

```python
cf.diagram([
    ("Start", "Process"),
    ("Process", "Decision"),
    ("Decision", "End", "yes"),
    ("Decision", "Process", "no"),
], kind="flow", title="My flow", scale=2)
```
<img width="918" height="439" alt="diag" src="https://github.com/user-attachments/assets/08495daf-354a-40ea-959d-85f63eaf2913" />

Edges are tuples: `(from, to)` or `(from, to, label)`.

### Sequence Diagram

```python
cf.diagram([
    ("User", "Server", "GET /api"),
    ("Server", "DB", "SELECT"),
    ("DB", "Server", "rows"),
    ("Server", "User", "200 OK"),
], kind="sequence", title="API call")
```
<img width="933" height="496" alt="diagg" src="https://github.com/user-attachments/assets/ffbef4b8-d08a-4700-b127-aaab76474d7c" />

Return arrows (right→left) are automatically dashed.

### Mermaid (advanced)

For complex diagrams (class diagrams, state machines, Gantt charts),
Mermaid is also available:

```python
cf.mermaid("""
graph TD
    A --> B --> C
    B --> D
""", scale=0.5)
```
<img width="928" height="798" alt="da" src="https://github.com/user-attachments/assets/fa8b114b-1a98-45fc-97be-41d4464d97cc" />

> **Note**: Mermaid renders client-side via mermaid.js. In PDF export, the
> source code is shown instead of the rendered diagram. Use `cf.diagram()`
> for diagrams that must appear in PDF.

---

## Interactive Widgets

Widgets render as interactive controls in the notebook. Each widget has a
`.value` property that reflects the current user selection.

### Slider

```python
lr = cf.slider("Learning rate", min=1, max=100, step=1, value=42)
lr  # display the slider

# Later, read the value:
print(lr.value)  # → 42 (or whatever the user dragged to)
```
![VERT_2026-04-14 00-03-26](https://github.com/user-attachments/assets/cbe5a788-cf19-4109-ba4b-d3dd14e45575)

### Dropdown

```python
opt = cf.dropdown("Optimizer", options=["Adam", "SGD", "AdamW"])
opt

print(opt.value)  # → "Adam"
```
![VERT_2026-04-14 00-06-23](https://github.com/user-attachments/assets/55937fa1-7099-4e01-8a68-e0224684344b)

### Text Input

```python
name = cf.text("Run name", value="experiment-1")
name

print(name.value)  # → "run-001" (or edited text)
```
![VERT_2026-04-14 00-08-29](https://github.com/user-attachments/assets/3f4b27e8-809f-4425-866c-d658d366704f)

### Button

```python
go = cf.button("Start training")
go

# In a later cell:
if go.value:
    print("Button was clicked!")
```
![VERT_2026-04-14 00-11-54](https://github.com/user-attachments/assets/078038e8-6e24-4be3-baab-84f4c0b40182)

Button `.value` is `None` initially, becomes `True` after click.

---

## UI Elements

### Stat Tile

Display a KPI metric with optional delta and caption.

```python
cf.stat("Accuracy", "94.2%", delta="+1.3%", caption="vs. last epoch")
```
<img width="932" height="272" alt="1" src="https://github.com/user-attachments/assets/46a2d493-7c5b-4fc8-809a-ea95f4e75c99" />

```python
cf.stat("Loss", "0.023", delta="-12%")
```
<img width="931" height="250" alt="2" src="https://github.com/user-attachments/assets/cac769fb-009b-4539-9dda-9983ac3bf50c" />

```python
cf.stat("Users", "1,247", caption="peak today")
```
<img width="929" height="271" alt="3" src="https://github.com/user-attachments/assets/75701545-5fc8-46d9-aa81-4e9f6d7a2301" />

- Positive delta renders green, negative renders red.

### Callout Box

Colored info/warning/error/success boxes.

```python
cf.callout("No pip install needed.", kind="info")
```
<img width="929" height="241" alt="1" src="https://github.com/user-attachments/assets/198aa055-29fb-4907-8402-9c64b117fa76" />

```python
cf.callout("Training complete!", kind="success", title="Done")
```
<img width="930" height="247" alt="2" src="https://github.com/user-attachments/assets/baa3f2f1-04aa-47de-a5b1-72502b56cdfe" />

```python
cf.callout("GPU above 90%.", kind="warning", title="Alert")
```
<img width="931" height="248" alt="3" src="https://github.com/user-attachments/assets/6fa3035c-60ec-4338-a835-d71caef7d603" />

```python
cf.callout("Connection lost.", kind="error", title="Error")
```
<img width="930" height="247" alt="4" src="https://github.com/user-attachments/assets/56106b53-1529-40ac-8db4-78b5587f0f24" />

### Progress Bar (static)

```python
cf.progress(73, 100, label="Epoch 73/100")
```
<img width="932" height="190" alt="1" src="https://github.com/user-attachments/assets/376bc50c-075c-445b-bf2e-a8eedeb013b2" />

```python
cf.progress(45, 100, color="#ff79c6")  # custom color
```
<img width="929" height="185" alt="2" src="https://github.com/user-attachments/assets/91de2a5b-a76a-49a2-bec1-18c7dba9e12d" />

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
![VERT_2026-04-14 00-17-42](https://github.com/user-attachments/assets/b733f2dd-eb1b-4567-9f7f-4ec14c65d200)

The progress bar updates in-place (no new lines). When the loop
finishes, it shows 100%.

### `cf.Progress` — manual control

```python
p = cf.Progress(total=100, label="Downloading")
p.show()

for i in range(100):
    p.update(i + 1)
    time.sleep(0.01)

p.done(label="Complete!")
```
![VERT_2026-04-14 00-17-42](https://github.com/user-attachments/assets/c1be58b7-28c3-4938-8136-8de1722f1835)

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
