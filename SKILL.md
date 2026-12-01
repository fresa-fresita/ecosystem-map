---
name: ecosystem-map
description: Build an ecosystem map for a company, product or service from public sources, delivered as a plain black PDF with the map, an actor table, breakpoints and numbered sources.
---

# Ecosystem Map

Use this when the user wants an ecosystem map: a diagram of the actors and parts behind a service, and how they depend on each other. The goal is to see the service as one connected system and to find the places where information or responsibility fails to pass between parts.

## Before starting
Ask once, grouped in one prompt:
1. Scope: whole company, one product, or one service.
2. Level: high level (strategy and the big picture) or detailed (specific fixes and improvements).
3. State: current state (default), or a future ideal state.
4. Sources: public web only (default), or public web plus what the user tells you.
5. Whether the company is the user's employer. If so, use public sources only so nothing internal ends up in the document.

## Research
- Run separate searches for each group of actors, not one combined query.
- Check that the company is the right one. Names are often shared (for example two companies with the same name in different countries). Say which one you used.
- Prefer the company's own pages, press releases and filings. Use news and reviews for the customer view and for pain points.
- When sources conflict, do not pick one silently. Record the conflict on the notes page.
- Use no exact figures from a source you cannot cite.

## Build the map
1. State the goal and the scope in one line.
2. List every actor that makes the service work. Mark each as frontstage (the customer sees it) or backstage (the customer does not) in the actor table. Cover customers, employees, contractors, suppliers, partners, regulators and supporting organizations.
3. For each actor note four things: its practice (what it does or delivers), the information it needs or shares, the tools and channels it uses, and who or what it interacts with.
4. Put the service at the center. Place the most important actors on the inner ring and supporting actors on rings further out. Group actors by role when the system is large.
5. Draw a dependency line wherever one actor relies on another. Label each line with what passes along it (information, responsibility, product, payment).
6. Find breakpoints: lines where something is needed and may not arrive, or where no one clearly owns the handover.
7. Add user pain points where public sources show them.
Mark a line or an actor that is reasoned and not stated in a source as (inferred). List what is not public in the place where it belongs.

## Output
PDF, landscape letter, two pages.
- Page 1: the map. The service in the center and 2 to 4 concentric dashed rings around it. Each actor sits on a ring with a short bold label, and the most important actors are on the inner ring. Dependencies are curved dashed lines between actors, with a short label for what passes along each line. Breakpoints are marked with a numbered tag. Simple black outline shapes may stand in for icons.
- Page 2: an actor table (actor, practice, information, tools and channels), then the breakpoints with a short note on cause and effect, then gaps and conflicts in the public information, then numbered sources with active links.
- Formatting: plain black text only, one font size throughout (about 9 pt), bold only for titles and the service name, no italics, no color except blue for clickable links, full page width with straight margins.
- Check page 1 by rendering it to an image. No label may overlap a line or another label, and every actor must fit on the page.

## Finish
Send the PDF with one or two sentences on the main finding, such as the most important breakpoint. Do not recap the steps. Say that the map is a snapshot and goes out of date as the service changes.
