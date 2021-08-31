[Image annotations created in EditMOM3](User-interventions:-Create-an-annotation-to-a-zone-in-the-image-in-EditMOM-3) are stored in two places:

The annotation rectangle itself is stored in metadata.annotation/svg/ in a hierarchy reflecting collection, archive, fonds, and id. The file name uses the name of the image file to which the annotations belong. (e.g.`metadata.annotation/svg/CensimentoDOZA/202/DOZA_Urkunden_12310918_r_jpg.xml`). This file stores the annotations as SVG rectangles, assigning to each an `@id`.

The `@id` of the individual annotation(s) in the SVG-XML connects it with the CEI-XML of the individual charter - the `@facs` value of the XML element to which the user wishes to connect an annotation must be identical to the `@id` value of the respective `cei:zone` element in the SVG. The `cei:zone` element may also contain a brief description in a `cei:desc` (e.g. https://www.monasterium.net/mom/atom/GET/metadata.charter.public/CensimentoDOZA/202.cei.xml).

Already existing SVG annotations may be added by simply adding the necessary `atom` tags and placing the file in `metadata.annotation/svg/`, within the above-described hierarchy.

The functionality is realised by https://github.com/icaruseu/mom-ca/tree/master/my/XRX/src/mom/app/annotation .