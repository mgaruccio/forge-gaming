# forge-gaming

Claude Code plugin for Linux gaming skills.

## Structure

- `skills/` — Claude Code skills (each in its own directory with SKILL.md)

## Skills

- `enhancing-game-visuals` — ReShade (DX games) and vkBasalt (Vulkan games) post-processing for Steam/Proton games, with hardware-aware research and shader recommendations

## Conventions

- Skills follow forge plugin conventions (YAML frontmatter, markdown headings, progressive disclosure)
- Reference files in `references/` subdirectory, linked from SKILL.md
- General-purpose: no hardcoded paths or system-specific assumptions
