## Installation
GetText.NET.Extractor can be installed as a [global .NET tool](https://learn.microsoft.com/dotnet/core/tools/global-tools). The 11.x tool targets .NET 10: install the .NET 10 SDK to use the installation commands and ensure the .NET 10 runtime is available when running it. This is separate from the core library's .NET Standard 2.0 compatibility.

```
	dotnet tool install -g GetText.NET.Extractor
```

NB: To enable installation of preview/pre-release versions, the exact version needs to be specified using the --version option. 

```
	dotnet tool install -g GetText.NET.Extractor --version <published-11.x-version>
```

Using 
```
	dotnet tool list -g
```
 to check installed tools and version:


|Package Id|Version|Commands|
|----------|-------|--------|
|gettext.net.extractor|your installed version|GetText.Extractor|

&nbsp;

Once installed, the tool can be used by simply calling "GetText.Extractor" on the [CLI](https://docs.microsoft.com/en-us/dotnet/core/tools/global-tools#use-a-tool).


## Update

The branch's `11.1-dev` setting is a versioning input, not necessarily the complete published package version. Replace `<published-11.x-version>` above with an exact version available from your configured NuGet source.

It's always recommended to update to the latest version. The GetText.Net.Extractor does not include any version check or upgrade capability, but uses the "dotnet" infrastructure:

```
	dotnet tool update -g GetText.NET.Extractor
```

For a specific preview/development build, add `--version <published-11.x-version>` to the update command. See the [release notes](https://github.com/perpetualKid/GetText.NET/blob/main/ReleaseNotes.md) for 11.x changes and [command-line options](Extractor-Command-Line) for usage.
