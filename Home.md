# GetText.NET Wiki

GetText.NET is a .NET cross-platform implementation of the GNU Gettext library, originally based on [NGettext](https://github.com/VitaliiTsilnyk/NGettext).
GetText.NET supports [**string interpolation**](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated) and [**FormattableString**](https://docs.microsoft.com/en-us/dotnet/api/system.formattablestring?redirectedfrom=MSDN&view=netcore-3.1).  
GetText.NET.Extractor extracts string values from C# source code in  GetText.ICatalog method calls to Get\*String(), and also Windows.Forms.Control and WPF element properties showing text, such as .Text, .HeaderText, .ToolTip or .Content.
Translations are loaded directly from gettext *.mo files. Multiple translation domains and multiple locales can be loaded in one application instance. There is no need to compile satellite assemblies. GetText.NET supports both little-endian and big-endian MO files, automatic (header-based) encoding detection and (optional) plural form rules parsing.

## 11.x development line

The core library remains .NET Standard 2.0. The extractor requires .NET 10, while Windows Forms and WPF packages target .NET Framework 4.6.1 and .NET 10 for Windows. See the repository's [release notes](https://github.com/perpetualKid/GetText.NET/blob/main/ReleaseNotes.md) for upcoming changes and historical fixes.

The extractor supports XAML literals and `Gettext` markup extensions as well as C# strings. WPF localization supports repeated language switching without overwriting bindings or template-owned text; see [WPF guidance](Wpf%20Intro) before using tree localization with realized templates.

[Using GetText](Using%20GetText)
--------------
Getting started with standard scenarions for GetText localization

[GetText.NET ICatalog interface](ICatalog)
-----------------------
The GetText catalog interface.

[GetText.NET WindowsForms](WindowsForms%20Intro)
-----------------------
Provides localization support for text properties of Windows Forms controls

[GetText.NET WPF](Wpf%20Intro)
-----------------------
Provides localization support for text properties of WPF elements

[GetText.NET Extractor](Extractor%20Intro)
-----------------------
GetText.NET.Extractor helps to extract literal string values from C# and XAML, similar to [xgettext from GNU gettext tools](https://www.gnu.org/software/gettext/). See [installation](Extractor-Installation) and [command-line options](Extractor-Command-Line).


