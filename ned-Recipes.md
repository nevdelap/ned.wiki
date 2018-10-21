This is new. I've just started it.

#### Convert h1's to Title Case where they might span multiple lines.
The --case-replacements option turns on replacements that convert to uppercase, lowercase, title case, or sentence case, using \U, \L, \I, and \F, respectively. \E endes the case change. The option is off by default since most of the time is it not used, and it is faster to avoid it.
```
ned --whole-file --case-replacements --recursive '(<h1>)(.*?)(</h1>)' --replace '$1\I$2\E$3
# or...
ned -wR --case-replacements '(<h1>)(.*?)(</h1>)' --replace '$1\I$2\E$3'
```