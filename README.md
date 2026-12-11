# mod-builds

Where the [Avenue](https://avenue4.dev) mod registry builds code mods. The registry starts
[`build-mod.yml`](.github/workflows/build-mod.yml) once per release and target with `workflow_dispatch`; the
workflow clones the mod's public repository at the release's commit, builds it, packs the release and reports each
step back to the registry through a signed callback.

The mod's own code runs only in the `build` job, which holds no secret and a read-only token. The `start` and
`report` jobs hold the callback secret and run nothing from the mod.

Every run here is one build of one published mod; the run name says which.

This repository only holds the workflow. To publish a mod, see [avenue4.dev/docs](https://avenue4.dev/docs).
