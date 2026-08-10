# Text & Diff Tools

## Diff Utility

**Location**: Sidebar → Diff Utility

Compare two inputs — pasted text **or** uploaded files — and visualize the differences.

### Usage

1. On each side, paste text **or** click **Upload file**
2. Click **Compare**
3. Readable inputs show an inline highlighted diff; binary files show a checksum comparison

### Features

- Each side is a textarea **or** an uploaded file
- Two input panes, with a single inline (unified) highlighted result
- Additions highlighted in green, deletions in red (diff-match-patch)
- **File upload with a binary fallback:** readable text (valid UTF-8, no NUL byte)
  is diffed inline; a **binary/unreadable file** is not rendered — instead the tool
  reports it is not readable and compares both files by **SHA-256 checksum**, with
  a clear "identical / differ" verdict and each file's checksum
- **Security:** each file is capped at **10 MiB** (enforced server-side and mirrored
  in the browser); binary content is never rendered; diff output is HTML-escaped

### API

```protobuf
rpc Diff(DiffRequest) returns (DiffResponse);
rpc DiffFiles(DiffFilesRequest) returns (DiffFilesResponse);

message DiffRequest {
  string text1 = 1;
  string text2 = 2;
}

message DiffResponse {
  string diff_html = 1;
}

message DiffFilesRequest {
  bytes file1 = 1;
  bytes file2 = 2;
}

message DiffFilesResponse {
  bool   is_text         = 1;  // both files readable → diff_html is populated
  string diff_html       = 2;
  string checksum1       = 3;  // SHA-256 hex
  string checksum2       = 4;
  bool   checksums_match = 5;
  string checksum_algo   = 6;  // "SHA-256"
  string message         = 7;  // shown on the binary/checksum path
  string error           = 8;
}
```

---

## Text Tools

**Location**: Sidebar → Text Tools

Manipulate and analyze text.

### Operations

| Action       | Description                        |
| ------------ | ---------------------------------- |
| Sort A-Z     | Sort lines alphabetically          |
| Sort Z-A     | Reverse alphabetical sort          |
| Reverse      | Reverse line order                 |
| Dedupe       | Remove duplicate lines             |
| Remove Empty | Delete blank lines                 |
| Trim         | Remove leading/trailing whitespace |

### Text Inspector

Shows real-time stats:

- Character count
- Word count
- Line count
- Byte count

### API

```protobuf
rpc TextInspect(TextInspectRequest) returns (TextInspectResponse);
rpc TextManipulate(TextManipulateRequest) returns (TextManipulateResponse);
```

---

## Similarity

**Location**: Sidebar → Similarity

Calculate text similarity using Levenshtein distance.

### Usage

1. Enter **Text 1**
2. Enter **Text 2**
3. View distance score

### Interpretation

- **Distance 0**: Identical texts
- **Lower is better**: Fewer edits needed

### Examples

| Text 1 | Text 2  | Distance |
| ------ | ------- | -------- |
| kitten | sitting | 3        |
| hello  | hello   | 0        |
| abc    | xyz     | 3        |

### API

```protobuf
rpc TextSimilarity(SimilarityRequest) returns (SimilarityResponse);

message SimilarityRequest {
  string text1 = 1;
  string text2 = 2;
}

message SimilarityResponse {
  int32  distance   = 1;
  float  similarity = 2;  // 0.0 to 1.0
  string error      = 3;
}
```

---

## Spell & Grammar Checker

**Location**: Sidebar → Spell & Grammar

Fully **offline** spell- and grammar-checker. No text ever leaves your machine — the
dictionaries and rules are embedded directly in the binary.

### Languages

- **English** (`en`, default)
- **Español (Latinoamérica)** (`es`)

The language registry is pluggable: drop a `<code>.txt` frequency list under
`internal/spellcheck/dict/` and register a language pack to add more. The
selector is populated from the engine at runtime via `SpellLanguages`.

### How it works

- **Spelling** uses a Norvig edit-distance corrector ranked by word frequency,
  backed by embedded ~50,000-word frequency dictionaries derived from the
  OpenSubtitles corpus via the MIT-licensed
  [hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords)
  project (see `internal/spellcheck/ATTRIBUTION.md`). A proper-noun heuristic
  only flags capitalized non-sentence-start words when a high-confidence
  correction exists, and contractions (`dont`, `youre`, …) are handled.
- **Grammar & punctuation rules**:
  - Repeated words (e.g. "the the")
  - Multiple consecutive spaces
  - Space before closing punctuation
  - Missing space after a comma/semicolon
  - Sentence capitalization (guarded against abbreviations, initials, decimals)
  - English `a`/`an` against the following word's sound
  - "would of" / "could of" / … → "would have"
  - Lowercase pronoun "i" → "I"
  - Spanish missing opening `¿` / `¡`

Each issue is classified as **spelling**, **grammar**, **punctuation**, or **style**.

### Usage

1. Pick a **language** (or use **Try sample**)
2. Type or paste text into **Your Text** — checking is debounced and automatic
3. In the **Review** pane each issue is wavy-underlined by type; hover or click an
   underline to open a popover with the description and one-click corrections (or **Ignore**)
4. The **Suggestions** side panel lists every issue, lets you jump to it in the
   text, apply a replacement, or ignore it

### Custom Dictionary

Words you add to the custom dictionary are never flagged as misspelled. The
dictionary is **server-side, persisted, and shared across all languages**.

- On any spelling issue, click **Add to dictionary** (in the suggestion card or
  the popover) — the word un-flags immediately and won't be flagged again.
- The **Custom dictionary (N)** panel lists your words; add one via the input or
  remove any with its ✕.
- Words are stored lowercased and matched case-insensitively; caps of **10,000
  words** and **64 characters** per word apply, and control characters are rejected.
- Persistence path is set by the `-custom-dict` / `CUSTOM_DICT` flag (default
  `<user-config-dir>/privutil/custom-dictionary.txt`); an empty value keeps it in
  memory only. See [Configuration](Configuration#custom-dictionary).

### Notes

- Issue offsets and lengths are **rune-based** (code points), so corrections map
  cleanly onto multi-byte text.
- Input is capped at **100,000 characters** (`maxTextRunes`); larger pastes return an error.
- Ignoring an issue keeps it hidden across re-checks (matched by rule + text + replacements).

### API

```protobuf
rpc SpellCheck(SpellCheckRequest) returns (SpellCheckResponse);
rpc SpellLanguages(SpellLanguagesRequest) returns (SpellLanguagesResponse);
rpc GetCustomWords(GetCustomWordsRequest) returns (CustomWordsResponse);
rpc AddCustomWords(AddCustomWordsRequest) returns (CustomWordsResponse);
rpc RemoveCustomWord(RemoveCustomWordRequest) returns (CustomWordsResponse);

message AddCustomWordsRequest   { repeated string words = 1; }
message RemoveCustomWordRequest { string word = 1; }
message GetCustomWordsRequest   {}
message CustomWordsResponse     { repeated string words = 1; string error = 2; }

message SpellCheckRequest {
  string text     = 1;
  string language = 2;  // language code, e.g. "en", "es" (default "en")
}

message SpellIssue {
  string          id             = 1;   // stable id for this issue within the response
  int32           offset         = 2;   // rune offset of the flagged span in text
  int32           length         = 3;   // rune length of the flagged span
  string          text           = 4;   // the flagged substring
  string          type           = 5;   // "spelling" | "grammar" | "punctuation" | "style"
  string          rule           = 6;   // rule identifier
  string          message        = 7;   // human-readable description
  repeated string replacements   = 8;   // suggested corrections (may be empty)
  string          context        = 9;   // surrounding text snippet
  int32           context_offset = 10;  // rune offset of the flagged span within context
}

message SpellCheckResponse {
  repeated SpellIssue issues     = 1;
  string              language   = 2;   // resolved language code
  int32               word_count = 3;
  string              error      = 4;
}

message SpellLanguage {
  string code  = 1;
  string label = 2;
}

message SpellLanguagesResponse {
  repeated SpellLanguage languages = 1;
}
```

---

## Token Counter

**Location**: Sidebar → Token Counter

Offline token counter that compares tokenization across model families. All
counting runs **locally** — no API keys, no network calls.

### Strategies

| Group | Strategy | Encoding | Type |
| ----- | -------- | -------- | ---- |
| OpenAI | GPT-4o / GPT-4o-mini | `o200k_base` | **Exact** BPE (tiktoken-go) |
| OpenAI | GPT-4 / GPT-4-turbo | `cl100k_base` | **Exact** BPE (tiktoken-go) |
| OpenAI | GPT-3.5-turbo | `cl100k_base` | **Exact** BPE (tiktoken-go) |
| Anthropic | Claude 3.5 / 4 | `claude-bpe` | Heuristic estimate |
| Meta | Llama 3 / 3.1 / 3.2 | `llama-spm` | Heuristic estimate |
| Google | Gemini 1.5 / 2 | `gemini-spm` | Heuristic estimate |
| Mistral | Mistral / Mixtral | `mistral-spm` | Heuristic estimate |
| Classic | Whitespace | `whitespace` | Whitespace split |
| Classic | Word | `word-boundary` | Word/punctuation tokens |
| Classic | Sentence | `sentence-boundary` | Sentence split |
| Classic | Character | `unicode-rune` | Unicode code points |

OpenAI counts are exact BPE via [tiktoken-go](https://github.com/pkoukk/tiktoken-go).
The other model families do not ship offline tokenizers, so they are
character-per-token **heuristic estimates** and are flagged as such.

### Usage

1. Pick a **Tokenizer** from the grouped dropdown (default: GPT-4o)
2. Paste or type text into **Input Text** — counting is debounced and automatic
3. The result card shows the token count, an **Estimate** badge when the result
   is heuristic, the underlying **encoding** name, and a toggleable **Token Preview**
4. The **Compare with other tokenizers** list shows every strategy side by side;
   click any row to make it the primary result

The header also reports live **character** and **byte** counts.

### Notes

- The **token preview** shows the first **up to 200** tokens (`maxSampleTokens`);
  exact BPE strategies decode each token id back to text, classic strategies show
  the literal token, and the character strategy renders whitespace as `[U+XXXX]`.
- The `exact` flag is `true` only for BPE encodings (`o200k_base`, `cl100k_base`,
  `p50k_base`, `r50k_base`).

### API

```protobuf
rpc TokenCount(TokenCountRequest) returns (TokenCountResponse);

message TokenCountRequest {
  string text     = 1;
  string strategy = 2;  // optional: strategy id filter (empty = return all)
}

message TokenStrategy {
  string          name     = 1;  // strategy id
  string          label    = 2;  // human-friendly name
  int32           count    = 3;
  repeated string sample   = 4;  // first N tokens as preview (capped at 200)
  bool            exact    = 5;  // true = exact BPE tokenization, false = heuristic estimate
  string          encoding = 6;  // underlying encoding used (e.g. "o200k_base")
  string          group    = 7;  // "openai" | "anthropic" | "meta" | "google" | "mistral" | "classic"
}

message TokenCountResponse {
  repeated TokenStrategy strategies  = 1;
  int32                  char_count  = 2;
  int32                  byte_count  = 3;
  string                 error       = 4;
}
```
