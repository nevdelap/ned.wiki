This is new. I've just started it.

# Convert headings to Title Case.
`ned --case-replacements'(<h1>)(.*?)(</h1>)' --replace '$1\I$2\E$3`