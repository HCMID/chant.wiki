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

### Section Divisons (Feast Day)

Divided by Feast Day using the Antiphonale Missarum Sextuplex (AMS) number. See: [AMS](https://www.dropbox.com/s/3dps0t2v3jukvom/Antiphonale%20Missarum%20Sextuplex.pdf?dl=0).  <br>
<br>
Coded as:<br>
`<div n="#"></div>`<br>
**#** should be replaced by the AMS number.

### Text

Record typical text and neumes as `<ab></ab>`.<br>
<br>
Start a new block after each string of text.  Check against [Cantus](http://cantus.uwaterloo.ca/search) for text block.

### Rubric

Often, the chant genre will be noted in abbreviation to the left of the text in a different color.  This is marked as Rubric.  This would appear as V, GR, CM, etc.<br>
<br>
Code as:<br>
`<ab type="rubric">Of</ab>`<br>
<br>
_See also: Abbreviations (below) as most Rubric are noted as an abbreviation._
## Recording Variances

### WIP

If there is an element to revisit, mark it with `<wip></wip>` tags.  This should be material to _revisit_ not something that will remain unclear.

### Unclear 

If an element is unclear, mark it with `<unclear></unclear>` and record as best as possible.  If there is a question on material, whether neume or text, it must be delineated. 

### Correction

If an element is wrong in the text, mark it as follows:<br>
`<choice><sic>iustitia</sic><corr>iustitiam</corr></choice>`<br>
<br>
`<choice></choice>`<br>
This governs the sic/corr tags, and marks an editorial choice.<br>
<br>
`<sic></sic>`<br>
This marks a noted error in the text, and wraps the incorrect text.<br>
<br>
`<corr></corr>`<br>
This marks a correction, and is an editorial suggestion.

### Abbreviation

When text is abbreviated, as in rubric, mark it as follows:<br>
`<choice><abbr>Of</abbr><expan>Offertory</expan></choice>`<br>
<br>
`<choice></choice>`<br>
This tag is used in and out of the Rubric characterization.  It marks an editorial choice, in this case to expand an abbreviation.<br>
<br>
`<abbr></abbr>` <br>
Marks an abbreviation. Can be used also outside of rubric, used with the choice tags.<br>
<br>
`<expan></expan>`<br>
Is used to mark an editorial addition. Also used outside rubric, with choice tags.  In this case, it marks our suggested expansion of an abbreviation.  

### Variant/Ambiguous Vowels

Use the code:<br>
`<w cana="syll"></w>`<br>
Delineate syllables with a - between each.  <br>
`<w cana="syll">Ser-ui-us</w>`
