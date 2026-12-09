<img src="../../assets/bridge/logo-primary.png" alt="BRIDGE" width="240">

<img src="../../assets/providers/openai.png" alt="openai" width="48">

# OpenAI / ChatGPT installation

Status: experimental; runtime verification pending. `SKILL.md` is the native entry point. Installation makes the BRIDGE instructions and shared core available to ChatGPT; it does not guarantee native slash-command registration.

## 1. Prepare

Obtain [SKILL.md](SKILL.md) and the six complete specifications from the [shared core](../../core/). Prepare a local folder named `bridge` containing SKILL.md and a `core/` subfolder containing the six unchanged core Markdown files. Do not copy learner data, scripts or credentials. The repository remains the authoritative source; no installation archive is distributed here.

## 2. Install

1. Open ChatGPT and select **Plugins** in the sidebar, then **Skills** in the Plugin Directory, if available.
2. Use the available skill editor or **Add → Create with chat** to provision SKILL.md as the entry point and the six core files as supporting resources, preserving the `core/` paths. If the host supports selecting a local skill folder, select the prepared `bridge/` folder instead.
3. Follow the actual scan, review and installation prompts. Do not bypass a blocked scan. Keep the skill private.
4. Confirm the installed skill is named `bridge` and all six complete core files are accessible. If the interface requires an archive or cannot preserve the resources, record BLOCKED and review the installation mechanism separately. Do not substitute summaries.

## 3. Verify

Start a fresh chat with the installed skill available. Try `/bridge help` and `@bridge help`. If the host offers a skill picker, select `bridge` there and submit `help`. Follow [VERIFY.md](VERIFY.md). Native invocation support must be observed, not assumed.

## 4. Availability and restrictions

OpenAI documents Skills for eligible Business, Enterprise, Healthcare and Edu workspaces, subject to settings. If Skills or upload is unavailable, record BLOCKED; a personal account is not guaranteed access. An exploratory private Project may use SKILL.md as project instructions and the six files as references, but is not a native skill installation and cannot certify native invocation.

No connected apps, arbitrary code execution, external writes or background tasks are authorized. Host-level tool availability may not be configurable; instruction restrictions are not a security sandbox. If approved artifact creation is unavailable, return inline output and disclose the limitation. Do not use real learner data before verification.

Official reference: [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), checked 2026-12-09. Direct provisioning and resource layout acceptance remain to be tested.

[Provider overview](README.md) · [Verification](VERIFY.md) · [Shared core](../../core/)

[Home](../../README.md) · [Guide](../../GUIDE.md)
