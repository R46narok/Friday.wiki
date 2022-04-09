This article will help you to get started with the F.R.I.D.A.Y project.

The project is developed with the microservice approach, hence a **docker-compose** and **tye** are used. 

## Running with docker-compose
To run the containers in detached mode:
`docker compose up -d` 

## Running with tye
Make sure you are in the root directory of the project and run:
`tye run`
to start the tye orchestrator. If you wish to run the .NET projects with code change scanning run:
`tye run --watch`