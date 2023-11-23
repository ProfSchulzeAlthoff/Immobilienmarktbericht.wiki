Ziel: Import der Excel Tabelle in eine PostgreSQL Datenbank

## Datenbankeinstellungen:
PostGIS Datenbank auf Hochschulserver - verfügbar über Horizon Client
Server: 192.168.210.181
Port:   5432
Datenbank: immobilien
Schema: public

## Versuch Import mit ogr2ogr
Daten werden eingelesen, aber es erfolgt ein grundsätzliches Mapping aller daten auf varchar - was die Auswertung unnötig verkompliziert

## Versuch eines Gesamtimports über FME
* Excel Daten lassen sich prima lesen und angucken
* Auffällig sind z.T. multiple Einträge - z.B. Flurstück, Teilfläche
* z.T. Varianten bzw. unvollständige Daten (z.B. Anteil 1/)

Bei automatisierter Erzeugung der Datenbanktabelle mit FME werden offensichtlich nicht alle Einträge zur Ermittlung der Feldlängen/des datentypens beachtet, so dass viele Fehler entstehen

## Import mit knime
Bei knime lässt sich der 'Feldscan' auf alle Daten erweitern, so dass auch die korrekten Feldtypen importiert werden können. Wichtig ist es, beim Reader die Scan die gesamte Tabelle zu betrachten

=> Alternative:

## Import von ausgewählten Felderen
* Für Teilauswertungen relevante Felder werden 'manuell' importiert, d.h. in FME werden die Datentypen explizit festgelegt
 
![columns](https://github.com/ProfSchulzeAlthoff/Immobilienmarktbericht/assets/149065668/a525d820-c672-4494-8b1d-7e1ec150989d)
