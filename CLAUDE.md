# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a comprehensive Python testing framework for Google Agent Development Kit (ADK) bidirectional streaming functionality. The project provides automated testing across multiple platforms and models with both text and voice interaction capabilities.

### Key Features
- **Multi-Platform Testing**: Google AI Studio and Gemini Enterprise
- **Dual Test Modes**: Text chat and voice chat testing
- **Model Coverage**: Tests multiple Gemini models including live, experimental, and native-audio variants
- **Voice Processing Pipeline**: Complete audio conversion, streaming, playback, and transcription
- **Automated Reporting**: Comprehensive test reports with metrics, transcriptions, and error analysis
- **Real-time Streaming**: Bidirectional streaming with chunked audio processing
- **Validation Framework**: Automated response verification with configurable success criteria
- **Headless Mode**: CI/GitHub Actions compatible mode that skips audio playback while preserving all validation functionality

### Technical Components
- Python virtual environment in `.venv/`
- Google ADK (version tracked in current_adk_version.txt) for AI agent development
- Audio processing capabilities (PyAudio for I/O, pydub for conversion)
- Google Cloud Speech-to-Text integration for voice validation
- MCP (Model Context Protocol) configuration with GitHub server access
- SSL certificate management with certifi
- Environment-based platform configuration

## Development Environment

### Virtual Environment
The project uses uv. `uv sync` creates `.venv/` and installs the locked dependencies; `uv run` executes commands inside it, so there is no need to activate the venv.

### Dependencies
Dependencies are declared in `pyproject.toml` and pinned in `uv.lock`. The `google-adk` version in `uv.lock` should match `current_adk_version.txt`; CI updates both when it tests a new release. Key dependencies include:
- **google-adk**: Google Agent Development Kit with streaming support (version specified in current_adk_version.txt)
- **google-cloud-speech**: Google Cloud Speech-to-Text API for voice transcription
- **PyAudio**: Audio I/O library for real-time audio playback (requires PortAudio)
- **pydub**: Audio format conversion and manipulation (requires FFmpeg)
- **python-dotenv**: Environment variable management for platform configuration
- **audioop-lts**: Audio operations compatibility for Python 3.13+

**System Dependencies (macOS)**:
```bash
# Install via Homebrew
brew install portaudio ffmpeg
```

**System Dependencies (Linux - Debian/Ubuntu)**:
```bash
# Install via apt
sudo apt-get install portaudio19-dev ffmpeg
```

**Python Dependencies**:
```bash
uv sync
```

## Common Commands

Development and testing commands for this ADK streaming test project:

### Environment Setup
- **Install dependencies**: `uv sync`
- **Pin a specific ADK version**: `uv lock --upgrade-package "google-adk==<version>" && uv sync`
- **Add a dependency**: `uv add <package>`

### Testing Commands
- **Run all tests (recommended)**: `uv run python test_tool.py`
- **Test specific platform**: `uv run python test_tool.py --platform google-ai-studio`
- **Test specific model**: `uv run python test_tool.py --platform ge --model gemini-3.8-live`
- **Test with specific region**: `uv run python test_tool.py --platform ge --region europe-west1`
- **Test specific model in region**: `uv run python test_tool.py --platform ge --model gemini-live-2.5-flash-native-audio --region us-west1`
- **Run in headless mode (CI/GitHub Actions)**: `uv run python test_tool.py --headless`
- **View test results**: Open generated timestamped report files

### Platform Configuration
- **Google AI Studio**: Requires `GOOGLE_API_KEY` in `.env`, sets `GOOGLE_GENAI_USE_VERTEXAI=FALSE`
- **Gemini Enterprise** (formerly Vertex AI): Requires `GOOGLE_CLOUD_PROJECT` in `.env`, sets `GOOGLE_GENAI_USE_VERTEXAI=TRUE`
  - Use "Gemini Enterprise" in prose and report output, and `ge` in identifiers (`--platform ge`, `Config.GE_MODELS`, `ge-` test name prefix). Only SDK names such as `GOOGLE_GENAI_USE_VERTEXAI` keep "vertex"
  - **Region Priority**: CLI `--region` parameter > `GOOGLE_CLOUD_LOCATION` env var > `us-central1` default

## MCP Configuration

The project includes MCP (Model Context Protocol) configuration in `.mcp.json` with access to:

- **GitHub MCP Server**: Provides GitHub API functionality including repository management, issues, pull requests, and user information access
- Used for accessing ADK documentation and examples from google/adk-docs repository
- Enables integration with GitHub workflow for issue tracking and documentation updates

## Project Structure

```text
adk-streaming-test/
├── .venv/                 # Python virtual environment
├── .env                   # Environment variables (create manually)
├── .mcp.json             # MCP configuration for GitHub access
├── CLAUDE.md             # Project documentation for Claude Code
├── README.md             # Comprehensive project documentation
├── pyproject.toml        # Python dependencies
├── uv.lock               # Locked dependency versions
├── test_tool.py          # Main ADK streaming test tool
├── test_report_*.md      # Generated test reports with region and timestamp
├── whattime.m4a          # Audio test file ("What time is it now?")
└── LICENSE               # Project license
```

### File Details

- **test_tool.py**: Comprehensive test framework with classes for streaming tests, voice handling, and report generation
- **test_report_*.md**: Auto-generated reports with success metrics, transcriptions, error traces, and methodology documentation (format: `test_report_{region}_{timestamp}.md`)
- **.env**: Contains API keys and project configuration (not tracked in git)
- **whattime.m4a**: M4A audio file used for voice testing, converted to PCM format during tests

## Architecture

This project provides a comprehensive testing framework for Google ADK streaming functionality with the following architecture:

### Core Classes

#### ADKStreamingTester

Main test orchestrator that handles:

- Platform environment configuration (Google AI Studio vs Gemini Enterprise)
- ADK agent session creation with Google Search tool integration
- Text chat testing with streaming response collection
- Voice chat testing with audio processing pipeline
- Error handling and result collection
- Test validation using configurable success criteria

#### VoiceHandler

Audio processing engine that manages:

- Audio file loading and format conversion (M4A to 16kHz PCM)
- Real-time audio streaming in 1KB chunks
- Audio playback through system speakers (24kHz output)
- Speech-to-Text transcription for response validation
- PyAudio instance management and cleanup

#### Config

Centralized configuration management:

- Platform-specific model definitions
- Audio processing parameters (sample rates, formats, chunk sizes)
- Test criteria and validation keywords
- Timeout and streaming configuration

### Testing Pipeline

1. **Environment Setup**: Dynamic platform configuration based on test target
2. **Agent Creation**: ADK agent with Google Search tool for time queries
3. **Session Management**: Live session creation and streaming setup
4. **Test Execution**: Parallel text and voice testing across all models
5. **Response Processing**: Audio conversion, playback, and transcription
6. **Validation**: Keyword-based success criteria validation
7. **Report Generation**: Comprehensive analytics and error documentation

### Supported Models

#### Google AI Studio

- `gemini-2.5-flash-native-audio-preview-09-2025`: Native audio model
- `gemini-2.5-flash-native-audio-preview-12-2025`: Native audio model (December 2025 version)
- `gemini-3.1-flash-live-preview`: Gemini 3.1 Flash Live (legacy preview)
- `gemini-3.8-live`: Gemini 3.8 Live (stable)
- `gemini-3.8-live-extended-thinking`, `gemini-4-live`: Gemini 3.8 Live with background reasoning (stable)

#### Gemini Enterprise

- `gemini-live-2.5-flash-native-audio`: Native audio model
- `gemini-3.8-live`: Gemini 3.8 Live (GA)

All of these models are audio-only. Text tests use AUDIO modality with output transcription (see `is_audio_only_model()`).

### Audio Processing Flow

1. **Input**: M4A file → pydub conversion → 16kHz, mono, 16-bit PCM
2. **Streaming**: PCM chunks → ADK Live API → Real-time processing
3. **Output**: 24kHz audio response → PyAudio playback
4. **Validation**: Audio → Google Cloud Speech-to-Text → Content verification

### Report Generation

Automated generation of detailed test reports including:

- Test summary with success rates and platform breakdown
- Model-specific results with pass/fail status
- Voice transcription results for all successful voice tests
- Detailed error traces with full stack traces for debugging
- Test methodology documentation
- Environment and configuration information
- Failed test analysis with categorized failure reasons

## Testing Strategy

### Test Execution Flow

1. **Comprehensive Testing** (`uv run python test_tool.py`):
   - Tests all Google AI Studio models with both text and voice
   - Tests all Gemini Enterprise models with both text and voice
   - Generates combined analytics and success metrics
   - Produces detailed test report with transcriptions and error analysis

2. **Platform-Specific Testing**:
   - Isolates testing to single platform for focused debugging
   - Useful for API key validation and platform-specific issues

3. **Model-Specific Testing**:
   - Tests individual models for detailed analysis
   - Helps identify model-specific capabilities and limitations

### Validation Criteria

- **Response Content**: Must contain time-related keywords (time, clock, hour, minute, am, pm, utc, gmt, o'clock)
- **Tool Usage**: Agent must successfully use Google Search tool for real-time information
- **Streaming**: Bidirectional communication must work without connection errors
- **Audio Quality**: Voice responses must be playable and transcribable

### Error Handling

- **Connection Errors**: WebSocket connection issues with detailed traces
- **Model Availability**: Graceful handling of unavailable models
- **Authentication**: Clear error messages for API key and permission issues
- **Audio Processing**: Comprehensive error handling for audio pipeline failures
- **Timeouts**: Configurable timeout handling with 60-second default for voice tests

## Development Workflows

### Adding New Models

1. Update model lists in `Config.GOOGLE_AI_STUDIO_MODELS` or `Config.GE_MODELS`
2. Ensure model supports required modalities (text/audio)
3. Test with both platforms to verify compatibility
4. Update documentation with model capabilities and limitations

### Modifying Test Criteria

1. Update `Config.TEST_QUESTION` for different test scenarios
2. Modify `Config.TIME_KEYWORDS` for different validation criteria
3. Adjust `_verify_time_response()` method for custom validation logic
4. Update methodology documentation in report generation

### Extending Audio Capabilities

1. Modify `VoiceHandler` class for different audio formats
2. Update audio configuration in `Config` class
3. Ensure compatibility with ADK Live API requirements
4. Test with different audio sample rates and formats

### Report Customization

1. Modify report generation functions for additional metrics
2. Add new analysis sections in `generate_test_report()`
3. Customize output format and content structure
4. Include additional debugging information as needed
