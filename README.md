# raczek-pack

Paczka modów serwera **Raczek** (Minecraft 1.21.1 + NeoForge). Wydania (Releases)
tego repo zawierają `manifest.json`, zip paczki i pliki modów — pobiera je
automatycznie **[Luncher Raczka](https://github.com/ttk0721/LuncherRaczka)**.

## Jak wydać nową wersję paczki

1. Złóż folder paczki (lokalnie):
   ```
   moja-paczka/
     pack.config.json   # jak ten z tego repo
     mods/              # pliki .jar
     config/            # konfiguracje
     CHANGELOG.md       # (opcjonalnie)
   ```
2. Mając lokalnie narzędzie publikujące (repo launchera u siebie), uruchom:
   ```bash
   npm run pack:publish -- 1.0.0 /ścieżka/do/moja-paczka --gh
   ```
   To wygeneruje `manifest.json`, spakuje zip, wgra wszystko jako **szkic** Release.
   Sprawdź i opublikuj na GitHub — launchery graczy wykryją nową wersję.

## Bany sprzętowe

Dodaj plik `banlist.json` jako asset najnowszego Release:
```json
{ "banned": ["<sha256-odcisku-sprzętu>"] }
```

> Uwaga: część modów ma licencje zabraniające redystrybucji. Takich modów nie
> hostuj tutaj — w `manifest.json` ustaw ich `download` na oficjalne źródło.
