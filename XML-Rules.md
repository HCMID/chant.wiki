# Rules of Encoding

## Structural Codes

### Meta Text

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

### Divisons

Divided by Feast Day using the Antiphonale Missarum Sextuplex (AMS) number. See: [AMS](https://www.dropbox.com/s/3dps0t2v3jukvom/Antiphonale%20Missarum%20Sextuplex.pdf?dl=0).  <br>
<br>
Coded as:<br>
`<div n="#"></div>`<br>
**#** should be replaced by the AMS number.

## Recording Variances

### Variant/Ambiguous Vowels

Use the code:<br>
`<w cana="syll"></w>`<br>
Delineate syllables with a - between each.  <br>
`<w cana="syll">Ser-ui-us</w>`
