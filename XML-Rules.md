# Rules of Encoding

## Structural Codes

### Introductory text

`<?xml version="1.0" encoding="UTF-8"?>`<br>
`<TEI xmlns="http://www.tei-c.org/ns/1.0">`<br>
&nbsp;&nbsp;`<teiHeader>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`<fileDesc>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<titleStmt>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<title>First advent</title>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`</titleStmt>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<editionStmt>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<p>Original diplomatic edition of MS Einsiedeln121</p>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`</editionStmt>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<publicationStmt>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<p>Digitally published by HC MID</p>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`</publicationStmt>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<sourceDesc>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<p>Directly edited from images</p>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`</sourceDesc>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`</fileDesc>`<br>
&nbsp;`</teiHeader>`

## Recording Variances

### Variant/Ambiguous Vowels

Use the code:<br>
`<w cana="syll"></w>`<br>
Delineate syllables with a - between each.  <br>
`<w cana="syll">Ser-ui-us</w>`
