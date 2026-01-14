# GitHub Copilot Instructions for Video Editor

## Repository Overview

This is a world-class open source video editor built for Windows using modern Microsoft technologies:

- **Platform**: Windows
- **UI Framework**: WinUI 3
- **Language**: C# 
- **Runtime**: .NET 10
- **Project Type**: Professional-grade desktop video editing application

The project aims to provide professional-grade video editing capabilities with a native Windows user experience.

## Build and Development Instructions

### Prerequisites
- .NET 10 SDK
- Visual Studio 2022 (or later) with the following workloads:
  - .NET Desktop Development
  - Windows application development (WinUI 3)
- Windows 10/11 SDK

### Installation
```bash
# Clone the repository
git clone https://github.com/Norman-Norman-Norman/video-editor.git
cd video-editor

# Restore dependencies (when project files are added)
dotnet restore

# Build the project
dotnet build

# Run the application
dotnet run
```

### Development Workflow
1. Open the solution file (.sln) in Visual Studio 2022
2. Restore NuGet packages if prompted
3. Set the startup project
4. Press F5 to build and run with debugging

## Project Structure

The project is in early development. Expected structure:

```
video-editor/
├── .github/                 # GitHub configuration and workflows
│   └── copilot-instructions.md
├── src/                     # Source code (to be added)
│   ├── VideoEditor.App/     # Main WinUI 3 application
│   ├── VideoEditor.Core/    # Core video processing logic
│   ├── VideoEditor.UI/      # UI components and controls
│   └── VideoEditor.Models/  # Data models and interfaces
├── tests/                   # Unit and integration tests
├── docs/                    # Documentation
└── README.md               # Project overview
```

## Coding Conventions

### C# Style Guidelines
- Follow [Microsoft C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- Use C# 13 features where appropriate
- Prefer nullable reference types (`#nullable enable`)
- Use async/await for asynchronous operations
- Follow PascalCase for public members, camelCase for private fields with underscore prefix (`_fieldName`)

### WinUI 3 Specific Patterns
- Use MVVM (Model-View-ViewModel) pattern for UI architecture
- Leverage data binding where possible
- Use dependency injection for service management
- Follow WinUI 3 naming conventions for XAML files and code-behind

### Code Organization
- One class per file
- Group related functionality into namespaces
- Keep UI logic separate from business logic
- Use partial classes appropriately for generated code

### Performance Considerations
- Video processing is performance-critical
- Use appropriate async patterns to keep UI responsive
- Consider memory management for large video files
- Profile and optimize hot paths

## Testing

### Test Framework
- **Unit Tests**: xUnit or NUnit
- **UI Tests**: WinUI 3 Test Framework or Appium
- **Integration Tests**: Custom test harness for video processing pipelines

### Running Tests
```bash
# Run all tests
dotnet test

# Run tests with coverage
dotnet test /p:CollectCoverage=true

# Run specific test project
dotnet test tests/VideoEditor.Core.Tests
```

### Testing Best Practices
- Write unit tests for core video processing logic
- Test edge cases (empty videos, corrupt files, large files)
- Mock UI dependencies in unit tests
- Include performance benchmarks for critical paths
- Test on different Windows versions (Windows 10, 11)

## Important Notes for AI Agents

### Critical Considerations
1. **Performance**: Video editing is highly performance-sensitive. Always consider memory usage and processing speed when making changes.

2. **Thread Safety**: Video processing often involves multi-threading. Ensure thread-safe operations and proper synchronization.

3. **UI Responsiveness**: Never block the UI thread. Use async/await and background workers for long-running operations.

4. **File Handling**: 
   - Videos can be very large files (multi-GB)
   - Always handle file operations asynchronously
   - Properly dispose of file handles and streams
   - Consider memory-mapped files for large video processing

5. **Error Handling**:
   - Video files can be corrupt or in unexpected formats
   - Provide graceful error handling and user feedback
   - Log errors comprehensively for debugging

6. **WinUI 3 Specifics**:
   - WinUI 3 uses the Windows App SDK
   - UI updates must happen on the UI thread
   - Use `DispatcherQueue` for UI thread marshaling

7. **Dependencies**:
   - Be mindful of library compatibility with .NET 10
   - Consider licensing when adding video codec libraries
   - Prefer maintained, actively developed libraries

8. **Platform Constraints**:
   - This is a Windows-only application
   - Leverage Windows-specific features (Windows Media Foundation, DirectX)
   - Consider Windows 10/11 API availability

### When Adding New Features
- Consider accessibility (screen readers, keyboard navigation)
- Follow Windows UX guidelines
- Add appropriate telemetry/logging
- Update documentation
- Write tests before implementation (TDD when possible)

### Security Considerations
- Validate all user input and file paths
- Be cautious with file system access
- Consider sandboxing video processing operations
- Protect against malicious video files

### Code Review Checklist
- Does it follow MVVM pattern?
- Is the UI thread kept responsive?
- Are resources properly disposed?
- Is error handling comprehensive?
- Are there appropriate tests?
- Is performance acceptable for video editing scenarios?
