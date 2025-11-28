# Mobile Dev Toolkit

Complete React Native/Expo development toolkit with UI/UX, testing, and scalability patterns for Claude Code.

Includes support for modern React Native animation libraries: Reanimated 3, Moti, Skia, and Lottie.

## Features

### Agents (5 Specialized Experts)
- **UI Designer** - Mobile UI/UX design, animations (Reanimated, Moti, Skia), accessibility (WCAG 2.2 AA), and design systems
- **Architecture Specialist** - Scalable app architecture, state management (Zustand, Redux, React Query), Clean Architecture patterns
- **Mobile Tester** - Comprehensive testing (Jest, Detox, accessibility, performance, E2E)
- **Performance Optimizer** - 60fps optimization, memory leak detection, bundle size reduction, FPS profiling
- **Native Integration Specialist** - Native modules, platform-specific code, SDK integration (iOS/Android)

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
- `/agent ui-designer` - For UI/UX design, animations, and accessibility
- `/agent architecture-specialist` - For architecture decisions and state management
- `/agent mobile-tester` - For comprehensive testing strategies
- `/agent performance-optimizer` - For FPS optimization and memory leak fixes
- `/agent native-integration-specialist` - For native module integration and platform-specific code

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
│   ├── tester.md
│   ├── performance-optimizer.md
│   └── native-integration-specialist.md
├── skills/
│   └── microinteraction-builder/
│       └── SKILL.md
├── commands/
│   └── create-screen.md
├── hooks/
│   └── hooks.json
└── .mcp.json
```

## Author

**Angel Mateus** (anuidev8)

## Version

1.0.0

## License

MIT
