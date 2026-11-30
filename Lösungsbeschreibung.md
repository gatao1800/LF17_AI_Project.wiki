# Lösungsbeschreibung

Umsetzung:
genereller Aufbau: lokal gehosteter WebServer (User-Interaktion) und Linux-Server (KI, welche Prompts von WebServer bekommt, verarbeitet und ein Ergebnis zurückgibt)
genauere Beschreibung: Meilenstein 1 (User wählt Art der Ausgabe aus (ERD oder RM), schreibt Prompt mit Struktur der Datenbank, bekommt von Linux-Server fertiges Diagramm zurück)
technische Details: WebSite (VueJS, TypeScript), Linux-Server mit KI (Debian, Llama-CPP), Website greift mit API auf KI-Linux-Server zu
KI-Modell: Qwen 3.5 9b