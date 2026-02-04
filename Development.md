# Development

This guide covers building Cliparino from source and contributing to the project.

## Prerequisites

- **.NET 8 SDK**: [Download](https://dotnet.microsoft.com/download/dotnet/8.0)
- **Git**: [Download](https://git-scm.com/downloads)
- **Visual Studio 2022** or **VS Code** (recommended)
- **OBS Studio**: For testing integration

## Clone the Repository

```bash
git clone https://github.com/angrmgmt/Cliparino.git
cd Cliparino
```

## Project Structure

```
Cliparino/
├── src/
│   └── Cliparino.Core/          # Main application
│       ├── Controllers/         # HTTP API
│       ├── Models/              # Data models
│       ├── Services/            # Business logic
│       ├── UI/                  # Windows Forms
│       └── wwwroot/             # Web player
├── src/tests/
│   └── Cliparino.Core.Tests/    # Unit tests
├── installer/                   # Inno Setup scripts
├── wiki/                        # Documentation source
├── .github/workflows/           # CI/CD
├── Cliparino.sln                # Solution file
└── LICENSE                      # LGPL 2.1
```

## Build from Source

### Command Line

```bash
# Restore dependencies
dotnet restore

# Build in Debug mode
dotnet build

# Build in Release mode
dotnet build -c Release
```

### Visual Studio

1. Open `Cliparino.sln`
2. Set `Cliparino.Core` as startup project
3. Press F5 to build and run

### VS Code

1. Open the repository folder
2. Install C# extension
3. Press F5 to launch (uses `.vscode/launch.json`)

## Run Tests

```bash
# Run all tests
dotnet test

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"

# Run specific test project
dotnet test src/tests/Cliparino.Core.Tests
```

## Configuration for Development

Create `appsettings.Development.json` for local settings:

```json
{
  "Twitch": {
    "ClientId": "YOUR_DEV_CLIENT_ID"
  },
  "Serilog": {
    "MinimumLevel": {
      "Default": "Debug"
    }
  }
}
```

**Note:** Never commit files containing real Client IDs.

## Publish Self-Contained

```bash
# Publish for Windows x64
dotnet publish src/Cliparino.Core -c Release -r win-x64 --self-contained

# Output location
# src/Cliparino.Core/bin/Release/net8.0-windows/win-x64/publish/
```

## Build Installer

Requires [Inno Setup](https://jrsoftware.org/isinfo.php) installed.

```bash
# First, publish the application
dotnet publish src/Cliparino.Core -c Release -r win-x64 --self-contained

# Then compile the installer
"C:\Program Files (x86)\Inno Setup 6\ISCC.exe" installer/Cliparino.iss

# Output: out/Cliparino-X.Y.Z-Setup.exe
```

## Code Style

- Use C# coding conventions
- Enable nullable reference types
- Prefer `record` types for immutable data
- Use dependency injection for services
- Follow async/await patterns

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Interfaces | I prefix | `IPlaybackEngine` |
| Private fields | underscore prefix | `_logger` |
| Async methods | Async suffix | `PlayClipAsync` |
| Properties | PascalCase | `CurrentState` |

## Adding a New Feature

### 1. Create Service Interface

```csharp
// Services/IMyFeature.cs
public interface IMyFeature
{
    Task DoSomethingAsync();
}
```

### 2. Implement Service

```csharp
// Services/MyFeature.cs
public class MyFeature : IMyFeature
{
    private readonly ILogger<MyFeature> _logger;

    public MyFeature(ILogger<MyFeature> logger)
    {
        _logger = logger;
    }

    public async Task DoSomethingAsync()
    {
        _logger.LogInformation("Doing something");
        // Implementation
    }
}
```

### 3. Register in DI

```csharp
// Program.cs
builder.Services.AddSingleton<IMyFeature, MyFeature>();
```

### 4. Add Tests

```csharp
// Tests/Services/MyFeatureTests.cs
public class MyFeatureTests
{
    [Fact]
    public async Task DoSomethingAsync_WhenCalled_DoesExpectedThing()
    {
        // Arrange
        var logger = Mock.Of<ILogger<MyFeature>>();
        var feature = new MyFeature(logger);

        // Act
        await feature.DoSomethingAsync();

        // Assert
        // Verify behavior
    }
}
```

## Adding a Chat Command

1. **Define Command Record** in `Models/ChatCommand.cs`:
   ```csharp
   public record MyCommand(ChatMessage Source, string Argument) : ChatCommand(Source);
   ```

2. **Add Parsing Logic** in `CommandRouter.cs`:
   ```csharp
   if (message.StartsWith("!mycommand", StringComparison.OrdinalIgnoreCase))
   {
       return new MyCommand(chatMessage, message[11..].Trim());
   }
   ```

3. **Add Execution Logic** in `CommandRouter.ExecuteCommandAsync`:
   ```csharp
   case MyCommand cmd:
       await HandleMyCommandAsync(cmd);
       break;
   ```

## Adding an API Endpoint

1. **Create or Modify Controller**:
   ```csharp
   [HttpPost("myendpoint")]
   public async Task<IActionResult> MyEndpoint([FromBody] MyRequest request)
   {
       // Implementation
       return Ok(new { message = "Success" });
   }
   ```

2. **Document in Wiki**: Update `HTTP-API.md`

## Debugging

### Enable Verbose Logging

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Verbose"
    }
  }
}
```

### Debug OBS Connection

```csharp
_logger.LogDebug("OBS request: {Request}", JsonSerializer.Serialize(request));
_logger.LogDebug("OBS response: {Response}", JsonSerializer.Serialize(response));
```

### Debug Twitch API

Check logs for HTTP requests and responses.

## CI/CD

### Build Workflow (`.github/workflows/build.yml`)

Runs on every push and PR:
1. Checkout code
2. Setup .NET 8
3. Restore dependencies
4. Build solution
5. Run tests

### Release Workflow (`.github/workflows/release.yml`)

Runs on version tags (`v*`):
1. Build and test
2. Publish self-contained app
3. Compile Inno Setup installer
4. Create GitHub release
5. Upload installer

### Creating a Release

```bash
# Update version in .csproj if needed
# Commit changes
git commit -am "Prepare v2.1.0 release"

# Create and push tag
git tag v2.1.0
git push origin v2.1.0

# GitHub Actions will:
# - Build the installer
# - Create a release
# - Upload Cliparino-2.1.0-Setup.exe
```

## Contributing

### Pull Request Process

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make changes and add tests
4. Ensure tests pass: `dotnet test`
5. Commit with clear message
6. Push and create PR

### Commit Message Format

```
type: brief description

Longer explanation if needed.

Closes #123
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Code Review

PRs require:
- Passing CI build
- Test coverage for new code
- Documentation updates if needed
- Approval from maintainer

## Resources

- [.NET 8 Documentation](https://docs.microsoft.com/en-us/dotnet/)
- [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/)
- [obs-websocket Protocol](https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md)
- [Twitch API Reference](https://dev.twitch.tv/docs/api/)
- [Inno Setup Documentation](https://jrsoftware.org/ishelp/)

---

**Next**: [Home](Home) | [Architecture](Architecture)
