### Datensicherheit:
* über Views/User in Datenbank

### Loginpage
* **An Backend**

    * E-Mail (String)
    * Passwort (String)

* **An Frontend**
    * Korrektheit

## Student (Jan)
### Kursübersicht
* **An Backend**

    * Datei

* **An Frontend**

    * eventuell Info ob Abgaben noch ausstehen oder nicht
    * eventuell Aufgabenstellung
    * Bereits abgegebene Datei
    * Kurse (In mehreren Seiten. Es sollen immer nur z.B. 5 Kurse abgefragt, damit nicht alle Kurse geladen werden müssen) 
    * Abgabe Frist für Klausuren/Aufgaben der angezeigten Kurse
    * Bewertung für eine zu bewertende Aufgabe
    * Profilbild/name

### Klausurübersicht

* **An Backend**

    * Datei

* **An Frontend**
    * eventuell Aufgabenstellung
    * Bereits abgegebene Datei
    * Klausuren (In mehreren Seiten sollen die einzelnen Semester dargestellt werden. Jede Seite beinhaltet die Kurse, welche in diesem Semester stattfinden. Werden mehrere Kurse zusammengerechnet, sollen diese in einer Gruppierung angezeigt werden mit der zusammengerechneten Note. Die einzelnen Aufgaben/Klausuren befinden sich in einer Dropdown Liste unter den Kursen. - Vergleichsweiße wie Dualis) 
    **Alle Aufgaben, welche in die Benotung eines Kurses mit einfließen werden hier hinzugezählt** 
    * Abgabe Frist
    * Profilbild/name

### Profilbearbeitung

* **An Backend**

    * Neus Profilbild

* **An Frontend**

    * Aktuelles Profilbild
    * Profilname


## Dozent (Noah)
### Kursübersicht

* **An Backend**

    * Matrikelnummer von neuem Student und (Name oder ID des Kurs)

* **An Frontend**

    * Kurse (in Seiten also werdern immer nur z.B. 5 Kurse abgefragt, damit nicht alle Kurse geladen werden müssen)
    * Filter Werte (Kurs Gruppen (19IN) oder Fach (S&SI oder Statistik))
    * Klausuren/Aufgaben der angezeigten Kurse 
    * Info über Zustand der Aufgaben/Kurs (Vollständig kontrolliert, Abgaben noch austehend)
    * Profilbild/name

### Kursbearbeiten

* **An Backend**

    * ID/Matrikelnummer von neuem Student und (Name oder ID des Kurs)

* **An Frontend**

    * 

### Kurs erstellen

* **An Backend**

    * Kurs Gruppe(19IN,bei Wahlfach leer)
    * Fachname
    * Kurs mitglieder

* **An Frontend**

    * Profilbild/name

### Klausurübersicht

* **An Backend**

    * Korrektur Datei
    * Note

* **An Frontend**
    
    * Aufgabestellung
    * Studenten im Kurs
    * Abgaben der Mitglieder
    * Info über Task(Abgabe Frist(Studenten, Korrektur), bereits Abgegebene Korrektur/Arbeiten
    * Profilbild/name

### Taskerstellung (Pop-Up Fenster)

* **An Backend**

    * Aufgabenstellung
    * Abgabe Limit
    * Name der Task
    * Kurs Name

* **An Frontend**

    *

### Profilbearbeitung

* **An Backend**

    * Neues Profilbild

* **An Frontend**

    * 

## Admin
### Kursübersicht (Katrin)

* **An Backend**

    * Matrikelnummer von neuem Student und (Name oder ID des Kurs)
    * Kursgruppe(19IN,DozentenName,Studentenname) (für Filter)

* **An Frontend**

    * Name/Matrikelnummer der Miglieder
    * Name Dozent
    * Kurse (in Seiten also werdern immer nur z.B. 5 Kurse abgefragt, damit nicht alle Kurse geladen werden müssen)

### Userverwaltung (Katrin)

* **An Backend**

    * Kursgruppe(19IN), Name Dozenten, name Studenten (für Filter)
    *
* **An Frontend**

    * Liste aller Studenten
    * Liste aller Kurse
    * Liste aller Studenten Gruppen
    * Liste aller Dozenten

### Kurs bearbeiten (Katrin)

### Kurs anlegen (Luca)
* **An Backend:**
    * Angelegter Kurs (Http-Post)
        * Name
        * Tags/Einordnung
        * Professor(en)
        * Studenten
        * (Authentifizierung?)
    * -> Antwort: Success/Fehlermeldung

* **An Frontend:**
    * Liste der Studenten und Studenten-Gruppen (evtl. gefiltert)
    * Liste aller Professoren (evtl. gefiltert)
    * bereits existierende Tags/Einsortierungen (schnellere Auswahl)

### Gruppe anlegen (Luca)
* **An Backend:**
    * Angelegte Gruppe (Http-Post)
        * Name
        * Tags/Einordnungen
        * Studenten
    * -> Antwort: Success/Fehlermeldung

* **An Frontend:**
    * Liste aller Studenten (und Studentengruppen) (evtl. gefiltert)
    * bereits existierende Tags/Einordnungen


### Kursgruppe anlegen (Luca)
* **An Backend:**
    * Angelegte Kursgruppe (Http-Post)
        * Name
        * Tags/Einordnung
        * Kurse
    * Antwort: Success/Fehlermeldung

* **An Frontend:**
    * Kurse (nur die ohne Gruppe? + evtl. gefiltert)
    * bereits existierende Tags/Einordnungen