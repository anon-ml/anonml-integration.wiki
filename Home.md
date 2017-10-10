# Description

# Setup
Individual instructions are given on the module pages
* [[Document Management]]
* [[Machine Learning based Recognition]]
* [[Rulebased Recognition]]
* [[Web]]
* [[Admin UI]]
* [[GUI]]

## Build order
To build the project locally, execute `mvn clean install` on the projects in this order:

1. Core
2. Document Management
3. Rulebased
4. Machine Learning
5. Web
6. Admin

## Common prerequisites
All AnonML services need access to MongoDB instance running on port 27017.
It is recommended to have at least 6GB of free RAM.

## Docker
The integration repository contains a docker file which installs all components.

* Change DockerFS to `aufs`
* cd into the `complete` directory
* run `docker build . --build-arg user=<githubusername>:<githubpassword> --build-arg branch=release -t anonml/all --no-cache`
* `docker run <some name> -p 9000:9000 -p 7000:7000`
* open `http://localhost:9000` to access the UI
* use `http://localhost:7000` to see the admin ui
