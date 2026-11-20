```
====================================================================================================
 TERMUX KOMPLETT-SPICKZETTEL (ALLE WICHTIGEN BEFEHLE FÜR DEINE 3-CLOUD-INFRASTRUKTUR)
====================================================================================================

 1. NAVIGATION & ORDNER (WO BIN ICH UND WOHIN GEHE ICH?)
 ---------------------------------------------------------------------------------------------------
 pwd                                      --> Zeigt den genauen aktuellen Ordnerpfad an
 ls -la                                   --> Listet alle Dateien & versteckten Dateien (.env, .git)
 ls -laR                                  --> Zeigt alle Ordner inklusive sämtlicher Unterordner
 cd ~/storage/shared/InterBOxSpiderWeb    --> Springt direkt in deinen Haupt-Elternordner
 cd Spider-Cloud                          --> Wechselt in Cloud 1 (Deine Master-Cloud)
 cd mein-ton-token/cloud-storage          --> Wechselt in Cloud 2 (Deine Cloudflare Bridge-Cloud)
 cd mein-ton-token/TGRAM                  --> Wechselt in Cloud 3 (Dein GitHub-Repo TGRAM)
 cd ..                                    --> Geht eine Ordnerebene nach oben zurück
 mkdir -p ordner/unterordner              --> Erstellt Ordner samt Unterordnern (ohne Fehler)

 2. DATEIEN ERSTELLEN, ANSEHEN & AUFRÄUMEN (OHNE EDITOR)
 ---------------------------------------------------------------------------------------------------
 cat datei.txt                            --> Zeigt den kompletten Inhalt einer Datei im Terminal
 head -n 50 ordner/*                      --> Zeigt die ersten 50 Zeilen aller Dateien im Ordner
 grep "SUCHWORT" datei.txt                --> Sucht gezielt nach einer Zeile (z. B. grep "KEY_" .env)
 cp quelle ziel                           --> Kopiert eine Datei (z. B. .env.example -> .env)
 mv quelle ziel                           --> Verschiebt oder benennt Dateien/Ordner um
 rm -f datei.txt                          --> Löscht eine einzelne Datei sofort ohne Nachfrage
 rm -rf ordnername                        --> Löscht einen kompletten Ordner samt Inhalt (Vorsicht!)

 cat << 'EOF' > datei.txt                 --> Schreibt mehrzeiligen Text direkt in eine Datei:
 dein text hier                               (Alles zwischen den EOF-Marken wird gespeichert)
 EOF                                          (Beendet das Schreiben und speichert die Datei)

 3. GIT & GITHUB (DEIN REPO RFOF-NETWORK/TGRAM VERWALTEN)
 ---------------------------------------------------------------------------------------------------
 gh auth status                           --> Prüft, ob du noch als RFOF-NETWORK eingeloggt bist
 gh auth login                            --> Startet neue GitHub-Anmeldung (Code im Browser)
 gh repo clone user/repo -- --depth 1     --> Klont ein Repo platzsparend (nur aktuellster Stand)
 git status                               --> Zeigt, welche Dateien neu, geändert oder ignoriert sind
 git add datei1 datei2                    --> Markiert Dateien für den nächsten GitHub-Upload
 git commit -m "Beschreibung"             --> Speichert den markierten Stand lokal im Verlauf
 git push                                 --> Lädt deine gespeicherten Commits auf GitHub hoch
 git pull                                 --> Holt die neuesten Änderungen von GitHub aufs Handy
 git checkout -f HEAD -- .                --> Stellt beschädigte/leere Repo-Dateien sauber wieder her
 git config --global --add safe.directory /storage/emulated/0/...  --> Schaltet Android-Ordner frei

 4. SYSTEM, PAKETE & SPEICHERPLATZ (TERMUX WARTUNG)
 ---------------------------------------------------------------------------------------------------
 df -h ~                                  --> Prüft, wie viel freier Speicherplatz (Avail) da ist
 pkg update && pkg upgrade -y             --> Aktualisiert alle installierten Termux-Pakete
 pkg install paketname -y                 --> Installiert ein neues Tool (immer kleingeschrieben!)
 apt clean && rm -rf ~/apt-cache/*.deb    --> Löscht alte Installationsdateien & gibt Platz frei
 CTRL + c                                 --> Bricht einen laufenden oder hängenden Befehl sofort ab

 5. PROGRAMMIERSPRACHEN, TUNNEL & SCHLÜSSEL (PYTHON, NODE, RUST, SSH)
 ---------------------------------------------------------------------------------------------------
 python3 skript.py                        --> Startet ein Python-Skript (z. B. PRVPNRFAI.py)
 node datei.js                            --> Startet ein JavaScript/Node.js-Skript
 cargo install --path . --ignore-rust-version  --> Kompiliert & installiert ein Rust-Projekt (Acton)
 ssh-keygen -lf datei.pub                 --> Zeigt den SHA256-Fingerprint eines Public Keys an
 curl -s ifconfig.me                      --> Zeigt deine aktuelle öffentliche IP-Adresse an
====================================================================================================
```