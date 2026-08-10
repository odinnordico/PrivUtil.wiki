# API Reference

PrivUtil exposes a [Connect](https://connectrpc.com/) API (connect-go) for all
tool operations. The single handler is served over h2c and speaks the Connect,
gRPC, and gRPC-Web protocols on the same path; the bundled web client uses
gRPC-Web (`nice-grpc-web`).

## Protocol

- **Protocol**: Connect / gRPC / gRPC-Web (connect-go, over h2c)
- **Default Port**: 8090
- **Path**: `/privutil.PrivUtilService/<Method>`

## Service Definition

All methods are defined in `proto/privutil.proto`.

```protobuf
service PrivUtilService {
  rpc Diff(DiffRequest) returns (DiffResponse);
  rpc DiffFiles(DiffFilesRequest) returns (DiffFilesResponse);
  rpc Base64Encode(Base64Request) returns (Base64Response);
  rpc Base64Decode(Base64Request) returns (Base64Response);
  rpc JsonFormat(JsonFormatRequest) returns (JsonFormatResponse);
  rpc Convert(ConvertRequest) returns (ConvertResponse);
  rpc ValidateData(ValidateRequest) returns (ValidateResponse);
  rpc GenerateUuid(UuidRequest) returns (UuidResponse);
  rpc GenerateLorem(LoremRequest) returns (LoremResponse);
  rpc CalculateHash(HashRequest) returns (HashResponse);
  rpc TextInspect(TextInspectRequest) returns (TextInspectResponse);
  rpc TextManipulate(TextManipulateRequest) returns (TextManipulateResponse);
  rpc UrlEncode(TextRequest) returns (TextResponse);
  rpc UrlDecode(TextRequest) returns (TextResponse);
  rpc HtmlEncode(TextRequest) returns (TextResponse);
  rpc HtmlDecode(TextRequest) returns (TextResponse);
  rpc TimeConvert(TimeRequest) returns (TimeResponse);
  rpc JwtDecode(JwtRequest) returns (JwtResponse);
  rpc RegexTest(RegexRequest) returns (RegexResponse);
  rpc JsonToGo(JsonToGoRequest) returns (JsonToGoResponse);
  rpc CronExplain(CronRequest) returns (CronResponse);
  rpc CertParse(CertRequest) returns (CertResponse);
  rpc ColorConvert(ColorRequest) returns (ColorResponse);
  rpc CaseConvert(CaseRequest) returns (CaseResponse);
  rpc StringEscape(EscapeRequest) returns (EscapeResponse);
  rpc TextSimilarity(SimilarityRequest) returns (SimilarityResponse);
  rpc SqlFormat(SqlRequest) returns (SqlResponse);
  rpc IpCalc(IpRequest) returns (IpResponse);
  rpc GeneratePassword(PasswordRequest) returns (PasswordResponse);
  rpc GenerateRsaKeyPair(RsaKeyRequest) returns (RsaKeyResponse);
  rpc BaseConvert(BaseConvertRequest) returns (BaseConvertResponse);
  rpc MarkdownToHtml(TextRequest) returns (TextResponse);
  rpc HtmlToMarkdown(TextRequest) returns (TextResponse);
  rpc HmacGenerate(HmacRequest) returns (HmacResponse);
  rpc OtpGenerate(OtpRequest) returns (OtpResponse);
  rpc OtpValidate(OtpValidateRequest) returns (OtpValidateResponse);
  rpc UlidGenerate(UlidRequest) returns (UlidResponse);
  rpc CaesarCipher(CaesarRequest) returns (CaesarResponse);
  rpc TextEncode(TextEncodeRequest) returns (TextEncodeResponse);
  rpc MorseCode(MorseRequest) returns (MorseResponse);
  rpc BasicAuthGenerate(BasicAuthRequest) returns (BasicAuthResponse);
  rpc ChmodCalc(ChmodRequest) returns (ChmodResponse);
  rpc Ipv4Convert(Ipv4ConvertRequest) returns (Ipv4ConvertResponse);
  rpc Ipv4RangeExpand(Ipv4RangeRequest) returns (Ipv4RangeResponse);
  rpc GeneratePort(PortRequest) returns (PortResponse);
  rpc GenerateMac(MacRequest) returns (MacResponse);
  rpc Slugify(SlugifyRequest) returns (SlugifyResponse);
  rpc HiddenChars(HiddenCharsRequest) returns (HiddenCharsResponse);
  rpc TextReplace(TextReplaceRequest) returns (TextReplaceResponse);
  rpc StringObfuscate(StringObfuscateRequest) returns (StringObfuscateResponse);
  rpc NumeronymGenerate(NumeronymRequest) returns (NumeronymResponse);
  rpc NatoAlphabet(NatoRequest) returns (NatoResponse);
  rpc ListProcess(ListRequest) returns (ListResponse);
  rpc MathEval(MathEvalRequest) returns (MathEvalResponse);
  rpc PercentageCalc(PercentageRequest) returns (PercentageResponse);
  rpc TempConvert(TempConvertRequest) returns (TempConvertResponse);
  rpc UnitConvert(UnitConvertRequest) returns (UnitConvertResponse);
  rpc DateDiff(DateDiffRequest) returns (DateDiffResponse);
  rpc LeapYear(LeapYearRequest) returns (LeapYearResponse);
  rpc DateAdd(DateAddRequest) returns (DateAddResponse);
  rpc DateFormat(DateFormatRequest) returns (DateFormatResponse);
  rpc DateInfo(DateInfoRequest) returns (DateInfoResponse);
  rpc UrlParse(UrlParseRequest) returns (UrlParseResponse);
  rpc UserAgentParse(UserAgentParseRequest) returns (UserAgentParseResponse);
  rpc HttpStatusSearch(HttpStatusSearchRequest) returns (HttpStatusSearchResponse);
  rpc MimeLookup(MimeLookupRequest) returns (MimeLookupResponse);
  rpc DockerRunToCompose(DockerRunToComposeRequest) returns (DockerRunToComposeResponse);
  rpc GitCheatSheet(GitCheatSheetRequest) returns (GitCheatSheetResponse);
  rpc SvgOptimize(SvgOptimizeRequest) returns (SvgOptimizeResponse);
  rpc ExifRead(ExifReadRequest) returns (ExifReadResponse);
  rpc FileToBase64(FileToBase64Request) returns (FileToBase64Response);
  rpc Base64ToFile(Base64ToFileRequest) returns (Base64ToFileResponse);
  rpc TokenCount(TokenCountRequest) returns (TokenCountResponse);
  rpc SpellCheck(SpellCheckRequest) returns (SpellCheckResponse);
  rpc SpellLanguages(SpellLanguagesRequest) returns (SpellLanguagesResponse);
  rpc GetCustomWords(GetCustomWordsRequest) returns (CustomWordsResponse);
  rpc AddCustomWords(AddCustomWordsRequest) returns (CustomWordsResponse);
  rpc RemoveCustomWord(RemoveCustomWordRequest) returns (CustomWordsResponse);
}
```

The spellchecker custom-dictionary RPCs share one response shape:

```protobuf
message AddCustomWordsRequest    { repeated string words = 1; }
message RemoveCustomWordRequest  { string word = 1; }
message GetCustomWordsRequest    {}
message CustomWordsResponse      { repeated string words = 1; string error = 2; }
```

## Method Reference

### Diff

Compare two texts.

```protobuf
message DiffRequest {
  string text1 = 1;
  string text2 = 2;
}

message DiffResponse {
  string diff_html = 1;
}
```

### Base64Encode / Base64Decode

Encode or decode Base64 strings.

```protobuf
message Base64Request {
  string text = 1;
  bytes  raw  = 3;  // binary input for file encode
}

message Base64Response {
  string text      = 1;  // base64 string (encode output)
  string error     = 2;
  bytes  data      = 3;  // decoded binary (decode output)
  string mime_type = 4;  // detected MIME type of decoded data
}
```

### JsonFormat

Format or minify JSON.

```protobuf
message JsonFormatRequest {
  string text = 1;
  string indent = 2;     // "2", "4", "tab", or "min" (minify)
  bool   sort_keys = 3;
}

message JsonFormatResponse {
  string text = 1;
  string error = 2;
}
```

### Convert

Convert between JSON, YAML, XML, TOML, and CSV.

```protobuf
enum DataFormat {
  JSON = 0;
  YAML = 1;
  XML  = 2;
  TOML = 3;
  CSV  = 4;
}

message ConvertRequest {
  string     data          = 1;
  DataFormat source_format = 2;
  DataFormat target_format = 3;
  string     csv_delimiter = 4;  // single character; defaults to ","
  bool       csv_no_header = 5;  // if true, CSV rows are arrays instead of objects
}

message ConvertResponse {
  string data = 1;
  string error = 2;
}
```

### GenerateUuid

Generate UUIDs.

```protobuf
message UuidRequest {
  bool   hyphen    = 1;
  bool   uppercase = 2;
  int32  count     = 3;
  string version   = 4;  // "v1", "v2", "v3", "v4", "v5", "v6", "v7", "v8"
  string namespace = 5;  // for v3, v5, v8: "dns", "url", "oid", "x500" (default "dns")
}

message UuidResponse {
  repeated string uuids = 1;
}
```

### TimeConvert

Convert timestamps.

```protobuf
message TimeRequest {
  string input = 1;  // "now", unix timestamp, or ISO format
}

message TimeResponse {
  int64  unix  = 1;
  string utc   = 2;
  string local = 3;
  string iso   = 4;
}
```

### IpCalc

Calculate IP subnet information.

```protobuf
message IpRequest {
  string cidr = 1;  // "192.168.1.0/24"
}

message IpResponse {
  string network   = 1;
  string broadcast = 2;
  string netmask   = 3;
  string first_ip  = 4;
  string last_ip   = 5;
  int64  num_hosts = 6;
  string error     = 7;
}
```

### TokenCount

Count tokens for text across model tokenizers (all offline). With `strategy`
empty, every strategy is returned; set it to a strategy id to return just one.

```protobuf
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

### SpellCheck

Run the offline spell- and grammar-checking engine over text. Offsets and
lengths are rune-based. Input is capped at 100,000 characters.

```protobuf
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
```

### SpellLanguages

List the languages supported by the offline engine.

```protobuf
message SpellLanguagesRequest {}

message SpellLanguage {
  string code  = 1;
  string label = 2;
}

message SpellLanguagesResponse {
  repeated SpellLanguage languages = 1;
}
```

## Using the API

### From TypeScript

```typescript
import { client } from "./lib/client";
import { DiffRequest } from "./proto/proto/privutil";

const response = await client.diff(
  DiffRequest.create({ text1: "hello", text2: "world" }),
);
console.log(response.diffHtml);
```

### From Go (testing)

```go
conn, _ := grpc.Dial("localhost:8090", grpc.WithInsecure())
client := pb.NewPrivUtilServiceClient(conn)

resp, _ := client.Diff(ctx, &pb.DiffRequest{
    Text1: "hello",
    Text2: "world",
})
fmt.Println(resp.DiffHtml)
```

## Error Handling

All responses include an optional `error` field:

- If empty: operation succeeded
- If set: contains error message

```typescript
const resp = await client.jsonFormat(req);
if (resp.error) {
  console.error("Error:", resp.error);
} else {
  console.log("Result:", resp.text);
}
```
