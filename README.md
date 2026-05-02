# Docs starter kit

Konvence dokumentace pro AI-driven vývoj. Primárně pro LLM (Claude Code, Codex, Cursor), sekundárně pro vývojáře, klient okrajově.

## Co v tom je

```
CLAUDE.md              ← entry point — Claude Code čte jako první (zdroj pravdy)
AGENTS.md              ← symlink na CLAUDE.md (pro Codex, Cursor)
.mcp.json              ← Context7 MCP pro externí knihovní docs
.gitignore             ← ignoruje .env a další citlivé věci
docs/
  constitution.md      ← pravidla projektu (LLM je nesmí porušit)
  gotchas.md           ← živý zápisník nečekaných chyb
  architecture/        ← AS IS — co systém je dnes
  reference/           ← API, datamodel, integrace
  operations/          ← provoz, deploy, runbook
  business/            ← proč to existuje, klient, SLA
  decisions/           ← ADR (Architecture Decision Records)
    _template.md       ← template pro nové ADR
    0001-example.md    ← vyplněný příklad
  modules/             ← rekurze pro velké projekty (malé nechají prázdné)
tasks/                 ← TO BE — cold storage, LLM nečte by default
  _EPIC-EXAMPLE/
    _TASK-EXAMPLE/
      assignment.md    ← co a proč
      plan.md          ← jak
      changelog.md     ← co se skutečně udělalo
src-example/
  DESCRIPTION.md       ← template pro každou složku se zdrojáky
BOOTSTRAP.md           ← prompt pro zavedení konvence na běžícím projektu
```

## Dva základní principy

**AS IS vs TO BE.** `docs/` popisuje, co systém **je dnes** — aktualizuje se při mergi. `tasks/` popisuje, co **se má stát** — vzniká před implementací, po dokončení zůstává jako historický záznam. LLM čte `docs/` jako kontext, `tasks/` jako zadání (a jen když je explicitně potřeba).

**Substrát, ne metodika.** Tahle struktura je základ, nad kterým můžeš stavět libovolný workflow — Spec-Driven Development, klasický agile, cokoliv. Substrát se nemění, metodiky ho jen rozšiřují. Když přijde nová best practice, přidáš ji, nepřepisuješ.

## Jak to použít na novém projektu

1. Zkopíruj obsah kitu do rootu svého repa (kromě `BOOTSTRAP.md` a tohoto `README.md` — ty jsou meta).
2. V `CLAUDE.md` vyplň placeholdery v hranatých závorkách: tech stack, install/test/deploy příkazy, overview projektu.
3. V `docs/constitution.md` upřesni pravidla specifická pro tento projekt a klienta.
4. Pro ostatní AI nástroje (Codex, Cursor) udělej symlink, aby četli stejný soubor:
   ```bash
   ln -s CLAUDE.md AGENTS.md
   ```
   Claude Code je primární — `CLAUDE.md` je zdroj pravdy. `AGENTS.md` je jen ukazatel pro nástroje, které čtou otevřený standard od Sourcegraph/OpenAI/Cursor. Takhle píšeš jen do jednoho souboru.

   Windows (PowerShell jako administrátor):
   ```powershell
   New-Item -ItemType SymbolicLink -Path AGENTS.md -Target CLAUDE.md
   ```
5. Smaž `_EPIC-EXAMPLE/` a `src-example/` — jsou to jen ukázky.
6. Smaž `docs/decisions/0001-example.md` nebo ho nahraď první skutečnou ADR.
7. Commit. Hotovo.

## Jak to použít na běžícím projektu

Viz `BOOTSTRAP.md` — obsahuje prompt, kterým donutíš LLM, aby retroaktivně vyplnil dokumentaci pro existující kód.

## Údržba konvence

**Minimum, které musíš hlídat:**

- `CLAUDE.md` zůstává **krátký** (< 150 řádků). Když roste, přesouvej detaily do `docs/` a nahrazuj je odkazy.
- `docs/architecture/` a `docs/reference/` **reflektují aktuální stav** systému. Staré informace mažeš, ne přidáváš vedle nových.
- ADR jsou **append-only**. Špatné rozhodnutí nepřepisuješ — vytvoříš nové ADR se statusem "Supersedes ADR-XXXX".
- `tasks/<EPIC>/<TASK>/` po dokončení už **neupravuješ** — je to historický záznam toho, co se stalo.

**Co LLM dělá za tebe (pokud to napíšeš do CLAUDE.md):**

- Updatuje `docs/architecture/` po mergi tasku.
- Vytvoří ADR, když rozhoduje o architektuře.
- Vytvoří `DESCRIPTION.md` při přidání nové složky do `src/`.
- Zapisuje do `docs/gotchas.md`, když narazí na něco nečekaného.

Všechny tyhle rutiny jsou v `CLAUDE.md` v sekci "Documentation maintenance rules". LLM je čte při každé session.

## Kdy to přeroste tento substrát

Tahle konvence funguje na projektech **do ~50 souborů v `docs/` a ~30 složek v `src/`**. Když roste za tuto hranici, zvaž:

- **Vlastní MCP server** pro navigaci v dokumentaci (nahrazuje Read/Glob sémantickým vyhledáváním).
- **Rekurzivní `docs/modules/<modul>/`** — každý modul má vlastní `architecture/`, `reference/`, atd.
- **Spec Kit od GitHubu** jako formálnější workflow nad tímto substrátem.

Substrát (jména složek a souborů) zůstává stejný. Přidávají se jen nástroje.

## Credits

Struktura vychází z přednášky o dokumentaci pro AI agenty (AS IS vs TO BE, rekurzivní struktura, substrát vs metodika), doplněno o:

- **AGENTS.md** — otevřený standard od Sourcegraph / OpenAI / Google / Cursor (agents.md)
- **ADR (Michael Nygard)** — pro zachycení reasoningu architektonických rozhodnutí
- **Context7 MCP** — pro aktuální docs externích knihoven
