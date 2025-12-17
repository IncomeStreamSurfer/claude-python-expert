# Claude Python Expert Plugin

A Claude Code plugin that provides expert Python development assistance with comprehensive type hints, modern best practices, and production-quality code generation.

## Overview

This plugin adds a specialized skill to Claude Code for writing production-ready Python code with full type safety, testing strategies, and modern Python patterns.

## Features

- **Type Hints Everywhere**: Comprehensive type annotations using Python's typing system
- **Modern Python**: Python 3.10+ features including match statements and union syntax
- **Best Practices**: PEP 8 compliance, SOLID principles, clean architecture
- **Testing Support**: pytest framework with fixtures, mocking, and parametrization
- **Async/Await**: Proper asyncio patterns for concurrent programming
- **Data Validation**: Pydantic models for robust data validation
- **Error Handling**: Comprehensive exception handling and logging
- **Framework Support**: FastAPI, Flask, Django integration guidance
- **Code Quality**: mypy, black, ruff configuration and compliance

## Installation

### Using Claude Code CLI

```bash
# Install from GitHub
claude-code plugins install https://github.com/IncomeStreamSurfer/claude-python-expert

# Or install to user scope
claude-code plugins install https://github.com/IncomeStreamSurfer/claude-python-expert --scope user

# Or install to project scope
claude-code plugins install https://github.com/IncomeStreamSurfer/claude-python-expert --scope project
```

### Manual Installation

1. Clone this repository to your Claude Code plugins directory
2. The plugin will be automatically detected by Claude Code

## Usage

Once installed, Claude Code will automatically use this skill when you ask for help with:

- Writing Python modules, classes, or functions
- Adding type hints to existing code
- Refactoring Python code
- Implementing design patterns
- Creating Python APIs
- Writing tests with pytest
- Async/await implementation
- Data validation with Pydantic

### Examples

**Create a typed function:**
```
Write a function to parse JSON with full type hints and error handling
```

**Generate a Pydantic model:**
```
Create a Pydantic model for a User with validation for email and age
```

**Build a FastAPI endpoint:**
```
Create a FastAPI endpoint for creating users with authentication
```

**Write tests:**
```
Write pytest tests for the UserService class including fixtures and mocking
```

**Refactor code:**
```
Add comprehensive type hints to this Python module and make it mypy strict compliant
```

## What This Skill Provides

### Type System Expertise
- Comprehensive type annotations
- Generic types and TypeVar usage
- Protocol for structural typing
- Type guards and runtime checking
- mypy strict mode compliance

### Modern Patterns
- Python 3.10+ features
- Context managers
- Decorators
- Generators
- Async/await patterns
- dataclasses and Pydantic
- Enums and Protocols

### Code Quality
- PEP 8 compliance
- Google/NumPy style docstrings
- Error handling patterns
- Structured logging
- SOLID principles
- Clean architecture

### Testing
- pytest framework
- Fixtures and parametrization
- Mocking and patching
- Integration tests
- Property-based testing with hypothesis
- Test coverage strategies

### Framework Integration
- **FastAPI**: Modern async web APIs
- **Flask**: Lightweight web applications
- **Django**: Full-featured web framework
- **Pydantic**: Data validation
- **SQLAlchemy**: Database ORM

## Code Templates Included

- Module template with proper structure
- Class template with type hints
- Protocol-based interfaces
- Async function templates
- Test templates with pytest
- FastAPI endpoint examples
- Error handling patterns
- Logging configuration

## Configuration Files

The skill provides guidance for:
- `pyproject.toml` - Project and tool configuration
- `mypy.ini` - Type checker settings
- `.pre-commit-config.yaml` - Pre-commit hooks
- `pytest.ini` - Test configuration

## Best Practices Covered

### Code Organization
- Project structure recommendations
- Module organization
- Import ordering
- Dependency management

### Performance
- Generator usage
- Caching strategies
- Profiling techniques
- Async vs multiprocessing

### Security
- Input validation
- Secret management
- SQL injection prevention
- Security linting

### Documentation
- Comprehensive docstrings
- Type hint documentation
- API documentation
- README best practices

## Requirements

- Python 3.10+
- Claude Code CLI
- Recommended tools: mypy, black, ruff, pytest

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

MIT License - see LICENSE file for details

## Resources

- [Python Documentation](https://docs.python.org/3/)
- [Type Hints Cheat Sheet](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Pydantic Documentation](https://docs.pydantic.dev/)
- [pytest Documentation](https://docs.pytest.org/)
- [Claude Code Documentation](https://docs.claude.com)
- [Agent Skills Best Practices](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices)

## Support

For issues or questions:
- Open an issue on [GitHub](https://github.com/IncomeStreamSurfer/claude-python-expert/issues)
- Check [Claude Code Documentation](https://docs.claude.com)

## Author

IncomeStreamSurfer

## Version

1.0.0
