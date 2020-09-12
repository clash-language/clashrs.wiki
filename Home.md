# **Clash (Combined Language And Shell)**
This page covers the high-level flow for managing the development milestones of the Clash compiler and its related technologies.  
Disclaimer: Clash is an attempt to improve the Linux OS community by offering a modern alternative to GNU Bash shell. The BASH terminal is something I love very dearly, and I want to honor its legacy with a fully-fledged general-purpose programming language and shell interpreter. The Clash Project is not affiliated with, or intends to compete with, the developers at [Clash-lang](https://github.com/clash-lang) who are working on a powerful, low-level engineering language with Haskell. Any similarity in our names is entirely coincidental, and there is little conceptual overlap in our respective endeavors. Please check them out and support their inspiring efforts.
***

## **Phase 1**
### Clash's Lexical Analysis
1. Create a Rust library project via `cargo init --lib bootstrap`
2. Create a directory containing test target files with `.clsh` extensions.
3. Prepare a file with a PEG grammar that is able to read in a single file with any amount of text or lines.
4. Create a test for (3).
5. Generate the list of all possible AST tokens that the bootstrapped parser should be able to detect and parse correctly.
6. For each possible token, prepare a file that has the desired syntax: beginning with single statements and gradually into more complex ones.
7. Using the experimental Clash snippets, create realistic `.clsh` files with the one or more scopes such that each contains at least two to four lines. In the same file, include examples of Clash syntax that should fail and be caught correctly.
8. Loop the general behavior:

```   
Is every test passing?
  -Yes
     Are all language features covered?```
       Yes
         Good job! Proceed to step (9). Reward yourself!
       No
         Add a new language construct to the PEG file, then add a corresponding test.
  -No
     Determine which failed: the grammar or the test.
       If the test failed, fix it until it compiles and works as expected.
       Otherwise, fix the PEG grammar so that it captures the tokens as expected.
```
9. Take a break and do some more research before proceeding to [Phase 2](https://github.com/clash-language/clashrs/wiki/_new#phase-2).

***

## **Phase 2** - Clash Language Query System (Core Query Engine)
The objective of this phase is to build a flexible query engine modeled after the system used by the Rust compiler team, such that it can read a designated configuration file (i.e. Cargo.toml or Engine.yml) and initialize the engine with the target entry-points for various Query Keychain (QK) lookups.
The initialization process should load various keychains: modules with query conversion entrypoints and always return the corresponding bijective mapping. In this context, bijective mapping means that the query should always return a reflexive response. For example, a bijection means that if I ask for _Death_, the engine should return _Cake_; and if I ask for _Cake_ then it responds with _Death_.
Additionally, this query engine needs to be able to disk cache some operations, load the cached results from before, make it possible to ignore what is in the cache and recompute things, and finally overwrite the cache's contents when it discovers something has changed on one of the keychained submodules.
### Steps of Phase 2
Note, steps 1 and 2 are co-requisites.

0. Review threading fundamentals, and learn how they apply to Rust's async/await patterns. In particular, learn how Rust uses `Future`s, callbacks, and new things like `Pin`. 
1. Create a Python package that prepares the Rust source for a QK module, including but not limited to 
- A configuration file specific to that QK
- A common entry-point function
- A standardized query decoding protocol
- A standardized query encoding protocol
- A number of tests to determine whether the requested query is possible given the names of known targets in a shared properties file.
Additionally, the package must read the shared properties file to retroactively update the configuration files of each known QK so that newer conversion targets are ubiquitous.
2. Create documentation on a Wiki page for the architecture of the query engine and the QK extensions. This should include generic details on the theoretical conversion process of each bijection. Likewise, it should include graphical elements for future people to join the project. Include citations of internet sources of the official specifications (if they exist) or external links to articles that elucidate their compostion. 
3. Add downloadable examples of binary and human readable query responses of the generated AST, HIR, MIR, LLVM IR, etc.
4. Create a file format specification for the blob of disk-cached queries. Or, if not, find one that is free to use and settle on this one instead.
Implement the Rust-bootstrapped Query Engine in [Phase 3](https://github.com/clash-language/clashrs/wiki/_new#3) using the guidelines and standards from steps (2.1) to (2.4).

## **Phase 3** - Clash Language Query System (Core Query Engine)
The objective of this phase is to build a query system that incorporates the completed lexical analysis pieces and AST tokenizer from [Phase 1](https://github.com/clash-language/clashrs/wiki/_new#phase-1)

## **Phase 4** - Bootstrapped Rust Compilation

The objective of this phase is to write a compiler in Rust that performs each of the following major milestones:

#### Modulate the bootstrapped package to take one of required options:
```
cargo test --all
```
Performs each of the tests in the tests sub-directory with human-readable debug logging written out to STDOUT

```
cargo run --example=<clash test file> --to=<unicode | ast | ast_desugared | borrow_checked | cfg | hir | ivwfmir | mir | llvmir>
```
Performs what you'd expect: checks for the filename. If the file is found and readable, try to compile to the `--to` degree. The identifiers from the `--to` argument are:
- _unicode_: A raw unicode stream that is formatted to UTF-8 for terminal output
- _ast_: The AST tree with syntactic sugar from the original source
- _ast_desugared_: The AST tree with syntactic sugar decomposition (SSD) applied
- _borrow_checked_: The AST tree with depth-first borrow checking applied
- _cfg_: The AST tree is converted to a complete control flow graph. The graph allows random sampling of nodes, casting one as an `FnOnce`, `Fn`, or `FnMut` with the appropriate arguments for the given entrypoint. (This is an essential testing construct, and needs to be reachable for testing expected output when called from `cargo test --all` and `cargo run --testname=<troublesome test that often fails>`.
- _iwfvmir (Imperative Wren fiber Vm MIR)_: MIR generated by the ported [Wren-lang Fiber VM](https://github.com/wren-lang/wren/tree/main/src/vm), a virtual machine I lack the skill, time, and knowledge to make on my own :stuck_out_tongue_closed_eyes: . Seriously Bob Nystrom, how are you so good? (Permission pending.)
- _llvm ir_ 

```
cargo run --testname=<some_test_name>
```
Performs a particular test named `<some_test_name>` which will be essential in debugging something that frequently fails. Tests run from the `testname` parameter are available when running the `all` parameter.
