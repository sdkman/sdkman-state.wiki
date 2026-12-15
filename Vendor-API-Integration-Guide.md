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
| `429`  | Rate limit exceeded (5 attempts/min) - wait and retry |

### Step 2: Use the Token

Include the token as a Bearer token in the `Authorization` header:

```bash
TOKEN="eyJhbGciOiJIUzI1NiIs..."

# Publish a version
curl -s -X POST https://state.sdkman.io/versions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "candidate": "gradle",
    "version": "9.7.1",
    "platform": "UNIVERSAL",
    "url": "https://services.gradle.org/distributions/gradle-9.7.1-all.zip"
  }'
```

> Most candidates ship a single, platform-independent distribution — use `"platform": "UNIVERSAL"` and omit `distribution` (that field is Java-specific, for vendors like `TEMURIN` or `CORRETTO`). See [Universal Releases](#universal-releases) vs [Multi-Platform Releases](#multi-platform-releases) below for when each applies.

**Success:** `204 No Content`

### Step 3: Handle Token Expiry

Tokens expire after **10 minutes**. There are no refresh tokens - simply request a new one:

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
    "candidate": "gradle",
    "version": "9.7.1",
    "platform": "UNIVERSAL",
    "url": "https://services.gradle.org/distributions/gradle-9.7.1-all.zip"
  }'
```

---

## Integration with GitHub Actions

> **Recommended:** use [`sdkman-release-action`](#using-sdkman-release-action-recommended)
> below. It handles login and the token for you. The raw `curl` steps in this
> section are for pipelines that can't use the action.

Store your credentials as repository secrets:

- `SDKMAN_VENDOR_EMAIL` - your vendor email
- `SDKMAN_VENDOR_PASSWORD` - your vendor password

### Universal Releases

Most candidates (Gradle, Maven, Ant, SBT, and the like) ship a single, platform-independent archive. Publish once with `platform: UNIVERSAL` and no `distribution`:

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
              "candidate": "gradle",
              "version": "${{ github.event.release.tag_name }}",
              "platform": "UNIVERSAL",
              "url": "https://services.gradle.org/distributions/gradle-${{ github.event.release.tag_name }}-all.zip"
            }'
```

> **Note:** `::add-mask::` ensures the token is redacted from workflow logs.

### Multi-Platform Releases

For candidates that ship separate binaries per OS/architecture, authenticate once and publish each platform. (Java is not published this way: Java versions come from the Foojay DISCO integration.)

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
                \"candidate\": \"my-tool\",
                \"version\": \"$VERSION\",
                \"platform\": \"$platform\",
                \"url\": \"https://github.com/myorg/my-tool/releases/download/$VERSION/my-tool-${platform}.zip\"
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
    "candidate": "gradle",
    "version": "9.7.1",
    "platform": "UNIVERSAL"
  }'
```

### Delete a Tag

```bash
curl -sf -X DELETE https://state.sdkman.io/versions/tags \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "candidate": "gradle",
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

## Using sdkman-release-action (recommended)

[`sdkman-release-action`](https://github.com/sdkman/sdkman-release-action) `v1` publishes to the State API. It logs in with your vendor email and password, handles the token, and fails the step with a clear message if login or publish goes wrong. No `curl`, no token management.

```yaml
      - name: Publish to SDKMAN!
        uses: sdkman/sdkman-release-action@v1
        with:
          email: ${{ secrets.SDKMAN_VENDOR_EMAIL }}
          password: ${{ secrets.SDKMAN_VENDOR_PASSWORD }}
          candidate: my-tool
          version: ${{ github.event.release.tag_name }}
          url: https://github.com/myorg/my-tool/releases/download/${{ github.event.release.tag_name }}/my-tool-${{ github.event.release.tag_name }}.zip
          tags: stable, latest
```

- `platform` defaults to `UNIVERSAL`. For platform-specific builds, run one step per platform (e.g. `platform: LINUX_X64`).
- `tags`: use `stable, latest` for a release that should become the default, and `latest` only for a pre-release so the default stays put. Sending tags replaces the version's tag set; leave `tags` out to keep existing tags. See [Tags, `latest` and the Default Version](https://github.com/sdkman/sdkman-state/wiki/Tags-and-Defaults).
- Optional inputs: `checksum-md5`, `checksum-sha-256`, `checksum-sha-512`, `visible`.

Publishing is an upsert, so re-running a job for the same release overwrites it instead of failing. The full list of inputs is in the action's [README](https://github.com/sdkman/sdkman-release-action#inputs).

---

## Need Help?

Join the SDKMAN! community on [Discord](https://discord.gg/y9mVJYVyu4) - head to the `#vendors` channel.
