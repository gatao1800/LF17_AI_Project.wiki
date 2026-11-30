# Vergleich der Modellierungssprachen
## Evaluationsrahmen & Vergleich textbasierter Modellierungssprachen

Dieses Dokument definiert einen fundierten architektonischen Evaluationsrahmen für Diagrams-as-Code- und Models-as-Code-Werkzeuge und wendet diesen systematisch auf PlantUML, TextUML, Mermaid, Umple, Structurizr, yUML und D2 an.

## Teil 1: Methodische Begründung der Bewertungsmaßstäbe
Die Auswahl eines textbasierten Modellierungswerkzeugs scheitert in der Praxis häufig daran, dass lediglich die visuelle Ästhetik der generierten Bilder verglichen wird. Um Fehlentscheidungen bei der Einführung in Softwareprojekten zu vermeiden, müssen die Werkzeuge entlang von fünf orthogonalen Dimensionen bewertet werden, die den gesamten Lebenszyklus eines Modells abdecken:

| Nr. | Bewertungsmaßstab | Kernfrage der Evaluation | Architektonische & Organisatorische Begründung | Risiko bei Nichtbeachtung |
| :-: | :---------------- | :----------------------- | :--------------------------------------------- | :------------------------ |
| 1 | Primärer Fokus & Modellierungsumfang | Auf welcher Abstraktionsebene und für welche Domäne arbeitet das Tool? | Jede Sprache wurde für ein spezifisches Problem entworfen (z.B. Code-Struktur vs. Systemlandschaft). Nur wenn die Ausdrucksstärke der Sprache zur Abstraktionsebene passt, lassen sich Sachverhalte präzise abbilden. | Zweckentfremdung: Teams versuchen, komplexe C4-Architekturen in Sequenz-Tools zu pressen oder feingranulare UML-Klassen in einfachen Flowchart-Tools nachzubauen. |
| 2 | Syntax-Stil & Lernkurve | Wie hoch ist die kognitive Last beim Schreiben, Lesen und Reviewen? | Der Hauptvorteil von Text-Modellen ist die Versionierbarkeit in Git (Pull-Request-Reviews, Diffs, Merges). Die Syntax muss so intuitiv und deklarativ sein, dass Entwickler sie im Alltag ohne ständiges Nachschlagen nutzen. | Veraltete Dokumentation: Ist die Syntax zu kryptisch oder überladen, wird das Modell nach der Initialerstellung nicht mehr gepflegt (Documentation Rot). |
| 3 | Architektur-Ansatz: Bild-Zeichner vs. Echtes Modell | Verwaltet das Tool ein semantisches Datenmodell oder nur Zeichenanweisungen? | Dies ist die tiefgreifendste technische Unterscheidung: Bild-Zeichner generieren isolierte Grafiken ohne Wissen über Zusammenhänge. Echte Modelle halten einen zentralen, validierbaren Graphen (Metamodell) im Speicher, aus dem widerspruchsfreie Sichten oder Code abgeleitet werden. | Inkonsistenz & Redundanz: Änderungen an einer Systemkomponente müssen manuell in zehn verschiedenen Diagramm-Dateien nachgezogen werden, was zwangsläufig zu Widersprüchen führt. |
| 4 | Rendering, Layout-Engine & Optik | Wie intelligent werden komplexe Graphen automatisch angeordnet? | Bei textbasierter Modellierung gibt der Autor die manuelle Pixel-Positionierung ab. Die Qualität des Layout-Algorithmus entscheidet darüber, ob ein Diagramm auch bei 30+ Knoten noch lesbar bleibt oder im   Linien-Chaos versinkt. | Layout-Hacks: Entwickler verbringen mehr Zeit damit, unsichtbare Hilfslinien einzufügen, um das Layout auszutricksen, als fachliche Inhalte zu modellieren. |
| 5 | Ökosystem, Integration & Betrieb | Wie reibungslos fügt sich das Tool in bestehende IDEs, Wikis und CI/CD-Pipelines ein? | Ein Modell entfaltet seinen Wert erst dort, wo das Team arbeitet (GitHub, GitLab, Confluence, VS Code). Zudem bestimmt der technische Unterbau (z. B. Java/Graphviz vs. reinem Browser-JS vs. Go-Binary) die Wartungskosten in Build-Pipelines. | Schatten-IT & Build-Brüche: Werkzeuge, die schwere Server-Infrastrukturen oder komplexe lokale Abhängigkeiten erfordern, werden im Entwickleralltag umgangen. |

### 1. Primärer Fokus & Modellierungsumfang

| Sprache | Primärer Fokus | Unterstützte Diagramm- & Modelltypen | Klare Abgrenzung (Nicht-Ziele) |
| :------ | :------------- | :----------------------------------- | :----------------------------- |
| PlantUML | Universeller Diagramm-Generator mit Schwerpunkt auf klassischer UML | Fast alle UML-Typen (Sequenz, Klasse, Aktivität, Zustand, Komponente, Use-Case, Deployment) sowie C4, ArchiMate, Gantt, ER und Wireframes via Makro-Bibliotheken. | Kein semantisches Metamodell; keine Code-Generierung aus dem Diagramm-Quelltext. |
| TextUML | Formale, standardkonforme UML-Modellierung (MDA) | Strukturmodelle (Pakete, Klassen, Schnittstellen, Assoziationen, Generalisierung) und Verhaltensmodelle (State Machines) strikt nach OMG-UML-Spezifikation. | Ungeeignet für freie Architektur-Skizzen, C4-Diagramme oder nicht-UML-konforme Visualisierungen. |
| Mermaid | Schnelle technische Dokumentation direkt in Markdown-Dokumenten | Flussdiagramme, Sequenz-, Klassen-, Zustands- und ER-Diagramme, Git-Graphen, Gantt-Charts, User Journeys, einfache C4-Sichten. | Eingeschränkte UML-Tiefe (es fehlen z. B. Assoziationsklassen, komplexe Rollen-Semantik oder feingranulare Multiplizitäten). |
| Umple | Model-Driven Engineering (MDE) & direkte Code-Generierung | Objektorientierte Klassenmodelle (Assoziationen, Kompositionen, Rollen, Multiplizitäten) und tief verschachtelte Zustandsautomaten (State Machines). | Kein allgemeines Visualisierungswerkzeug für Netzwerke, Cloud-Infrastruktur oder Management-Charts. |
| Structurizr | Softwarearchitektur strikt nach dem C4-Modell | System Context, Container, Component, Deployment-Nodes, Dynamic Diagrams (Interaktionen) und unternehmensweite Systemlandschaften. | Ungeeignet für feingranulare Klassenstrukturen, Datenbank-Schemas oder Algorithmus-Abläufe. |
| yUML | Minimalistische Ad-hoc-Skizzen für den schnellen Austausch | Einfache Klassendiagramme, Use-Case-Diagramme und rudimentäre Aktivitätsdiagramme. | Keine Sequenzdiagramme, keine komplexen Architekturen, keine Container-Verschachtelungen. |
| D2 | Moderne, deklarative System- und Architekturvisualisierung | Universelle Blockdiagramme, verschachtelte Container, Sequenzdiagramme, ER-Tabellen, Code-Blöcke und Netzwerktopologien. | Erzwingt keine formale Methodik (wie UML oder C4); rein strukturell-visuelle Beschreibung. |

### 2. Syntax-Stil & Lernkurve

| Sprache | Syntax-Stil & Sprachdesign | Lernkurve | Stärken & Schwächen in der täglichen Handhabung |
| :------ | :------------------------- | :-------- | :---------------------------------------------- |
| PlantUML | Imperativ/deklarativ gemischt; nutzt ASCII-Art-Pfeile (`-->`, `*--`) und Schlüsselwörter. | Mittel | |
| TextUML | Programmiersprachen-ähnliche DSL, stark angelehnt an die textuelle UML-Notation. | Steil | Stärke: Exakte, eindeutige Abbildung von UML-Semantik. <br> Schwäche: Hoher Schreibaufwand (Boilerplate); erfordert tiefes Wissen über das UML-Metamodell. |
| Mermaid | Deklarativ, stark auf lesbaren Klartext und Markdown-Ästhetik optimiert. | Flach | Stärke: Extrem schneller Einstieg; hervorragende Lesbarkeit im Rohzustand. Schwäche: Bei großen Diagrammen wird die flache Syntax unübersichtlich. |
| Umple | Hybride Syntax aus Java/C++/PHP und deklarativen UML-Schlüsselwörtern (class, isA, association). | Mittel bis Steil | Stärke: Entwickler können Code und Modell nahtlos in einer Datei mischen. <br> Schwäche: Für reine Architekten ohne Programmierfokus zu code-lastig. |
| Structurizr | Strukturierte, hierarchische DSL mit klarer Trennung zwischen Modell-Definition und Sichten (Views). | Flach bis Mittel | Stärke: Sehr sauber, logisch und Git-freundlich; minimale Redundanz. <br> Schwäche: Striktes Korsett des C4-Modells lässt wenig Raum für freie Formen. |
| yUML | Extrem kompakte, einzeilige Notation (z. B. [Kunde]1-0..*[Bestellung]). | Sehr flach | Stärke: In Sekunden erlernbar; ideal für schnelle Einweg-Skizzen in Tickets oder Wikis. <br> Schwäche: Bei mehr als 10 Elementen kaum noch wartbar oder lesbar. |
| D2 | Moderne, baumartige Konfigurationssyntax mit verschachtelten Blöcken ({}) und Punkt-Notation. | Flach | Stärke: Sehr konsistent, sauber strukturiert und leicht zu refaktorieren. <br> Schwäche: Noch vergleichsweise jung, daher weniger Best-Practice-Beispiele im Netz als bei PlantUML. |

### 3. Architektur-Ansatz: Bild-Zeichner vs. Echtes Modell

| Sprache | Kategorie | Technischer Unterbau & Datenmodell | Konsequenzen für Wartbarkeit & Konsistenz |
| :------ | :-------- | :--------------------------------- | :---------------------------------------- |
| PlantUML | Bild-Zeichner | Text-Parser übersetzt Zeilen direkt in Layout-Anweisungen für die Rendering-Engine. | Jede `.puml`-Datei ist isoliert. Ein System, das in 5 Diagrammen vorkommt, muss 5-mal definiert und gepflegt werden. |
| TextUML | Echtes Modell | Basiert auf dem Eclipse Modeling Framework (EMF) und dem offiziellen UML2-Metamodell. | Single Source of Truth: Das Textfile ist ein validierbares Modell. Fehlerhafte UML-Beziehungen werden vom Compiler abgewiesen. |
| Mermaid | Bild-Zeichner | JavaScript-Parser erzeugt pro Code-Block einen isolierten SVG-DOM-Baum im Browser. | Rein visuelle Projektion ohne semantisches Gedächtnis über Diagrammgrenzen hinweg. |
| Umple | Echtes Modell | Eigener Compiler mit vollständigem objektorientiertem Metamodell (inkl. referenzieller Integrität). | Höchste Konsistenz: Aus dem Modell wird direkt ausführbarer Code (Java, C++, PHP, Ruby) generiert; Diagramme sind bloße Nebenprodukte. |
| Structurizr | Echtes Modell | Erzeugt einen zentralen Architektur-Graphen (JSON-Workspace), aus dem beliebige C4-Views projiziert werden. | Ideal für Architektur: Elemente und Beziehungen werden einmal definiert. Änderungen aktualisieren automatisch alle abgeleiteten Diagramme. |
| yUML | Bild-Zeichner | Stateless URL-Parser, der Zeichenketten direkt in Raster-/Vektorgrafiken umwandelt. | Keinerlei Modell-Persistenz oder Wiederverwendbarkeit von Elementen. |
| D2 | Bild-Zeichner (strukturiert) | Erzeugt einen internen Objekt-Graphen mit hierarchischen Scopes, jedoch ohne fachliche Domänen-Semantik. | Besser strukturiert als klassische Bild-Zeichner (unterstützt Imports/Komposition), bleibt aber ein reines Visualisierungswerkzeug. |

### 4. Rendering, Layout-Engine & Optik

| Sprache | Verwendete Layout-Engine(s) | Visuelle Qualität & Standard-Optik | Umgang mit Komplexität & Layout-Kontrolle |
| :------ | :-------------------------- | :--------------------------------- | :---------------------------------------- |
| PlantUML | Primär Graphviz (DOT); experimentell Smetana (Java-Port) und ELK. | Funktional, klassisch ("Retro-UML"); durch Themes und skinparam stark anpassbar. | Bei großen Graphen neigt DOT zu unübersichtlichen Linienkreuzungen; oft sind manuelle Richtungs-Hints (-down->) nötig. |
| TextUML | Eclipse-interne Layout-Algorithmen (z. B. GEF / Papyrus-Integration). | Traditionelle, nüchterne CASE-Tool-Optik. | Fokus liegt auf Korrektheit, nicht auf Ästhetik; komplexe Layouts erfordern oft manuelle Nachbearbeitung in Eclipse. |
| Mermaid | Primär Dagre; zunehmend ELK (Eclipse Layout Kernel) für komplexe Graphen. | Modern, flach, sauber; fügt sich nativ in Web-Oberflächen und   Dark-Modes ein. | Gute Ergebnisse bei kleinen bis mittleren Diagrammen; bei sehr großen Flussdiagrammen stößt Dagre an Grenzen. |
| Umple | Delegiert das Rendering an Graphviz oder generiert PlantUML-Code als Zwischenschritt. | Entspricht der klassischen Graphviz/PlantUML-Optik; schlicht und technisch. | Das Layout ist sekundär, da der Fokus auf der Code-Generierung liegt. |
| Structurizr | Clientseitige Web-Engine (Structurizr UI / Diagrams.js) sowie Export nach PlantUML/Mermaid/D2. | Sehr professionell, aufgeräumt, interaktiv (Zoom, Filter, Tooltips, Animationen bei Dynamic Views). | Bietet automatisches Layout sowie die Möglichkeit, Positionen im Browser manuell zu feinjustieren und im JSON zu speichern. |
| yUML | Proprientäre, einfache Backend-Engine. | Charakteristischer "Handgezeichnet"-Look (Sketch-Style) oder schlichte Boxen. | Kaum Einflussmöglichkeiten auf das Layout; bei wachsender Elementzahl schnell unübersichtlich. |
| D2 | Dagre, ELK und die proprietäre TALA-Engine (speziell für Softwarearchitekturen). | Herausragend: Moderne Typografie, exzellentes Kanten-Routing,   unterstützt Markdown, Code-Snippets und Icons in Knoten. | Minimiert Linien-Überlappungen vorbildlich; TALA liefert auch bei tief verschachtelten Systemlandschaften erstklassige Ergebnisse. |

### 5. Ökosystem, Integration & Betrieb

| Sprache | Wichtigste Integrationen (IDEs, Wikis, Plattformen) | Technische Laufzeit & Betrieb | CI/CD-Eignung & Infrastruktur-Aufwand |
| :------ | :-------------------------------------------------- | :---------------------------- | :------------------------------------ |
| PlantUML | De-facto-Standard: Confluence, Jira, GitLab, VS Code, IntelliJ, AsciiDoc, Sphinx. | Benötigt Java (JVM) und Graphviz lokal oder einen zentralen PlantUML-Server. | Hoch, aber schwergewichtig: Docker-Container oder JVM-Installation in der Build-Pipeline erforderlich. |
| TextUML | Stark an die Eclipse IDE gebunden (CLI-Compiler verfügbar). | Benötigt Java und das Eclipse-Plugin-Ökosystem. | Mittel: Integration in Maven/Gradle-Builds möglich, aber im modernen Cloud-Umfeld unüblich. |
| Mermaid | Nativ in GitHub, GitLab, Notion, Obsidian, Azure DevOps, VS Code. | Reines JavaScript (läuft direkt im Browser des Betrachters). | Exzellent (Zero-Setup): Keine Server-Infrastruktur nötig; für statischen Bild-Export wird mermaid-cli (Headless Chrome) genutzt. |
| Umple | Web-IDE (UmpleOnline), Eclipse-Plugin, VS Code Extension. | Eigenständiger Java-basierter Compiler (umple.jar). | Gut (für MDE): Lässt sich problemlos als Compiler-Schritt in Java/C++-Build-Pipelines einbinden. |
| Structurizr | Structurizr Lite (Docker), Cloud/On-Premise Server, CLI, Spring Boot / C# / TypeScript SDKs. | Go/Java-CLI für Validation/Export; Web-UI via Docker-Container. | Sehr hoch: Architekturen können automatisiert in CI/CD validiert und als statische HTML-Sites oder Bilder publiziert werden. |
| yUML | Beliebige Webseiten und Markdown-Dateien via direkter Bild-URL (<img src="...">). | Reiner Cloud-Dienst / Web-API (auch lokal via Docker hostbar). | Niedrig bis Mittel: Abhängigkeit von externem Web-Dienst (Datenschutz/Verfügbarkeit); für sensible Firmenarchitekturen ungeeignet. |
| D2 | VS Code Extension, Obsidian, GitHub Actions, CLI-Tool. | Einzelnes, kompiliertes Go-Binary ohne externe Abhängigkeiten. | Exzellent: Extrem schnelle Ausführung in CI/CD-Pipelines ohne JVM-Overhead oder Headless-Browser. |

## Teil 2: Zusammenfassende Entscheidungsmatrix

| Anwendungsfall/Szenario | Empfohlene Sprache | Begründung anhand der Evaluationskriterien |
| :---------------------- | :----------------- | :----------------------------------------- |
| Schnelle Dokumentation in GitHub/GitLab/Wikis | Mermaid | Native Browser-Integration (Kriterium 5) und flachste Lernkurve (Kriterium 2) schlagen minimale optische Einschränkungen. |
| Unternehmensweite Softwarearchitektur (C4) | Structurizr | Einziges Werkzeug im Vergleich mit echtem Architektur-Modell für C4 (Kriterium 3) und interaktiver Sichten-Navigation (Kriterium 4). |
| Hochästhetische System- & Infrastrukturdiagramme | D2 | Überlegene Layout-Engines (Kriterium 4), moderne Verschachtelungs-Syntax (Kriterium 2) und einfaches Go-Binary für CI/CD (Kriterium 5). |
| Komplexe, detaillierte UML-Spezifikationen | PlantUML | Größter UML-Funktionsumfang (Kriterium 1) und breiteste Unterstützung in bestehenden Enterprise-Tools wie Confluence/IntelliJ (Kriterium 5). |
| Model-Driven Engineering & Code-Generierung | Umple | Echtes Metamodell mit direkter Übersetzung in produktiven Quellcode (Kriterium 1 & 3). |

Die Verantwortung sowie das Copyright für dieses Dokument liegen bei Gustav Strubl.