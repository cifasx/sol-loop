Sol-loop

An open-source, reference-driven multi-agent development and quality assurance framework for Claude Code, Blender and Roblox Studio.

Sol-loop is designed to improve the reliability, visual accuracy and efficiency of AI-assisted 3D development through structured iteration, independent criticism, technical validation and persistent project memory.

Overview

AI-assisted development often suffers from inconsistent outputs, premature task completion, poor visual reference interpretation and excessive token consumption.

Sol-loop addresses these challenges by introducing a structured development lifecycle in which construction and quality assurance are separated into independent roles.

Rather than relying on a single agent to generate and approve its own work, Sol-loop establishes an iterative workflow with measurable acceptance criteria, independent auditing and evidence-based corrections.

Core Features

- Multi-agent orchestration: Separates construction from independent quality assurance.
- Single-writer architecture: Prevents conflicting modifications by multiple agents.
- Read-only critic: Introduces a fresh auditing agent during each review cycle.
- Reference-driven development: Requires visual references and defined acceptance criteria before construction begins.
- Technical quality gates: Defines checks for geometry, collisions, materials, textures and performance.
- Adaptive model budgeting: Supports different Claude model configurations to balance quality and consumption.
- Critic calibration: Records false positives, missed defects and recurring errors.
- Stagnation detection: Requires alternative approaches when consecutive iterations fail to improve quality.
- Prompt orchestration: Integrates with 4ghouls-prompter for structured research and prompt generation.
- Persistent project memory: Supports cross-session continuity through local state files and Obsidian.
- Native wake-mode support: Requests operating-system mechanisms to prevent interruptions during long development sessions without installing additional software.

Development Lifecycle

1. Collect and analyse visual references.
2. Structure research using 4ghouls-prompter.
3. Establish a measurable development contract.
4. Construct assets in controlled stages.
5. Execute available technical validation checks.
6. Perform constructor self-criticism.
7. Launch an independent read-only critic.
8. Verify reported defects.
9. Correct confirmed issues.
10. Repeat until acceptance criteria are satisfied.
11. Conduct a final inspection from previously unexplored angles.
12. Record results and technical decisions in persistent project memory.

Supported Workflows

Sol-loop is designed for:

- Roblox game development
- Blender 3D modelling
- Environment and level design
- Character and asset production
- Materials and shader development
- Collision and geometry validation
- Visual reference reconstruction
- Iterative AI-assisted quality assurance
- Long-running development sessions

Model Budget Profiles

Profile| Director / Constructor| Critic
High| Opus| Sonnet or Haiku
Medium| Sonnet| Haiku
Low| Sonnet| Haiku
Experimental| Haiku| Haiku

Model availability and effort settings depend on the user's Claude environment.

Installation

Copy the Sol-loop skill directory into your Claude Code skills directory.

Install the accompanying 4ghouls-prompter skill before invoking Sol-loop.

Once both skills are available, invoke "/sol-loop" within Claude Code and provide your development objective alongside relevant visual references.

Blender and Roblox Studio integration requires appropriate tools and permissions within your development environment.

Project Status

Sol-loop is currently in beta.

The framework is implemented primarily through structured agent instructions. Automated enforcement, technical validation and tool availability depend on the connected development environment.

The project aims to make advanced AI-assisted production workflows more accessible to independent developers, small game studios and creators without extensive programming experience.

Roadmap

- Automated geometry and collision validation scripts
- Improved visual reference interpretation
- Enforced read-only critic permissions
- Model consumption benchmarking
- Configurable iteration and spending limits
- Expanded Blender and Roblox Studio integrations
- Reproducible development examples
- Improved multilingual documentation
- Simplified plugin installation
- Community-driven workflow improvements

Contributing

Contributions, bug reports, workflow improvements and real-world testing results are welcome.

Developers are encouraged to submit reproducible examples, report limitations and propose improvements through GitHub Issues and Pull Requests.

Licence

Distributed under the MIT Licence.

Disclaimer

Sol-loop is an independent community project and is not officially affiliated with Anthropic, Blender, Roblox Corporation or Obsidian.

AI-generated outputs should always be independently verified before production deployment.

---

Looping by Sol, beta.

Building more reliable AI-assisted development workflows through structured iteration, independent criticism and continuous improvement.
