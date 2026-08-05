# Formatters & Converters

## JSON Formatter

**Location**: Sidebar → JSON Formatter

Format, minify, and validate JSON.

### Indent Options

| Option   | Description             |
| -------- | ----------------------- |
| 2 spaces | Standard formatting     |
| 4 spaces | Wider indentation       |
| Tab      | Tab characters          |
| Minify   | Compress to single line |

### Features

- Syntax validation
- Error highlighting
- One-click copy

---

## Universal Converter

**Location**: Sidebar → Universal Converter

Convert between JSON, YAML, and XML.

### Supported Conversions

- JSON → YAML
- JSON → XML
- YAML → JSON
- YAML → XML
- XML → JSON
- XML → YAML

### Usage

1. Paste source data
2. Select source format
3. Select target format
4. Click **Convert**

---

## SQL Formatter

**Location**: Sidebar → SQL Formatter

Beautify SQL queries.

### Features

- Uppercase keywords
- Proper indentation
- Newlines for readability

### Example

**Input:**

```sql
select * from users where id = 1 and name = 'John'
```

**Output:**

```sql
SELECT *
FROM users
WHERE id = 1
AND name = 'John'
```

---

## Color Converter

**Location**: Sidebar → Color Converter

Convert between color formats.

### Supported Formats

**Input** accepts HEX (6- or 3-digit) or RGB; **HSL is produced as output only**
(you can't paste an `hsl(...)` value as input).

| Format    | Example              | Direction     |
| --------- | -------------------- | ------------- |
| HEX       | `#3b82f6`            | input, output |
| Short HEX | `#f00`               | input         |
| RGB       | `rgb(59, 130, 246)`  | input, output |
| HSL       | `hsl(217, 91%, 60%)` | output only   |

### Features

- Live color preview
- Color picker input
- One-click copy

---

## Case Converter

**Location**: Sidebar → String Utils

Convert between naming conventions.

### Supported Cases

| Case       | Example            |
| ---------- | ------------------ |
| camelCase  | `myVariableName`   |
| PascalCase | `MyVariableName`   |
| snake_case | `my_variable_name` |
| kebab-case | `my-variable-name` |
| UPPER_CASE | `MY_VARIABLE_NAME` |
| lower case | `my variable name` |
| Title Case | `My Variable Name` |

---

## Time Converter

**Location**: Sidebar → Time Converter

Convert between timestamp formats.

### Supported Inputs

- `now` - Current time
- Unix seconds: `1609459200`
- Unix milliseconds: `1609459200000`
- ISO 8601: `2021-01-01T00:00:00Z`

### Output Formats

- Unix timestamp (seconds)
- Unix timestamp (milliseconds)
- ISO 8601
- Human readable
- UTC

---

## IP Calculator

**Location**: Sidebar → IP Calc

Calculate subnet information from CIDR notation.

### Input

CIDR notation: `192.168.1.0/24`

### Output

| Field      | Value         |
| ---------- | ------------- |
| Network    | 192.168.1.0   |
| Broadcast  | 192.168.1.255 |
| Netmask    | 255.255.255.0 |
| Host Count | 254           |
| First Host | 192.168.1.1   |
| Last Host  | 192.168.1.254 |

---

## Markdown Converter

**Location**: Sidebar → Markdown

Convert between Markdown and HTML.

### Supported Conversions

- Markdown → HTML (using [goldmark](https://github.com/yuin/goldmark))
- HTML → Markdown (using [html-to-markdown](https://github.com/JohannesKaufmann/html-to-markdown))

### Usage

1. Select conversion direction (Markdown → HTML or HTML → Markdown)
2. Paste source content
3. Click **Convert**
4. Copy the result

---

## HTML/MD Viewer

**Location**: Sidebar → HTML/MD Viewer (`/viewer`)

Render arbitrary HTML or Markdown in an isolated preview pane. Markdown is converted server-side with goldmark, then handed to the preview iframe; HTML is rendered as-is. Designed for safely previewing untrusted snippets, README fragments, email templates, or design mock-ups.

### Features

- **Mode toggle**: Markdown or HTML
- **Live preview** with debounced re-render
- **File upload** (drag-and-drop or browse): `.html`, `.htm`, `.md`, `.markdown`, `.txt` (max 1 MB); mode auto-detected from extension
- **Allow images** toggle (off by default) — opt-in image loading
- **Show rendered HTML** toggle — inspect the HTML sent to the iframe
- **Download HTML** — save the rendered document as a standalone `.html` file
- **Load sample** / **Clear** / **Refresh** controls

### Security guardrails

Preview content is treated as untrusted. Defence-in-depth layers:

1. **Sandboxed iframe** — `<iframe sandbox="" srcdoc="…">` with the most restrictive sandbox value. Blocks JavaScript, forms, popups, plugins, top-level navigation, and runs the document in a unique opaque origin (no access to parent storage, cookies, or the gRPC client).
2. **Content Security Policy** — a strict `<meta http-equiv="Content-Security-Policy">` is injected into the rendered document:
   - `default-src 'none'` — block all by default
   - `style-src 'unsafe-inline'` — allow inline `<style>` for layout
   - `img-src` — `'none'` by default; opt-in to `https:`/`http:`/`data:` via the toggle
   - `font-src data:` — local data-URI fonts only
   - `base-uri 'none'`, `form-action 'none'`, `frame-ancestors 'none'`
3. **Referrer policy** — `referrerpolicy="no-referrer"` on the iframe
4. **No external loads** — the document is delivered via `srcdoc`, never as a remote URL
5. **Upload validation** — extension whitelist + 1 MB size cap before the content is touched
6. **Server-side Markdown** — `MarkdownToHtml` runs in Go via goldmark; the parent React app never executes the input

### Try it

Paste this snippet in HTML mode to confirm the sandbox blocks scripts and the CSP blocks tracking pixels:

```html
<h1>Test</h1>
<script>alert('xss')</script>
<img src="https://tracker.example/pixel.gif" onerror="alert('xss')">
<p>Hello after the blocked elements.</p>
```

The `alert` never fires, the pixel does not load (until **Allow images** is enabled), and the paragraph still renders.
