# Third-party notices

Files under `.claude/agents/`, `.claude/skills/` and `docs/threejs-reference/` are adapted from the projects below
(shallow clones taken on the date this was set up). Each is used under its licence; the copyright notices are kept here.
Adaptations: plugin prefixes removed, framework-only front-matter fields removed, a project-adaptation note added to the
game-studio agents, descriptions of `ecc-*` agents changed to "only when asked".

| Project | Used for | Licence | Commit |
|---|---|---|---|
| Donchitos/Claude-Code-Game-Studios | 20 agents | MIT, (c) 2026 Donchitos | abc0de7 |
| obra/superpowers | 12 skills | MIT, (c) 2025 Jesse Vincent | 522986d |
| nextlevelbuilder/ui-ux-pro-max-skill | `ui-ux-pro-max` skill | MIT, (c) 2024 Next Level Builder | fc9f19d |
| affaan-m/everything-claude-code | 6 agents (`ecc-*`) | MIT, (c) 2026 Affaan Mustafa | 98f77d1 |
| heagandev/threejs-agent-starter | `docs/threejs-reference/` sheets, design ideas | MIT, (c) 2025 heagan.dev | 0865eaa |
| NafisRayan/3D-Game-Template-Ultimate | design ideas only (no files copied; it has no licence) | none | afe1586 |
| upstash/context7 | MCP server configuration (the hosted service) | MIT, (c) 2021 Upstash, Inc. | 9f2004b |
| thedotmack/claude-mem | plugin registration (installed by Claude Code, not vendored) | Apache-2.0 | ed1d2bc |

MIT licence text: permission is granted to use, copy, modify, merge, publish, distribute and sell copies, provided the
copyright notice and permission notice are included in all copies or substantial portions of the software; the software
is provided "as is", without warranty of any kind.

## Game assets shipped in `neon-bay-3d/public/`

| Asset | Files | Source | Licence |
|---|---|---|---|
| Asphalt 02 (Rob Tuytel) | `tex/asphalt_color.ktx2`, `tex/asphalt_normal.ktx2` | polyhaven.com/a/asphalt_02 | CC0 |
| Concrete Pavement (Charlotte Baglioni) | `tex/sidewalk_color.ktx2`, `tex/sidewalk_normal.ktx2` | polyhaven.com/a/concrete_pavement | CC0 |
| Asphalt 04 (Sergej Majboroda, Jenelle van Heerden) | `tex/concrete_*.ktx2` | polyhaven.com/a/asphalt_04 | CC0 |
| Basis Universal transcoder (via three.js) | `basis/basis_transcoder.js`, `.wasm` | three/examples/jsm/libs/basis | Apache-2.0 |

The textures are the 1k JPG downloads, resized (normal maps to 512 px) and encoded to KTX2 (Basis ETC1S for colour and
roughness, UASTC for normals) with the `ktx2-encoder` npm package; CC0 needs no attribution, the credits are kept anyway.
