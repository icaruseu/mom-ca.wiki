The single charter view is build from three sources: a template, the charter-widget and an XSLT:
* the charter-view template (`tag:www.monasterium.net,2011:/mom/template/charter-view`)
* the charter widget: 
 * Includes a subwidget for the image display (`tag:www.monasterium.net,2011:/mom/widget/charter-image-viewer`)
 * The components of the widget are partially listed in `xrx:div` wrappers and partially coded explicitly in the `xrx:view`.
 * The section `(: charter view :)` includes the template and transforms it with the XSLT
* the charter2html xsl
 * converts `<insert-[name]/>` elements from the template into data.