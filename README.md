# Aurelia Client

**Aurelia Client** is a next-generation, high-performance desktop launcher for **Minecraft Java Edition**, engineered over **many months of dedicated development, architectural iteration, and rigorous refinement** in **Rust**. Designed from the ground up with memory safety, deterministic state transitions, zero-cost abstractions, high-concurrency asynchronous networking, and a meticulously crafted modern user interface, **Aurelia Client** has reached the **final stretch** of development amid **active beta testing**. What started as a long-term engineering vision now brings together a sleek, high-polish visual experience, deep instance and profile orchestration, automated runtime and modpack pipelines, and resilient authentication workflows for legitimate players and power users alike.

## Months of Engineering & Reaching the Final Stretch

Building a modern desktop game launcher from scratch takes far more than stitching together basic process invocation—it demands months of iterative design, edge-case debugging, state machine hardening, and UX polishing:

- **Months of Iterative Architecture & Rust Systems Work:** Over many months of continuous development, the core engine has been crafted and refined in **Rust** to deliver minimal idle and active memory footprint, predictable performance, structured error handling, and non-blocking background execution without UI stalls.
- **From Early Prototypes to Active Beta Testing:** After months of internal prototyping, refactoring, and stress-testing across real-world scenarios, **Aurelia Client** is now in **active beta testing**, validating startup speed, asset integrity, profile isolation, and day-to-day usability under realistic workloads.
- **Final Stretch Polish & Production Readiness:** The project is now in its **final stretch**, focusing on fine-tuning UI polish, smoothing edge-case transitions, hardening error diagnostics, completing the migration to local loopback authentication via `http://localhost`, and finalizing official App ID approval so users get a seamless end-to-end experience.

## Highlights, UI Craft & Feature Set

- **Rust-Powered Performance Core:** Built in **Rust** for low overhead, safe concurrency, parallel asset and library downloads, integrity verification, and responsive execution even while heavy downloads or instance setups run in the background.
- **Refined Modern Interface & UX:** Crafted with a cohesive, dark-mode-first visual identity, crisp typography and layout hierarchy, instant navigation, clear status feedback, and an interface built to feel modern, fast, and uncluttered.
- **Multi-Profile & Isolated Instance Management:** Manage separate instances with custom Minecraft Java Edition versions, isolated game directories, tailored JVM flags, configurable memory limits, automatic or managed Java runtime selection, and fast profile duplication.
- **Modding, Loaders, Shaders & Content Workflows:** Streamlined support for mod loaders, curated mod setups, resource packs, shader configurations, and instance-level overrides kept neatly separated from global directories.
- **Resilient Diagnostics & State Clarity:** Structured logging and explicit user-facing status handling ensure that network hiccups, configuration issues, or pending API approvals are surfaced clearly rather than failing silently.

## Microsoft Entra ID, Xbox Live, XSTS & Minecraft Authentication Pipeline

**Aurelia Client** implements a multi-stage authentication pipeline designed for public desktop applications using **Microsoft Entra ID** (`f9390fd1-3341-43c5-84f0-cb63bf195b36`) and `http://localhost` loopback redirection, completing the transition from manual device flows to seamless local browser authentication:

1. **Public Client Registration & Loopback Redirects:** Registered as a public desktop client supporting personal Microsoft accounts (`consumers`) with public client flows enabled and `http://localhost` redirect handling—avoiding embedded client secrets in distributed binaries.
2. **Transition to Localhost Authorization Flow:** Evolving from manual device code entry (`oauth20_remoteconnect.srf`) to a streamlined local loopback flow on `http://localhost`, allowing players to authenticate cleanly in their browser and return control directly to the launcher.
3. **Xbox Live & XSTS Token Exchange:** Exchanges the Microsoft identity token with Xbox Live authentication services (`user.auth.xboxlive.com`) and requests an **XSTS** token (`xsts.auth.xboxlive.com`) scoped for Minecraft services.
4. **Minecraft Services Session & Profile Resolution:** Exchanges the XSTS token with `api.minecraftservices.com` to obtain the Minecraft authentication token, verify **Minecraft Java Edition** ownership, and fetch player profile data.
5. **Explicit Review & Error State Handling:** Handles service responses explicitly—including clear diagnostics for `HTTP 403` app registration review states (`https://aka.ms/AppRegInfo`) while official App ID approval is being finalized in the home stretch.

## Compliance, Security & Fair Play

- **Legitimate Microsoft Accounts Only:** **Aurelia Client** is built exclusively for legitimate players signing in with valid Microsoft accounts that own **Minecraft Java Edition**. Offline or cracked account modes are not supported.
- **Public Client Security Posture:** No confidential client secrets are embedded inside client builds, and authentication flows follow public desktop client best practices.
- **Guidelines Alignment:** Developed in alignment with the Minecraft Usage Guidelines and Microsoft identity platform standards.

## Project Status & Overview

- **Project Name:** Aurelia Client (`Aurelia-Client`)
- **Maintainer:** `orzechhh`
- **Milestone Status:** Final stretch after months of development — active beta testing, UI & Rust core refinement, `http://localhost` OAuth flow rollout, and Mojang/Microsoft App ID review.
