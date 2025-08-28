# BlogProject

A simple blog platform built with ASP.NET Core Razor Pages (.NET 8), Entity Framework Core (Code First), and SQLite.

## Features

- CRUD operations for blog posts (Create, Read, Update, Delete)
- Entity Framework Core with SQLite database
- Razor Pages with Bootstrap 5 for responsive UI
- Data validation for required fields and max length
- Example seed data on first run
- Navigation bar with "Home" and "Posts"
- Ready for future API endpoints and Swagger integration

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- Visual Studio 2022 or later

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/blogproject.git
   cd blogproject
   ```
2. **Open the project:**
   - Launch Visual Studio 2022.
   - Open the solution file `BlogProject.sln` from the cloned repository.

3. **Run the project:**
   - Set the project as the startup project.
   - Press `F5` or click on "Start Debugging". This will build the project and launch it in your browser.

4. **Access the app:**
   Open your browser and navigate to `https://localhost:5001` or the URL shown in the console.

### Database

- The SQLite database (`blog.db`) is created automatically at startup.
- Example blog posts are seeded if the database is empty.

### Project Structure

- `Models/Post.cs` - Blog post entity
- `Data/BlogDbContext.cs` - Entity Framework Core context
- `Pages/Posts/` - Razor Pages for CRUD operations
- `Pages/Shared/_Layout.cshtml` - Navigation bar and layout

### Customization

- To add or modify seed data, edit the seeding section in `Program.cs`.
- To enable Swagger for future API endpoints, add the Swagger middleware in `Program.cs`.

## License

This project is licensed under the MIT License.