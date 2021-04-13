MSBuild usage:

 1. command-line builds (optionally with `/r` to restore NuGet packages)
 2. in-IDE builds (Visual Studio):
   - evaluation
   - design-time builds
   - "real" builds
 3. programmatic usage via API
   - MSBuildWorkspace
   - Buildalyzer
   - extracting compiler invocations from a binlog

The Visual Studio Project System is a component in Visual Studio responsible for reading the .sln, listing projects, and loading/unloading each project. There are actually two project systems in VS that can open .csproj: legacy (old, written in C++) and CPS + Managed (modern, written in .NET). VS currently decides which project system to use when loading a project by the project GUID specified in the .sln file. CPS is the new Common Project System written in C# that uses MEF for composition. SDK-style projects open with CPS. Managed project system https://github.com/dotnet/project-system extends CPS (which is agnostic of the project language) to provide C# and VB specific logic.

Visual Studio for Mac uses a different (but also managed) project system, not related to CPS. https://twitter.com/lastexitcode is the maintainer and expert on VSMac project system and NuGet integration.

Visual Studio Code uses OmniSharp (which is similar to MSBuildWorkspace) for the project system.

A project system does three things: evaluation, design-time builds and "real" builds.




