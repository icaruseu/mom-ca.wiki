You can search for

# a fixed phrase

by putting your search tearms in quotation marks:
`"salutem et apostolicam benedictionem"` searches for the given sequence instead of the occurence of each word anywhere in the charter

# a not occuring word

by putting a `-` in front of the term:
`salutem -apostolicam` searches for every charter containing _salutem_ but not containing _apostolicam_

# the beginning of a word

by putting a `*` at the end of the word:
`salu*` searches for _salus_, _salutem_, _salutare_ etc.

# a word with a wildcard for a single letter

by putting a `?` in the place of the letter:
`sal?are` searches for _salvare_, _saltare_ etc.

# words in neighbourhood

by putting the words in quotation marks and adding `~` with the maximum of words between the two search terms:

`"salutem benedictionem"~4` searches for all charters in which the words _salutem_ and _benedictionem_ occur not more than 4 words apart.

See for more details the [Lucene Query Syntax Tutorial](http://www.lucenetutorial.com/lucene-query-syntax.html).