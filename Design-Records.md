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

Planned Architecture
<img width="749" alt="registry" src="https://github.com/user-attachments/assets/24df5ce4-fced-4485-a69e-dafca18f5959" />

# General Architecture Overview

<img width="1764" alt="enclave-high-level-architecture-2" src="https://github.com/user-attachments/assets/a31c8ec8-e92f-4ee5-80b6-9a7db17f09da" />


