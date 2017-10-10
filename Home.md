# Description

# Installation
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
1. Give docker about 6 GB of ram
2. Clone https://github.com/anon-ml/anonml-integration/tree/release and check out the release branch
3. cd into ‚complete‘ and run `docker build . --build-arg user=yourgithubusername:yourgithubpassword --build-arg branch=release -t anonml/release --no-cache` (this might take a while)
4. start with `docker run -p 9000:9000 -p 7000:7000 -p9333:9333 anonml/release` (takes some minutes as well)
* open http://localhost:9000 to access the UI
* use http://localhost:7000/admin to see the admin ui
* use http://localhost:7000 to load the document management page

