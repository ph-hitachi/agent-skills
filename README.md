# My Agent Skills

A collection of reusable **Agent Skills** (`SKILL.md`) aligned with the open [Agent Skills](https://agentskills.io) standard — compatible with **Antigravity**, **Claude Code**, and **skills.sh**.

## Structure

```text
my-agent-skills/
├── README.md
├── LICENSE
└── skills/
    └── pre-change-check/
        ├── SKILL.md
        └── references/
            └── pre-change-script.md
```

## Installation

Once pushed to a public GitHub repository, install with `npx skills`:

```bash
# List available skills
npx skills add <your-username>/my-agent-skills --list

# Install into your project
npx skills add <your-username>/my-agent-skills
```

## Publishing to `skills.sh`

1. Initialize and push this folder to a **public** GitHub repository:
   ```bash
   cd my-agent-skills
   git init
   git add .
   git commit -m "Initial agent skills repo"
   git branch -M main
   git remote add origin https://github.com/<your-username>/my-agent-skills.git
   git push -u origin main
   ```
2. Install once using `npx skills add <your-username>/my-agent-skills` so it is indexed with the open ecosystem.
