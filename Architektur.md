# 0. Einführung und Aufbau der Dokumentation

Diese Architekturdokumentation orientiert sich am [arc42-Template](https://arc42.org) für die Dokumentation von Softwarearchitekturen. Das Template bietet eine strukturierte und bewährte Vorgehensweise zur Beschreibung technischer Architekturen und wird in der Praxis vielfach erfolgreich eingesetzt. Ziel ist es, alle relevanten Aspekte der Architektur unserer Android-App so zu dokumentieren, dass Entwicklung, Wartung und Weiterentwicklung effizient und nachvollziehbar erfolgen können.

Im Folgenden wird ein Überblick über die einzelnen Kapitel gegeben:

 1. **Einleitung und Ziele** – Beschreibung der grundlegenden Ziele, Stakeholder und Randbedingungen der Software.
 2. **Randbedingungen** – Technische, organisatorische und gesetzliche Rahmenbedingungen.
 3. **Kontextabgrenzung** – Darstellung des Systems im Kontext seiner Umgebung (Nachbarsysteme, Benutzer, externe Schnittstellen).
 4. **Lösungsstrategie** – Beschreibung der grundsätzlichen Architekturentscheidungen.
 5. **Bausteinsicht** – Zerlegung des Systems in funktionale Bausteine mit Beschreibung ihrer Verantwortlichkeiten.
 6. **Laufzeitsicht** – Beschreibung dynamischer Aspekte des Systems (z.B. wichtige Abläufe, Interaktionen).
 7. **Verteilungssicht** – Darstellung der Verteilung von Softwarebausteinen auf Hardware/Netzwerke.
 8. **Querschnittliche Konzepte** – Beschreibung technischer und fachlicher Konzepte, die mehrere Bausteine betreffen.
 9. **Entscheidungen** – Dokumentation bedeutender Architekturentscheidungen inklusive Alternativen und Begründungen.
10. **Qualitätsanforderungen** – Definition und Bewertung der wichtigsten Qualitätsziele.
11. **Risiken und technische Schulden** – Auflistung erkannter Risiken und technischer Schulden.
12. **Glossar** – Erläuterung wichtiger Begriffe.
13. **Anhang** – Weitere Informationen, Quellen, Referenzen.

# 1. Einleitung und Ziele

In diesem Kapitel werden die wesentlichen Anforderungen und treibenden Kräfte (Stakeholder) beschrieben, die im Entwicklungsprozess der App "Mix It" berücksichtigt werden müssen.

## Über Mix It

Mix It ist ein einfaches, aber faszinierendes Spiel, in dem es darum geht, Elemente miteinander zu verbinden, um neue Elemente zu erschaffen bzw. zu entdecken. Der Spieler beginnt mit den vier grundlegenden Elementen: Feuer, Wasser, Erde und Luft. Durch kreatives Kombinieren lassen sich daraus neue Elemente generieren. Ist eine Kombination dem Spiel noch unbekannt, wird eine KI verwendet, um ein neues Element zu generieren, wodurch das Spiel theoretisch unendlich erweiterbar ist.

Spielmodi:

- **Freies Spiel**: Spieler kombinieren Elemente ohne konkretes Ziel.
- **Arcade-Modus**: Spieler müssen ein konkretes Zielwort in möglichst kurzer Zeit oder mit wenigen Zügen erreichen.

## Stakeholder

| Stakeholder | Rolle | Beschreibung |
|-------------|-------|--------------|
| Prof. Schultes | Auftraggeber/ Product Owner | Möchte eine Android-App mit KI-Funktion, die im Modul "Mobile Technologien" entwickelt wird. Die App soll Inhalte der Vorlesung aufgreifen. |
| Kurs aus dem Modul | Potenzielle Nutzer | Geben Feedback bei Präsentationen. |
| Wir (Entwicklungsteam) | Entwickler | Ziel ist es, eine unterhaltsame App zu entwickeln, dabei viel zu lernen und die Anforderungen des Professors zu erfüllen. |

## Anforderungen

Im Feinkonzept wurden folgende funktionale Anforderungen definiert:

**Must-Have:**

- Freies Spiel & Arcade-Modus
- Funktionalitäten im Spiel:
  - Mockup-Realisationen
  - Zusammenziehen mit Animation
  - Löschen aller Elemente
  - Landscape-Modus ab bestimmter Bildschirmbreite
- Erfolge
- Fortschritt zurücksetzen
- Fortschritt in Datenbank speichern

**Nice-to-Have:**

- Einstellungen:
- Mehrere Sprachen
  - Farbschema
  - Schriftgröße
- Verschiedene Erfolgsstufen
- Weitere Spielmodi:
  - Themen (z. B. Star Wars)
  - Daily Challenges
- Services: z. B. "Heutiges Wort ist ..."
  - Push-Benachrichtigungen

**Integration von Vorlesungsinhalten:**

| Thema | Umsetzung |
|-------|-----------|
| 02 Layouts | in allen Screens |
| 03 Logging | in allen Komponenten |
| 04 Activities | in der gesamten App |
| 05 Listen | Anzeige freigeschalteter Elemente, Erfolge |
| 06 Fragments | für Elementliste mit Suche, Canvas, etc. |
| 07 Server-Anbindung I | Anbindung an OpenAI |
| 08 Nebenläufigkeit I | für alle Serveranfragen |
| 09 Material Design I | Anwendung von Themes und UI-Komponenten |
| 10 Unit Tests | für Datenhaltung und Business-Logik |
| 11 Services | Push-Benachrichtigungen für Daily Challenges |
| 13 Berechtigungskonzept | Nutzung für Benachrichtigungen |
| 14 Material Design II | Animationen bei Element-Fusion |

# 2. Randbedingungen

In diesem Kapitel werden die organisatorischen und technischen Rahmenbedingungen sowie verbindliche Konventionen beschrieben, die den Entwurfs- und Entwicklungsprozess beeinflussen oder einschränken.

## 2.1 Organisatorische Randbedingungen

### Teamstruktur und Projektorganisation

- Die App wird im Rahmen des Moduls "Mobile Technologien" in einem studentischen Team von 4-5 Personen entwickelt.
- Jedes Team erstellt eine eigene native Android-App in Java.
- Die Anwendung soll fachlich sinnvoll, in sich abgeschlossen und keine reine technische Demo sein.
- Die Integration von Inhalten der Lehrveranstaltung ist explizit gefordert und beeinflusst die Bewertung.

### Projektziele und Themenstellung

- Oberthema für alle Teams: "Künstliche Intelligenz (KI)".
- Jede App soll eine sinnvolle KI-Komponente enthalten.
- Die Einarbeitung in technische Details der gewählten KI-Anbindung ist Teil der Aufgabe.

### Zeitliche Vorgaben und Meilensteine

| Termin | Aktivität |
|--------|-----------|
| 21\. Mai | Zugang zu git.thm.de |
| 4\. Juni | Teambildung |
| 11\. Juni | Kickoff: Grobkonzept |
| 18\. Juni | Kickoff: Feinkonzept |
| 9\. Juli | 1\. Zwischenpräsentation |
| 1\. September | 2\. Zwischenpräsentation |
| 10\. September | Abschlusspräsentation |

### Bewertungskriterien

| Gewicht | Aspekt |
|---------|--------|
| 10% | Zwischenpräsentationen |
| 15% | Fachlichkeit / Idee / sinnvolle KI-Anbindung |
| 10% | Design / UI / Usability |
| 20% | Technische Umsetzung / Robustheit |
| 20% | Berücksichtigung von Vorlesungsinhalten |
| 5% | Verständliche Darstellung der verwendeten KI im Abschlussvortrag |

### Weitere Vorgaben

- Aktive Nutzung von Git (→ https://git.thm.de) mit regelmäßigen Pushes.
- Jeder Entwickler verwendet einen eigenen Git-Account für Commits. [^1]

## 2.2 Technische Randbedingungen

### Zielplattform und Sprache

- **Plattform:** Android
- **Programmiersprache:** Java
- **Java-Kompatibilität:**
  - `sourceCompatibility = JavaVersion.VERSION_11`
  - `targetCompatibility = JavaVersion.VERSION_11`
- **Android SDK:**
  - `minSdk = 24`
  - `targetSdk = 36`

### Externe Dienste

- Anbindung an eine KI ist verpflichtend, bevorzugt:
  - Google ML Kit
  - OpenAI API (ggf. über die vom Dozenten bereitgestellte Variante)

## 2.3 Konventionen

Alle verwendeten Konventionen sind im separaten Dokument unter [home/conventions](home/conventions) dokumentiert.

# 3. Kontextabgrenzung

Die Kontextabgrenzung stellt das System "Mix It" im Zusammenhang mit seinen externen Schnittstellen, Benutzern und Nachbarsystemen dar. Ziel dieses Kapitels ist es, die Kommunikationsbeziehungen des Systems mit seiner Umwelt transparent zu machen.

## 3.1 Kontextdiagramm

Nachfolgend wird ein konzeptionelles Kontextdiagramm skizziert. Dieses wird im späteren Verlauf als grafische Darstellung ergänzt.

**Systemkontext:**

| Beteiligtes System | Beschreibung |
|--------------------|--------------|
| **Nutzer** | Person, die Funktionen über die App in Anspruch nimmt. |
| **Mix It-App** | Android-Anwendung, die Elementkombinationen entgegennimmt, bekannte Kombinationen verarbeitet und bei unbekannten Kombinationen die OpenAI API nutzt. |
| **OpenAI API** | Externer Dienst zur Generierung neuer Elemente basierend auf textbasierten Anfragen. |

## 3.2 Beschreibung der Schnittstellen

- **Nutzer ←→ Mix It-App:**
  - Touch-Interface zur Auswahl und Kombination von Elementen.
  - Anzeige neu entdeckter Elemente und Fortschritte.
- **Mix It-App ←→ OpenAI API:**
  - HTTP-Anfragen an ein Sprachmodell (z. B. GPT) mit Informationen über nicht definierte Kombinationen.
  - Antwort enthält ein generiertes neues Element mit Name, Beschreibung und ggf. Symbol.

## 3.3 Abgrenzung

Die App ist ein in sich geschlossenes Client-System ohne persistente externe Anbindung außer zur OpenAI API. Sie kommuniziert ausschließlich:

- mit dem Nutzer über die grafische Benutzeroberfläche,
- mit der OpenAI API über das Internet.

Persistenz und Nutzererkennung erfolgen lokal auf dem Gerät.

# 4. Lösungsstrategie

Für die Entwicklung einer geeigneten Architektur wurde ein Top-Down-Ansatz gewählt. Die Entwicklung erfolgt schrittweise von der konzeptionellen Spielidee hin zu konkreten Architekturbausteinen und deren technischer Umsetzung.

## 4.1 Spielprinzip und Technologiewahl

Zunächst wurde das Spielprinzip festgelegt, einschließlich der geplanten Spielmodi. Der Technologiestack ist durch die organisatorischen Randbedingungen bereits größtenteils vorgegeben.

![grobkonzept.png](uploads/17b2a6e003e403f11f4163c556b9ea03/grobkonzept.png)Abbildung 1: Überblick über Technologien und Spielmodi

> ⚑ **Milestone 1:** Grobkonzept wird vorgestellt

## 4.2 Feature-Ableitung und Mockup-Erstellung

Auf Basis des Spielprinzips wurden zentrale Features abgeleitet. Parallel entstanden Mockups aller App-Seiten, um eine erste Vorstellung der Benutzeroberfläche zu erhalten. Der Designprozess ist iterativ und wird kontinuierlich weiterentwickelt.

![mocks.svg](uploads/895ca49b9425511d4b7023495ce807c4/mocks.svg)Abbildung 2: Mockups

Das "Hauptmenü" ist der Einstiegspunkt in die App und von dort aus können alle Unterseiten aufgerufen werden Von den Unterseiten gelangt man immer wieder zurück zum Hauptmenü.

Die Hauptfunktionalität der App kann unter dem Punkt "Freies Spiel" oder "Arcade" erreicht werden. Beide Knöpfe führen in eine sehr ähnliche Spielansicht. Der Arcademodus unterscheidet sich lediglich durch einen angepassten Header, der zusätzliche Informationen wie Zielwort, vergangene Zeit und Anzahl der Züge enthält. Der FAB in der unteren linken Ecke öffnet die Elementliste, die vom unteren (oder rechten) Rand eingeblendet wird. In der Elementliste sind alle bereits freigeschalteten Elemente sichtbar. Diese können über die Suchzeile gesucht und durch Klicken dem Spielfeld (Canvas) hinzugefügt werden. Zusätzlich befindet sich in der linken Ecke ein Besen zum Leeren des Spielfelds. Diese Ansicht ist ebenfalls im Querformat verfügbar.

Nach erfolgreichem Finden des Zielwortes im Arcademodus erscheint die "Arcade Gewonnen"-Ansicht. Hier erhält der Spieler eine Zusammenfassung des Spiels und kann ein neues Spiel starten oder zum Hauptmenü zurückkehren.

Weitere Ansichten umfassen:

- **Erfolge:** Darstellung des Spielfortschritts in einer scrollbaren Liste mit Titel, Beschreibung und ggf. Fortschrittsanzeige.
- **Einstellungen:** Anpassung wichtiger Optionen und Möglichkeit zum Zurücksetzen des Spielfortschritts (mit Bestätigungsdialog).

## 4.3 Feature-Priorisierung und Machbarkeitsstudie

Die identifizierten Features wurden in Must-Haves und Nice-to-Haves kategorisiert (siehe Kapitel 1). Zusätzlich wurde ein erster Prompt erstellt und das Spielprinzip anhand von Beispielkombinationen getestet (z. B. „Schokokuchen“).

> ⚑ **Milestone 2:** Feinkonzept wird vorgestellt

## 4.4 Navigation und Komponentenplanung

Die Mockups wurden analysiert, um daraus relevante Activities und Fragments abzuleiten. Die Navigation zwischen diesen Komponenten wurde definiert. Zusätzlich wurden UI-Komponenten und Schlüsselfeatures spezifiziert. Erste Komponententests validierten die Ergebnisse. Abschließend wurden die benötigten Layouts bestimmt.

![activities.svg](uploads/7f763a4859e3e1532a0bc6fa4474e476/activities.svg)Abbildung 3: Mockups mit Activities und Fragments

Die Mockups lassen sich fünf Activities zuordnen. Der Arcade- und Freispielmodus teilen sich eine Activity, da beide ähnliche Funktionalität erfordern.

Zusätzlich wurden drei Fragments identifiziert. Diese kommen sowohl in der Hoch- als auch Querformatansicht zum Einsatz.

Kommentare in grauer Schrift ordnen den Mockups zugehörige Layoutdateien zu. Mit Pfeilen markierte Annotationen beschreiben zentrale Komponenten innerhalb der Layouts.

## 4.5 Schichtendiagramm

Basierend auf den vorangegangenen Analysen wurde ein Schichtendiagramm erstellt, welches sich an den Empfehlungen der offiziellen Android-Dokumentation orientiert.

![image.png](uploads/358139fe12467134701edc27540959ce/image.png)Abbildung 4: Schichtendiagramm

Die App-Architektur gliedert sich in drei Hauptsichten:

- **UI-Schicht**
- **Domänenschicht**
- **Datenschicht**

Jede Schicht ist zusätzlich noch in weitere unterschichten Unterteilt

### 4.5.1 UI Layer

Die UI-Schicht ist für die Darstellung der Benutzeroberfläche zuständig. Sie reagiert auf Änderungen der zugrunde liegenden Daten und aktualisiert entsprechend die Anzeige. Diese Schicht besteht aus zwei Hauptbestandteilen:

- UI-Elemente: Diese Komponenten, realisiert als klassische Views, sind verantwortlich für das Rendern der Daten auf dem Bildschirm.
- State Holder: Hierbei handelt es sich um Klassen wie ViewModels, die den Zustand verwalten, Daten bereitstellen und die Logik zur Steuerung der UI enthalten. [^4]

### 4.5.2 Domain Layer (optional)

Die Domänenschicht enthält die zentrale Spiellogik der App. Insbesondere wiederverwendbare Logik, die in mehreren ViewModels gebraucht wird, ist hier aufgehoben. Die Hauptbestandteile dieser Schicht sind sogenannte UseCases oder Utility-Klassen, die jeweils eine klar abgegrenzte Funktionalität implementieren. [^5]

### 4.5.3 Data Layer

Die Datenschicht ist für das Erstellen, Speichern und Verändern von Daten verantwortlich. Ein zentrales Element sind hier die Repositories, die typischerweise folgende Aufgaben übernehmen:

- Bereitstellung einer einheitlichen Schnittstelle zwischen Datenquellen (z. B. Datenbank, Netzwerk) und App-Logik
- Verwaltung und zentrale Koordination von Datenänderungen
- Abstraktion der zugrundeliegenden Datenzugriffe

Jedes Repository kann eine oder mehrere Data Sources einbinden. Für jede externe oder interne Datenquelle existiert eine eigene Klasse, beispielsweise für Netzwerkzugriffe oder lokale Speicherung in einer Datenbank. [^6]

### 4.5.4 Vorteile der Schichtenarchitekur

#### Klar definierte Grenzen und Verantwortlichkeiten

- Module geben nur notwendige Informationen preis.
- Jede Komponente ist isoliert testbar.
- Abhängigkeiten bestehen nur zu direkt darunterliegenden Schichten.

#### Single Source of Truth

- Daten sind eindeutig zugeordnet.
- Nur die zuständige Instanz darf Daten verändern.
- Externe Änderungen erfolgen über klar definierte Schnittstellen.

#### Unidirektionaler Datenfluss

- Daten fließen von oben nach unten.
- Änderungs-Events wandern in entgegengesetzter Richtung. [^2] [^3]

#### Einfaches Verwalten von Abhängigkeiten

- **Dependency Injection:** Klassen deklarieren Abhängigkeiten, erzeugen sie aber nicht selbst. Andere Komponenten liefern diese bei Bedarf.

## 4.6 Infrastruktur und Projektorganisation

Vor der technischen Umsetzung wird die Projektinfrastruktur vorbereitet:

- **Repository:** Versionsverwaltung über die Infrastruktur der THM mithilfe von Git
- **Planung:** GitHub Issues & Kanban-Board mithilfe eines GitHub Projects, GitLab und GitHub sind unidirektional miteinander verknüpft.
- **Tests:** CI/CT mit GitLab Pipelines
- **Konzeption:** Erstellung von Modellen und Mockups mit Excalidraw
- **Kommunikation:** Discord-Server mit GitLab-Integration
- **Dokumentation:** JavaDoc und GitLab Wiki

## 4.7 Umsetzung der Kernfunktionalität

Beginn der Implementierung zentraler Spielfunktionen: Kombination von Elementen, Anzeige und Nutzung von Prompts.

> ⚑ **Milestone 3:** Erste Zwischenpräsentation

# 5. Bausteinsicht

![layers.svg](uploads/867b66d3d7ae83bf3f51eddec793c4ad/layers.svg)Abbildung 5: Klassen aufgeteilt auf die verschiedenen Schichten

Die folgende Abbildung zeigt alle Wichtigen Klassen und ihre Abhängigkeiten. Ausgenommen sind Model Klassen, da diese als Datenaustauschobjekt von so ziemlich jeder Klasse einer Domäne benötigt werden.

![dependency.svg](uploads/10c85ecd5154b94989aee5de03239585/dependency.svg)Abbildung 6: Abhängigkeiten der Klassen untereinander

| Klasse | Funktion | Dependencies |
|--------|----------|--------------|
| MainActivity | Haupteinstiegspunkt in die App, Navigation in alle weiteren Activities | GameActivity, AchievementActivty, SettingActivity |
| GameActivity | Spielansicht, beinhaltet Plaground mit Itemliste. Wenn die Spielansicht im Arcademodus gestartet wird, enthält die Ansicht ebenfalls Zielwort und Spielstatistiken | GameViewModel, ArcadeVictoryActivity, PlaygroundFragment, ElementListFragment, ArcadeFragment |
| ArcadeVictoryActivity | Gewinneransicht; wird aufgerufen, sobalt ein Arcadespiel erfolgreich abgeschlossen wurde |  |
| AchievementActivity | Ansicht über alle abgeschlossenen, begonnen und offenen Erfolge | AchievementViewModel |
| SettingsActivity | Ansicht mit Appeinstellungen und der Möglichkeit, den Spielfortschritt zurückzusetzen | ResetProgressDialogFragment |
| PlaygroundFragment | Spielfeld auf dem beliebig viele ElementChips frei bewegt werden können. Enthält UI-Logik für das Spielfeld | GameViewModel, ElementDiffCallback |
| ElementListFragment | Filterbare Liste mit allen freigeschalteten Elementen. Enthält UI-Logik für die ElementListe | GameViewModel |
| ArcadeStatsFragment | Enthält Zielwort, Spielzeit und Anzahl Züge. Wird nur angezeigt, wenn die Spielansicht im Arcademodus gestartet wurde | GameViewModel |
| ResetProgressDialogFragment | Popup to confirm reset of the game progress |  |
| GameViewModel | Enthält UI-State und State-Logik, kommuniziert mit Domain und Datenschicht. | CombinationUseCase, ElementRepository |
| AchievementsViewModel | Update, lade und speichere Erfolge | StatisticRepository, AchievementRepository |
| CombinationUseCase | Logik für das Kombinieren von zwei Elementen (Siehe Kapitel 6 für Details) | ElementRepository, CombinationRepository |
| GameStateUseCase | Logik für das Speichern des Spielstandes, sowie das aktualisieren wichtiger Metriken für Erfolge | ElementRepository, CombinationRepository, GameStateRepository, StatisticRepository |
| ElementRepository | Datenzugriffslogik für Elemente; Verwaltet lokal gespeicherte Elemente, sowie Zugriffe auf die ElementRemoteDateSource, sollten die Elemente nicht lokal gespeichert sein | ElementRemoteDataSource, ElementLocalDataSource |
| CombinationRepository | Datenzugriffslogik für Kombinationen | CombinationLocalDataSource |
| GameStateRepository | Datenzugriffslogik für Spielstände (Arcade und Endloss) | GameStateDataSource |
| StatisticRepository | Datenzugriffslogik für Statistiken (Spielzeit, Anzahl Züge, gefundene Begriffe, etc.) | StatisitcDataSource |
| AchievementRepository | Datenzugriffslogik für Erfolge | AchievementDataSource |

# 6. Laufzeitsicht

## 6.1 Kombination von zwei Elementen

Sobalt zwei Elemente auf dem Playground zusammengeschoben werden, wird via dem `GameViewModel` der zentrale UseCase der App aufgerufen, der `CombinationUseCase`.

![sequence.svg](uploads/ffb99d891429afe79e87e2d4a47efe06/sequence.svg)Abbildung 7: Sequenzdiagramm Elemente kombinieren

1. Mithilfe des `CombinationRepository` wird überprüft, ob die Kombination bereits existiert.
   - 1.1 Dafür fragt das `CombinationRepository` die lokale Datenbank über das `CombinationDao` ab.
   - 1.2 Das `CombinationRepository` gibt entweder die exisiterende Kombination zurück, oder erstellt eine neue Kombination aus den Edukten ohne ein Produkt.
2. Wenn die Kombination bereits exisitert, wird mithilfe des `ElementRepositoriy` das entsprechende Produkt über die outputId gefunden.
   - 2.1 Das `ElementRepository` fragt die lokale Datenbank über das `ElementDao` ab und gibt das gefundene Element zurück.
3. Exisitert die Kombination hingegen nicht, wird mithilfe des `ElementRepository` ein neues Element angefragt.
   - 3.1 Das `ElementRepository` fragt die `ElementRemoteDateSource` nach einem neuen Element, basierend auf den beiden Edukten.
   - 3.2 Aus der Anfrage wird ein neues Element erstelt und zurückgegeben
4. Der Name des neuen Elements wird mithilfe des `ElementRepository` in der Datenbank nachgeschlagen, um zu prüfen, ob es dieses Element bereits gibt. (Weil es beispielweise schon durch eine andere Kombination erschaffen wurde.)
   - 4.1 Ist ein Element mit dem Namen bereits bekannt, wird mit dem bereits exisiterenden Element weitergearbeitet. (Damit Elemente mit dem gleichen Namen auch immer das gleiche Emoji haben.)
   - 4.2 Wenn das Element nicht exisitert wird es in der lokalen Datenbank über `ElementRepository` und `ElementDao` gespeichert.
5. Die neue Kombination wird mithilfe des `CombinationRepository` gespeichert
   - 5.1 Das `CombinationRepository` persistiert die Kombination über das `CombinationDao`

# 7. Glossar

| Begriff | Erklärung |
|---------|-----------|
| Element | Ein bereits freigeschalteter Begriff im Spiel, klassischerweise wird mit dem vier Elementen (Feuer, Wasser, Erde, Luft) begonnen |
| Combination / Kombination | Die Verbindung/ Mischung zweier Elemente (die Reihenfolge spielt hierbei keine Rolle). Aus einer Verbindung entsteht immer genau ein Element. Da die Verbindungen durch KI geniert werden, sind diese im Vorhinein nicht deterministisch bestimmbar |
| Freies Spiel | Spielmodus ohne festes Ziel. Der Spieler bekommt weder Spielzeit noch Züge angezeigt und muss ebenfalls kein GoalWord erreichen |
| Arcade | Spielmodus bei dem ein vorher geniertes GoalWord so schnell und mit so wenig Zügen wie möglich gefunden werden muss |
| Playground | Die Spielflache auf die Elemente frei plaziert und kombiniert werden können |
| GoalWord | Ein generiertes Element welches im Arcademodus gefunden werden muss. Tatsächlich handelt es sich um eine Liste von ähnlichen Begriffen, um das gewinnen etwas zu vereinfachen |
| GameState | Umfasst plazierte Elemente auf dem Playground, Spielzeit, Anzahl der Züge und ggf. das GoalWord |
| Statistic | Sammlung roher Spieldaten über alle Spiele hinweg. Umfasst Daten wie Spielzeit, Anzahl kombinierter Elemente, Längstes gefundenes Element, etc. |
| Achievement/ Erfolg | Konkretes Spiel welches ein Spieler erreichen kann. Ein Achievement muss immer auf Werte der Statistics aufbauen |
| Binary Achievement | Erfolgstyp bei dem eine einzelnes Event erreicht werden muss (z.B. Finde das Element "Schokokuchen") |
| Progress Achievement | Erfolgstyp bei dem eine gewisse Anzahl an Events benötigt wird, die dann durch eine Progressbar dargestellt werden (z.B. Spiele 5 Stunden, Finde 10 neue Elemente) |
| ElementChip | Containertyp für ein Element. Ein ElementChip symbolisiert ein konkretes Element auf dem Playground und erweitert dieses um Koordinaten (x, y) und eine eindeutige sequenzielle ID |

# 8. Anhang

Weitere Informationen, Quellen, Referenzen.

## 8.1 Quellen und Referenzen

[^1]: [Klein, aber fein – und mit KI: Projekt „Teil Schultes“ im Sommersemester 2025 von „Mobile Technologien“](https://moodle.thm.de/pluginfile.php/1218398/mod_resource/content/0/2025-SS-StP-MT-Projektkonzept.pdf)

[^4]: [UI Layer](https://developer.android.com/topic/architecture/ui-layer)

[^5]: [Domain Layer](https://developer.android.com/topic/architecture/domain-layer)

[^6]: [Data Layer](https://developer.android.com/topic/architecture/data-layer)

[^2]: [Guide to app architecture](https://developer.android.com/topic/architecture)

[^3]: [Recommendations for Android architecture](https://developer.android.com/topic/architecture/recommendations)
