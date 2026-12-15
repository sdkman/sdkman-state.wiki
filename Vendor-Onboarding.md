# Vendor Onboarding

SDKMAN! lets SDK vendors publish their releases directly onto the platform, so
that millions of developers can install them with a single `sdk install`
command. This page explains who qualifies, how to get set up, and where to go
next.

If you just want to publish versions and already have an account, jump to the
[Vendor API Integration Guide](https://github.com/sdkman/sdkman-state/wiki/Vendor-API-Integration-Guide).

---

## Which path applies to you?

There are three distinct routes onto SDKMAN!, and picking the right one saves
everyone time.

### ☕ Java distributions: nothing to do

Every Java distribution on SDKMAN! (Temurin, Corretto, Zulu, GraalVM, Liberica,
and the rest) is sourced automatically from the [Foojay DISCO API](https://api.foojay.io),
which pushes new builds to us directly.

**You do not use the vendor API for Java.** If a Java version is missing, it
usually means DISCO hasn't picked it up yet - raise it with the
[Foojay DISCO project](https://github.com/foojayio/discoapi) or the distribution
vendor.

Want to add a **new JDK distribution** to SDKMAN!? Come and talk to us in the
**#vendors** channel on [Discord](https://discord.gg/y9mVJYVyu4) and we'll help you
get it onboarded.

### 📦 Vendor-managed candidates: use the API

If you maintain a JVM SDK other than Java (such as a build tool, language,
framework, or CLI) and you want to publish your own releases as they happen,
you're a **vendor-managed candidate**. You get an account and publish versions
yourself through the SDKMAN! State API.

This is what the rest of this guide is about. See
[Getting started as a vendor](#getting-started-as-a-vendor) below.

### 🆕 A candidate that isn't on SDKMAN! yet

If your SDK isn't a candidate on SDKMAN! at all, it needs to be created first.
See [Requesting a new candidate](#requesting-a-new-candidate).

### 🚫 What doesn't qualify

SDKMAN! is focused on the **JVM ecosystem**. A tool qualifies if it's either
built on the JVM or directly serves JVM developers (build tools, JVM languages,
frameworks, and the like).

Tools with no connection to the JVM universe are **out of scope** - for example
Go, Rust, Node.js, Python, or Ruby toolchains. They're excellent tools; they
just belong with ecosystem-specific managers rather than SDKMAN!. If you're not
sure which side of the line your project falls on, ask in the **#vendors**
channel on [Discord](https://discord.gg/y9mVJYVyu4) before applying and we'll let
you know.

---

## Requesting a new candidate

Before any versions can be published, the candidate itself must exist in the
SDKMAN! registry (this is what drives `sdk list`).

New candidates are registered through **[sdkman-contrib](https://github.com/sdkman/sdkman-contrib)**.
Install the `contrib` tool (`sdk install contrib`), run
`contrib new register <identifier>` in a fork of sdkman-contrib, fill in the
file, run `contrib check`, and open a pull request. The
[README](https://github.com/sdkman/sdkman-contrib#readme) has the full steps. The
registration needs:

- **Candidate identifier** - lowercase, letters and digits only, max 20
  characters (e.g. `gradle`, `springboot`). This is what users type:
  `sdk install <identifier>`.
- **Display name** - e.g. `Gradle`, `Spring Boot`.
- **Description** - a short paragraph saying what your SDK is and does. See
  [Writing the description](#writing-the-description) below.
- **Website URL** - an `https://` link to your project's homepage.

Once the registration is merged and applied, the candidate exists in SDKMAN!.
Then follow [Getting started as a vendor](#getting-started-as-a-vendor) to get
the vendor account you'll publish your releases with.

### Writing the description

The description shows in full in `sdk list`, wrapped at 80 columns, so its
length is how many lines a user reads. Every candidate follows the same house
style:

- **Open with the product name.** `Micronaut is...`, not `A framework that...`.
- **One to three sentences**, which comes out at 2-5 lines in `sdk list`. Three
  lines is typical.
- **End with a full stop.** No exclamation marks.
- **Stick to the facts.** Say what it is and what it does. Skip the marketing,
  first-person voice (`we`, `our`), and `Name - tagline` titles.
- **Plain ASCII, one paragraph.** Line breaks are joined, and `™`, `®`, `(tm)`
  and `(R)` are removed.

For example:

> Micronaut is an open source microservice framework for the JVM. It resolves
> dependency injection and configuration at compile time, giving fast startup
> and a low memory footprint.

We may edit a description to fit this style before registering it, keeping
your factual claims intact.

---

## Getting started as a vendor

1. **Request access.** Join us on [Discord](https://discord.gg/y9mVJYVyu4) and start
   a new thread in the **#vendors** channel introducing your project: what it is,
   who's behind it, and what you'd like to publish. If your candidate doesn't
   exist yet, register it first (see
   [Requesting a new candidate](#requesting-a-new-candidate)). Prefer email? Reach us at [info@sdkman.io](mailto:info@sdkman.io).
2. **Share a public PGP key.** Our preferred way to deliver credentials securely
   is encrypted over PGP. Sending an
   [armoured public PGP key](https://www.gnupg.org/gph/en/manual/x56.html)
   (`gpg --armor --export`) is the smoothest path; if that's tricky for you, say
   so and we'll sort out a secure alternative.
3. **We provision your account.** You'll receive a vendor email and a generated
   password (encrypted to your PGP key), scoped to the specific candidate(s)
   you're authorised to publish. Store it somewhere safe.
4. **Integrate.** Follow the
   [Vendor API Integration Guide](https://github.com/sdkman/sdkman-state/wiki/Vendor-API-Integration-Guide)
   to authenticate (JWT) and publish versions - with `curl` and GitHub Actions
   examples.

---

## Reference

- **[Vendor API Integration Guide](https://github.com/sdkman/sdkman-state/wiki/Vendor-API-Integration-Guide)** - auth + publishing, step by step
- **[Well-formed SDK Archives](https://github.com/sdkman/sdkman-state/wiki/Well-formed-SDK-Archives)** - how to lay out your distribution archive
- **[Platform and Distribution Reference](https://github.com/sdkman/sdkman-state/wiki/Platform-and-Distribution-Reference)** - the exact platform and distribution values
- **[Tags, `latest` and default](https://github.com/sdkman/sdkman-state/wiki/Tags-and-Defaults)** - how the default/stable version works now
- **[Migrating from the old Vendor API](https://github.com/sdkman/sdkman-state/wiki/Migrating-from-the-old-Vendor-API)** - if you were on the old Consumer-Key API
- **[API Reference](https://github.com/sdkman/sdkman-state/wiki/API-Reference)** - Swagger UI + OpenAPI spec

Questions? The **#vendors** channel on [Discord](https://discord.gg/y9mVJYVyu4) is
the fastest way to reach us.
