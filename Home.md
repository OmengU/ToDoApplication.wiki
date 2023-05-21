# ToDoApplication Documentation
This wiki includes the documentation of the ToDoApplication project. General information about the project can be found in the README.md file of the Repository. This documentation will include:
- Information about the underlying architecture of the project
- Instructions on how to run the individual components of the application
- Explanation of code and the tech stack
- Documentation of the API

## Architecture(structure) of the project:
<img src="https://raw.githubusercontent.com/OmengU/ToDoApplication/fcf9a9f5c0237f265bee6c11b535253f83b5274a/documentation/images/architecture.png" alt="architecture" height="750rem">

A detailed description of the backend can be found [here](https://github.com/OmengU/ToDoApplication/wiki/Backend).

## Getting started:

Currently there are no builds of the application available, because providing those is beyond my level of expertise. I have, however tried my best make the process of running the code as simple as possible. The following sections will explain how to start the three main components of the application.

### backend
Required software:
- Visual Studio (2022)
- Docker (Desktop)

Steps:
1. Open ```ToDoApi.sln``` in Visual Studio
2. Start the database. This is done through docker as I have provided a docker-compose file
   1. Open Developer PowerShell or open folder in Powershell. Developer Powershell can be enabled at **View -> Terminal** 
   2. change into the ToDoApi directory (```cd TodoAPI```)
   3. start the docker container with this command: ```docker compose up```. When first running the Project this command is to be used instead: ```$env:PASSWORD="password"; docker-compose up```.
3. Apply the database migration: Open Package Manager Console(**View --> Other Windows**) and execute this command: ```update-database```. This step can be skipped if the migration has already been applied.
4. Start the program

### frontend_WPF
The backend needs to be started first. See instructions above.
Required software:
- Visual Studio (2022)

Steps:
1. Open ```frontend_WPF.sln``` in Visual Studio
2. Start the program

### frontend_lit
The backend needs to be started first. See instructions above.
Required software:
- Web Browser
- Node.js (npm)

Steps:
1. Open frontend_lit directory in Terminal
2. Execute this command: ```npm run parcel```
3. Head to http://localhost:1234

## Explanation of Code
- [backend](https://github.com/OmengU/ToDoApplication/wiki/Backend)
- [API](https://github.com/OmengU/ToDoApplication/wiki/API)
- [frontend_lit](https://github.com/OmengU/ToDoApplication/wiki/frontend_lit)
- [frontend_WPF](https://github.com/OmengU/ToDoApplication/wiki/frontend_WPF)

## Discussion of the Results
This Project has brought me a great insight in the development of APIs and the Web.

Asp.net is a great tool for developing backends and i can prefer it over Spring Boot, because it is easier to use and doesn't require unintuitive, often buggy bundlers like maven or cradle to function. The NuGet packages are also a lot easier to use than the Spring Boot dependencies. Lit is a great library for getting started with component based frontend development as it is easy and light weight. WPF on the other hand I would never touch again if I didn't have to, because writing markup/styling in Xaml is extremely annoying (Especially styling). Working with C# in the frontend is nice, so I would probably try something like [Blazor](https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor) instead.

There were also some features which couldn't be implemented due to time restrictions:
- user system
- search functionality using **GetById** endpoint