# CLAUDE.md

ha-dashboard-kit: společné stavební kameny karet Klima, Energie a Dům (knihovna, ne karta). Odpovídej česky.

@../ha-config/AGENTS.md

- Pravidla, agenti, UX systém, spec a historie jsou v soukromém repozitáři `ha-config` vedle tohoto; session se otevírá tam (uživatel 12. 11. 2026 k návrhu přesunout pravidla, agenty, UX systém a kontrolu dokumentace: „Q121 ano“).
- Kód a pravidla kódu kitu: `README.md`, `.github/copilot-instructions.md` a spec `ha-config/kit/CURRENT_SPEC.md`. Testy: `npm test`.
- Kit je veřejný a nic soukromého neobsahuje (pravidlo 12 v `ha-config/AGENTS.md`).

- **Do `main` se nezapisuje přímo.** Pracuje se ve větvi; na pokyn uživatele „nasaď“ nebo „merge“ squash merge do `main`, sestavení a nasazení na Home Assistant (pravidlo 8 v `ha-config/AGENTS.md`).
