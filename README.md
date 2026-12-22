# Łódzki Przegub

Prosta gra przeglądarkowa, którą można zainstalować jako aplikację PWA.

## Publikacja na GitHub Pages

Workflow `.github/workflows/pages.yml` można uruchomić ręcznie z karty **Actions**. Nie uruchamia się automatycznie po pushu. Aby rozpocząć publikację, ustaw w repozytorium **Settings → Pages → Build and deployment → Source** na **GitHub Actions**. Pages nie jest włączane automatycznie.

## Wydania

Każdy push na `main` tworzy GitHub Release z automatycznie generowanymi release notes i tagiem `v1.0.<numer uruchomienia workflow>`.
