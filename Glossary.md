### Manifest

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

Example:

```yaml
apiVersion: blueprint.enclave-runner.de/v1alpha1
kind: Blueprint
metadata:
  name: myBlueprint
spec:
    source: <namespace>:<world>/<interface>@hash:<hash>
    function: myFunc                     # default: main
    params:
      - 125
      - true
      - "Test"
    args:
      - "command"
    env:
      - key: USERNAME                    # enables support for value references
        value: joe
    callback: https://callback.com/xyz   # the URL that will be called once the job terminates
    retention: 1d                        # period after which a terminated job will be deleted

```
### Permission Group (Manifest)

Wraps multiple Permissions and/or Permission Groups

### Permission

Permissions allow jobs to access information outside the sandbox. By default a job has no permissions and is fully isolated.

### Job

A job is a realized Blueprint that is spawned by the API Server

#### Receive Results of a finished job
**Option 1 - Polling:**

-> poll the API-Server for the result of a given job

**Option 2 - WebHook:**

-> specify callback URL in blueprint that will be called by a finished job including the job status

#### Lifecycle

```mermaid
stateDiagram-v2
    [*] --> queued

    queued --> assigned: Picked up by runner
    assigned --> running: Job started running
    assigned --> failed: Job initialization failed

    running --> queued: Threw error and is retried
    running --> succeeded: Completed successfully
    running --> failed: Cannot be retried and fails permanently
```


### Artifact

Artifacts can be compared to the concept of Docker Images. They contain code that was compiled to Web Assembly and a label that can be referenced by Blueprints.


