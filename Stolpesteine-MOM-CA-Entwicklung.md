# Besonderheiten der Entwicklung in MOM-CA

***

## Anlegen von automatisch generierten XML-Dokumenten
Bei der automatischen Generierung von XML-Dokumenten aus einer XQuery-Funktion ist darauf zu achten, dass das Dokument durchgängig mit einem Namespace versehen wird.

Beispiel:

    <momathons>
    <momathon id="1"/>
    <momathon id="2"/>
    </momathons>

lässt sich über ein Widget nicht auslesen!

    <xrx:momathons>
    <xrx:momathon id="1"/>
    <xrx:momathon id="2"/>
    </xrx:momathons>
funktioniert allerdings ohne Probleme!