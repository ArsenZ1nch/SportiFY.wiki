    Lädt eine JSON-Konfigurationsdatei, die Einstellungen und Datenbankstruktur für das Projekt enthält.
    Die Klasse Configuration öffnet die Datei und wandelt sie mit json.load() in ein Python-Dictionary um.
    Die komplette Konfiguration wird in self.map gespeichert.
    Der Teil der Konfiguration, der die Datenbanktabellen beschreibt, wird in self.database_tables gespeichert.
    Das Objekt default_config erstellt automatisch eine Standard-Konfiguration, damit andere Dateien sie direkt benutzen können.
