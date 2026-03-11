Erstellt automatisch Datenbanktabellen anhand einer Konfigurationsstruktur.

Die Funktion configure_DB() liest Tabellen, Spalten, Primary Keys und Foreign Keys aus der Config.

Für jede Spalte werden passende Objekte (Column, PrimaryKey, ForeignKey) erzeugt.

Anschließend wird über database.create_table() die Tabelle in SQLite erstellt.

Im Testteil (__ main __) wird eine Datenbank erstellt, zurückgesetzt und komplett neu aufgebaut.