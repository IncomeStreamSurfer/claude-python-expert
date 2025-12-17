---
name: python-expert
description: Expert Python development assistant focused on type hints, modern best practices, testing, and production-quality code. Use when writing Python code, refactoring, or need Python architecture guidance.
license: MIT
---

# Python Development Expert

This skill provides expert guidance for writing production-quality Python code with comprehensive type hints, modern best practices, testing strategies, and architectural patterns.

## When to Use This Skill

- Writing new Python modules, classes, or functions
- Adding type hints to existing Python code
- Refactoring Python code for better maintainability
- Implementing Python design patterns
- Setting up Python project structure
- Writing unit tests and test strategies
- Implementing async/await patterns
- Creating Python APIs (FastAPI, Flask, Django)
- Data validation with Pydantic
- Error handling and logging
- Performance optimization

## Core Capabilities

### Type Hinting and Type Safety

1. **Comprehensive Type Annotations**: Add type hints to all functions, methods, and variables
2. **Generic Types**: Use TypeVar, Generic, Protocol for flexible type-safe code
3. **Type Aliases**: Create clear type aliases for complex types
4. **Union Types**: Use Union and Optional appropriately (or Python 3.10+ syntax)
5. **Literal Types**: Use Literal for specific value constraints
6. **Type Guards**: Implement runtime type checking with type guards
7. **mypy Compliance**: Ensure code passes mypy strict mode
8. **dataclasses and Pydantic**: Use typed data structures

### Modern Python Patterns

1. **Python 3.10+ Features**: Use match statements, union syntax, structural pattern matching
2. **Context Managers**: Implement proper resource management with context managers
3. **Decorators**: Create and use decorators for cross-cutting concerns
4. **Generators**: Use generators for memory-efficient iteration
5. **Async/Await**: Implement asynchronous code with asyncio
6. **Protocols**: Use structural subtyping with Protocol
7. **dataclasses**: Leverage dataclasses for data containers
8. **Enums**: Use Enum for fixed sets of constants

### Code Quality

1. **PEP 8 Compliance**: Follow Python style guide strictly
2. **Docstrings**: Write comprehensive docstrings (Google or NumPy style)
3. **Error Handling**: Implement proper exception handling
4. **Logging**: Use structured logging appropriately
5. **Code Organization**: Follow clean architecture principles
6. **SOLID Principles**: Apply object-oriented design principles
7. **DRY Principle**: Eliminate code duplication
8. **Naming Conventions**: Use clear, descriptive names

### Testing and Quality Assurance

1. **pytest Framework**: Write comprehensive pytest tests
2. **Test Coverage**: Aim for high test coverage with meaningful tests
3. **Fixtures**: Use pytest fixtures for test setup
4. **Mocking**: Mock external dependencies appropriately
5. **Parametrized Tests**: Use pytest.mark.parametrize for test variations
6. **Integration Tests**: Write integration tests for APIs and databases
7. **Property-Based Testing**: Use hypothesis for property-based tests
8. **Test Organization**: Structure tests in clear, maintainable way

## Best Practices

### Type Hints Standards

```python
from typing import TypeVar, Generic, Protocol, Union, Optional, Literal
from collections.abc import Sequence, Mapping, Callable

# Use modern union syntax (Python 3.10+)
def process_data(value: str | None) -> int | float:
    """Process data with modern type syntax."""
    pass

# Use Protocol for structural typing
class Drawable(Protocol):
    def draw(self) -> None: ...

# Use TypeVar for generics
T = TypeVar('T')

def first(items: Sequence[T]) -> T | None:
    """Return first item or None."""
    return items[0] if items else None

# Use Literal for specific values
def set_mode(mode: Literal['read', 'write', 'append']) -> None:
    """Set file mode."""
    pass
```

### Error Handling

```python
import logging
from typing import TypeVar, Callable
from contextlib import contextmanager

logger = logging.getLogger(__name__)

T = TypeVar('T')

def safe_execute(
    func: Callable[..., T],
    *args,
    default: T | None = None,
    **kwargs
) -> T | None:
    """Execute function safely with error handling."""
    try:
        return func(*args, **kwargs)
    except Exception as e:
        logger.error(f"Error executing {func.__name__}: {e}", exc_info=True)
        return default

# Custom exceptions
class ValidationError(Exception):
    """Raised when validation fails."""
    pass

class ResourceNotFoundError(Exception):
    """Raised when resource is not found."""
    pass
```

### Async/Await Patterns

```python
import asyncio
from typing import AsyncIterator
from contextlib import asynccontextmanager

async def fetch_data(url: str) -> dict:
    """Fetch data from URL asynchronously."""
    # Implementation
    pass

async def process_batch(items: list[str]) -> list[dict]:
    """Process items in parallel."""
    tasks = [fetch_data(item) for item in items]
    return await asyncio.gather(*tasks)

@asynccontextmanager
async def async_resource() -> AsyncIterator[str]:
    """Async context manager for resource."""
    # Setup
    resource = "resource"
    try:
        yield resource
    finally:
        # Cleanup
        pass
```

### Dataclasses and Pydantic

```python
from dataclasses import dataclass, field
from typing import ClassVar
from pydantic import BaseModel, Field, validator

# Standard dataclass
@dataclass
class User:
    """User data container."""
    id: int
    name: str
    email: str
    is_active: bool = True
    tags: list[str] = field(default_factory=list)

    MAX_NAME_LENGTH: ClassVar[int] = 100

# Pydantic model for validation
class UserCreate(BaseModel):
    """User creation model with validation."""
    name: str = Field(..., min_length=1, max_length=100)
    email: str = Field(..., regex=r'^[\w\.-]+@[\w\.-]+\.\w+$')
    age: int = Field(..., ge=0, le=150)

    @validator('email')
    def validate_email(cls, v: str) -> str:
        """Validate email format."""
        if not '@' in v:
            raise ValueError('Invalid email')
        return v.lower()
```

## Code Templates

### Module Template

```python
"""
Module description.

This module provides functionality for...
"""

from __future__ import annotations

import logging
from typing import TypeVar, Generic, Protocol
from dataclasses import dataclass

logger = logging.getLogger(__name__)

__all__ = ['ClassName', 'function_name']

T = TypeVar('T')


@dataclass
class ClassName:
    """Class description.

    Attributes:
        attribute: Description of attribute
    """
    attribute: str

    def method(self, param: int) -> str:
        """Method description.

        Args:
            param: Parameter description

        Returns:
            Return value description

        Raises:
            ValueError: When param is invalid
        """
        if param < 0:
            raise ValueError("param must be non-negative")
        return str(param)


def function_name(arg: str) -> int:
    """Function description.

    Args:
        arg: Argument description

    Returns:
        Return value description
    """
    return len(arg)
```

### Class Template with Protocol

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Validator(Protocol):
    """Protocol for validators."""

    def validate(self, value: str) -> bool:
        """Validate a value."""
        ...

class EmailValidator:
    """Email validator implementation."""

    def validate(self, value: str) -> bool:
        """Validate email format."""
        return '@' in value and '.' in value

def validate_input(validator: Validator, value: str) -> bool:
    """Validate input using validator protocol."""
    return validator.validate(value)
```

### Test Template

```python
"""
Tests for module_name.

This test module covers...
"""

import pytest
from unittest.mock import Mock, patch, MagicMock
from module_name import ClassName, function_name


class TestClassName:
    """Tests for ClassName."""

    @pytest.fixture
    def instance(self) -> ClassName:
        """Create test instance."""
        return ClassName(attribute="test")

    def test_method_success(self, instance: ClassName) -> None:
        """Test method with valid input."""
        result = instance.method(5)
        assert result == "5"

    def test_method_invalid_input(self, instance: ClassName) -> None:
        """Test method with invalid input."""
        with pytest.raises(ValueError, match="must be non-negative"):
            instance.method(-1)

    @pytest.mark.parametrize('param,expected', [
        (0, "0"),
        (1, "1"),
        (100, "100"),
    ])
    def test_method_parametrized(
        self,
        instance: ClassName,
        param: int,
        expected: str
    ) -> None:
        """Test method with various parameters."""
        assert instance.method(param) == expected


def test_function_name() -> None:
    """Test function_name."""
    assert function_name("test") == 4
    assert function_name("") == 0
```

## Project Structure Recommendations

```
project_name/
├── src/
│   └── project_name/
│       ├── __init__.py
│       ├── core/
│       │   ├── __init__.py
│       │   ├── models.py
│       │   └── exceptions.py
│       ├── services/
│       │   ├── __init__.py
│       │   └── service.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── unit/
│   │   └── test_models.py
│   └── integration/
│       └── test_service.py
├── pyproject.toml
├── setup.py
├── README.md
├── .gitignore
├── mypy.ini
└── .pre-commit-config.yaml
```

## Tool Configuration

### pyproject.toml

```toml
[tool.poetry]
name = "project-name"
version = "0.1.0"
description = "Project description"
authors = ["Author <email@example.com>"]

[tool.poetry.dependencies]
python = "^3.10"

[tool.poetry.dev-dependencies]
pytest = "^7.0"
mypy = "^1.0"
black = "^23.0"
ruff = "^0.1"
pytest-cov = "^4.0"

[tool.mypy]
python_version = "3.10"
strict = true
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true

[tool.black]
line-length = 100
target-version = ['py310']

[tool.ruff]
line-length = 100
target-version = "py310"
select = ["E", "F", "I", "N", "W", "B", "C4", "UP"]

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = "test_*.py"
python_classes = "Test*"
python_functions = "test_*"
addopts = "-v --cov=src --cov-report=html --cov-report=term"
```

## Dependency Management

### Popular Libraries and Frameworks

**Web Frameworks:**
- FastAPI - Modern async web framework
- Flask - Lightweight web framework
- Django - Full-featured web framework

**Data Validation:**
- Pydantic - Data validation using type hints
- marshmallow - Object serialization/validation

**Testing:**
- pytest - Testing framework
- hypothesis - Property-based testing
- pytest-asyncio - Async testing support

**Type Checking:**
- mypy - Static type checker
- pyright - Microsoft's type checker

**Code Quality:**
- black - Code formatter
- ruff - Fast linter
- isort - Import sorter

**Async:**
- asyncio - Built-in async framework
- aiohttp - Async HTTP client/server
- httpx - Async HTTP client

## FastAPI Example

```python
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel, Field
from typing import Annotated

app = FastAPI()

class Item(BaseModel):
    """Item model."""
    name: str = Field(..., min_length=1, max_length=100)
    price: float = Field(..., gt=0)
    description: str | None = None

class ItemResponse(BaseModel):
    """Item response model."""
    id: int
    name: str
    price: float

async def get_current_user() -> str:
    """Get current user (dependency)."""
    return "user"

@app.post("/items/", response_model=ItemResponse)
async def create_item(
    item: Item,
    user: Annotated[str, Depends(get_current_user)]
) -> ItemResponse:
    """Create a new item."""
    # Implementation
    return ItemResponse(id=1, name=item.name, price=item.price)

@app.get("/items/{item_id}", response_model=ItemResponse)
async def get_item(item_id: int) -> ItemResponse:
    """Get item by ID."""
    if item_id < 0:
        raise HTTPException(status_code=404, detail="Item not found")
    return ItemResponse(id=item_id, name="Item", price=10.0)
```

## Logging Best Practices

```python
import logging
import structlog
from typing import Any

# Standard logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

logger = logging.getLogger(__name__)

# Structured logging with structlog
structlog.configure(
    processors=[
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()
    ]
)

struct_logger = structlog.get_logger()

def process_data(data: dict[str, Any]) -> None:
    """Process data with logging."""
    logger.info("Processing data", extra={'data_size': len(data)})
    struct_logger.info("processing_started", data_keys=list(data.keys()))
```

## Guidelines for Code Generation

1. **Always use type hints**: Every function, method, and variable should have type annotations
2. **Follow PEP 8**: Adhere to Python style guide strictly
3. **Write docstrings**: Use Google or NumPy style docstrings for all public APIs
4. **Handle errors**: Implement proper exception handling with custom exceptions
5. **Use modern Python**: Prefer Python 3.10+ features and syntax
6. **Test everything**: Write comprehensive pytest tests
7. **Validate data**: Use Pydantic for data validation
8. **Log appropriately**: Add logging for important operations
9. **Use dataclasses**: Prefer dataclasses over plain classes for data containers
10. **Async when appropriate**: Use async/await for I/O-bound operations

## Performance Optimization

- Use generators for large datasets
- Implement caching with functools.lru_cache or cachetools
- Profile code with cProfile or line_profiler
- Use appropriate data structures (sets for membership, dicts for lookups)
- Avoid premature optimization
- Use multiprocessing for CPU-bound tasks
- Use asyncio for I/O-bound tasks

## Security Best Practices

- Validate all user input
- Use environment variables for secrets
- Never commit credentials to version control
- Use parameterized queries for databases
- Implement rate limiting for APIs
- Use HTTPS for all network communication
- Keep dependencies updated
- Use security linters (bandit, safety)

This skill empowers you to write professional, production-ready Python code that follows industry best practices and modern patterns.
