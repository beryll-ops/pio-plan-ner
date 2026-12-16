# 0001. PWA instead of native apps

- Status: Accepted
- Date: 2026.12.11

## Context

App is being created and maintained as a hobby, I need something, that works for 2 people, on 4 different OSs (Linux, Win, iOS, Android) and is relatively easy to maintain as a solo dev.

## Considered Options

1. Native apps for each system
    - [+] would work excelently
    - [+] could use native features ie. widgets
    - [-] time required to learn
    - [-] complexity of different architectures
    - [-] required dev account for iOS (99$/year)

2. TWA
    - [+] cool for Android
    - [-] still no widgets
    - [-] I'm totally unfamiliar with this technology

3. PWA
    - [+] I'm already familiar with it
    - [+] Ease of use on each system
    - [+] Most complex tasks are already handled by the browser
    - [+] Efficient solution for 1 dev 4 OS situation
    - [-] No widgets

## Decision

I choose option 3. PWA because it's pros completely outweighs concurent options. It is the only one that I can keep up with.

## Consequences

No widgets and lack of interactions with system level things.
