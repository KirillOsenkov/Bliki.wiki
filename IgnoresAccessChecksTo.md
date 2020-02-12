There is a relatively little known partner attribute to `InternalsVisibleToAttribute` called `IgnoreAccessChecksToAttribute`. Where IVT allows the library author to grant internal access to a specified set of callers, ICAT allows the library consumer to bypass accessibility checks on specific APIs without needing cooperation from the library author. This attribute is already fully supported by the runtime and used in a number of code generation scenarios. However there is no language support for this. 
 
There was a request last year from the community, and internal teams, to formally support this in the compiler itself. This came in the form of a PR and LDM meeting:
 
 * https://github.com/dotnet/csharplang/blob/master/meetings/2017/LDM-2017-11-06.md#roslyn-20870
 * https://github.com/dotnet/roslyn/pull/20870

Community has already written some tooling:
 * https://github.com/aelij/IgnoresAccessChecksToGenerator
 * https://github.com/0xd4d/dnSpy/tree/master/Build/MakeEverythingPublic
 
The LDM decision was to not support this in the language. Recently this came up again in the community via a blog post and twitter discussion:

 * https://twitter.com/KirillOsenkov/status/1049723201008201729
 * https://www.strathweb.com/2018/10/no-internalvisibleto-no-problem-bypassing-c-visibility-rules-with-roslyn/

Arguments for it:
 * The CLR supports it and C# traditionally wants to be true to the runtime. Case in point: static interface members were allowed because the CLR supports it.
 * InternalsVisibleTo already exists. All arguments against IACT can also be applied against IVT itself. Still, IVT exists.