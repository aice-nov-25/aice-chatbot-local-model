# Chatbot Project - Local Models & Refactored Architecture

This version builds on the MCP integration from `1-mcp` by adding **local model support** and implementing a **comprehensive refactored architecture** with clean separation of concerns.

## Dependencies

This version adds support for local models and includes architectural improvements:

- **[langchain-ollama](https://python.langchain.com/docs/integrations/chat/ollama/)**: Integration with local Ollama models  
- **[pytest](https://docs.pytest.org/)**: Testing framework with configuration for deprecation warning suppression
- **Enhanced Architecture**: Modular design with configuration management and provider patterns

## New Features in This Version

### 🤖 Multi-Model Support
- **Gemini Models**: Cloud-based models via Google AI
- **Ollama Models**: Local models (gemma3:1b, phi4:latest, qwen3:32b) via Ollama
- **Model Selection**: Dropdown interface for choosing between different models

### 🏗️ Refactored Architecture  
- **lib/config.py**: Centralized configuration management with ModelConfig, ModelRegistry, and UIConstants
- **lib/model_providers.py**: Provider pattern implementation with BaseModelProvider, GeminiProvider, OllamaProvider, and ModelFactory
- **lib/ui.py**: UI component separation with setup_page(), render_sidebar(), display_chat_history()
- **ChatbotApp Class**: Object-oriented main application class replacing procedural code

### 🎛️ Enhanced Configuration Management
- **ModelConfig**: Dataclass for model specifications (name, display_name, provider)
- **ModelRegistry**: Central registry for available models with lookup methods
- **UIConstants**: Centralized UI strings and configuration values
- **Provider Factory**: Dynamic model creation based on provider type

### 📊 Reduced Console Noise
- **Logging Optimization**: Reduced log levels from DEBUG to INFO
- **Simplified Debug Info**: Streamlined debug panel with essential information only
- **Clean Console Output**: Minimal MCP debug logging (level 0)

## Project Structure
```
2-local-model/
├── lib/                     # Enhanced modular architecture
│   ├── __init__.py         # Package initialization
│   ├── ai.py               # AI models, chains, and MCP agents  
│   ├── config.py           # NEW: Configuration management
│   ├── model_providers.py  # NEW: Provider pattern for models
│   ├── ui.py               # NEW: UI component separation
│   └── utils.py            # Streamlined utilities
├── main.py                 # Refactored with ChatbotApp class
├── pyproject.toml          # Updated with pytest config
└── .env                    # Environment variables
```

## Differences from 1-mcp

This version represents a significant architectural evolution:

1. **✅ Local Model Support**: Added Ollama integration for offline model usage
2. **✅ Clean Architecture**: Implemented proper separation of concerns with dedicated modules
3. **✅ Configuration Management**: Centralized model and UI configuration  
4. **✅ Provider Pattern**: Extensible model provider system for easy addition of new model types
5. **✅ Reduced Noise**: Optimized logging and console output for better developer experience
6. **✅ OOP Design**: Converted from procedural to object-oriented ChatbotApp class
7. **✅ Testing Setup**: Added pytest configuration with warning suppression

### Technical Implementation Notes

- **Model Factory**: Dynamic model instantiation based on configuration
- **Provider Abstraction**: Unified interface for different model providers
- **UI Separation**: Modular UI components for better maintainability  
- **Configuration Registry**: Type-safe model configuration management
- **Error Handling**: Graceful fallbacks when Ollama is not available
- **Session Management**: Improved state handling with centralized UI functions

This version demonstrates production-ready patterns for multi-provider model integration with clean, maintainable architecture suitable for enterprise applications.