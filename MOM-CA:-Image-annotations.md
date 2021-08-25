[Image annotations created in EditMOM3](User-interventions:-Create-an-annotation-to-a-zone-in-the-image-in-EditMOM-3) are stored in two places:

The annotation rectangle itself is stored in metadata.annotation/svg/ in a hierarchy reflecting collection, archive, fonds, and id. The file name uses the name of the image file to which the annotations belong. (e.g.`metadata.annotation/svg/CensimentoDOZA/202/DOZA_Urkunden_12310918_r_jpg.xml`). This file stores the annotations rectangles as SVG rectangles, assigning to each an `@id`.

The id from the annotation is used in the CEI-XML of the individual charter stored in the attribut `@facs` of the XML element to which the user has connected the annotation and the respective `cei:zone` elements, that can contain a brief description in `cei:desc` (e.g. https://www.monasterium.net/mom/atom/GET/metadata.charter.public/CensimentoDOZA/202.cei.xml).

The functionality is realised by https://github.com/icaruseu/mom-ca/tree/master/my/XRX/src/mom/app/annotation .