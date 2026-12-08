# Szablon wiki firmowego

Prosty szablon „drugiego mózgu” firmy: folder z plikami tekstowymi, z którego korzystasz Ty, Twój zespół i agent AI (np. Claude Code). Materiał do kursu „Claude Code dla nie-programistów” w Agents Club.

## Co jest w środku

```
wiki-firmowe/
├── AGENTS.md    instrukcje dla agenta, wczytywane automatycznie
├── CLAUDE.md    jedna linijka: @AGENTS.md (żeby Claude Code wczytał AGENTS.md)
├── index.md     mapa notatek: link i jedno zdanie opisu
├── log.md       dziennik zmian: data i co dodano, zmieniono albo usunięto
└── wiki/
    ├── firma/       podstawowe informacje o firmie
    ├── oferta/      produkty i usługi
    ├── klienci/     najważniejsze informacje o klientach
    └── procesy/     powtarzalne procesy krok po kroku
```

Nazwy podfolderów w `wiki/` możesz dowolnie zmieniać i dodawać nowe. Stałe nazwy muszą mieć tylko `AGENTS.md` i `CLAUDE.md`, bo agent wczytuje je automatycznie.

## Jak zacząć

1. Kliknij zielony przycisk **Code** → **Download ZIP** albo **Use this template**, jeśli masz konto GitHub.
2. Rozpakuj folder i otwórz go w Claude Code.
3. Napisz: „Przeczytaj AGENTS.md, zadaj mi pytania o moją firmę i uzupełnij ten plik”.
4. Wrzucaj do rozmowy materiały o firmie i proś, żeby zamienił je na notatki w `wiki/`.

Pełny poradnik krok po kroku: [Instrukcja: wiki firmowe (Google Docs)](https://docs.google.com/document/d/1tFXfuwp0aeggZVAp99iLq2uXT0k2ywkztvZYs_btVgs/edit?usp=sharing)
