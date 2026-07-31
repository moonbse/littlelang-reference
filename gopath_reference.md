# A Guide to GOPATH: History, Structure, and Module Transition

This document explains the **`GOPATH`** mechanism—Go's legacy workspace model—and compares it to modern **Go Modules**. It provides a clear reference for how Go resolves imports and how we leveraged `GOPATH` to compile this project without changing any source code.

---

## 1. What is `GOPATH`?

Before Go 1.11 (and in default mode prior to Go 1.16), Go did not use a `go.mod` file to manage packages. Instead, it relied on a global workspace directory specified by the **`GOPATH`** environment variable.

* By default, `GOPATH` is set to `~/go` (e.g., `/Users/username/go` on macOS).
* **The Rule**: All Go code, third-party libraries, and compiled binaries on your computer *had* to reside within this single directory tree. If you wrote Go code outside of your `GOPATH`, Go would refuse to compile it.

---

## 2. Directory Structure of `GOPATH`

A standard `GOPATH` workspace is split into three directories:

```
$GOPATH/
├── bin/      # Compiled executable binaries (e.g., go install outputs)
├── pkg/      # Cached pre-compiled package files (.a files) to speed up builds
└── src/      # The actual source code of your projects and dependencies
```

### The `src/` Directory Layout
Within `src/`, directories mirror the exact import paths of your code. For example, if your code has:
```go
import "github.com/benhoyt/littlelang/interpreter"
```
Go expects to find the source code for that package at:
```
$GOPATH/src/github.com/benhoyt/littlelang/interpreter/
```

---

## 3. How Package Import Resolution Works

When you build a program under the `GOPATH` system (with module mode disabled):

1. **Relative Imports are Prohibited**: You cannot import a package using relative paths like `import "../interpreter"`.
2. **Absolute Matching**: Go only accepts import paths relative to the `$GOPATH/src` directory.
3. **Lookup Flow**:
   * Go looks at your import: `"github.com/benhoyt/littlelang/interpreter"`
   * It checks: `[GOPATH]/src/github.com/benhoyt/littlelang/interpreter`
   * If it exists, it compiles it. Otherwise, it throws a "cannot find package" error.

---

## 4. Why Go Transitioned to Go Modules

While simple, the `GOPATH` model had major limitations that led to the introduction of **Go Modules** (`go.mod`) in Go 1.11:

| Feature | Legacy `GOPATH` | Modern Go Modules (`go.mod`) |
| :--- | :--- | :--- |
| **Code Location** | Must live inside `$GOPATH/src/`. | Can live **anywhere** on your computer. |
| **Dependency Versioning** | No built-in version control. `go get` always fetched the latest commit (`main`/`master`), often breaking builds. | Strict version tracking (semver) stored in `go.mod` and `go.sum`. |
| **Reproducible Builds** | Extremely difficult. Two developers building the same project could get different binaries depending on when they ran `go get`. | Guaranteed. Every build uses the exact dependency versions locked in `go.mod`. |
| **Multiple Versions** | You could only have one version of a library installed globally in your `GOPATH`. | Different projects can use different versions of the same library concurrently. |

---

## 5. Demystifying the "Temporary `GOPATH`" Build Trick

In your workspace, you wanted to build the project without modifying any files. The project contains files like `littlelang.go` which still import absolute paths:
```go
import "github.com/benhoyt/littlelang/interpreter"
```

To compile this without adding a `go.mod` file, we tricked the Go compiler by creating a temporary, virtual `GOPATH`:

```bash
# 1. We create the expected GOPATH/src path in a temporary directory
mkdir -p /tmp/littlelang-gopath/src/github.com/benhoyt

# 2. We symlink your actual project folder to the mock path
ln -sf "$(pwd)" /tmp/littlelang-gopath/src/github.com/benhoyt/littlelang

# 3. We run the compiler with overridden environment variables
GO111MODULE=off GOPATH=/tmp/littlelang-gopath go build -o ./littlelang github.com/benhoyt/littlelang
```

### What each variable did:
* **`GO111MODULE=off`**: Forces Go to disable its modern module-aware mode and fallback to legacy `GOPATH` lookups.
* **`GOPATH=/tmp/littlelang-gopath`**: Forces Go to search `/tmp/littlelang-gopath/src/` for imports instead of your default `~/go` folder.
* **`github.com/benhoyt/littlelang`**: The entry point package. Go finds the symlinked directory, resolves the imports locally, and builds the executable `./littlelang` directly in your current directory.

---

## 6. Modern Go Modules: How They Work & Essential Commands

Go Modules are the standard dependency management system for Go. A module is a collection of Go packages stored in a file tree with a `go.mod` file at its root. 

### How Go Modules Work Under the Hood

1. **`go.mod`**: Defines the module's path (its import identity) and lists the dependencies your project requires, along with the minimum versions needed.
2. **`go.sum`**: Contains the expected cryptographic checksums (SHA-256 hashes) of all your dependencies. This ensures that the dependencies do not change unexpectedly over time, preventing man-in-the-middle or malicious modification attacks.
3. **Module Cache**: When dependencies are downloaded, they are stored globally in your module cache (usually under `$GOPATH/pkg/mod`). Multiple projects on your system share this cache, saving disk space and download time.

---

### Key Concepts to Know

* **Semantic Versioning (SemVer)**: Go Modules require dependency versions to follow SemVer (e.g., `v1.2.3`). If a dependency doesn't have a release tag, Go uses a **pseudo-version** which includes a timestamp and git commit hash (e.g., `v0.0.0-20260731000000-abcdef123456`).
* **Minimal Version Selection (MVS)**: Unlike other build tools that automatically fetch the latest version of dependencies, Go builds projects using the *oldest* version of a dependency that satisfies the constraints of all imports. This leads to highly predictable, reproducible builds.
* **Direct vs. Indirect Dependencies**: 
  * A **direct** dependency is one your code imports directly.
  * An **indirect** dependency (marked with `// indirect` in `go.mod`) is a dependency of one of your dependencies.

---

### Essential Go Module Commands

Here are the most common commands you will use when managing Go Modules:

#### 1. Initialize a New Module
Creates a new `go.mod` file in the current directory.
```bash
go mod init <module-path>
# Example:
go mod init github.com/moonbse/littlelang-reference
```

#### 2. Clean Up and Fetch Dependencies
Scans your source files for imports, downloads any missing dependencies, removes unused ones from `go.mod`, and updates `go.sum`.
```bash
go mod tidy
```

#### 3. Add or Update a Dependency
Downloads a package and adds it to your `go.mod`. You can specify a version, branch name, or git commit.
```bash
go get <package-path>@<version>
# Examples:
go get github.com/gin-gonic/gin@latest     # Get latest version
go get github.com/gin-gonic/gin@v1.9.0      # Get a specific version
go get github.com/gin-gonic/gin@master      # Get master branch
```

#### 4. Replace Dependencies (Redirect Imports)
Redirects an import path to a different module path or a local directory.
```bash
go mod edit -replace <original-path>=<new-path>
# Example (local redirection):
go mod edit -replace github.com/benhoyt/littlelang=./
```

#### 5. List Active Dependencies
Lists all modules that the current build depends on, along with their resolved versions.
```bash
go list -m all
```

#### 6. Debug Dependency Graph
Prints the entire tree of module requirements so you can trace why a specific library is being imported.
```bash
go mod graph
```

