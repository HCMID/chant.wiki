# The Quick-Start Guide to Editing Chant

There are three steps to editing:
* Edit
* DSE
* validate & verify

## Edit

You will need: 
* the edition (found in [chant/editions](https://github.com/HCMID/chant/tree/master/editions))
* hesbert-sequence (for feast and chant ID numbers) found in [toarmstrong/chant-tutorial18/hesbert/](https://github.com/toarmstrong/chants-tutorial18/blob/master/hesbert/hesbert-sequence.tsv)
* the surface (citable image files found in [chant/surfaces](https://github.com/HCMID/chant/tree/master/views))
* allowed XML vocabulary (found in [toarmstrong/chant-tutorial18/chants-vocab.cex](https://github.com/toarmstrong/chants-tutorial18/blob/master/chants-vocab.cex))

### Structure of editing:

`<div n="FEASTID">`<br>
     `<div n="CHANTID">`<br>
        `<ab n="ARBITRARY NUMBER">THE TEXT/NEUMES GO HERE</ab>`<br>
     `</div>`<br>
`</div>`

The feast & chant ID numbers come from Hesbert.  We precede these numbers with an `h` for Hesbert.  

The number for the `<ab>` begins with `1` for each new chant.  When describing a rubric, use `rubric`.  

### Using Hesbert

The Feast & Chant identification numbers come from the Corpus Antiphonarium Officium, organized by Rene Jean Hesbert.  The records list a three-digit feast ID number and a two-digit chant ID number.  We match the text and feast to Hesbert's records, and use the feast and chant number in our URN.

Hesbert's records appear like:

`001	09	Cm	 Dominus dabit benignitatem	RB KS`

* The first number (3 digits) is the Feast ID.
* The second number (2 digits) is the Chant ID.
* The third column describes the genre of the chant.
* The fourth lists the text -- compare these beginning words to our text.
* The fifth column lists manuscript sources. 

### Various Editing Standards

* Rubric is always noted with the chant it refers to, and the `<ab>` it belongs to is named `rubric`.
* When an Alleluia has 'Alleluia' and a verse without rubric to define the verse as a new chant, they belong to the same chant.
* The title of a feast day is often encoded with `h00` as the chant ID, according to Hesbert.
* When a chant or feast does not occur in Hesbert, it is given an arbitrary number distinguished with a preceding `x`.

## DSE

'DSE' stands for Digital Scholarly Edition. It serves as a scheme for our edition, since we complete it in order of the manuscript.  The DSE indexes three units: the text, the reference image, and the context.  

### The Text Citation

The text citation uses a CTS URN to describe the text.  CTS = Canonical Text Sequence, and URN = universally recognized name.  It is a way to persistently refer to the same section of text, whether it moves texts, appears separate from the rest of a text, or appears "in order."

Generate the text citation for chant with this template:

`urn:cts:chant:massordinary.MANUSCRIPT.VERSION:FEAST ID.CHANT ID.SUBSECTION`

The first part, `urn:cts:chant:massordinary` will be consistent in the chant manuscripts we have begun so far, since they are all books of chant for the Mass Ordinary.  

* Manuscript: for our purposes, the 'exemplar' section of the URN is the manuscript.  This could be eins121, sg359, or sg339 for the manuscripts we have already begun.
* Version: either text or neumes
* Feast ID: comes from Hesbert ([toarmstrong/chant-tutorial18/hesbert/](https://github.com/toarmstrong/chants-tutorial18/blob/master/hesbert/hesbert-sequence.tsv)) and describes each new feast, is preceded with `h`
* Chant ID: comes from Hesbert ([toarmstrong/chant-tutorial18/hesbert/](https://github.com/toarmstrong/chants-tutorial18/blob/master/hesbert/hesbert-sequence.tsv)) and describes each chant within the feast day, is preceded with `h`
* Subsection: begins with `1` for each section within a chant, or it could be `rubric` for the rubric beginning each chant

An example of a complete text citation: `urn:cts:chant:massordinary.sg359.text:h008.h00.1`

### Image Region of Interest

Generate the URN for the image region of interest (each cited section) using Cite2 (linked here: [chant/surfaces](https://github.com/HCMID/chant/tree/master/views)).  

Make sure to include the entire text and all associated neumes.  Avoid anything that is not directly relevant to the cited text (You don't need to include the rubric when citing the chant.  You don't need to include the chant when citing the rubric.)  

Whatever text is included in the text citation (you can check with the edition to confirm!) should appear in the image citation.

### Surface 

The surface URN (like the text URN) has a standard format with specific variables.  

`urn:cite2:SOURCE:MANUSCRIPTpages.v1:PAGE NUMBER`

* Source: The images we have used so far come from e-codices, so we cite them with `ecod`
* Manuscript: The same code as appears in the Text URN: eins121, sg359, sg339 ("pages" appears here, it could also be images, but since we are citing pages, it stays!)
* Page Number: As according to e-codices' numbering system

A complete example: `urn:cite2:ecod:sg359pages.v1:36`

## Validate & Verify

Validating = computer checking

Verifying = human checking

### Running the commands

Open the terminal.  On windows, this is Git Bash. On Macs, it is the Terminal.

Enter `sbt console` to launch the scala console in the terminal.

Enter `:load scripts/validate.sc` to load the validation script.

Enter `validate("PageURN")` replacing PageURN with the appropriate page urn (found in the last column of the dse).

To quit the scala terminal, use the command `:q`.  To quit the terminal, use `exit`.

### Checking the results

Once generated, validations live in chant/validation.  

Check `summary.md` first.  Are there errors in the dse?

Next, check `dse-validation.md`.  Are the records consistent? Are there any errors?

Finally, check `dse-verification.md`.  You may want to turn on markdown preview in Atom - Packages > Markdown Preview > Toggle Preview. Follow the link `all dse relations of page...`. Are all areas of the page covered?  Are all the boxes fully formed?