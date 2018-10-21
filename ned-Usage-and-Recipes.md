### Default options.
Put default options into `NED_DEFAULTS`. This example causes `ned` to by default recurse, ignore non-ASCII, non-UTF-8 files, and always show colors.
```
# In Bash.
export NED_DEFAULTS="-Ru --colors=always"
# In FishShell.
set -gx NED_DEFAULTS "-Ru --colors=always"
```

### Searching
#### Using colors with less.
Use the -R option on less to page through colored output.
```
ned --colors=always 'something' | less -R
```

### Replacing/Bulk Editing
Stage or commit changes before doing bulk edits so that you can reset and retry until you get the result you are looking for.

#### Convert h1's to Title Case where they might span multiple lines.
The `--whole-files` option means matches are not line oriented - `.` matches newlines and the `.*?` can span lines, unlike `sed`, and we can do replacements, unlike `grep`.

The `--case-replacements` option turns on replacements that convert to uppercase, lowercase, title case, or sentence case, using `\U`, `\L`, `\I`, and `\F`, respectively. `\E` endes the case change. The option is off by default since most of the time is it not used. Unless you have a special need, or you are using it in a script, it shouldn't generally be put in `NED_DEFAULTS`.
```
ned --whole-files --recursive --case-replacements '(<h1>)(.*?)(</h1>)' --replace '$1\I$2\E$3
# or...
ned -wR --case-replacements '(<h1>)(.*?)(</h1>)' --replace '$1\I$2\E$3'
```