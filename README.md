# FilterCamera Backend API

A modern ASP.NET Core Web API backend service for a mobile photo filtering application. This service provides the server-side infrastructure to support user management, photo processing, and cloud storage capabilities for the FilterCamera mobile app.

## Features

- **User Management System**: Secure user authentication and profile management
- **Photo Storage**: Cloud-based file storage for user photos and filtered images
- **API Endpoints**: RESTful API design for seamless mobile app integration
- **Cross-Platform**: Built with .NET 8 for optimal performance across platforms

## Technology Stack

- **Framework**: ASP.NET Core 8.0
- **Language**: C# 12
- **Architecture**: RESTful Web API
- **Database**: Configurable (Entity Framework ready)
- **Authentication**: JWT Token-based security

## Getting Started

### Prerequisites

- .NET 8.0 SDK
- Visual Studio 2022 or VS Code
- Git

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd FilterCamera
```

2. Restore packages
```bash
dotnet restore
```

3. Run the application
```bash
dotnet run --project FilterCamera/FilterCamera.csproj
```

The API will be available at `https://localhost:5001` with Swagger UI at `https://localhost:5001/swagger`.

## Project Structure

```
FilterCamera/
├── Controllers/          # API controllers
├── Models/              # Data models
├── Services/            # Business logic services
├── Data/                # Database context and migrations
├── Properties/          # Launch settings
├── appsettings.json     # Configuration
└── Program.cs           # Application entry point
```

## API Endpoints

- `GET /WeatherForecast` - Sample weather forecast endpoint
- `POST /api/auth/login` - User authentication (planned)
- `POST /api/photos/upload` - Photo upload (planned)
- `GET /api/photos/{id}` - Photo retrieval (planned)

## Development

This project follows modern .NET development practices with:
- Minimal API design
- Dependency injection
- Async/await patterns
- Comprehensive error handling

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License.