# Lernpilot

Responsiver, deutschsprachiger Lernraum im Deep-Space-Glass-Stil. Die Oberfläche läuft als Web-App auf Laptop, Tablet und Smartphone.

## Starten

Node.js 18 oder neuer wird benötigt. Im Projektordner ausführen:

```sh
node server.mjs
```

Dann `http://127.0.0.1:8000` öffnen. Ohne KI-Schlüssel läuft der Quellenchat im nachvollziehbaren Demo-Modus mit Beispielauszügen.

### Kostenlose lokale KI mit Ollama

1. Installiere Ollama für macOS von [ollama.com/download](https://ollama.com/download).
2. Im Terminal lade und starte ein lokales Modell: `ollama run gemma3:4b` (beim ersten Start ca. 3,4 GB Download).
3. Setze in `.env` `AI_PROVIDER=ollama`, `OLLAMA_URL=http://127.0.0.1:11434` und `OLLAMA_MODEL=gemma3:4b`.
4. Starte Lernpilot mit `node server.mjs` neu. Im Notebook sollte **Ollama lokal verbunden** stehen.

Das Modell läuft auf dem eigenen Mac; Tempo und Antwortqualität hängen von der Hardware ab. Ollama-Modelle und Installationsdetails findest du in der [Ollama-Bibliothek](https://ollama.com/library/gemma3:4b).

### OpenAI-API verwenden

1. `.env.example` nach `.env` kopieren.
2. `AI_PROVIDER=openai` setzen.
3. `OPENAI_API_KEY` serverseitig in `.env` eintragen; den Schlüssel niemals in Browserdateien oder in Git speichern.
4. Bei Bedarf `OPENAI_MODEL` anpassen und `node server.mjs` neu starten.

Wenn eine KI verbunden ist, zeigt Lernpilot vor dem Senden an, dass Frage und verbundene Quellenauszüge an OpenAI übertragen werden. Der Server sendet Anfragen über die Responses API und fordert Antworten nur auf Basis der Quellen mit Dateinachweisen an. API-Nutzung kann Kosten verursachen.

Für iPhone: lokal gehostete Apps sind nicht automatisch von anderen Geräten erreichbar. Zum Testen auf einem Gerät kann die App in Safari über **Teilen → Zum Home-Bildschirm** installiert werden; für geräteübergreifende Nutzung ist ein HTTPS-Deployment nötig.

## Enthaltene Abläufe

- Lokale Demo-Registrierung, Anmeldung und Abmeldung (keine echte Server-Authentifizierung)
- Dashboard, Fächer und Lernplan
- Materialbibliothek mit Fachfiltern, Suche und Datei-Auswahl
- Notebooks mit Quellenchat, Quellenliste sowie Beispiel-Generatoren für Karteikarten, Quiz und Kurzberichte
- Suche über Materialien, Notebooks und Notizen
- Notizen mit lokalem Browser-Speicher und Monatskalender
- Responsive Darstellung

## Grenzen des Prototyps

Echte Nutzerkonten, Synchronisierung, PDF-/Bilderkennung (OCR), dauerhafte Dateiablage und automatische Erstellung aus beliebigen Uploads sind noch nicht implementiert. Uploads speichern aktuell nur Dateimetadaten. Für echte KI-Chat-Antworten braucht der Server einen gültigen API-Schlüssel. Der lokale Chat-Demo-Modus nutzt fest hinterlegte Beispielauszüge und fragt nach, wenn er darin keinen Beleg findet. Demo-Konten, Notizen, Chats und Material-Metadaten bleiben im `localStorage` des jeweiligen Browsers.
