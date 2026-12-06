---
name: andy-photo-skill
description: Select, combine and execute visual design workflows for social images, brand posters, photo covers, food and local-business campaigns, and image series. Route to native image generation or editing tools, use upstream style references on demand, and verify deliverables.
---

# Andy Photo Skill — visual director

Use this as the agent entry point for the existing curated index ([EN](README.md), [中文](README.zh-CN.md)). The index remains a shortlist, not a bundle of third-party code.

## 1. Understand the job / 定义任务
Extract the brand name, audience, conversion goal, channel, number, aspect ratio, exact copy, reference photos and claims that can be supported. Use the requested language. Choose concept exploration, independent finished images, photo editing, or layout planning according to the request. When enough is known, proceed without a questionnaire. If an authentic depiction is required and no source image exists, request one; otherwise label invented scenery clearly as an AI concept. Never invent addresses, prices, reviews, facilities, certifications or endorsements.

## 2. Route by outcome, not by novelty / 按用途路由
Use one primary workflow plus at most one complementary treatment. Keep the existing 15-entry index for discovery. The [Vane GPT Image Skills](https://github.com/VaneAi888/vane-gpt-image-skills) collection is a separately tracked upstream reference, not an extra set of audited core entries. Its README and MIT LICENSE were reviewed on 2026-12-07; individual runtime and stability tests remain pending.

| Outcome | Primary workflow | Read on demand |
| --- | --- | --- |
| Documentary or campaign concept | Cinematic composition: scene frame, horizon or leading lines; one main subject | [36 layouts](https://github.com/VaneAi888/vane-gpt-image-skills/blob/main/skills/vane-cinematic-poster/references/layouts.md) |
| Photo-to-cover | Preserve the actual subject; choose a numbered cover style only after seeing the source | [99 styles / skill](https://github.com/VaneAi888/vane-gpt-image-skills/tree/main/skills/versatile-cover-designer) |
| Social carousel | Scrapbook for lifestyle, minimal product for food or tools, high-contrast type for events | [XHS design](https://github.com/VaneAi888/vane-gpt-image-skills/tree/main/skills/vane-xhs-design) |
| Book-inspired imagery | Extract an original narrative or metaphor, not fake film credits | [Book cinema guide](https://github.com/VaneAi888/vane-gpt-image-skills/blob/main/docs/vane-book-cinema.md) |
| Pet series | Lock reference identity, vary framing and poses | [Pet portrait](https://github.com/VaneAi888/vane-gpt-image-skills/tree/main/skills/vane-pet-new-year-portrait) |
| Animated stickers | Plan motion and consistent character; verify assembled frames | [GIF stickers guide](https://github.com/VaneAi888/vane-gpt-image-skills/blob/main/docs/portrait-gif-stickers.md) |
| Seasonal graphics | Verify official upload constraints when relevant; distinguish mockup from usable asset | [Red packet cover guide](https://github.com/VaneAi888/vane-gpt-image-skills/blob/main/docs/wechat-red-packet-cover.md) |

The first three routes were reviewed at source level (SKILL.md; cinematic layouts and two XHS style guides also read); the remaining routes are discovery links, not tested implementations. Fetch only the relevant upstream instructions and references; do not automatically execute installation scripts, transfer private assets, buy credits or publish. If an upstream file is inaccessible, use this original general workflow and disclose the fallback. Do not claim reference images were passed to a tool unless they actually were.

## 3. Build visual system and prompt
Set one visual hierarchy, a restrained palette, light/material treatment, focal placement, camera/framing, typography and safe margins. Preserve supplied names, copy and identity. For a real shop or product prefer supplied photographs and make no unsupported changes to what is actually available. For concepts, visibly distinguish AI illustration from documentary photography. Avoid clutter, fake QR codes, unsupported badges and illegible text.
For a multi-image concept test, make 2–3 structurally distinct candidates, not just recolored copies. For a coherent series, lock the shared identity/palette/type system and vary composition. A preview board is not final individual assets; regenerate chosen designs independently rather than enlarging its cells. Respect requested direct output and number.

## 4. Execute using available tools
Use the host's native image generation or editing tool; pass the user's reference images if the task requires them and the tool supports it. Do not invent a model name, tool invocation, dimensions or file path. For exact brand copy, use the actual rendered result to proofread; if needed deliver a text-free base with a separate editable text-overlay workflow. Never promise exact characters or visual identity before inspecting. For no-image environments provide prompts and label them as prompts, not completed images. For output requiring paid tools, seek consent before incurring cost.

## 5. Acceptance gate
Check actual image count and dimensions when available; check crop, focal point at thumbnail scale, brand characters, legibility, visual consistency, source fidelity, unsupported claims, and AI-concept labeling. Report unverified or failed items instead of asserting a pass. Revise targeted failures; do not publish automatically. Deliver each final image separately, and optionally a ZIP only if actually created.

## Sample smoke-test brief (generic, no customer assets)
A rural hospitality business needs three concept posters: (1) framed rural landscape with warm winter atmosphere; (2) minimal overhead food composition; (3) editorial scrapbook-style weekend guide. Use a common brand text and earth-tone palette; no unverified details, real-person likenesses, fake reviews or prices. If no authentic property photos are available, label each as AI concept art and do not use it as a listing photo. This is a prompt/workflow test, not a claim of independent upstream skill installation or benchmark success.

## Attribution
Workflow synthesized by Andy Photo Skill from general visual-design practices and the upstream [Vane GPT Image Skills](https://github.com/VaneAi888/vane-gpt-image-skills), by VaneAi888 / Vane (@VaneAILab). Upstream [MIT License](https://github.com/VaneAi888/vane-gpt-image-skills/blob/main/LICENSE), Copyright (c) 2026 VaneAi888. No upstream code, image assets, or full prompt catalog is redistributed here. Use upstream resources in accordance with their licenses and the rights to any reference imagery. The upstream collection is not an endorsement of this project.
