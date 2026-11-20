Welcome to the TGRAM wiki!

P![alt](url)rojektbericht: InterBOxSpiderWeb & Dreistufige Cloud-Infrastruktur

Datum: 20. November 2026
Umgebung: Android Smartphone (Termux CLI)
GitHub-Account: RFOF-NETWORK (geschützt über anonyme GitHub-noreply-Adresse)

1. Ausgangslage & Zielsetzung

Ziel des Projekts ist der Aufbau einer souveränen, mehrstufigen Entwickler- und Cloud-Infrastruktur direkt auf dem Smartphone, ohne auf einen Laptop angewiesen zu sein. Dabei werden lokaler Gerätespeicher, eigene Server- und Edge-Clouds (Cloudflare) sowie dezentrale Blockchain-Komponenten (TON & Telegram) strikt nach Berechtigungen und Sichtbarkeit getrennt:
1. Souveräne Root-Ebene (Spider-Cloud): Volle Admin-Kontrolle über Master-Keys, kryptografische Schlüsselpaare und DNS-Routing (.dev -> .net -> .app).
2. Bridge-Ebene (mein-ton-token / cloud-storage): Multi-Service-Speicher- und API-Brücke zur Auslastung externer Cloud-Kontingente.
3. Blockchain- & Produkt-Ebene (TGRAM / blockchain-cloud): Mit GitHub synchronisiertes Haupt-Repository für Wallet, DEX, Launchpad, eigene Token (Jettons), Telegram-Anbindung und VPN-Tunneling.

2. Bisherige Meilensteine (Erreichter Stand)

• Entwicklungsumgebung eingerichtet: In Termux wurden git, gh (GitHub CLI), python, nodejs, openssh und rust (cargo) eingerichtet und mit dem geteilten Android-Speicher (~/storage/shared) verknüpft.
• GitHub-Sicherheit & Datenschutz: Die Anmeldung bei RFOF-NETWORK ist aktiv; E-Mail-Datenschutz (noreply-Adresse) verhindert die Veröffentlichung privater Adressen bei Commits.
• Dreifache .gitignore-Absicherung: Alle drei Ebenen (Spider-Cloud, mein-ton-token, TGRAM) sind durch umfangreiche .gitignore-Regeln gegen versehentlichen Upload von .env-Dateien, Private Keys (RSA, ECDSA, ED25519), Caches und fremden Tools geschützt.
• Kryptografische Identität verknüpft: Die drei durch openssh erzeugten Schlüsselpaare (ED25519 256, ECDSA 256, RSA 3072) wurden im Termux-Systempfad (/data/data/com.termux/files/usr/etc/ssh/) lokalisiert und sowohl über ihre Private-Key-Pfade als auch über ihre Public Keys direkt mit Spider-Cloud/.env verknüpft.
• Umgebungs-Trennung (.env & .env.example):
	• Spider-Cloud verwaltet Master-Secrets, SSH-Keys, DNS-Records (A, @, CNAME) und Infrastruktur-IPs.
	• mein-ton-token hält den CLOUDFLARE_API_TOKEN strikt lokal.
	• TGRAM arbeitet ohne Cloudflare-Master-Token und verwaltet stattdessen Telegram, Toncenter (Mainnet/Testnet), TON Console (NEC & CSC) sowie die WireGuard-Tunnel-Konfiguration (PRVPNRFAI.py).

3. Nächste Schritte (Offene Umsetzungspunkte)

1. Code-Dateien ausrollen: Die definierten Programmdateien für Spider-Cloud (dns-routing.json, spider-core.js, dns-sync.js), cloud-storage (adapters/) und TGRAM/blockchain-cloud (serverless-apifull/, serverfull-validators/, apiless-onchain/) per Terminal anlegen und blockchain-cloud auf RFOF-NETWORK/TGRAM pushen.
2. Cloudflare Bridge live schalten: In mein-ton-token/cloud-storage den Cloudflare KV-Namespace anlegen, die ID in wrangler.toml hinterlegen und worker.js live deployen.
3. Acton-CLI abschließen: Den lokalen Build von tools/acton in Termux fertigstellen (oder über GitHub Codespaces ausführen) und temporäre Build-Artefakte (target/) zur Speicherschonung bereinigen.

Teil A: Architektur-Grafik (ASCII)
```text
====================================================================================================
 EBENE 1: EIGENE SOUVERÄNE ROOT-CLOUD (Nur dir gehörend / Lokal & Master-Control)
 Ordner: ~/storage/shared/InterBOxSpiderWeb/
====================================================================================================
  ├── Spider-Cloud/               <-- Cloud 1: Deine private Master- & Steuer-Cloud
  │    ├── .env                   <-- Master-Keys, SSH-Keys (ED25519/ECDSA/RSA), DNS (A/@/IP)
  │    ├── spider-core.js         <-- Verteilt Speicher & Routing über alle verknüpften Dienste
  │    └── dns-routing.json       <-- Domain-Steuerung: .dev (Bau) -> .net (Cloud) -> .app (Live)
  │
  └── mein-ton-token/             <-- Lokale Dev-Umgebung & Multi-Service-Zentrale
       │
       =============================================================================================
        EBENE 2: DIE BRIDGE-CLOUD (Multi-Service-Aggregator / Admin & Nutzer)
        Ordner: ~/storage/shared/InterBOxSpiderWeb/mein-ton-token/
       =============================================================================================
       ├── .env / .env.example    <-- Zentrale Brücke (Cloudflare + künftige Dienste)
       ├── cloud-storage/         <-- Cloud 2: Dienst-übergreifende Speicher- & API-Brücke
       │    ├── worker.js         <-- Cloudflare Workers / KV / D1 (aktueller Startpunkt)
       │    └── adapters/         <-- Platzhalter für weitere Clouds (IPFS, Supabase, AWS etc.)
       │
       └── TGRAM/                 <-- GitHub-Repo: RFOF-NETWORK/TGRAM
            │
            ========================================================================================
             EBENE 3: HYBRID BLOCKCHAIN & CRYPTO CLOUD (Serverless + Serverfull | APIfull + APIless)
             Ordner: ~/storage/shared/InterBOxSpiderWeb/mein-ton-token/TGRAM/
            ========================================================================================
            ├── .env / .env.example   <-- Telegram, Toncenter, TON Console (NEC/CSC), WireGuard
            ├── tools/acton/          <-- Lokal eingebundenes TON-Tool (in .gitignore geschützt)
            │
            └── blockchain-cloud/     <-- Cloud 3: Krypto-, Wallet-, DEX- & Launchpad-Infrastruktur
                 ├── serverless-apifull/     <-- Schnelle Edge- & REST/RPC-Schicht (Toncenter, Telegram)
                 ├── serverfull-validators/  <-- Dauerhafte Knoten, Validatoren & VPN (PRVPNRFAI.py)
                 └── apiless-onchain/        <-- Dezentral On-Chain (Smart Contracts, Wallet, DEX, Launchpad)

====================================================================================================
 DOMAIN- & PUBLIKATIONS-PIPELINE (DNS-Steuerung über Spider-Cloud)
====================================================================================================
  [ .DEV ] Entwickeln        --->   [ .NET ] Cloud-Offizieren      --->   [ .APP ] Publizieren
  Lokaler & Testnet-Code            Bridge- & Validator-Backend           Live-Wallet, DEX & Launchpad
  (TGRAM / Acton / Testnet)         (Cloudflare / RPC / Server)           (DNS: A-Record -> IP, @ -> Root)
====================================================================================================
```
Verwende Code mit Vorsicht.

Teil B: Vollständiges Verzeichnis & Status-Übersicht

Code anzeigen
Diagramm-SVG herunterladen
