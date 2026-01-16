# GitHub Copilot Instructions for Video Editor

## Project Overview

This is a world-class open source video editor built with **WinUI 3** and **C#** targeting **.NET 10**. The application is designed to provide professional-grade video editing capabilities for Windows.

### Technology Stack

- **Framework**: WinUI 3 (Windows UI Library 3)
- **Language**: C# 12+
- **Runtime**: .NET 10
- **Platform**: Windows 10/11
- **Architecture**: MVVM (Model-View-ViewModel)

## File Structure Guidelines

### Recommended Directory Structure

```
/
├── src/
│   ├── VideoEditor/              # Main application project
│   │   ├── Views/                # XAML views and code-behind
│   │   ├── ViewModels/           # View models (MVVM pattern)
│   │   ├── Models/               # Data models and business logic
│   │   ├── Services/             # Application services
│   │   ├── Controls/             # Custom user controls
│   │   ├── Converters/           # Value converters for XAML binding
│   │   ├── Helpers/              # Helper and utility classes
│   │   ├── Assets/               # Images, icons, and resources
│   │   └── Strings/              # Localization resources
│   └── VideoEditor.Core/         # Core video processing library
│       ├── Processing/           # Video processing engine
│       ├── Codecs/              # Video/audio codec implementations
│       ├── Effects/             # Video effects and filters
│       └── Timeline/            # Timeline management
├── tests/
│   ├── VideoEditor.Tests/        # Unit tests
│   └── VideoEditor.IntegrationTests/  # Integration tests
├── docs/                         # Documentation
└── samples/                      # Sample projects and examples
```

## C# Coding Conventions

### General Guidelines

- **Naming Conventions**:
  - PascalCase for classes, methods, properties, and public fields
  - camelCase for private fields with underscore prefix (`_fieldName`)
  - UPPER_CASE for constants
  - Interfaces start with `I` (e.g., `IVideoService`)
  - Async methods end with `Async` suffix

- **File Organization**:
  - One class per file
  - File name matches class name
  - Organize using statements: System namespaces first, then third-party, then project namespaces

- **Modern C# Features**:
  - Use nullable reference types (`#nullable enable`)
  - Prefer primary constructors where appropriate (C# 12+)
  - Use file-scoped namespaces
  - Use pattern matching and switch expressions
  - Prefer `async`/`await` over blocking calls
  - Use `required` keyword for required properties

### Code Example

```csharp
using System;
using System.Threading.Tasks;
using Microsoft.UI.Xaml.Controls;
using VideoEditor.Core.Services;

#nullable enable

namespace VideoEditor.ViewModels;

public sealed partial class TimelineViewModel : ObservableObject
{
    private readonly IVideoService _videoService;
    private readonly ITimelineService _timelineService;
    
    [ObservableProperty]
    private double _playbackPosition;
    
    [ObservableProperty]
    private bool _isPlaying;
    
    public TimelineViewModel(IVideoService videoService, ITimelineService timelineService)
    {
        _videoService = videoService ?? throw new ArgumentNullException(nameof(videoService));
        _timelineService = timelineService ?? throw new ArgumentNullException(nameof(timelineService));
    }
    
    [RelayCommand]
    private async Task PlayAsync()
    {
        IsPlaying = true;
        await _videoService.PlayAsync();
    }
}
```

## WinUI 3 Specific Guidelines

### XAML Conventions

- **View Structure**:
  - Keep code-behind minimal - business logic belongs in ViewModels
  - Use `x:Bind` instead of `Binding` for better performance
  - Leverage WinUI 3 controls: `NavigationView`, `InfoBar`, `TeachingTip`
  - Use `ThemeResource` for colors and brushes to support light/dark themes

- **Resource Management**:
  - Define styles in `ResourceDictionary` files
  - Use merged dictionaries for organization
  - Follow WinUI 3 naming conventions for resources

### MVVM Pattern

- **ViewModels**:
  - Inherit from `ObservableObject` (CommunityToolkit.Mvvm)
  - Use `[ObservableProperty]` source generators for properties
  - Use `[RelayCommand]` for command bindings
  - Implement `INavigationAware` for navigation lifecycle
  - Keep ViewModels testable - inject dependencies

- **Models**:
  - Keep models simple and focused
  - Use record types for immutable data
  - Implement `INotifyPropertyChanged` only if needed for dynamic updates

- **Services**:
  - Define interfaces for all services
  - Register services in dependency injection container
  - Use async/await for I/O operations
  - Follow single responsibility principle

### Dependency Injection

```csharp
// Register services in App.xaml.cs or using Microsoft.Extensions.DependencyInjection
services.AddSingleton<IVideoService, VideoService>();
services.AddTransient<TimelineViewModel>();
```

## Video Processing Guidelines

### Performance Considerations

- **Async Processing**: All video/audio processing must be asynchronous
- **Threading**: Use `Task.Run` for CPU-intensive operations, keep UI thread responsive
- **Memory Management**: 
  - Dispose of video frames and buffers properly
  - Use `IDisposable` pattern for resource management
  - Leverage `MemoryPool<T>` for buffer reuse
- **Streaming**: Process video in chunks, not entire files in memory

### Video Format Support

- Prioritize common formats: MP4, MOV, AVI, MKV
- Support modern codecs: H.264, H.265/HEVC, VP9, AV1
- Handle both variable and constant frame rates
- Support multiple audio tracks and subtitles

## Testing Conventions

### Unit Tests

- **Framework**: xUnit or MSTest
- **Naming**: `MethodName_Scenario_ExpectedBehavior`
- **Structure**: Arrange-Act-Assert pattern
- **Mocking**: Use Moq or NSubstitute for dependencies
- **Async Tests**: Use `async Task` for async method tests

```csharp
[Fact]
public async Task PlayAsync_WhenCalled_ShouldStartPlayback()
{
    // Arrange
    var mockVideoService = new Mock<IVideoService>();
    var viewModel = new TimelineViewModel(mockVideoService.Object, /* ... */);
    
    // Act
    await viewModel.PlayCommand.ExecuteAsync(null);
    
    // Assert
    Assert.True(viewModel.IsPlaying);
    mockVideoService.Verify(s => s.PlayAsync(), Times.Once);
}
```

### Integration Tests

- Test actual video processing pipelines
- Use small sample video files for testing
- Verify output quality and format correctness
- Test performance under various scenarios

## Common Patterns

### ✅ Best Practices

1. **Separation of Concerns**: Keep UI, business logic, and data access separate
2. **Async All The Way**: Avoid blocking calls in async methods
3. **Resource Cleanup**: Always dispose of video resources (frames, decoders, encoders)
4. **Error Handling**: Use try-catch for file operations and codec errors
5. **Progress Reporting**: Use `IProgress<T>` for long-running operations
6. **Cancellation**: Support `CancellationToken` for cancellable operations
7. **Immutability**: Prefer immutable data structures where possible
8. **Null Safety**: Enable nullable reference types and handle nulls explicitly

### ❌ Anti-Patterns to Avoid

1. **Blocking UI Thread**: Never block with `.Result` or `.Wait()` in UI code
2. **Memory Leaks**: Forgetting to unsubscribe from events or dispose resources
3. **God Objects**: Creating ViewModels or services that do too much
4. **Hard-coded Paths**: Always use configurable paths and settings
5. **Ignoring Exceptions**: Catch specific exceptions, log them, provide user feedback
6. **Synchronous File I/O**: Always use async file operations
7. **Tight Coupling**: Avoid direct dependencies - use interfaces and DI
8. **Magic Numbers**: Use named constants for frame rates, resolutions, etc.

## Project-Specific Rules

### Video Timeline Management

- Timeline should support multiple video/audio tracks
- Use frame-accurate seeking (frame numbers, not just time)
- Implement non-destructive editing (store edits as metadata)
- Support undo/redo for all timeline operations

### Effects and Filters

- Effects should be composable and stackable
- Use GPU acceleration where possible (DirectX, compute shaders)
- Support real-time preview with lower quality for performance
- Cache rendered frames for scrubbing performance

### Export Settings

- Provide presets for common platforms (YouTube, Instagram, etc.)
- Support custom resolution, bitrate, and codec settings
- Show estimated file size before export
- Support hardware-accelerated encoding (Intel Quick Sync, NVIDIA NVENC, AMD VCE)

### User Experience

- Auto-save project periodically
- Show progress indicators for long operations
- Support keyboard shortcuts for common actions
- Implement zoom and pan for timeline navigation
- Provide visual feedback for all user actions

## Performance Optimization

- **UI Virtualization**: Use `ItemsRepeater` for large lists
- **Image Loading**: Load thumbnails asynchronously and cache them
- **Hardware Acceleration**: Leverage GPU for video decoding/encoding
- **Lazy Loading**: Load project assets on-demand
- **Background Processing**: Process video in background threads
- **Memory Pressure**: Monitor memory usage and unload unused resources

## Accessibility

- Support keyboard navigation throughout the application
- Provide screen reader support with proper XAML automation properties
- Support high contrast themes
- Provide text alternatives for visual elements
- Follow Windows accessibility guidelines

## Localization

- Use resource files (.resw) for all user-facing strings
- Support multiple languages from the start
- Never hard-code user-facing text in code or XAML
- Use `x:Uid` for XAML element localization

## Documentation Standards

- XML documentation comments for all public APIs
- Document complex algorithms and video processing logic
- Include code examples for non-obvious usage
- Keep README updated with setup and build instructions

## Security Considerations

- Validate all user input and file paths
- Sanitize file names before writing to disk
- Handle untrusted video files safely (codec vulnerabilities)
- Don't execute arbitrary code from project files
- Use secure methods for any network operations

## Build and Deployment

- Target Windows 10 version 1809+ for WinUI 3 compatibility
- Package as MSIX for Microsoft Store distribution
- Support both Debug and Release configurations
- Include version information in assembly metadata
- Use CI/CD for automated builds and testing

---

**Last Updated**: 2026-01-16  
**Target Framework**: .NET 10  
**WinUI Version**: 3.x  
**C# Version**: 12+
