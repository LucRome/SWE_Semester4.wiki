# Admin:
## Kursübersicht:
* Kurse ([1-5], [6-10], ... (gefiltert))
    * mit 1 Dozent pro Kurs (nur Name)

* Filtermöglichkeiten (get-form):
    * Studentengruppen
    * Dozent (Name)
    * Studenten (Name)
    * Kursnamen
### Studenten pro Kurs (als IFrame bei Bedarf)
* geg. zusätzl. Dozenten
* Studenten pro Kurs 
* (evtl. diese Studentenliste & Studentenliste aus Userverwaltung in einem IFrame umsetzen, mit den entsprechenden Filtern halt)
## Kurs anlegen
* **V1**
    * *hinzufügen von Studenten und Dozenten über Texteingabe*
    -> keine Daten empfangen
    * Form zu Kursobjekt
    * erstes mal laden (get)
        * leeres Formular
    * **Senden:** (Post)
        * (automatisch generiertes Form zu Kurs)
        * Kursnamen
        * Studentenliste
        * Dozent(en)
        * gültig -> bestätigung
        * falsch -> wieder leeres Formular
* **V2**
    * *Auswahl der Teilnehmer(gruppen) + Profs über an + abwählen*
    * *Als IFrame oder so*

## Kurs bearbeiten
* Kursattribute
* Dozenten (in IFrame)
* Studenten (in IFrame)
* **Bearbeiten: (post)**
    * V1:
        * *IFrame mit Texteingabefeldern (V1)*
    * V2:
        * über an+abwählen
    * Kursname
    * Hinzufügen Dozenten
    * Hinzufügen von Studenten
* **Löschen: (post)**
    * in den jeweiligen IFrames
    * form (mit radio-btns oder so)
    * '-' Buttons bei den Personen
    * Liste mit den gelöschten Personen an Backend
## Userverwaltung
*(Benutzer anlegen + löschen)*
### User anlegen
* *keine Daten vom Backend*
* **senden (post):**
    * Form zu dem jeweiligen Usertyp
### Studentenliste (als IFrame)
* Studenten [1..20], [21..40], ... *Intervalle noch nicht fest*
* Filter (get)
    * Name
    * Matr-Nr
### Mitarbeiter und Admin Liste (als IFrame)
* Admins + Mitarbeiter [1..20], [21..40], ... *Intervalle noch nicht fest*
* Filter (get)
    * Name

### Dozentenliste (als IFrame)
* (wie Studentenliste)
* Dozenten [1..20], [21..40], ... *Intervalle noch nicht fest*
* Filter (get)
    * Name
## SHOULD -> hintenanstellen
### Gruppen anlegen
* **V1**
    * *hinzufügen von Studenten und Dozenten über Texteingabe*
    -> keine Daten empfangen
    * erstes mal laden (get)
        * leeres Formular
    * **Senden:** (Post)
        * Kursnamen
        * Studentenliste
        * gültig -> bestätigung
        * falsch -> wieder leeres Formular
* **V2**
    * *Auswahl der Teilnehmer über an + abwählen*
    * *Als IFrame oder so*

### Kursgruppen anlegen
* **V1**
    * *hinzufügen von Kursen über Texteingabe*
    -> keine Daten empfangen
    * erstes mal laden (get)
        * leeres Formular
    * **Senden:** (Post)
        * Kurse
        * gültig -> bestätigung
        * falsch -> wieder leeres Formular
* **V2**
    * *Auswahl der Teilnehmer über an + abwählen*
    * *Als IFrame oder so*