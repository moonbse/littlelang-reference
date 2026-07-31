# Littlelang Project Analysis & Build Guide

This project is a Go implementation of **littlelang**, a dynamically and strongly-typed programming language. It includes:
1. A Go-based tree-walk interpreter.
2. A self-hosted version of the interpreter written in littlelang itself (`littlelang.ll`).

Below is an analysis of why your build failed, how to compile it without altering files, and how to execute programs.

---

## 1. Why `go build` Failed

The project uses absolute import paths inside `littlelang.go`:
```go
import (
	...
	"github.com/benhoyt/littlelang/interpreter"
	"github.com/benhoyt/littlelang/parser"
	"github.com/benhoyt/littlelang/tokenizer"
)
```

In modern Go versions (since Go 1.16+), Go compiles in **module-aware mode** by default. Because there is no `go.mod` file in the root folder, Go does not know what module namespace this code belongs to, causing the error:
> `cannot find main module; to create a module here, run: go mod init`

---

## 2. How to Build (Two Methods)

Since you asked not to make any changes to the project files, you have two choices:

### Option A: The Mod-less / Clean Build (Zero Workspace Changes)
We can bypass Go's module system by temporarily setting up a legacy `GOPATH` in your `/tmp` directory, linking your project folder inside it, and building with `GO111MODULE=off`. This leaves your project repository completely pristine.

Run the following command from the root of your project:
```bash
# 1. Create a mock GOPATH src structure in /tmp
mkdir -p /tmp/littlelang-gopath/src/github.com/benhoyt

# 2. Symlink this project directory to it
ln -sf "$(pwd)" /tmp/littlelang-gopath/src/github.com/benhoyt/littlelang

# 3. Build using legacy GOPATH mode directly into a local binary
GO111MODULE=off GOPATH=/tmp/littlelang-gopath go build -o ./littlelang github.com/benhoyt/littlelang
```
This generates a `./littlelang` executable in your workspace without modifying any source files.

### Option B: The Modern Go Module Way (Creates `go.mod` using Fork Module Name)
If you are fine with adding a `go.mod` file, you can initialize the module using your fork module name (`github.com/moonbse/littlelang-reference`). 

To avoid having to edit all the `.go` source files (which still import `"github.com/benhoyt/littlelang/..."`), you can use Go's `replace` directive to point those imports directly to the local folder. This guarantees that Go uses your local files only, with **zero dependency** on the original source repository.

Run the following commands:
```bash
# 1. Initialize module with your fork name
go mod init github.com/moonbse/littlelang-reference

# 2. Redirect original imports to the local directory
go mod edit -replace github.com/benhoyt/littlelang=./

# 3. Tidy the module configuration to link dependencies locally
go mod tidy

# 4. Build the project
go build
```
This produces the `./littlelang` binary and keeps all Go compilation entirely self-contained.

---

## 3. How to Run the Programs

Once you have compiled the `./littlelang` binary, you can test it against the provided examples:

### A. Run the basic Readme Example
```bash
./littlelang examples/readme.ll
```
*Expected Output:*
```
["B", "a", "foo", "z"]
a
B
foo
z
add5(3) = 8
Bob, aged 42
```

### B. Run the Benchmark Example
The benchmark accepts a number argument for iterations:
```bash
./littlelang examples/readme.ll
./littlelang examples/benchmark.ll 1000
```
*Expected Output:*
```
499500
```

### C. Run the Self-Hosted Interpreter (Very Cool!)
Because littlelang has a self-hosted interpreter written in littlelang (`littlelang.ll`), you can run your code interpreted by littlelang itself:

1. **One level of nested interpretation:**
   The Go binary runs `littlelang.ll`, which interprets `readme.ll`:
   ```bash
   ./littlelang littlelang.ll examples/readme.ll
   ```
2. **Two levels of nested interpretation (Inception):**
   The Go binary runs `littlelang.ll`, which runs `littlelang.ll`, which runs `readme.ll`:
   ```bash
   ./littlelang littlelang.ll littlelang.ll examples/readme.ll
   ```

---

## 4. Codebase Architecture

The project is structured into three clean compiler/interpreter stages:

* **[tokenizer](file:///Users/nirbhaysingh/Projects/littlelang-reference/tokenizer/tokenizer.go)**: Performs lexical analysis. It reads source bytes and generates a stream of tokens (keywords, literals, operators).
* **[parser](file:///Users/nirbhaysingh/Projects/littlelang-reference/parser/parser.go)**: Performs syntax analysis. It consumes tokens and constructs an Abstract Syntax Tree (AST) (types defined in [ast.go](file:///Users/nirbhaysingh/Projects/littlelang-reference/parser/ast.go)).
* **[interpreter](file:///Users/nirbhaysingh/Projects/littlelang-reference/interpreter/interpreter.go)**: A tree-walk interpreter. It traverses the AST to execute the code. Builtin function implementations reside in [functions.go](file:///Users/nirbhaysingh/Projects/littlelang-reference/interpreter/functions.go).

> [!NOTE]
> **Issue in `examples/unique_words.ll`**:
> The `unique_words.ll` program fails with:
> `name error at 2:13: name "input" not found`
>
> This is because the interpreter does not have a built-in `input()` function. To get it to run, you can define `input` at the top of `unique_words.ll` using the `read()` builtin (which fetches standard input):
> ```littlelang
> func input() {
>     return split(read(), "\n")
> }
> ```

---

## 5. Distributing the Language & Go Module Caveats

When you are ready to share your language with others, there are two primary distribution models:

### A. Distributing Pre-Compiled Binaries
If you only distribute compiled binaries (e.g., uploading the executable files to GitHub Releases), the end-user only needs the binary. 
* **Impact**: None. The `go.mod` file, local paths, and import statements have absolutely no impact on the end-user. Go compiles and statically links everything into a single, standalone binary.

### B. Distributing the Go Source Code
If you want other Go developers to be able to download and import your code (e.g., running `go get github.com/moonbse/littlelang-reference`), there is an important caveat regarding Go's module resolution.

> [!WARNING]
> Go **ignores `replace` directives** in dependency modules. 
> If another Go developer imports your module, Go will look at your code's import statements. Since files like `littlelang.go` still import `"github.com/benhoyt/littlelang/..."`, their build will fail.

#### Recommended Refactoring for Source Sharing:
To make your repository fully independent for source distribution:
1. Initialize the module using your fork name: `go mod init github.com/moonbse/littlelang-reference`.
2. Perform a search-and-replace across the codebase to update all internal imports:
   * **Old**: `"github.com/benhoyt/littlelang/interpreter"`
   * **New**: `"github.com/moonbse/littlelang-reference/interpreter"`
