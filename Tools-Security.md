# Security & Encoding Tools

## Base64

**Location**: Sidebar → Base64 Tool

Encode and decode Base64, with a MIME-aware inline preview of decoded content.

### Encode

Encode typed text, or **Upload file** to Base64-encode raw bytes of any file:

```
Input:  hello world
Output: aGVsbG8gd29ybGQ=
```

### Decode

Accepts a raw Base64 string **or** a `data:<mime>;base64,…` data URI, and is
lenient about the variant (standard, URL-safe, with or without padding). The
server detects the content type and the tool renders the decoded bytes inline:

| Detected type            | Rendered as                                             |
| ------------------------ | ------------------------------------------------------- |
| text / JSON / XML        | read-only text area with **Copy**                       |
| image/\*                 | inline image preview                                    |
| application/pdf          | embedded PDF viewer (iframe)                            |
| audio/\*                 | `<audio>` player                                        |
| video/\*                 | `<video>` player                                        |
| binary / gRPC / unknown  | text-decoded inline **up to 5 MB** (larger → download)  |

Every non-text result also offers a **Download** button.

### Error Handling

Input that isn't valid Base64 in any variant shows an error message.

---

## URL Encoder

**Location**: Sidebar → Encoders → URL tab

Encode/decode URL components.

### Encode

```
Input:  hello world & more
Output: hello%20world%20%26%20more
```

### Decode

```
Input:  hello%20world
Output: hello world
```

---

## HTML Entities

**Location**: Sidebar → Encoders → HTML tab

Encode/decode HTML entities.

### Encode

```
Input:  <script>alert('xss')</script>
Output: &lt;script&gt;alert(&#39;xss&#39;)&lt;/script&gt;
```

### Decode

Reverses the encoding.

---

## JWT Debugger

**Location**: Sidebar → Dev Utils → JWT tab

Decode and inspect JSON Web Tokens.

### Usage

1. Paste JWT token
2. View decoded header and payload

### JWT Structure

```
header.payload.signature
```

### Example

**Input:**

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**Header:**

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload:**

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022
}
```

---

## Certificate Parser

**Location**: Sidebar → Certificate

Parse X.509 PEM certificates.

### Usage

1. Paste PEM-encoded certificate
2. View parsed details

### Output Fields

- Subject
- Issuer
- Valid From/To
- Subject Alternative Names (DNS names)

---

## Regex Tester

**Location**: Sidebar → Dev Utils → Regex tab

Test Go-compatible regular expressions.

### Usage

1. Enter pattern
2. Enter test text
3. View match results

### Features

- Real-time matching
- Match highlighting
- Captured groups display

### Example

**Pattern:** `\d+`
**Text:** `Order 12345 confirmed`
**Matches:** `12345`

---

## JSON to Go

**Location**: Sidebar → Dev Utils → JSON to Go tab

Generate Go structs from JSON.

### Usage

1. Paste JSON
2. Enter struct name
3. Get Go code

### Example

**Input:**

```json
{
  "name": "John",
  "age": 30,
  "active": true
}
```

**Output:**

```go
type Person struct {
    Name   string `json:"name"`
    Age    int64  `json:"age"`
    Active bool   `json:"active"`
}
```
