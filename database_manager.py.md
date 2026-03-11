Enthält eine eigene Datenbank-API für SQLite, die SQL-Abfragen über Python-Klassen steuert.

Die Klassen Column, PrimaryKey und ForeignKey beschreiben die Struktur von Tabellen-Spalten.

Die Klassen ColumnData und DataMatrix speichern Daten so, dass sie leicht in die Datenbank eingefügt werden können.

Die Klasse DBTable repräsentiert eine Tabelle und verwaltet ihre Spalten und den Primary Key.

Die Klasse DataBase führt Datenbankoperationen aus wie create_table, insert_values, select oder joins_select.
