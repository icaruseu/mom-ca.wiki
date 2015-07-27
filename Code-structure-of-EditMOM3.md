
# Datenmodell

Eine XRX-instance,

    <xrx:instances>
        <xrx:instance id="icharter">{ $entry-as-string }</xrx:instance>
    </xrx:instances>

deren Eigenschaften und Methoden in `XRX/res/xml/src/model/instance.js` (class) beschrieben werden.

XRX-bind (data-binding), 

         <xrx:binds>
             <!-- abstract -->
              <xrx:bind id="bidno" nodeset="/descendant::cei:body/child::cei:idno"/>
         </xrx:binds>
         <xrx:view>
            <xrx:layout>
               <xrx:center>
                  <div data-demoid="26331a1b-46ff-40f0-b0d0-5208019bc30a">
                        <xrx:visualxml attributes="no" bind="bidno" elements="no"/>
                  </div>
               </xrx:center>
           </xrx:layout>
         </xrx:view>

dessen Eigenschaften und Methoden werden in `XRX/res/xml/src/model/bind.js` (class) beschrieben.

# Programmsteuerung

Mit `XRX/res/xml/src/model/controller.js` werden xml-Daten synchronisiert.

# Präsentation

CODEMIRROR-Bibliothek und JQuery UI-Features werden in das Widget eingebunden:

       <xrx:resource>tag:www.monasterium.net,2011:/xrx/resource/js/codemirror/lib/codemirror</xrx:resource>
       <xrx:resource>tag:www.monasterium.net,2011:/xrx/resource/jquery/ui/draggable</xrx:resource>

Durch das JQUERY UI Widget aus `XRX/jquery.ui.visualxml.js` wird codemirror initialsiert. 

      _create: function() {
	      	var self = this, textarea = self.element[0];
	       	if(self.options.repeatflag) {
			var ref = $(textarea).attr('data-xrx-ref');
			var index = $(textarea).attr('data-xrx-index');

			$(textarea).val(self._transformXml(self.options.xml));
			self._codemirrorInstance(textarea);
			$(self.codemirror.getInputField()).attr('data-xrx-ref', ref);
			$(self.codemirror.getInputField()).attr('data-xrx-index', index);
	    		…
	      	}

## Anlegen einer Urkunden-Instanz durch Charter New Service

Durch Service `my-collection-charter-new.service.xml` wird eine neue Urkunde in der Datenbank in `db/mom-data/xrx:user/[userl]/metadata.charter/[ID-Collection]/[ID-Urkunde]` angelegt.

    <xrx:variable>
        <xrx:name>$charter-name</xrx:name>
            <xrx:expression>i18n:translate(<xrx:i18n><xrx:key>new-charter</xrx:key><xrx:default>New Charter</xrx:default></xrx:i18n>)
            </xrx:expression>
       </xrx:variable>
    <xrx:variable>
        <xrx:name>$entry</xrx:name>
        <xrx:expression>mycollection:charter-new-empty($atomid, $uuid, $charter-name)</xrx:expression>
    </xrx:variable>
    <xrx:body>
        {
            let $post := atom:POST($feed, $entryname, $entry)
            return
            $post
         }
     </xrx:body>

Zusammensetzung von $entry:

In mycollection.xqm gibt es eine Funktion ´my-collection-charter-new-empty´ wird Template einer leeren (Urkunden)-Instanz angefragt: 

    let $template := template:get('tag:www.monasterium.net,2011:/mom/template/mycollection-charter', false())

## Aktualisieren der Urkunden-Instanz durch Autosave im EDITOR-Widget 

    my-collection-charter-edit.widget.xml

Benutze ich den Editor werden alle Änderungen mit der Funktion `autosave()` über POST dem Server übermittelt.

# PROGRAMMABLAUF 

z.B. ein Attribut wird eingefügt: 

Drag and drop durch JQuery UI aus `xrx/js/jquery.ui.xrxAttribute.js`: `_attributeDroppable: function(droppableAttribute) `

    {… $('.xrx-instance').xrxInstance().insertAttributes(contextId, attributes);}

Das JQuery UI widget Objekt ruft die Funktion aus `xrx/js/xrxinstance.js` auf

    $.fn.insertAttributes = function(contextId, attributes) {
        $(this).text(window.XML.insertAttributes($(this).text(), contextId, attributes));
		autosave();
	};
      function autosave() {
	clearTimeout(onautosave);
        $("#autoSaveStatus").text("Saving ...");
		onautosave = setTimeout( function() {
		// TODO: replace with event handler
		$(document).xmleditor("save");
		$(".xrx-report").xrxReport("validate");
		$("#autoSaveStatus").text("All changes saved.");
		}, 1000);
	};

xmleditor/js/jquery.ui.xmleditor.js

        save: function() {
        var self = this;
        $.ajax({url: self.options.requestRoot + serviceMyCollectionSave,
			type: "POST",
			contentType: "application/xml",
			data: $(".xrx-instance").text()
		});

