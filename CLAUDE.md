# CLAUDE.md - AI Assistant Guide for ADK Short Bot

## Project Overview

**ADK Short Bot** is a Python-based AI agent built with Google's Agent Development Kit (ADK) and Vertex AI. The agent shortens messages while preserving their core meaning and important details.

### Key Technologies
- **Google ADK** - Agent framework for building AI agents
- **Vertex AI** - Google Cloud's AI platform
- **Gemini 2.0 Flash** - LLM model powering the agent
- **Poetry** - Python dependency management
- **Python 3.12+** - Runtime environment

## Architecture

### Project Structure
```
deploy-adk-agent-engine/
├── adk_short_bot/              # Main package
│   ├── __init__.py            # Package initialization
│   ├── agent.py               # Agent definition (Gemini 2.0 Flash)
│   ├── prompt.py              # Prompt templates and instructions
│   └── tools/                 # Agent tools
│       ├── __init__.py
│       └── character_counter.py  # Character counting utility
├── deployment/                 # Deployment scripts
│   ├── local.py               # Local testing script
│   ├── remote.py              # Remote deployment to Agent Engines
│   └── cleanup.py             # Resource cleanup utility
├── .env.example               # Environment variable template
├── pyproject.toml             # Poetry configuration
├── poetry.lock                # Locked dependencies
└── README.md                  # User documentation
```

### Core Components

#### 1. Agent (`adk_short_bot/agent.py`)
The root agent is configured with:
- **Name**: `adk_short_bot`
- **Model**: `gemini-2.0-flash`
- **Description**: "A bot that shortens messages while maintaining their core meaning"
- **Tools**: `count_characters` function
- **Instruction**: Defined in `ROOT_AGENT_INSTRUCTION`

#### 2. Prompt System (`adk_short_bot/prompt.py`)
The agent follows a structured prompt that:
- Counts original message characters
- Creates a concise version
- Counts new message characters
- Returns results in a standardized format
- Follows quality rules (grammar, meaning preservation, no excessive abbreviations)

#### 3. Tools (`adk_short_bot/tools/`)
Currently implements:
- **`count_characters(message: str) -> int`**: Returns character count of a message

#### 4. Deployment Scripts

**Local Deployment** (`deployment/local.py`):
- Creates local `AdkApp` instance
- Manages sessions locally
- Streams query responses
- Used for development and testing

**Remote Deployment** (`deployment/remote.py`):
- Deploys agent to Google Cloud Agent Engines
- Manages remote sessions
- Supports CRUD operations on deployments
- Production-ready deployment

**Cleanup** (`deployment/cleanup.py`):
- Cleans up all deployments
- Force deletes resources
- Useful for development iteration

## Development Workflow

### Environment Setup
1. Clone repository
2. Install Poetry: `curl -sSL https://install.python-poetry.org | python3 -`
3. Install dependencies: `poetry install`
4. Activate environment: `source $(poetry env info --path)/bin/activate`
5. Create `.env` file from `.env.example`
6. Configure Google Cloud: `gcloud auth login && gcloud config set project <project-id>`

### Required Environment Variables
```bash
GOOGLE_GENAI_USE_VERTEXAI=TRUE
GOOGLE_CLOUD_PROJECT=<your-project-id>
GOOGLE_CLOUD_LOCATION=us-central1
GOOGLE_CLOUD_STAGING_BUCKET=gs://<your-bucket>
```

### Local Testing Workflow
```bash
# Run local test
poetry run deploy-local

# The script will:
# 1. Initialize Vertex AI
# 2. Create an AdkApp instance
# 3. Create a session
# 4. Send a test message
# 5. Stream the response
```

### Remote Deployment Workflow
```bash
# 1. Deploy agent
poetry run deploy-remote --create

# 2. Create session (save the session_id from output)
poetry run deploy-remote --create_session --resource_id=<resource-id>

# 3. Send messages
poetry run deploy-remote --send \
  --resource_id=<resource-id> \
  --session_id=<session-id> \
  --message="Your message here"

# 4. Cleanup when done
poetry run deploy-remote --delete --resource_id=<resource-id>
```

## Code Modification Guide

### Adding a New Tool

1. Create tool file in `adk_short_bot/tools/`:
```python
# adk_short_bot/tools/word_counter.py
def count_words(message: str) -> int:
    """Count words in a message."""
    return len(message.split())
```

2. Export tool in `adk_short_bot/tools/__init__.py`:
```python
from .character_counter import count_characters
from .word_counter import count_words

__all__ = ["count_characters", "count_words"]
```

3. Add tool to agent in `adk_short_bot/agent.py`:
```python
from adk_short_bot.tools import count_characters, count_words

root_agent = Agent(
    name="adk_short_bot",
    model="gemini-2.0-flash",
    description="A bot that shortens messages",
    instruction=ROOT_AGENT_INSTRUCTION,
    tools=[count_characters, count_words],  # Add new tool
)
```

### Modifying the Prompt

Edit `adk_short_bot/prompt.py`:
```python
ROOT_AGENT_INSTRUCTION = """
Your modified instructions here...
"""
```

The agent will use the new instructions on next deployment.

### Changing the Model

Edit `adk_short_bot/agent.py`:
```python
root_agent = Agent(
    name="adk_short_bot",
    model="gemini-1.5-pro",  # Change model here
    # ... rest of config
)
```

Available models: `gemini-2.0-flash`, `gemini-1.5-pro`, `gemini-1.5-flash`

## Current Implementation Status

### ✅ Completed Features
- [x] Agent definition with ADK
- [x] Message shortening functionality
- [x] Character counting tool
- [x] Local deployment and testing
- [x] Remote deployment to Agent Engines
- [x] Session management (create, list, get)
- [x] Streaming query responses
- [x] CLI interface with flags
- [x] Environment configuration
- [x] Resource cleanup utilities
- [x] Comprehensive README

### ⚠️ Known Limitations
- No unit or integration tests
- Basic error handling only
- No retry logic for API failures
- No structured logging or monitoring
- No conversation history persistence
- Simple character counting (just `len()`)
- No customization options for shortening style
- No cost tracking or usage metrics

### 🚧 Recommended Next Steps

**Priority 1: Testing & Reliability**
1. Add pytest test suite
2. Write unit tests for tools
3. Add integration tests for deployment
4. Implement error handling and retries
5. Add structured logging

**Priority 2: Features**
1. Add more sophisticated tools (sentiment analysis, keyword extraction)
2. Implement configurable shortening parameters
3. Add conversation context preservation
4. Support different shortening styles
5. Multi-language support

**Priority 3: Developer Experience**
1. Add pre-commit hooks (black, isort, mypy)
2. Setup CI/CD pipeline
3. Add type hints throughout
4. Generate API documentation
5. Create architecture diagrams

**Priority 4: Production Readiness**
1. Add cost tracking and monitoring
2. Implement rate limiting
3. Add user authentication
4. Create metrics dashboard
5. Setup alerting

## Common Tasks for AI Assistants

### Task: Add a New Test
```bash
# Create tests directory
mkdir -p tests

# Create test file
# tests/test_tools.py
import pytest
from adk_short_bot.tools import count_characters

def test_count_characters():
    assert count_characters("hello") == 5
    assert count_characters("") == 0
```

### Task: Add Error Handling
Look for bare function calls and add try-catch blocks:
```python
try:
    result = some_api_call()
except Exception as e:
    logger.error(f"API call failed: {e}")
    raise
```

### Task: Add Logging
```python
import logging

logger = logging.getLogger(__name__)

def some_function():
    logger.info("Starting operation")
    # ... code ...
    logger.debug(f"Processing: {data}")
    logger.error("Operation failed")
```

### Task: Add Type Hints
```python
from typing import List, Optional

def count_characters(message: str) -> int:
    """Count characters in message."""
    return len(message)

def list_sessions(user_id: str) -> List[dict]:
    """List all sessions for user."""
    # ...
```

## Deployment Patterns

### Pattern 1: Quick Test Iteration
```bash
# Make code changes
vim adk_short_bot/agent.py

# Test locally (fastest)
poetry run deploy-local
```

### Pattern 2: Remote Testing
```bash
# Deploy to cloud
poetry run deploy-remote --create

# Get resource ID from output, test it
poetry run deploy-remote --create_session --resource_id=<id>
poetry run deploy-remote --send --resource_id=<id> --session_id=<sid> --message="Test"

# Clean up
poetry run deploy-remote --delete --resource_id=<id>
```

### Pattern 3: Production Deployment
```bash
# 1. Test locally first
poetry run deploy-local

# 2. Deploy to staging environment
GOOGLE_CLOUD_PROJECT=staging-project poetry run deploy-remote --create

# 3. Run integration tests against staging
# ... test scripts ...

# 4. Deploy to production
GOOGLE_CLOUD_PROJECT=prod-project poetry run deploy-remote --create

# 5. Monitor and validate
poetry run deploy-remote --list
```

## Troubleshooting

### Issue: Authentication Errors
```bash
# Re-authenticate
gcloud auth login
gcloud auth application-default login
gcloud config set project <project-id>
```

### Issue: Deployment Fails
```bash
# Check environment variables
cat .env

# Enable required APIs
gcloud services enable aiplatform.googleapis.com

# Check bucket exists
gsutil ls gs://<your-bucket>

# Clean up failed deployments
poetry run cleanup
```

### Issue: Agent Not Responding
- Check session ID is correct
- Verify resource_id is active
- Check GCP quotas and billing
- Review Vertex AI logs in console

## Git History

Recent commits show documentation improvements:
- `b5ffcd4` - update readme.md
- `a411f57` - improve readme
- `988ad85` - more improvements
- `cb65537` - Improved readme
- `e556d05` - first commit

## Resources

### Documentation
- [Google ADK Docs](https://cloud.google.com/vertex-ai/docs/adk)
- [Vertex AI Agent Engine](https://cloud.google.com/vertex-ai/docs/agent-engine)
- [Poetry Documentation](https://python-poetry.org/docs/)

### Related Files
- User Documentation: `README.md`
- Package Config: `pyproject.toml`
- Environment Template: `.env.example`

## Notes for AI Assistants

When working with this codebase:

1. **Always test locally first** before remote deployment
2. **Use the existing CLI scripts** rather than creating new ones
3. **Follow the modular tool pattern** when adding functionality
4. **Preserve the agent's core instruction** unless explicitly asked to change it
5. **Clean up resources** after testing to avoid costs
6. **Check environment variables** are set before running commands
7. **Use Poetry** for all dependency management
8. **Add type hints** to new code
9. **Document new features** in both code and README
10. **Consider costs** - remote deployments use billable resources

## License

Apache License 2.0

---

*Last Updated: 2025-11-16*
*Repository: https://github.com/bhancockio/deploy-adk-agent-engine*
