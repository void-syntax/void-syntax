# Asim — GitHub profile SVG pack (v3)

A fixed and rebuilt set of seven independent SVG panels based on the supplied resume and the visual reference banner.

## Files

1. `01-hero.svg` — wide hero banner inspired by the reference: grid background, profile intro, a central security shield connected to network nodes, animated packet paths and small labels. Combines **networking + security + programming** in one visual.
2. `02-domains.svg` — three clearly separated domains: Networking, Security and Programming, each with its own visual language.
3. `03-toolkit.svg` — workbench grouping systems, network analysis, security testing and developer workflow.
4. `04-programming.svg` — terminal/editor panel for Python, C, C++, Bash and SQL.
5. `05-projects.svg` — four project cards with unique mini-icons and resume-based descriptions.
6. `06-education-events.svg` — Odlar Yurdu University and participation timeline.
7. `07-languages.svg` — spoken languages and levels.

## Add to your GitHub profile

Upload all SVG files to your profile repository (for example, `void-syntax`) and paste this into `README.md`:

```md
<p align="center">
  <img src="./01-hero.svg" alt="Asim — Computer Engineering" width="100%">
</p>

<p align="center">
  <img src="./02-domains.svg" alt="Networking, security and programming" width="100%">
</p>

<p align="center">
  <img src="./03-toolkit.svg" alt="Technical toolkit" width="100%">
</p>

<p align="center">
  <img src="./04-programming.svg" alt="Programming languages" width="100%">
</p>

<p align="center">
  <img src="./05-projects.svg" alt="Selected projects" width="100%">
</p>

<p align="center">
  <img src="./06-education-events.svg" alt="Education and events" width="100%">
</p>

<p align="center">
  <img src="./07-languages.svg" alt="Spoken languages" width="100%">
</p>
```

## Accuracy notes

- Resume-based items: Computer Engineering at Odlar Yurdu University; Linux administration, shell scripting, homelab management, system automation, TCP/IP, network management, basic cybersecurity, network discovery/scanning; Git, Vim/Neovim, Linux CLI, Docker; Python, C, C++, Bash, SQL; four listed projects; event participation; language levels.
- Nmap, Burp Suite, Wireshark, Wazuh and OWASP ZAP were included because you requested them in the earlier conversation. The resume itself does not list them, so the pack presents them as a separate security-tooling set, not as resume-verified proficiency.
- Phone number and email are omitted from public graphics.
- SVG motion uses SMIL animation. GitHub generally displays SVG images, but animation behavior can vary by client/browser; all important information remains visible in static form.

## Changes in v3

- `01-hero.svg`: removed the HOMELAB tag; the BAKU, AZ tag moved up from the bottom edge.
- `02-domains.svg`: networking graph no longer touches the heading; shield fits inside its card; the dashed ring now rotates around its own centre (it used to orbit the card corner and spill out); connectors moved into the gaps between cards.
- `03-toolkit.svg`: icons no longer collide with titles (all moved to the bottom-right corner); Developer Flow icon is now a git-branch glyph.
- `04-programming.svg`: code is laid out on a fixed monospace grid, so the blinking cursor always sits at the end of the last line regardless of the viewer's font.
- `06-education-events.svg`: the pulse now marks the latest event instead of a random one in the middle.
- `07-languages.svg`: four equal columns inside the content margins (Turkish no longer overflows); bars sit under the labels and fill in with a short animation.
- All panels: added Helvetica/sans-serif font fallbacks.
