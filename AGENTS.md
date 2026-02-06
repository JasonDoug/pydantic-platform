# AGENTS.md

This file contains essential information for agentic coding agents working in the pydantic-platform repository.

## Project Overview

This is a **Pydantic AI** project - a modern AI agent framework using Python 3.12+. The project focuses on building sophisticated AI agents with web interfaces and API integrations.

## Package Management

This project uses **`uv`** as the package manager (modern pip replacement).

```bash
# Install dependencies
uv sync

# Add new dependencies
uv add package-name

# Run commands
uv run python main.py
```

## Development Commands

### Running Code
```bash
# Run main entry point
uv run python main.py

# Run any python script
uv run python script_name.py
```

### Linting & Formatting (Recommended Setup)
```bash
# Add ruff for linting/formatting if not present
uv add --dev ruff

# Lint code
uv run ruff check .

# Format code
uv run ruff format .
```

### Testing (Recommended Setup)
```bash
# Add testing dependencies if not present
uv add --dev pytest pytest-asyncio pytest-mock

# Run all tests
uv run pytest

# Run single test file
uv run pytest tests/test_specific.py

# Run single test function
uv run pytest tests/test_specific.py::test_function_name

# Run with verbose output
uv run pytest -v

# Run with coverage
uv run pytest --cov=src
```

## Code Style Guidelines

### General Standards
- **Python**: 3.12+ with strict type hints required
- **Style**: PEP 8 + ruff formatting
- **Documentation**: Docstrings for all public functions and classes

### Import Organization
```python
# Standard library imports first
import asyncio
from typing import Any, Dict, List, Optional

# Third-party imports
import pydantic
from pydantic_ai import Agent, RunContext
from fastapi import FastAPI

# Local imports
from .models import MyModel
from .utils import helper_function
```

### Naming Conventions
- **Classes**: `PascalCase` (e.g., `MyAgent`, `DataModel`)
- **Functions/Variables**: `snake_case` (e.g., `process_data`, `agent_config`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `MAX_RETRIES`, `API_BASE_URL`)
- **Files**: `snake_case.py` (e.g., `data_processor.py`, `agent_runner.py`)

### Type Annotations
```python
from typing import Any, Dict, List, Optional
from pydantic import BaseModel

def process_data(
    input_data: List[Dict[str, Any]], 
    config: Optional[Dict[str, str]] = None
) -> Dict[str, Any]:
    """Process input data and return results."""
    pass

class MyModel(BaseModel):
    """Pydantic model for structured data."""
    name: str
    age: int
    metadata: Optional[Dict[str, Any]] = None
```

## Pydantic AI Patterns

### Agent Definition
```python
from pydantic_ai import Agent, RunContext
from pydantic_ai.models.openai import OpenAIModel

# Define agent with model
model = OpenAIModel('gpt-4o', api_key='your-key')
agent = Agent(
    model,
    system_prompt="You are a helpful assistant.",
    deps_type=MyDependencies  # Optional dependencies
)

@agent.tool
async def get_weather(ctx: RunContext[MyDependencies], location: str) -> str:
    """Get current weather for location."""
    # Implementation here
    pass
```

### Async Patterns
```python
import asyncio
from pydantic_ai import Agent

async def run_agent(input_text: str) -> str:
    """Run agent asynchronously."""
    agent = Agent('openai:gpt-4o')
    result = await agent.run(input_text)
    return result.data

# Always use async/await for AI operations
async def main():
    result = await run_agent("Hello, world!")
    print(result)

if __name__ == "__main__":
    asyncio.run(main())
```

## Error Handling

### Structured Error Handling
```python
from typing import Union
from pydantic import BaseModel, ValidationError

class CustomError(BaseModel):
    error_type: str
    message: str
    details: Optional[Dict[str, Any]] = None

async def safe_operation() -> Union[str, CustomError]:
    """Perform operation with error handling."""
    try:
        # Your code here
        result = await some_async_operation()
        return result
    except ValidationError as e:
        return CustomError(
            error_type="validation_error",
            message=f"Validation failed: {e}",
            details={"errors": e.errors()}
        )
    except Exception as e:
        return CustomError(
            error_type="unknown_error",
            message=f"Unexpected error: {str(e)}"
        )
```

## Project Structure Recommendations

```
pydantic-platform/
├── src/
│   ├── agents/          # Agent definitions
│   ├── models/          # Pydantic models
│   ├── tools/           # Agent tools/utilities
│   └── utils/           # General utilities
├── tests/
│   ├── unit/            # Unit tests
│   ├── integration/     # Integration tests
│   └── conftest.py      # pytest configuration
├── main.py              # Entry point
├── pyproject.toml       # Project configuration
└── README.md            # Project documentation
```

## Key Dependencies

- **pydantic-ai**: Core AI agent framework
- **logfire**: Observability and monitoring
- **openai**: OpenAI API integration
- **anthropic**: Anthropic Claude integration
- **fastapi**: Web framework (if building APIs)
- **gradio**: Web UI components (if building interfaces)

## Development Workflow

1. **Always use `uv`** for package management
2. **Type hints required** for all functions and classes
3. **Async patterns** preferred for AI operations
4. **Write tests** for all agent tools and critical functions
5. **Use Logfire** for monitoring agent behavior
6. **Follow Pydantic patterns** for data validation

## Common Tasks

### Adding a New Agent
1. Create agent file in `src/agents/`
2. Define agent with proper type hints
3. Add tools with async patterns
4. Write tests in `tests/unit/`

### Adding API Integration
1. Use structured Pydantic models for requests/responses
2. Implement proper error handling
3. Add retry logic for external APIs
4. Write integration tests

### Adding Web Interface
1. Use FastAPI for APIs
2. Use Gradio for web UIs
3. Ensure async compatibility
4. Add proper CORS and security handling

## Testing Guidelines

- **Unit tests** for individual functions and tools
- **Integration tests** for agent workflows
- **Mock external APIs** in tests
- **Test error scenarios** and edge cases
- **Use pytest fixtures** for common setup