# Vendor API Integration Guide

This guide explains how vendors authenticate with the SDKMAN! State API using JWT tokens, and how to integrate this into your release pipeline.

## Overview

The State API uses **JWT (JSON Web Token)** authentication. The flow is:

1. Exchange your vendor credentials for a short-lived JWT token
2. Use the token as a Bearer token on all subsequent API calls
3. Request a new token when it expires (tokens are valid for **10 minutes**)

## Prerequisites

- A vendor account provisioned by the SDKMAN! team (email + password)
- The base URL of the State API (provided during onboarding)

---

## Authentication with curl

### Step 1: Obtain a JWT Token

```bash
curl -s -X POST https://state.sdkman.io/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "vendor@example.com",
    "password": "your-password"
  }'
```

**Success (200):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Possible errors:**

| Status | Meaning |
|--------|---------|
| `401`  | Invalid credentials |
| `429`  | Rate limit exceeded (5 attempts/min) — wait and retry |

### Step 2: Use the Token

Include the token as a Bearer token in the `Authorization` header:

```bash
TOKEN="eyJhbGciOiJIUzI1NiIs..."

# Publish a version
curl -s -X POST https://state.sdkman.io/versions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "candidate": "mytool",
    "version": "1.0.0",
    "platform": "UNIVERSAL",
    "distribution": "OPENJDK",
    "url": "https://example.com/releases/mytool-1.0.0.zip"
  }'
```

**Success:** `204 No Content`

### Step 3: Handle Token Expiry

Tokens expire after **10 minutes**. There are no refresh tokens — simply request a new one:

```bash
# Full example: login, capture token, publish
TOKEN=$(curl -sf -X POST https://state.sdkman.io/login \
  -H "Content-Type: application/json" \
  -d '{"email": "vendor@example.com", "password": "your-password"}' \
  | jq -r '.token')

curl -sf -X POST https://state.sdkman.io/versions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "candidate": "mytool",
    "version": "1.0.0",
    "platform": "UNIVERSAL",
    "distribution": "OPENJDK",
    "url": "https://example.com/releases/mytool-1.0.0.zip"
  }'
```

---

## Integration with GitHub Actions

Store your credentials as repository secrets:

- `SDKMAN_VENDOR_EMAIL` — your vendor email
- `SDKMAN_VENDOR_PASSWORD` — your vendor password

### Example Workflow

```yaml
name: Publish to SDKMAN!

on:
  release:
    types: [published]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - name: Authenticate with SDKMAN! State API
        id: auth
        run: |
          TOKEN=$(curl -sf -X POST https://state.sdkman.io/login \
            -H "Content-Type: application/json" \
            -d "{\"email\": \"${{ secrets.SDKMAN_VENDOR_EMAIL }}\", \"password\": \"${{ secrets.SDKMAN_VENDOR_PASSWORD }}\"}" \
            | jq -r '.token')
          echo "::add-mask::$TOKEN"
          echo "token=$TOKEN" >> "$GITHUB_OUTPUT"

      - name: Publish version
        run: |
          curl -sf -X POST https://state.sdkman.io/versions \
            -H "Authorization: Bearer ${{ steps.auth.outputs.token }}" \
            -H "Content-Type: application/json" \
            -d '{
              "candidate": "mytool",
              "version": "${{ github.event.release.tag_name }}",
              "platform": "UNIVERSAL",
              "distribution": "OPENJDK",
              "url": "https://example.com/releases/mytool-${{ github.event.release.tag_name }}.zip"
            }'
```

> **Note:** `::add-mask::` ensures the token is redacted from workflow logs.

### Multi-Platform Releases

For candidates distributed across multiple platforms, authenticate once and publish each platform:

```yaml
      - name: Authenticate
        id: auth
        run: |
          TOKEN=$(curl -sf -X POST https://state.sdkman.io/login \
            -H "Content-Type: application/json" \
            -d "{\"email\": \"${{ secrets.SDKMAN_VENDOR_EMAIL }}\", \"password\": \"${{ secrets.SDKMAN_VENDOR_PASSWORD }}\"}" \
            | jq -r '.token')
          echo "::add-mask::$TOKEN"
          echo "token=$TOKEN" >> "$GITHUB_OUTPUT"

      - name: Publish all platforms
        env:
          TOKEN: ${{ steps.auth.outputs.token }}
          VERSION: ${{ github.event.release.tag_name }}
        run: |
          BASE_URL="https://state.sdkman.io"

          for platform in LINUX_X64 LINUX_ARM64 MAC_X64 MAC_ARM64 WINDOWS_X64; do
            curl -sf -X POST "$BASE_URL/versions" \
              -H "Authorization: Bearer $TOKEN" \
              -H "Content-Type: application/json" \
              -d "{
                \"candidate\": \"mytool\",
                \"version\": \"$VERSION\",
                \"platform\": \"$platform\",
                \"distribution\": \"OPENJDK\",
                \"url\": \"https://example.com/releases/mytool-$VERSION-$platform.zip\"
              }"
            echo "Published $platform"
          done
```

---

## Other Operations

### Delete a Version

```bash
curl -sf -X DELETE https://state.sdkman.io/versions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "candidate": "mytool",
    "version": "1.0.0",
    "platform": "UNIVERSAL",
    "distribution": "OPENJDK"
  }'
```

### Delete a Tag

```bash
curl -sf -X DELETE https://state.sdkman.io/versions/tags \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "candidate": "mytool",
    "tag": "latest",
    "platform": "UNIVERSAL"
  }'
```

---

## Error Reference

| Status | Meaning |
|--------|---------|
| `204`  | Success (no content) |
| `400`  | Validation error (check request body) |
| `401`  | Missing, invalid, or expired token |
| `403`  | Token valid but not authorised for this candidate |
| `404`  | Resource not found |
| `429`  | Rate limit exceeded on login (5 attempts/min per IP) |

---

## Platforms

| Platform | Identifier |
|----------|-----------|
| Linux x86_64 | `LINUX_X64` |
| Linux x86 | `LINUX_X32` |
| Linux ARM 64-bit | `LINUX_ARM64` |
| Linux ARM 32-bit (hard float) | `LINUX_ARM32HF` |
| Linux ARM 32-bit (soft float) | `LINUX_ARM32SF` |
| macOS x86_64 | `MAC_X64` |
| macOS ARM (Apple Silicon) | `MAC_ARM64` |
| Windows x86_64 | `WINDOWS_X64` |
| Platform-independent | `UNIVERSAL` |

---

## Need Help?

Join the SDKMAN! community on [Discord](https://discord.gg/sdkman) — head to the `#vendors` channel.
