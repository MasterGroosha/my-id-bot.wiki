```bash
#!/usr/bin/env bash

# Some defaults
PROJECT_PREFIX="my-id-bot"
TEMPLATE="/tmp/$PROJECT_PREFIX-XXXXXXXX"
GIT_TAG="master"
DOCKER_TAG="latest"

# Check for -t/--tag argument
while [[ "$#" -gt 0 ]]; do
    case $1 in
        -t|--tag) GIT_TAG="$2"; shift ;;
        *) echo "Unknown parameter passed: $1"; exit 1 ;;
    esac
    shift
done

# Set docker tag to git tag if necessary
if [ "${GIT_TAG}" != "master" ]; then
  DOCKER_TAG=${GIT_TAG};
fi

# Create temp directory to clone project to
RESULT=$(mktemp -d ${TEMPLATE})

if ! mktemp -d ${TEMPLATE}; then
  echo "Could not create temp dir. Exiting"
  exit 1
fi

cd "$RESULT" || exit 1
echo "Switched to temp directory: $(pwd). Cloning tag ${GIT_TAG}"

# Clone to selected tag or master branch
git clone -c advice.detachedHead=false --depth 1 --branch "${GIT_TAG}" \
"https://github.com/MasterGroosha/$PROJECT_PREFIX.git" .

# Push to DockerHub
docker buildx build --platform "linux/amd64,linux/arm64" \
--push -t "groosha/${PROJECT_PREFIX}:${DOCKER_TAG}" .

# If we used tag from git, update "latest" tag on DockerHub too
if [ "${DOCKER_TAG}" != "lasest" ]; then
  docker buildx build --platform "linux/amd64,linux/arm64" \
  --push -t "groosha/${PROJECT_PREFIX}:latest" .
fi

# Done!
echo "Done. Check your new build at https://hub.docker.com/r/groosha/${PROJECT_PREFIX}/tags"
```