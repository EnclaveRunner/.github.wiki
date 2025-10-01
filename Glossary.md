### Manifest

```mermaid
sequenceDiagram
    loop Daily query
        Alice->>Bob: Hello Bob, how are you?
        alt is sick
            Bob->>Alice: Not so good :(
        else is well
            Bob->>Alice: Feeling fresh like a daisy
        end

        opt Extra response
            Bob->>Alice: Thanks for asking
        end
    end
```

Manifests are declarative resource definitions that are interpreted by the API Server.

The following kinds are defined:

* Blueprint
* Permission Group

### Blueprint (Manifest)

A blueprint contains information about a job that should be executed once, or on a schedule.

The information consists of:
* The kind of artifact
* The label (version) of the artifact
* Parameter values
* Permissions/Permission groups
* (Optional) Name/ID
* (Optional) Schedule + Repetition count
* (Optional) Priority
* (TBD) Callback route

### Permission Group (Manifest)

Wraps multiple Permissions and/or Permission Groups

### Permission

Permissions allow jobs to access information outside the sandbox. By default a job has no permissions and is fully isolated.

### Job

A job is a realized Blueprint that is spawned by the API Server

### Artifact

Artifacts can be compared to the concept of Docker Images. They contain code that was compiled to Web Assembly and a label that can be referenced by Blueprints.


