This article will help you to get started with the F.R.I.D.A.Y project.

The project is developed with the microservice approach, hence a **docker-compose** and **tye** are used. 

## Running with docker-compose
To run the containers in detached mode:
```text
docker compose up -d
```

## Running with tye
Tye is a tool made by Microsoft and is relatively new, but makes developing microservices a joke. Check out the [official repository](https://github.com/dotnet/tye).
To install the tool run:
```text
dotnet tool install -g Microsoft.Tye --version "0.11.0-alpha.22111.1"
```

Make sure you are in the root directory of the project and run the following command to start the tye orchestrator:
```text
tye run
```
 If you wish to run the .NET projects with hot reload run the following. This will scan the project's files for any changes and will automatically rebuild the changed libraries and executables.
```text
tye run --watch
```