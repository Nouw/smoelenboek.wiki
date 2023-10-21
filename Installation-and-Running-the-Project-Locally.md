This guide provides steps on how to install and run the project locally using Docker.

## Prerequisites
* Ensure you have [Docker](https://docs.docker.com/get-docker/) installed on your system.
* Clone the project repository from GitHub to your local machine.

## Epilog
To set up the project environment locally, we utilize Docker, a platform that enables developers to develop, ship, and run applications inside containers. Containers are lightweight, standalone, and executable software packages that include everything needed to run a piece of software, including the code, runtime, libraries, and system tools.

## Running the project
1. Navigate to the root directory of the project using your terminal or command prompt.
2. Run the following command: `docker compose up --build`. 
> What does this command do?
> - `docker compose up`: This starts up the services defined in the docker-compose.yml file.
> - `--build`: This flag ensures that Docker builds the images before starting the containers. It's especially useful when running the project for the first time or after making changes to the Dockerfile or the project's source code.

3. Wait for Docker to build the images and start the containers. Once completed, the project will be running locally.

## Accessing the Project
- **API**: The API service can be accessed at [localhost:8080](http://localhost:8080/).
- **Frontend**: The frontend of the project is available at [localhost:8000](http://localhost:8000/).

## Running the CLI
To execute commands, you have to use the following prefix: `docker exec -it smoelenboek-backend sh -c "<command>"`. Then you execute the command in the docker container instead of your host machine.