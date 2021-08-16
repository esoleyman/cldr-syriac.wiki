## Style Guide

### SAM

![](https://r12a.github.io/c/Syriac/070F.png)

The SYRIAC ABBREVIATION is a line drawn horizontally above one or more characters, which may or may not have diacritics. 

#### Location

At the end of a word or group of characters that is followed by a character other than a Syriac letter or diacritic mark. Ideally, the SYRIAC ABBREVIATION has a dot at each end and the center, as seen in the examples shown in this proposal. However, while not preferable, it has become acceptable for computers to render the SYRIAC ABBREVIATION as a line without the dots. The line is acceptable for the presentation of Syriac in plain text, while the presence of dots is recommended in liturgical texts.  

#### Uses 

There are two general uses: **letter numbers, and contractions** (Robinson 1962). 

The SYRIAC ABBREVIATION is generally placed extending from above the final character of the word toward the front until the first tall character is reached. A common exception to this rule is found with letter numbers that are preceded by a preposition character as seen in the second line below.

![](https://r12a.github.io/scripts/syriac/images/sam_numeric.png)

Reference: https://www.unicode.org/L2/L1998/98050-syriac-proposal.pdf


***


### Currency

I believe it behooves us to follow the [CLDR Arabic Number Formatting Patterns](https://st.unicode.org/cldr-apps/v#/ar/Number_Formatting_Patterns/)

**Symbol**: XDR U+00A4 ¤

The currency sign ¤ is a character used to denote an unspecified currency.


***


### Date/time format

I believe it behooves us to follow the [CLDR Arabic Number Formatting Patterns](https://st.unicode.org/cldr-apps/v#/ar/Number_Formatting_Patterns/) 

**Date**

Full: EEEE، d MMMM y

Long: d MMMM y

Medium: dd‏/MM‏/y

Short: d‏/M‏/y

**Time**

Full: h:mm:ss a zzzz

Long: h:mm:ss a z

Medium: h:mm:ss a

Short: h:mm a


***


### Numbering

We should follow the latin numbering system but should NOT follow the Arabic-Indic digit patterns.


standard-decimal: #,##0.###

standard-currency: ¤ #,##0.00

standard-percent: #,##0%

standard-scientific: #E0

accounting-currency: ¤#,##0.00;(¤#,##0.00)

