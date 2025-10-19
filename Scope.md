## Goal

Building a **Job Execution Platform**

Developers should be able to execute and manage jobs from their project.

Platforms might implement the framework for community provided extensions/plugins that need to run isolated. Users choose extensions (in the form of artifacts) from a public offering (marketplace). Enclave would only provide the means to, again, execute and manage the artifacts and jobs, but platforms need to implement permissions, blueprints and interfaces themself.

For easy adoption a CLI and Web GUI are provided that allow developers to monitor and debug jobs running on Enclave. Additionally monitoring through prometheus is supported natively.

Aimed benefits
* Lightweight through the use of Web Assembly
* Declarative resource model, comparable to KRM (Kubernetes Resource Model)
* Secure due to explicit permissions and isolation
* Scalable
* Deployable on Kubernetes and Docker (single image?)

## Detailed Scope

### Must

* Local Artifact Registry
* One time jobs
* Permissions (jobs)
  * File system permissions
  * Air gap or not
  * Callbacks
  * Standard I/O
* Permissions/Users (management)
* CLI
* Web GUI
* Auth
  * Basic Auth
  * Token Auth

### Should

* Fine grained network permissions (scope domains and endpoints)
* Upstream artifact registry
* Scheduled jobs
* Job priorities

### Could

* Jobs triggering jobs
* Workflow (Manifest containing a series of blueprints)
