## [1. Read the Docker install page](https://docs.docker.com/engine/installation/)
You should install the docker toolbox.

The first time you run the container, it will pull the image from docker hub, and will take a while to download it all.

## Running the server
If you want to run the server, you just have to run `./run_server.sh`. the server will be at the IP the docker daemon declares when the quickstart terminal opens.

## Running the container with Bash
run `./run_server.sh bash`

Your terminal will then be running bash inside the container.

## Running the Testsuite
run `run_server.sh test`.

To add tests to the script, simply put them in the script.
