# Extractor command line (11.x)

The command is `GetText.Extractor`; the 11.x tool requires .NET 10. See [installation](Extractor-Installation).

## --source, -s

Accepts source directories or existing solution/project files. With no source option, the current directory is used. When a file is supplied, the current implementation recursively scans its containing directory; it does not restrict extraction to the project's compile items or the solution's project graph.

The scan includes `.cs`, `.razor`, `.cshtml` and `.xaml`, excluding `obj`, `packages`, `bin`, `.vs` and `.git` directories. XAML literals and `Gettext` markup extensions are supported; other bindings/markup extensions are not evaluated. Repeat `--source` for multiple sources.

## --target, -t
 
Sets the PO template (`.pot`) output path. The default is `messages.pot` in the current directory. An existing target is backed up to `<target>.bak` before a newly generated template is written; the previous backup is replaced. No output is written when no messages are found.

## --unixstyle, -u

producing unix-style (forward slash '/') path separators in output .pot files even on Windows systems.

```
#: ..\Gettext\examples\Examples.HelloForms\Form1.cs:38
msgid "Text encoding"
msgstr ""
```
vs

```
#: ../Gettext/examples/Examples.HelloForms/Form1.cs:38
msgid "Text encoding"
msgstr ""
```
While tools like GetText.Net or PoEdit will work with both path separator styles, some other tools like GNU commandline tools (xgettext and thelike) will always expect unix-style path separators. <br/> 
If such tools are used in the process, specify the -u option to enforce forward-slash path separators also when running on Windows systems, otherwise you can omit.

## --order, -o

In 11.x, sorting uses the internal context/message key. It does not sort source references within an entry. Duplicate references to the same source location are removed, but a message used at different locations retains each distinct reference.

Sorting entries makes catalog templates easier to compare in diff/merge workflows.
If not explicitly sorted, catalogue entries may have an arbitrary order on each export, caused by parallelization of the extractor. 


## --version
```
    gettext.extractor --version
```
Displays the installed tool's version.

## Aliases -as, -ad, -ap, -adp
* -as, --aliasgetstring
* -ad, --aliasgetparticular
* -ap, --aliasgetplural
* -adp, --aliasgetparticularplural

Provides alternative method names such as GNU-style shorthands. Pass multiple aliases as separate arguments, not a comma-separated string.

```
    gettext.extractor -as _
```
or
```
    GetText.Extractor -as _ gs gets
```


## --verbose, -v

Reports processed-file counts, elapsed extraction time, distinct messages and source-reference counts.

## --merge, -m

This option appears in the current help output but is not wired into template generation. Do not rely on it to merge an existing template: normal backup-and-replace behavior still applies. Use your gettext/PO editing workflow to merge updated templates with translations.

## --help, -h, -?
```
        gettext.extractor --help
```

Displays usage and options for the installed tool. Defaults in help output reflect the directory from which the tool is invoked.
