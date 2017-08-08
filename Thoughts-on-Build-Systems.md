# Disk layout
Build systems should be tripartite: immutable source directory, intermediate build directory, final output directory.

Source directory is read-only, output directory is write-only and every file is write-once. Deleting the intermediate and output directories should be roughly equivalent to `git clean`.

# Double-writes
When a destination file is copied to from more than one source or is being written more than once, it's a double-write. It's a harmful condition that introduces non-determinism and race conditions into builds, resulting in unpredictable build results.

# Build languages
Build systems consist of two parts: declarative ("What" to build) and imperative ("How" to build). E.g. MSBuild items (declarative) and Tasks (imperative). The declarative part should be some DSL or a data language. The imperative part is best in C# or any other OOP with great tooling and a debugger. The declarative and imperative parts should be orthogonal.

# Traits of builds and Problems
## Determinism
Deterministic builds are of paramount importance. The same inputs should reliably produce the same outputs in any build environment. From a given source control revision it should be possible to enlist, build and obtain the exact byte-for-byte identical outputs any time. This eliminates the "we lost the symbols"/"we lost the binaries for this release" problem.