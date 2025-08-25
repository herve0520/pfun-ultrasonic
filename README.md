# appSOS (pfun-ultrasonic)

利用超聲波來製造求救訊號，透過18khz~20khz來傳送訊號。有固定的格式，包含gps、age、id、timestemp、seq no、battery level。

## Quick Start

1. **Read CLAUDE.md first** - Contains essential rules for Claude Code
2. Follow the pre-task compliance checklist before starting any work
3. Use proper module structure under `src/main/swift/`
4. Commit after every completed task

## Project Structure

```
appSOS/
├── CLAUDE.md              # Essential rules for Claude Code
├── README.md              # Project documentation
├── .gitignore             # Git ignore patterns
├── src/                   # Source code (NEVER put files in root)
│   ├── main/              # Main application code
│   │   ├── swift/         # Swift-specific code
│   │   │   ├── core/      # Core business logic
│   │   │   ├── utils/     # Utility functions/classes
│   │   │   ├── models/    # Data models/entities
│   │   │   ├── services/  # Service layer
│   │   │   └── api/       # API endpoints/interfaces
│   │   └── resources/     # Non-code resources
│   │       ├── config/    # Configuration files
│   │       └── assets/    # Static assets
│   └── test/              # Test code
│       ├── unit/          # Unit tests
│       └── integration/   # Integration tests
├── docs/                  # Documentation
├── tools/                 # Development tools and scripts
├── examples/              # Usage examples
└── output/                # Generated output files
```

## Features

- **Ultrasonic Signal Generation**: 18-20kHz frequency range
- **Structured Data Format**: GPS, age, ID, timestamp, sequence number, battery level
- **Swift Implementation**: Native iOS development
- **Audio Processing**: Core Audio framework integration

## Development Guidelines

- **Always search first** before creating new files
- **Extend existing** functionality rather than duplicating  
- **Use Task agents** for operations >30 seconds
- **Single source of truth** for all functionality
- **Swift best practices** - proper error handling, type safety, ARC
- **Audio processing** - Use Core Audio for ultrasonic signal generation
- **GitHub backup** - Auto-push after every commit
