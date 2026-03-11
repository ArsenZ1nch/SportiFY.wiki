Liest Schülerdaten aus einer Excel-Datei mithilfe der Bibliothek openpyxl.

Die Funktion get_student_info() sucht in der Tabelle nach Kategorien wie Vorname, Nachname, Semester und Wünsche.

Alle gefundenen Spaltenwerte werden in einem Dictionary mit Listen gespeichert.

fill_student_DB() konvertiert die Excel-Daten in Datenbankwerte und ordnet Sportwünsche den Kurs-IDs zu.

Am Ende werden alle Schülerdaten gesammelt und mit insert_values() in die Datenbank eingefügt.