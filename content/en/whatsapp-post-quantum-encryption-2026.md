---
title: "WhatsApp is adding encryption built to resist future quantum computers. Here's what changes, and what you won't see"
date: 2026-12-28
slug: whatsapp-post-quantum-encryption-2026
category: smartphones-gadgets
world: techhigh
type: news
excerpt: "Meta has started adding hybrid protection against future quantum computers to WhatsApp's end-to-end encryption, beginning with one-to-one messages on mobile and web. It turns on by default, it doesn't replace the existing encryption, and there's no setting to switch on. The atom icon that was tested didn't ship, so you can't tell which chats are already covered."
image: img/posts/whatsapp-post-quantum-encryption-2026-hero.webp
image_alt: "A transparent glass padlock with colorful layers, on a surface lit by blue lines"
image_credit: "Image: Engineering at Meta"
image_credit_url: "https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/"
source_links:
  - "https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/"
  - "https://wabetainfo.com/whatsapp-is-rolling-out-post-quantum-encryption-for-messages/"
---

End-to-end encryption on WhatsApp means only the people in a chat can read the messages. The concern being discussed now is a future one: a powerful enough quantum computer could break some of the algorithms used to create encryption keys. Computers like that don't exist yet, but an attacker could save encrypted traffic today and try to open it later.

On December 21, Meta wrote on its engineering blog that it is speeding up its move to encryption that can resist quantum computers. One example: the connection between the apps and WhatsApp's messaging servers already uses this kind of hybrid protection at the transport layer. Meta has also started adding hybrid post-quantum protection to WhatsApp's end-to-end encryption, starting with one-to-one messages on mobile and web. More surfaces and platforms are due in the first half of 2027.

![Timeline of post-quantum encryption on WhatsApp: already used for the connection to the servers, text messages in individual chats, some group chats, and calls and more later](img/posts/whatsapp-pqc-timeline-en.webp "What's already on and what's coming, according to Meta and WABetaInfo, December 2026. Graphic: TechSite")

## What "hybrid" means

According to WABetaInfo, WhatsApp combines a classical algorithm with one designed to resist quantum computers. If one of them fails, the other can still protect the messages. The new protection doesn't replace end-to-end encryption. It updates the algorithm behind it.

Meta didn't say in this post which specific algorithm is going into WhatsApp's end-to-end encryption, so we won't guess.

## What's reaching users

On December 24, WABetaInfo reported that the protection is rolling out on Android, iPhone and web, and that it's available to some users. According to that report:

- For now it covers text messages in individual chats.
- It's slowly reaching messages in some group chats as well.
- Based on their research, calls are expected to get the protection over the coming months.
- It works by default. There's no new option to turn on.
- It also applies to messages sent from WhatsApp Web, and to the stable version of the app, as well as the beta.

The rollout is gradual, so it may take a while before everyone has it.

## Why there's no mark on the message

WABetaInfo previously wrote that WhatsApp was testing an atom icon to mark messages protected with post-quantum encryption. That icon didn't make it into the release users are getting. So you can't look at a chat and tell whether a message already has the new layer.

What stays the same: you can still verify encryption for messages and calls from the chat info screen, as before.

![What the new encryption doesn't solve: cloud backups, messages already stored, a mark on the message, and two-step verification and screen lock](img/posts/whatsapp-pqc-check-en.webp "Everyday risks stay the same. Graphic: TechSite")

## What this doesn't change

The update doesn't make WhatsApp immune to every problem. It targets a future threat to the algorithms, not a stolen phone, a message sent to the wrong person, or someone looking at your screen.

Meta didn't say cloud backups are included at this stage, so we won't assume they are. And there's nothing to do on your side: no switch, and no need to install another app. Just keep WhatsApp updated.

In Israel it's the same as everywhere else. The protection arrives account by account, gradually, with no special notice and no cost.
