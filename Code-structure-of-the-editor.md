##MVC-Architektur
###DATENMODELL
Xrx-instance, 
       ` <xrx:instances>`
           `<xrx:instance id="icharter">{ $entry-as-string }</xrx:instance>`
        `</xrx:instances>`
dessen Eigenschaften und Methoden werden in XRX/res/xml/src/model/instance.js (class) beschrieben.

Xrx-bind (data-binding), 
         `<xrx:binds>`
             `<!-- abstract -->`
              `<xrx:bind id="bidno" nodeset="/descendant::cei:body/child::cei:idno"/>`
         `</xrx:binds>`
         `<xrx:view>`
            `<xrx:layout>`
               `<xrx:center>`
                  `<div data-demoid="26331a1b-46ff-40f0-b0d0-5208019bc30a">`
                        `<xrx:visualxml attributes="no" bind="bidno" elements="no"/>`
                  `</div>`
               `</xrx:center>`
           `</xrx:layout>`
         `</xrx:view>`
dessen Eigenschaften und Methoden werden in XRX/res/xml/src/model/bind.js (class) beschrieben.

###PROGRAMMSTEUERUNG
in XRX/res/xml/src/model/controller.js werden xml-Daten synchronisieret.

###PRÄSENTATION
CODEMIRROR-Bibliothek und JQery UI-Features werden in Widget eingebunden
       `<xrx:resource>tag:www.monasterium.net,2011:/xrx/resource/js/codemirror/lib/codemirror</xrx:resource>`
       `<xrx:resource>tag:www.monasterium.net,2011:/xrx/resource/jquery/ui/draggable</xrx:resource>`
Durch JQUERY UI Widget  aus XRX/jquery.ui.visualxml.js wird codemirror initialsiert. 
      `_create: function() {`
	      	`var self = this, textarea = self.element[0];`
	       	`if(self.options.repeatflag) {`
			`var ref = $(textarea).attr('data-xrx-ref');`
			`var index = $(textarea).attr('data-xrx-index');`

			`$(textarea).val(self._transformXml(self.options.xml));`
			`self._codemirrorInstance(textarea);`
			`$(self.codemirror.getInputField()).attr('data-xrx-ref', ref);`
			`$(self.codemirror.getInputField()).attr('data-xrx-index', index);`
	    		`…`
	      	`} `
