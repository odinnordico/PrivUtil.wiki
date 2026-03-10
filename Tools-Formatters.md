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

| Format    | Example              |
| --------- | -------------------- |
| HEX       | `#3b82f6`            |
| Short HEX | `#f00`               |
| RGB       | `rgb(59, 130, 246)`  |
| HSL       | `hsl(217, 91%, 60%)` |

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
