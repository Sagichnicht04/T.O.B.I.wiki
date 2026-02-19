# Programmentwurf
**Bezeichnung:** [Bezeichung]  

**Name:** [Name, Vorname]  
**Matrikelnummer:** [MNR]  

**Abgabedatum:** [DATUM]  

## Allgemeine Anmerkungen
- Es darf nicht auf andere Kapitel als Leistungsnachweis verwiesen werden (z.B. „XY wurde schon in Kapitel 2 behandelt, daher hier keine Ausführung“).  
- Alles muss in UTF-8 codiert sein (Text und Code).  
- Sollten mündliche Aussagen den schriftlichen Aufgaben widersprechen, gelten die schriftlichen Aufgaben (ggf. an Anpassung der schriftlichen Aufgaben erinnern!).  
- Alles muss ins Repository (Code, Ausarbeitung und alles was damit zusammenhängt).  
- Die Beispiele sollten, wenn möglich, vom aktuellen Stand genommen werden:  
  - Finden sich dort keine entsprechenden Beispiele, dürfen auch ältere Commits unter Verweis auf den Commit verwendet werden.  
  - Ausnahme: Beim Kapitel **Refactoring** darf von vorne herein aus allen Ständen frei gewählt werden (mit Verweis auf den entsprechenden Commit).  
- Falls verlangte Negativ-Beispiele nicht vorhanden sind, müssen entsprechend mehr Positiv-Beispiele gebracht werden:  
  - Achtung: Werden im Code entsprechende Negativ-Beispiele gefunden, gibt es keine Punkte für die zusätzlichen Positiv-Beispiele.  
  - Beispiel:  
    - „Nennen Sie jeweils eine Klasse, die das SRP einhält bzw. verletzt.“  
      - Antwort: Es gibt keine Klasse, die SRP verletzt, daher hier 2 Klassen, die SRP einhalten: [Klasse 1], [Klasse 2]  
      - Bewertung: Falls im Code tatsächlich keine Klasse das SRP verletzt: volle Punktzahl. Falls im Code mind. eine Klasse SRP verletzt: halbe Punktzahl.  
- Verlangte Positiv-Beispiele müssen gebracht werden.  
- Code-Beispiel = Code in das Dokument kopieren.  

---

## Kapitel 1: Einführung

### Übersicht über die Applikation
[Was macht die Applikation? Wie funktioniert sie? Welches Problem löst sie/welchen Zweck hat sie?]  

### Wie startet man die Applikation?
[Wie startet man die Applikation? Welche Voraussetzungen werden benötigt? Schritt-für-Schritt-Anleitung]  

### Wie testet man die Applikation?
[Wie testet man die Applikation? Welche Voraussetzungen werden benötigt? Schritt-für-Schritt-Anleitung]  

---

## Kapitel 2: Clean Architecture

### Was ist Clean Architecture?
Clean Architecture ist für uns: 
- Eine Ansammlung von gemeinsam festgelegten Prinzipien, damit der Code möglichst homogen ist 
- Die Einhaltung dieser Prinzipien und Regeln, damit der Code in Zukunft wartbar bleibt auch für neue Personen
[Allgemeine Beschreibung der Clean Architecture in eigenen Worten]  

### Analyse der Dependency Rule
- (1 Klasse, die die Dependency Rule einhält und eine Klasse, die die Dependency Rule verletzt)  
- UML der Klasse und Analyse der Abhängigkeiten in beide Richtungen (von wem hängt die Klasse ab und wer hängt von der Klasse ab) in Bezug auf die Dependency Rule.  

**Positiv-Beispiel:** Dependency Rule  
**Negativ-Beispiel:** Dependency Rule  

### Analyse der Schichten
- Jeweils 1 Klasse zu 2 unterschiedlichen Schichten der Clean Architecture:  
  - UML der Klasse (ggf. auch zusammenspielende Klassen)  
  - Beschreibung der Aufgabe  
  - Einordnung mit Begründung in die Clean Architecture  

**Schicht:** [Name]  
**Schicht:** [Name]  

---

## Kapitel 3: SOLID

### Analyse Single-Responsibility-Principle (SRP)
- Jeweils eine Klasse als positives und negatives Beispiel für SRP  
- UML der Klasse und Beschreibung der Aufgabe bzw. der Aufgaben und möglicher Lösungsweg des Negativ-Beispiels (inkl. UML)  

**Positiv-Beispiel:**  
**Negativ-Beispiel:**  

### Analyse Open-Closed-Principle (OCP)
- Jeweils eine Klasse als positives und negatives Beispiel für OCP  
- UML der Klasse und Analyse mit Begründung, warum das OCP erfüllt/nicht erfüllt wurde  
  - Falls erfüllt: warum sinnvoll/welches Problem gab es?  
  - Falls nicht erfüllt: wie könnte man es lösen (inkl. UML)?  

**Positiv-Beispiel:**  
**Negativ-Beispiel:**  

### Analyse Liskov-Substitution- (LSP), Interface-Segregation- (ISP), Dependency-Inversion-Principle (DIP)
- Jeweils eine Klasse als positives und negatives Beispiel für entweder LSP, ISP oder DIP  
- UML der Klasse und Begründung, warum das Prinzip erfüllt/nicht erfüllt wird  
- Hinweis: Nur ein Prinzip auswählen  

**Positiv-Beispiel:**  
**Negativ-Beispiel:**  

---

## Kapitel 4: Weitere Prinzipien

### Analyse GRASP: Geringe Kopplung
- Jeweils eine bis jetzt noch nicht behandelte Klasse als positives und negatives Beispiel geringer Kopplung  
- UML-Diagramm mit zusammenspielenden Klassen, Aufgabenbeschreibung und Begründung  

**Positiv-Beispiel:**  
**Negativ-Beispiel:**  

### Analyse GRASP: Hohe Kohäsion
- Eine Klasse als positives Beispiel hoher Kohäsion  
- UML-Diagramm und Begründung  

### Don’t Repeat Yourself (DRY)
- Ein Commit angeben, bei dem duplizierter Code/duplizierte Logik aufgelöst wurde  
- Code-Beispiele (vorher/nachher), Begründung und Auswirkung  

---

## Kapitel 5: Unit Tests

### 10 Unit Tests
- Nennung von 10 Unit-Tests und Beschreibung, was getestet wird  

| Unit Test | Beschreibung | Klasse#Methode |
|-----------|--------------|----------------|
|           |              |                |

### ATRIP
- **Automatic:** [Begründung/Erläuterung, wie ‘Automatic’ realisiert wurde]  
- **Thorough:** jeweils 1 positives und negatives Beispiel; Code-Beispiel, Analyse, Begründung  
- **Professional:** jeweils 1 positives und negatives Beispiel; Code-Beispiel, Analyse, Begründung  

### Code Coverage
- Analyse und Begründung der Code Coverage im Projekt  

### Fakes und Mocks
- Analyse und Begründung des Einsatzes von 2 Fake/Mock-Objekten  
- UML-Diagramm der Klasse  

---

## Kapitel 6: Domain Driven Design

### Ubiquitous Language
- 4 Beispiele für die Ubiquitous Language: Bezeichnung, Bedeutung, kurze Begründung  

| Bezeichnung | Bedeutung | Begründung |
|-------------|----------|------------|
|             |          |            |

### Entities
- UML, Beschreibung und Begründung des Einsatzes  
- Falls keine Entity vorhanden: ausführliche Begründung, warum nicht sinnvoll  

### Value Objects
- UML, Beschreibung und Begründung des Einsatzes  
- Falls nicht vorhanden: ausführliche Begründung  

### Repositories
- UML, Beschreibung und Begründung des Einsatzes  
- Falls nicht vorhanden: ausführliche Begründung  

### Aggregates
- UML, Beschreibung und Begründung des Einsatzes  
- Falls nicht vorhanden: ausführliche Begründung  

---

## Kapitel 7: Refactoring

### Code Smells
- Jeweils 1 Code-Beispiel zu 2 Code Smells aus der Vorlesung  
- Code-Beispiel und möglichen Lösungsweg bzw. gewählten Lösungsweg beschreiben (inkl. Pseudo-Code)  

### 2 Refactorings
- Zwei unterschiedliche Refactorings aus der Vorlesung anwenden, begründen  
- UML vorher/nachher  
- Auf die Commits verweisen  

---

## Kapitel 8: Entwurfsmuster
- Zwei unterschiedliche Entwurfsmuster aus der Vorlesung (oder nach Absprache) sinnvoll einsetzen  
- Begründung und UML-Diagramm  

**Entwurfsmuster:** [Name]  
**Entwurfsmuster:** [Name]  