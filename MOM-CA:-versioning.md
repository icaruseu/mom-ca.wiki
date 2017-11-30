MOM-CA uses several concepts for versioning:

1. eXist-DB internal versioning (currently switched-off)
2. relationships between charter representations.

The relationship between charter representations is stored in the atom-wrapper in `atom:link`. `atom:link/@ref` contains the atom:id of the base charter.