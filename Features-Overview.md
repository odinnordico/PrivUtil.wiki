# Features Overview

PrivUtil provides 65+ developer tools organized into 11 categories. All tools run locally — no data ever leaves your machine.

## Tool Categories

### 📝 Text & Diff Tools

| Tool | Description |
| ---- | ----------- |
| [Diff Utility](Tools-Text-Diff#diff-utility) | Compare pasted text or uploaded files; readable text diffed inline, binary files compared by SHA-256 checksum |
| [Text Tools](Tools-Text-Diff#text-tools) | Sort, dedupe, reverse, trim, inspect line/word/byte count |
| [Similarity](Tools-Text-Diff#similarity) | Levenshtein distance and similarity percentage |
| [Spell & Grammar Checker](Tools-Text-Diff#spell--grammar-checker) | Fully offline spelling + grammar/punctuation checking; English and Latin American Spanish; inline wavy underlines with one-click fixes; persistent custom dictionary (add words that are never flagged again) |
| [Token Counter](Tools-Text-Diff#token-counter) | Offline LLM token counter; exact BPE for OpenAI, heuristic estimates for Claude/Llama 3/Gemini/Mistral, plus classic tokenizers; side-by-side comparison |

### 🔄 Formatters & Converters

| Tool | Description |
| ---- | ----------- |
| [JSON Formatter](Tools-Formatters#json-formatter) | Format, minify, sort keys, validate |
| [Universal Converter](Tools-Formatters#universal-converter) | JSON ↔ YAML ↔ XML ↔ TOML ↔ CSV (bidirectional, configurable delimiter) |
| [Data Validator](Tools-Formatters#data-validator) | Validate JSON, YAML, XML, TOML with line/column error reporting |
| [SQL Formatter](Tools-Formatters#sql-formatter) | Beautify and format SQL queries |
| [Color Converter](Tools-Formatters#color-converter) | HEX ↔ RGB ↔ HSL with live preview |
| [Case Converter](Tools-Formatters#case-converter) | camelCase, snake_case, PascalCase, kebab-case, CONSTANT_CASE, Title Case |
| [Time Converter](Tools-Formatters#time-converter) | Unix timestamps, timezone conversion, ISO 8601 |
| [Number Base Converter](Tools-Formatters#number-base-converter) | Decimal ↔ Hex ↔ Binary ↔ Octal ↔ Base64 |
| [IP Calculator](Tools-Formatters#ip-calculator) | IPv4/IPv6 subnet: network, broadcast, netmask, host range, count |
| [Markdown ↔ HTML](Tools-Formatters#markdown--html) | Bidirectional conversion |
| [HTML/MD Viewer](Tools-Formatters#htmlmd-viewer) | Render HTML or Markdown in a sandboxed iframe with strict CSP, file upload, opt-in images |

### ⚡ Generators

| Tool | Description |
| ---- | ----------- |
| [UUID Generator](Tools-Generators#uuid) | v1–v8; configurable hyphens, uppercase, count |
| [Hash Calculator](Tools-Generators#hash) | MD5, SHA-1, SHA-256, SHA-512, bcrypt (configurable cost) |
| [Lorem Ipsum](Tools-Generators#lorem-ipsum) | Words, sentences, paragraphs, configurable count |
| [Password Generator](Tools-Generators#password-generator) | Custom charset, length, bulk generation |
| [RSA Key Pair](Tools-Generators#rsa-key-pair) | 1024/2048/4096-bit key generation |

### 🔐 Security & Encoding

| Tool | Description |
| ---- | ----------- |
| [Base64](Tools-Security#base64) | Encode text or files; decode raw or data-URI input with MIME-aware inline preview (text, image, PDF, audio, video, binary) |
| [URL Encoder/Decoder](Tools-Security#url-encoder) | Percent-encoding |
| [HTML Entity Encoder/Decoder](Tools-Security#html-entities) | Named and numeric entities |
| [JWT Debugger](Tools-Security#jwt-debugger) | Decode header and payload; highlights expiration |
| [Certificate Parser](Tools-Security#certificate-parser) | Parse X.509 PEM certificates (subject, issuer, SANs, validity) |
| [Regex Tester](Tools-Security#regex-tester) | Go-compatible regex, match highlighting, captured groups |
| [JSON to Go](Tools-Security#json-to-go) | Generate Go structs with json tags from any JSON |
| [Cron Tools](Tools-Security#cron-tools) | Explain cron expressions, next 5 run times |
| [String Escape/Unescape](Tools-Security#string-escape) | JSON, Java, SQL, HTML entity modes |

### 🌐 Network Tools

| Tool | Description |
| ---- | ----------- |
| chmod Calculator | Interactive Unix permission calculator; octal ↔ symbolic ↔ checkboxes; setuid/setgid/sticky |
| IPv4 Converter | Decimal ↔ dotted ↔ hex ↔ binary representations |
| IPv4 Range Expander | Start+end → individual IPs + CIDR summary |
| Port Generator | Random port(s), configurable range, exclude well-known |
| MAC Address Generator | Random or OUI-specific, configurable separator, unicast/local bits |

### 🔑 Encoding & Crypto

| Tool | Description |
| ---- | ----------- |
| HMAC Generator | SHA-256/SHA-512/SHA-1/MD5 with hex and base64 output |
| OTP/TOTP | Generate and validate RFC 6238 codes; configurable period/digits/algo |
| ULID Generator | Monotonic option, bulk generation |
| Caesar Cipher / ROT13 | Arbitrary shift, encode/decode |
| Text Encode | Text ↔ binary, hex, octal, decimal codepoints |
| Morse Code | Encode/decode with standard alphabet |
| Basic Auth Generator | Encode/decode `user:password` as Authorization header |

### 🔤 Text & String

| Tool | Description |
| ---- | ----------- |
| Slugify | URL-safe slug with separator, uppercase, max-length options |
| Hidden Character Detector | Reveals zero-width spaces, BOM, non-breaking spaces; annotated/cleaned output |
| Find & Replace | Plain text or regex, case-insensitive option, replacement count |
| String Obfuscator | Partial masking, configurable keep-start/keep-end/mask-char |
| Numeronym Generator | i18n, k8s, a11y style |
| NATO Alphabet | Encode/decode text to/from NATO phonetic alphabet |
| List Tools | Sort, dedupe, shuffle, unique-only, duplicates, frequency, reverse, trim, remove-empty |

### 🧮 Math & Units

| Tool | Description |
| ---- | ----------- |
| Math Expression Evaluator | Recursive-descent parser, 30+ functions (trig, log, factorial, gcd, lcm…), variables, degrees mode |
| Percentage Calculator | 4 modes: X% of Y, X is what % of Y, % change, reverse percentage |
| Temperature Converter | Celsius ↔ Fahrenheit ↔ Kelvin with formulas |
| Unit Converter | 6 categories: bytes (SI+binary), length, mass, area, volume, speed |

### 📅 Date & Time

| Tool | Description |
| ---- | ----------- |
| Date Difference | Calendar-aware diff (years/months/days/hours/minutes/seconds + totals) |
| Leap Year Checker | Single year, comma list, or YYYY-YYYY range |
| Date Add/Subtract | Add/subtract years, months, weeks, days, hours, minutes, seconds |
| Date Formatter | 20+ output formats: ISO 8601, RFC 2822/850, Unix (s/ms/µs/ns), ordinal, SQL, ISO week date… |
| Date Info | Week number, quarter, zodiac sign, season, day-of-year, days-left, days-since-epoch |

### 🛠️ Web & DevOps

| Tool | Description |
| ---- | ----------- |
| URL Parser | Scheme, credentials, host, port, path, query params, fragment |
| User-Agent Parser | Browser, version, OS, engine, device type |
| HTTP Status Codes | Searchable reference of all 63 codes (1xx–5xx) with descriptions |
| MIME Type Lookup | Bidirectional: extension → MIME or MIME → extensions; category filter |
| Docker run → Compose | Full flag parser (30+ flags), generates docker-compose.yml |
| Git Cheat Sheet | 11 categories, 120+ commands, searchable, copy-on-click |

### 🖼️ Media Tools

| Tool | Description |
| ---- | ----------- |
| SVG Optimizer | 4 presets (safe/aggressive/minimal/custom), 9 configurable transforms, size stats, inline preview |
| Image Metadata (EXIF) | JPEG full EXIF (camera/GPS/settings), PNG chunks, WebP RIFF; GPS decimal + DMS + Maps link |
| Base64 ↔ File | Encode any file to base64/data URI; decode base64/data URI to downloadable file; image preview |

---

## Using Tools

1. **Navigate**: Click any tool in the sidebar or Dashboard
2. **Input**: Enter your data in the input fields
3. **Process**: Click action buttons or wait for auto-processing
4. **Output**: Copy results with one click

## Search

Use the Dashboard search bar to quickly find tools by name or description.
