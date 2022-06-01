[work in progress, app to be released soon]

# Introduction

The SKOS-Editor-App allows users to modify SKOS files in the database with a simple user interface (currently only the [Glossary of Illuminated Charters](https://www.monasterium.net/mom/index/IllUrkGlossar) is supported, other files coming soon). [SKOS (Simple Knowledge Organization System)](https://www.w3.org/TR/skos-reference/) is a W3C recommendation for the representation of controlled vocabularies such as glossaries, taxonomies, etc. Several such controlled vocabularies are available through the [Monasterium index](https://www.monasterium.net/mom/index).

# Usage

To use the SKOS-Editor, the user first has to select a controlled vocabulary via Search -> Index Search. On the home page of the vocabulary there is a _Create Personal Copy_-Button - clicking this button creates a copy of the vocabulary in the user's personal directory in the database (this is only possible as long as no other user is currently modifying the same vocabulary). The editor can now be accessed via MyArchive -> SKOS-Editor.

The editor lists all available concepts from the current SKOS files. The user can select a concept from the drop-down menu at the top or create a new concept. The editor displays all available _skos:prefLabel_- and _skos:broader_- entries for the selected concept, i.e. preferred labels for the concept in different languages and umbrella terms. Such entries can be added or removed via the app. The description text can be modified in the editor window at the bottom. Changes to the text can be saved to the file by clicking on the _Save_-button on the bottom left.

When all desired changes have been made, the personal copy of the vocabulary can be published by clicking on the _Publish_-button on the bottom right. The changes are then reviewed by a moderator, and afterwards added to the public file.

# Under the hood
The app is located under `[...]/src/mom/app/skos-editor/`. It consists of one widget, the main editor view, and separate services for adding, removing, and modifying the various SKOS elements, as well as copying the vocabulary file to the user directory and publishing it from there. The services are launched from the main widget via AJAX calls. `my-collection-copy-skos.service` begins by creating a subfolder for vocabularies in the user directory, if none exists, and saving a copy of the selected vocabulary there. Those services that make modifications to the SKOS file use [eXist-db's XQuery Update Extension](https://exist-db.org/exist/apps/doc/update_ext). The editor used for modifying description texts is [CKEditor](https://ckeditor.com/), which comes included with mom-ca and is available through `<script type="text/javascript" src="/bfResources/scripts/ckeditor/ckeditor.js"/>`. Finally, publishing a vocabulary works essentially the same way as publishing a change to a charter, the `publish-vocabulary.service` is almost identical to the `publish-charter.service`.