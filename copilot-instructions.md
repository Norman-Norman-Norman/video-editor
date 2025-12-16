# Copilot Instructions for Video Editor

This document provides guidance for GitHub Copilot when working on the video-editor project, a professional-grade video editor built with WinUI 3 and C# (.NET 10).

## Project Overview

**video-editor** is a world-class open source video editor for Windows, leveraging the modern WinUI 3 framework and .NET 10 to deliver professional-grade video editing capabilities.

## Technology Stack

- **Framework**: .NET 10
- **Language**: C# 12 or later
- **UI Framework**: WinUI 3 (Windows App SDK)
- **Platform**: Windows 10/11

## Code Style and Standards

### General C# Guidelines

- Follow Microsoft's C# coding conventions
- Use modern C# features (pattern matching, records, file-scoped namespaces, etc.)
- Prefer `var` when the type is obvious from the right side of the assignment
- Use nullable reference types (`#nullable enable`)
- Follow async/await best practices - suffix async methods with `Async`
- Use expression-bodied members for simple properties and methods
- Prefer LINQ for collection operations when it improves readability

### Naming Conventions

- **Classes/Interfaces/Structs**: PascalCase (e.g., `VideoTimeline`, `IMediaProcessor`)
- **Methods/Properties**: PascalCase (e.g., `ProcessVideo()`, `CurrentFrame`)
- **Private fields**: camelCase with underscore prefix (e.g., `_videoStream`, `_frameBuffer`)
- **Local variables**: camelCase (e.g., `frameCount`, `videoPath`)
- **Constants**: PascalCase (e.g., `MaxFrameRate`, `DefaultBufferSize`)
- **Async methods**: Suffix with `Async` (e.g., `LoadVideoAsync()`, `ExportAsync()`)

### File Organization

```
/src
  /VideoEditor.Core          # Core video processing logic
  /VideoEditor.UI            # WinUI 3 UI components
  /VideoEditor.Effects       # Video effects and filters
  /VideoEditor.Codecs        # Video/audio codec support
  /VideoEditor.Services      # Business logic services
/tests
  /VideoEditor.Tests.Unit
  /VideoEditor.Tests.Integration
/docs
```

## WinUI 3 Specific Guidelines

### XAML Best Practices

- Use `x:Bind` instead of `Binding` for better performance
- Implement MVVM pattern with clear separation of concerns
- Use `ObservableCollection` for dynamic lists
- Leverage `INotifyPropertyChanged` or community MVVM toolkits (CommunityToolkit.Mvvm)
- Use resource dictionaries for shared styles and templates
- Prefer custom controls over code-behind when logic is reusable

### UI/UX Considerations

- Follow Windows 11 design language (Fluent Design System)
- Implement proper keyboard navigation and accessibility features
- Support dark and light themes
- Use appropriate controls from WinUI 3 gallery
- Ensure responsive layouts for different window sizes
- Implement proper error handling with user-friendly messages

### Performance Optimization

- Use virtualization for large lists (`ItemsRepeater`, `ListView` with virtualization)
- Implement lazy loading for heavy resources
- Dispose of unmanaged resources properly (`IDisposable`, `using` statements)
- Use background threads for heavy computations, never block UI thread
- Leverage `Task.Run` for CPU-bound operations
- Cache frequently accessed resources

## Video Editing Domain Guidelines

### Video Processing

- Support multiple video formats (MP4, AVI, MOV, MKV, etc.)
- Implement efficient frame-by-frame processing with buffering
- Use hardware acceleration when available (GPU rendering)
- Handle large video files with streaming and chunking
- Implement proper memory management for video buffers
- Support multiple video/audio tracks

### Performance Critical Areas

- **Timeline scrubbing**: Must be smooth and responsive
- **Real-time preview**: Target 30+ fps for preview playback
- **Rendering/Export**: Use multi-threading and progress reporting
- **Undo/Redo**: Implement efficient command pattern
- **Effects processing**: Optimize for real-time application

### Audio/Video Sync

- Maintain precise audio-video synchronization
- Handle variable frame rate videos correctly
- Implement accurate timestamp management
- Support multiple audio tracks and mixing

## Architecture Patterns

### MVVM Pattern

```csharp
// ViewModel example
public class TimelineViewModel : ObservableObject
{
    private TimeSpan _currentPosition;
    
    public TimeSpan CurrentPosition
    {
        get => _currentPosition;
        set => SetProperty(ref _currentPosition, value);
    }
    
    public ICommand PlayCommand { get; }
    public ICommand PauseCommand { get; }
}
```

### Dependency Injection

- Use built-in .NET dependency injection
- Register services in `App.xaml.cs` or a separate configuration class
- Prefer constructor injection
- Use interfaces for better testability

### Service Layer

```csharp
public interface IVideoService
{
    Task<VideoInfo> LoadVideoAsync(string path, CancellationToken ct);
    Task<bool> ExportVideoAsync(ExportSettings settings, IProgress<double> progress);
    Task ApplyEffectAsync(IEffect effect, TimeRange range);
}
```

## Error Handling

- Use try-catch blocks appropriately, especially for I/O operations
- Provide meaningful error messages to users
- Log errors with sufficient context for debugging
- Handle file access errors gracefully (permissions, file in use, etc.)
- Implement retry logic for transient failures
- Use `ILogger` for structured logging

## Testing Guidelines

- Write unit tests for business logic and services
- Mock file system operations and external dependencies
- Test edge cases (empty files, corrupted media, large files)
- Integration tests for video processing pipeline
- UI tests for critical user workflows
- Aim for high code coverage in core logic

## Async/Await Best Practices

```csharp
// Good: Async all the way
public async Task ProcessVideoAsync(string path)
{
    var data = await LoadVideoDataAsync(path);
    await ProcessDataAsync(data);
    await SaveResultAsync();
}

// Use ConfigureAwait(false) in library code
var result = await operation.ConfigureAwait(false);

// Use CancellationToken for long-running operations
public async Task<Video> LoadVideoAsync(string path, CancellationToken ct)
{
    ct.ThrowIfCancellationRequested();
    // ... implementation
}
```

## Security Considerations

- Validate all user input (file paths, URLs, settings)
- Implement file type validation before processing
- Handle potentially malicious video files safely
- Don't expose internal file paths in error messages
- Implement proper sandboxing for user-provided plugins/scripts
- Use secure file handling APIs

## Accessibility

- Provide keyboard shortcuts for all major operations
- Implement screen reader support with proper XAML automation properties
- Ensure high contrast mode compatibility
- Support keyboard navigation throughout the application
- Provide text alternatives for visual indicators

## Comments and Documentation

- Use XML documentation comments for public APIs
- Explain complex algorithms and business logic
- Document performance-critical code paths
- Keep comments up-to-date with code changes
- Avoid obvious comments ("// increment i" is not helpful)

## Common Pitfalls to Avoid

- **Memory leaks**: Always unsubscribe from events, dispose resources
- **Blocking the UI thread**: Use async/await, never `Task.Wait()` or `.Result` on UI thread
- **Large objects in memory**: Stream large files, don't load entirely into memory
- **Improper exception handling**: Don't catch and swallow exceptions without logging
- **Not cancelling async operations**: Always pass and respect `CancellationToken`
- **Synchronization issues**: Use proper thread synchronization for shared state

## Recommended NuGet Packages

- **CommunityToolkit.Mvvm**: MVVM helpers and base classes
- **CommunityToolkit.WinUI.UI.Controls**: Additional UI controls
- **FFMpegCore** or **MediaFoundation**: Video processing
- **Serilog**: Structured logging
- **FluentAssertions**: Better test assertions
- **Moq** or **NSubstitute**: Mocking framework for tests

## Git Commit Messages

- Use imperative mood ("Add feature" not "Added feature")
- Keep first line under 72 characters
- Provide detailed description when necessary
- Reference issue numbers when applicable

## Additional Resources

- [WinUI 3 Documentation](https://learn.microsoft.com/windows/apps/winui/winui3/)
- [.NET 10 Documentation](https://learn.microsoft.com/dotnet/)
- [C# Coding Conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- [Windows App SDK](https://learn.microsoft.com/windows/apps/windows-app-sdk/)

---

**Note**: This is a living document. Update these instructions as the project evolves and new patterns emerge.
