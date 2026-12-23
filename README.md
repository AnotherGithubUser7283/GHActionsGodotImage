# GHActionsGodotImage
Build repository for Docker images capable of building Godot games while being compatible with Github Actions

The Dockerfile is taken from https://github.com/abarichello/godot-ci with small adaptations. Kudos to them.

The Github Action will use the Dockerfile to create a Docker image, which will be uploaded to the Github Container Registry.

```docker pull ghcr.io/anothergithubuser7283/ghactionsgodotcontainer:main```

An example usage can be found under example.yml.
This action uses checkout to get the game repository and then export it to web as a .pck file uploaded to Github Artifacts.
