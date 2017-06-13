# Modifying existing charters:
* "Save and edit": creates an `xrx:saved`-entry in the `{user}.xml//xrx:saved_list` and copies the actual XML into `metadata.charter.saved` under the name of the atom:id (replacing `/` with `#`). Attention: if by any reasons the `/xrx:user/xrx:storage/xrx:saved_list`-path does not exist, the service cannot create the entry in the {user}.xml.
* "edit": User modifies the copy in `metadata.charter.saved`
* "release": ?? and send a notification to the moderator stored in `xrx.user\{user-id}\{user}.xml`
* "moderate": ??

# Creating a new charter via the MyCollections environment:
* "add bookmarked charter to collection": creates an empty XML from the template in the collection, adding an `<atom:link rel="versionOf" href="[ATOM:ID]">` to the atom-header
* "publish collection": copies the charter data from the user-space (user/metadata.charters) to metadata.charters.public and the collection data from user/metadata.mycollection to metata.mycollection.public


* [Code structure of EditMOM3](./Code-structure-of-EditMOM3)