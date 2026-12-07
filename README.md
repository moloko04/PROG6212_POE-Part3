RaceDay Platform - Part 3

CI/CD Status [![.NET Build](https://github.com/moloko04/PROG6212_POE-Part3/actions/workflows/dotnet.yml/badge.svg)](https://github.com/moloko04/PROG6212_POE-Part3/actions/workflows/dotnet.yml)

This is the final part of the RaceDay platform, bringing together the API and the MVC frontend into a production-ready application.

Features Implemented
*   **ASP.NET Core MVC Frontend:** A complete web interface that consumes the Part 2 RESTful API using `HttpClient`. No direct database access exists in this project.
*   **Session-Based Authentication:** Users can register and log in. A JWT token is retrieved from the API and stored in the session to authenticate subsequent API requests.
*   **Role-Based Interfaces:** Distinct UI and navigation experiences for Organisers and Participants. Unauthenticated users are blocked from protected routes.
*   **Azure Blob Storage Integration:** The API handles image uploads.
*   **Docker Support:** The MVC application is containerized.

Prerequisites
*   .NET 8.0 SDK 
*   SQL Server (Running locally)
*   Docker Desktop (Optional, for containerization)

How to Run Locally (Visual Studio)
1. Open `RaceDay.API.sln` in Visual Studio.
3. Right-click the Solution in Solution Explorer -> **Properties** -> **Configure Startup Projects**.
4. Select **Multiple startup projects**.
5. Set both `RaceDay.API` and `RaceDay.Web` to **Start**.
6. Press `F5` to run. Two browser windows should open: Swagger for the API, and the Web UI.

🐳 Docker Instructions
To build and run the MVC Web application inside a Docker container, navigate to the root directory (where the `.sln` and `Dockerfile` are located) and run the following commands:

1. Open a terminal in the `RaceDay.Web` project folder.
2. Build the Docker image:
   ```bash
   docker build -t raceday-web -f Dockerfile .
3. docker run -d -p 8080:8080 --name raceday-web-container raceday-web
4. Access the application at: http://localhost:8080


YouTube Video
[Watch my explanation video here](https://youtu.be/1MYHwklq6FQ?si=vPlYT50bjRjb3_x1)
