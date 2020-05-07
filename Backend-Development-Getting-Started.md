Clone the repository and work in the backend/ directory.  
Install these dependencies before moving on:
- Docker


### To run server unit tests:
```bash
# Copy tests into a golang docker container and run it to execute them
$> ./run-tests.sh
```

### To build container:
```bash
# Build server and tag docker image as crossword-app-server:local-build
$> ./make-container.sh
```

## Backend Container Builds
Official Release Builds - https://hub.docker.com/r/rbrajcich/crossword-app-server/tags

Development Pipeline Builds - https://hub.docker.com/r/rbrajcich/crossword-app-server-dev/tags