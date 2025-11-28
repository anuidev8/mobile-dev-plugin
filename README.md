# Mobile Dev Toolkit

Complete React Native/Expo development toolkit with UI/UX, testing, and scalability patterns for Claude Code.

Includes support for modern React Native animation libraries: Reanimated 3, Moti, Skia, and Lottie.

## Features

### Agents
- **UI Designer** - Expert in mobile UI/UX design patterns and best practices
- **Architecture Specialist** - Mobile app architecture, state management, and scalability
- **Tester** - Comprehensive testing strategies for mobile applications

### Skills
- **Microinteraction Builder** - Create smooth, engaging mobile microinteractions

### Commands
- **Create Screen** - Quickly scaffold new screens with best practices

### Hooks
- Custom hooks for mobile development workflows

## Installation

### From Marketplace

If you have the marketplace configured in your `.mcp.json`:

```json
{
  "marketplaces": [
    {
      "source": "anuidev8/mobile-dev-marketplace"
    }
  ]
}
```

Then install via Claude Code plugin manager.

### Manual Installation

1. Clone this repository to your Claude Code plugins directory
2. Restart Claude Code

## Usage

### Using Agents

Invoke agents using the Task tool or through Claude Code's agent interface:
- `/agent ui-designer` - For UI/UX design help
- `/agent architecture-specialist` - For architecture decisions
- `/agent tester` - For testing strategies

### Using Skills

Access skills through the Skill tool:
- Microinteraction Builder for creating mobile animations

### Using Commands

Run commands with slash notation:
- `/create-screen` - Scaffold a new mobile screen

## Plugin Structure

```
mobile-dev-plugin/
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   ├── ui-designer.md
│   ├── architecture-specialist.md
│   └── tester.md
├── skills/
│   └── microinteraction-builder/
│       └── SKILL.md
├── commands/
│   └── create-screen.md
└── hooks/
    └── hook.json
```

## Author

**Angel Mateus** (anuidev8)

## Version

1.0.0

## License

MIT
