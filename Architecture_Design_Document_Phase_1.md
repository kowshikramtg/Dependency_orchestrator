# Architecture Design Document (ADD) --- Phase 1

> **Document Status:** Draft v0.1 (Architecture Foundation)

------------------------------------------------------------------------

# 1. System Vision

The platform acts as a **host-level dependency orchestration service**
that sits above traditional package managers.

``` text
                    Developer
                        │
                        ▼
             Development Manager (GUI / CLI)
                        │
        ┌───────────────┼────────────────┐
        ▼               ▼                ▼
 Project Scanner   Runtime Manager   Repository Manager
        │               │                │
        └───────────────┼────────────────┘
                        ▼
              Metadata Database
                        │
                        ▼
          Global Dependency Repository
                        │
        ┌───────────────┼────────────────┐
        ▼               ▼                ▼
     Node Adapter   Python Adapter   Java Adapter
                        │
                        ▼
              Existing Package Managers
```

------------------------------------------------------------------------

# 2. High-Level Modules

Instead of one huge application, we'll split responsibilities into
independent modules.

## 2.1 Project Scanner

**Responsibility**

-   Detect projects.
-   Detect project type.
-   Read manifests.
-   Register projects.

**Example**

``` text
Project
package.json
      ↓
Node Adapter
      ↓
Dependencies extracted
      ↓
Metadata stored
```

------------------------------------------------------------------------

## 2.2 Repository Manager

Responsible for:

-   Global library repository
-   Storage
-   Version indexing
-   Duplicate detection
-   Package integrity

This is the "brain" of storage.

------------------------------------------------------------------------

## 2.3 Runtime Manager

Responsible for:

-   Preparing execution environment
-   Creating links
-   Resolving versions
-   Temporary provisioning
-   Cleanup

Think of it as the **Dependency Loader**.

------------------------------------------------------------------------

## 2.4 Metadata Manager

Stores:

-   Projects
-   Libraries
-   Versions
-   Usage
-   Statistics
-   Relationships

Primarily structured information.

------------------------------------------------------------------------

## 2.5 Ecosystem Adapter

Every language gets one adapter.

**Node Adapter**

``` text
package.json
package-lock.json
pnpm-lock.yaml
```

**Python Adapter**

``` text
requirements.txt
pyproject.toml
Pipfile
```

**Java Adapter**

``` text
pom.xml
build.gradle
```

Every adapter exposes the same interface to the manager.

------------------------------------------------------------------------

## 2.6 CLI

``` bash
devmgr scan
devmgr run my-project
devmgr restore
devmgr clean
devmgr status
```

------------------------------------------------------------------------

## 2.7 Desktop GUI

Purpose:

-   Dependency management
-   Libraries
-   Versions
-   Projects
-   Repository
-   Storage
-   Logs

------------------------------------------------------------------------

# 3. Overall Directory Structure

``` text
DevelopmentManager/

├── apps/
│   ├── desktop/
│   └── cli/
│
├── core/
│   ├── scanner/
│   ├── runtime/
│   ├── repository/
│   ├── metadata/
│   ├── provisioning/
│   └── adapters/
│
├── adapters/
│   ├── node/
│   ├── python/
│   ├── java/
│   ├── rust/
│   └── ...
│
├── repository/
├── database/
├── config/
├── docs/
└── tests/
```

------------------------------------------------------------------------

# 4. Internal Database

## Project

``` text
Project
id
name
path
language
lastOpened
environmentID
```

## Library

``` text
Library
id
name
language
size
```

## Version

``` text
Version
id
libraryID
version
checksum
storagePath
```

## ProjectDependency

``` text
ProjectID
VersionID
required
linked
lastUsed
```

## Environment

``` text
Environment
id
Node
Python
Java
Redis
MongoDB
CUDA
```

------------------------------------------------------------------------

# 5. Dependency Lifecycle

``` text
Open Project
      ↓
Scanner detects project
      ↓
Read dependency manifest
      ↓
Repository lookup
      ↓
Already exists?
│
├── YES
│      ↓
│  Create links
│
└── NO
       ↓
 Download once
       ↓
 Store globally
       ↓
 Create links
       ↓
 Run project
```

------------------------------------------------------------------------

# 6. Runtime Provisioning

Instead of:

``` text
npm install
```

Target workflow:

``` text
Run Project
      ↓
Read Metadata
      ↓
Resolve Versions
      ↓
Create Runtime Links
      ↓
Start Project
      ↓
Destroy Temporary Runtime
      ↓
Repository remains
```

------------------------------------------------------------------------

# 7. Plugin Architecture

Never place ecosystem-specific logic inside the core.

``` text
Core
  ↓
Adapter Interface
  ↓
Node Adapter
Python Adapter
Java Adapter
```

Every adapter implements:

``` text
Scan()
Install()
Restore()
Resolve()
Provision()
Validate()
```

------------------------------------------------------------------------

# 8. API Contracts

Scanner → Repository

``` text
registerProject(ProjectManifest)
```

Repository → Runtime

``` text
resolveDependencies(ProjectID)
```

Runtime → Adapter

``` text
provision(ProjectID)
```

Adapter → Repository

``` text
storePackage(Package)
```

GUI → Metadata

``` text
getLibraryInventory()
```

CLI → Runtime

``` text
runProject(ProjectID)
```

------------------------------------------------------------------------

# 9. Questions We Intentionally Leave Open

-   Should dependency links use symbolic links, hard links, or another
    strategy?
-   How should native binaries and platform-specific packages be
    handled?
-   Can every ecosystem support the same provisioning model?
-   What metadata format should be portable across machines?
-   Which local database best fits our needs?
-   How should rollback and recovery work if provisioning is
    interrupted?

------------------------------------------------------------------------

# Architect's Note

We will design this like a systems software product.

-   No rushed implementation.
-   No unnecessary feature creep.
-   Research before assumptions.
-   Stable architecture before coding.

A disciplined design phase will naturally produce a maintainable and
extensible codebase.
