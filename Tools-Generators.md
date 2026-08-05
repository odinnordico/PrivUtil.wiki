# Generators

## UUID Generator

**Location**: Sidebar → Generators → UUID tab

Generate Universally Unique Identifiers.

### Options

| Option    | Description                                                                       |
| --------- | --------------------------------------------------------------------------------- |
| Count     | Number of UUIDs to generate (1-100)                                               |
| Version   | v1, v2, v3, v4 (default), v5, v6, v7, v8                                           |
| Namespace | For name-based versions (v3/v5/v8): DNS, URL, OID, or X.500                        |
| Hyphens   | Include `-` separators                                                            |
| Uppercase | Output in uppercase                                                               |

### Example Outputs

```
# v4 with hyphens
550e8400-e29b-41d4-a716-446655440000

# v4 without hyphens
550e8400e29b41d4a716446655440000

# v4 uppercase
550E8400-E29B-41D4-A716-446655440000
```

---

## Hash Calculator

**Location**: Sidebar → Generators → Hash tab

Calculate cryptographic hashes.

### Supported Algorithms

| Algorithm | Length    |
| --------- | --------- |
| MD5       | 32 chars  |
| SHA-1     | 40 chars  |
| SHA-256   | 64 chars  |
| SHA-512   | 128 chars |
| Bcrypt    | ~60 chars |

### Usage

1. Enter text
2. Select algorithm
3. View hash

For **Bcrypt**, a **Cost** control sets the work factor (default 10). The server
clamps the effective cost to a maximum of **15** to bound CPU usage.

### Example

**Input:** `hello`

| Algorithm | Hash                                  |
| --------- | ------------------------------------- |
| MD5       | `5d41402abc4b2a76b9719d911017c592`    |
| SHA-256   | `2cf24dba5fb0a30e26e83b2ac5b9e29e...` |
| Bcrypt    | `$2a$10$wI/zM.H...`                   |

---

## RSA Key Pair Generator

**Location**: Sidebar → Generators → RSA Keys

Generate an RSA key pair entirely offline (`crypto/rand`).

### Options

| Option   | Description                                              |
| -------- | ------------------------------------------------------- |
| Key size | Bits — UI offers 1024 / 2048 / 4096 (default 2048)      |

### Output

- **Private key**: PEM, PKCS#1 (`-----BEGIN RSA PRIVATE KEY-----`)
- **Public key**: PEM, PKIX (`-----BEGIN PUBLIC KEY-----`)

The server accepts sizes from 1024 to 8192 bits.

---

## Number Base Converter

**Location**: Sidebar → Number Base

Convert arbitrarily large numbers between varying bases simultaneously in real-time.

### Supported Bases

| Base | Description | Example Target |
| -- | -- | -- |
| Decimal | Base 10 | `255` |
| Hexadecimal | Base 16 | `FF` |
| Binary | Base 2 | `11111111` |
| Octal | Base 8 | `377` |
| Base64 | Base 64 numeric representation | `/w` |

### Features
- Type any valid number to automatically convert to the remaining 4 bases.
- Supports JavaScript `BigInt` capability for converting infinitely large numbers perfectly.
- Invalid text safely clears the other boxes.

---

## Lorem Ipsum

**Location**: Sidebar → Generators → Lorem tab

Generate placeholder text.

### Options

| Type       | Description             |
| ---------- | ----------------------- |
| Words      | Generate N random words |
| Sentences  | Generate N sentences    |
| Paragraphs | Generate N paragraphs   |

### Example

**5 Words:**

```
Lorem ipsum dolor sit amet
```

**2 Sentences:**

```
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
```

---

## Cron Tools

**Location**: Sidebar → Cron Tools

Explain and test cron expressions.

### Input Format

```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6, 0=Sunday)
│ │ │ │ │
* * * * *
```

### Features

- Human-readable description
- Next 5 execution times

### Examples

| Expression    | Description       |
| ------------- | ----------------- |
| `* * * * *`   | Every minute      |
| `*/5 * * * *` | Every 5 minutes   |
| `0 0 * * *`   | At midnight daily |
| `0 9 * * 1-5` | 9 AM on weekdays  |

---

## Password Generator

**Location**: Sidebar → Password Generator

Generate secure random passwords.

### Options

| Option  | Description                  |
| ------- | ---------------------------- |
| Length  | Password length (4-64 chars) |
| Count   | Number of passwords (1-10)   |
| A-Z     | Include uppercase letters    |
| a-z     | Include lowercase letters    |
| 0-9     | Include numbers              |
| Symbols | Include special characters   |
| Custom  | Use custom character set     |

### Features

- One-click copy to clipboard
- Generate multiple passwords at once
- Visual feedback when copied

### Example

**Length 16, all character sets:**

```
K7@mPx#9nLqR2$Zw
```
