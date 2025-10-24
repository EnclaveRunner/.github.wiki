This section will contain information about design decisions

# Artifact Registry

The artifact registry is responsible for storing compiled WASM code (artifacts) for later usage by jobs.

Artifacts have the following metadata:

- Name: The identifier of the artifact. Groups different versions of artifacts under the same name.
- Tags: A list of tags for the artifact. A tag can only be used by one version of an artifact.
- Hash (auto): The unique identifier of a version of an artifact.

A registry must provide the following endpoints:

- `file`: Up and download artifacts
- `tag`: Edit the tags of an artifact version. 
- `artifact`: Manage artifacts.
- `list-artifacts`: Query stored artifacts

# General Architecture Overview

<img width="1137" height="496" alt="image" src="https://github.com/user-attachments/assets/53ed3137-45c9-42b1-963e-4140d6e0b17b" />
