# Claude Skills

A collection of custom skills for [claude.ai](https://claude.ai) designed to streamline information retrieval and automate specific tasks.

## Installation

1. Go to the **Upload a plugin/skill** menu on claude.ai.
2. Upload your desired skill file.
3. Supported formats: `.skill`, `.zip`, or `.md` (must include `SKILL.md` or `.claude-plugin/plugin.json`).

## Available Skills

### `darurat.skill`
Provides instant access to emergency contact numbers across Indonesia—including police, fire department (*damkar*), ambulance, Basarnas, BPBD/BNPB, and local regional services.

* **Triggers:** Activates automatically when a message starts with or contains `"darurat"` (e.g., `"darurat Bandung"`, `"/darurat Medan"`), asks for emergency numbers, or reports fires, accidents, crimes, missing persons, and disasters.
