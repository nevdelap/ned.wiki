This is new. I've just started it.

#### Convert h1's to Title Case where they might span multiple lines.
```
ned --whole-file --case-replacements --recursive '(<h1>)(.*?)(</h1>)' --replace '$1\I$2\E$3
# or...
ned -wR --case-replacements '(<h1>)(.*?)(</h1>)' --replace '$1\I$2\E$3'
```