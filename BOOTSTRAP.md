# Bootstrap — zavedení konvence na existující projekt

Tento soubor obsahuje prompty, kterými donutíš LLM retroaktivně vyplnit dokumentaci pro tvůj už běžící kód. Použij je v Claude Code, Codex CLI, nebo Cursor agentu — otevři projekt a zkopíruj prompt do chatu.

**Jak to funguje:** LLM projde kód, zeptá se tě na věci, které z kódu nezjistí (business kontext, jméno klienta, SLA), a vygeneruje ti vyplněné soubory. Děláme to ve dvou fázích, aby ses mohl po cestě zorientovat a korigovat.

---

## Než začneš

1. Zkopíruj kostru kitu do svého repa — všechny prázdné složky a placeholder soubory (`docs/`, `tasks/`, `CLAUDE.md`, `.mcp.json`, atd.). Placeholdery v hranatých závorkách nech tak, jak jsou — LLM je vyplní.
2. Commit to jako "chore: add docs convention skeleton" do samostatné větve (`docs/bootstrap`). Budeš to reviewovat, ne všechno bude chtít commitnout hned.
3. Otevři projekt v Claude Code / Codex / Cursor.
4. Pusť **Prompt 1** níže.

---

## Prompt 1 — Discovery

```
Tenhle projekt už běží a chci na něj retroaktivně zavést dokumentační konvenci, kterou mám v kostře v rootu (CLAUDE.md, docs/, tasks/, atd.). Tvůj úkol je DISCOVERY fáze — zmapovat, co v projektu je, a zeptat se mě na věci, které z kódu sám nezjistíš.

Postup:

1. Přečti CLAUDE.md a docs/constitution.md — uvidíš, co má výstup obsahovat a jaká jsou pravidla projektu.

2. Prozkoumej repo:
   - Strukturu adresářů (top-level + src/).
   - package.json / pyproject.toml / requirements.txt / Dockerfile — tech stack.
   - Hlavní entry pointy (main.py, index.ts, app.py, api routes).
   - README, pokud existuje.
   - .env.example — externí integrace a jejich povaha.
   - Scheduled joby, cron, Cloud Functions triggery — hlavní workflows.

3. Napiš mi report ve třech částech:

   A) CO JSEM ZJISTIL Z KÓDU (fakta — tech stack, moduly, integrace, data flow).

   B) CO POTŘEBUJI ZJISTIT OD TEBE (otázky, na které odpověď není v kódu):
      - Byznys kontext: proč projekt existuje, kdo je klient, jaké success metriky.
      - Non-goals: co projekt vědomě nedělá.
      - SLA / provozní požadavky: kdy běží, kdo monitoruje, kdy volat.
      - Deploy proces: kdo schvaluje, rollback strategie.
      - Historie: znáš důvody pro klíčové technické volby? (budou z nich ADR)

   C) NÁVRH STRUKTURY: jestli budou existovat moduly v docs/modules/ (tj. projekt je dost velký) nebo postačí plochá struktura v docs/ rootu.

POZOR:
- Ještě NIC NEVYTVÁŘEJ ani neupravuj. Jen report.
- Na otázky mi dej pořadí priorit — které jsou kritické, které doplňkové.
- Neměň kód, jen čti.
```

**Tvůj úkol po tomhle promptu:** odpovídej postupně na otázky v části B. Není hloupá otázka — čím víc odpovíš, tím líp bude dokumentace reflektovat reálný kontext, který LLM z kódu nikdy nezjistí.

---

## Prompt 2 — Generování

Pusť až po odpovědi na Prompt 1 a po tvých odpovědích na otázky.

```
Dobře, máš dost kontextu. Teď vygeneruj dokumentaci podle konvence.

Pravidla pro tuhle fázi:

1. Vyplň placeholdery v těchto souborech na základě toho, co víš z kódu a mých odpovědí:
   - CLAUDE.md (overview, tech stack, kde je co, common commands, project-specific rules)
   - docs/constitution.md (pravidla specifická pro tenhle projekt — zachovej obecné rules z template, přidej tech-specific)
   - docs/architecture/README.md (komponenty, data flow, integrace)
   - docs/reference/README.md + případně docs/reference/api.md, data-model.md, integrations.md, env.md (co z toho má smysl založit pro tenhle projekt)
   - docs/operations/README.md + setup.md, deploy.md (z toho, co víme)
   - docs/business/README.md (z mých odpovědí na discovery)

2. Vytvoř DESCRIPTION.md v každé top-level složce src/ (nebo ekvivalentu).
   Ne rekurzivně v každé pod-složce — zatím jen první úroveň.
   Obsah: purpose, public surface, dependencies, used by.

3. Vytvoř ADR soubory v docs/decisions/ pro klíčová architektonická rozhodnutí, která
   jsi zjistil z kódu nebo která jsem ti řekl:
   - Očísluj je 0001, 0002, ... (smaž 0001-example.md, pokud tam je)
   - Status: "Accepted" (protože už v projektu jsou)
   - Date: dnešní datum
   - Deciders: Já (moje jméno) (+ klient u business rozhodnutí)
   - Alternativy: pokud znáš, napiš. Pokud ne, napiš "Not recorded at decision time."
   - Pro každé rozhodnutí, kde neznáš reasoning, přidej TODO komentář ať se ho zeptám

4. Pokud projekt NENÍ dost velký na moduly, nech docs/modules/ prázdné
   (jen README.md, který je uvnitř).

5. tasks/ nech prázdné KROMĚ README.md. Historické tasky nebudeme retroaktivně rekonstruovat —
   tasks/ se začne plnit od teď pro novou práci.

6. gotchas.md — pokud jsi při procházení narazil na nějaký nenáročný bod co stojí za zmínku,
   přidej 1-2 záznamy. Jinak nech prázdné s formátem.

NEUDĚLEJ:
- Nezaváděj žádné nové soubory mimo konvenci.
- Neupravuj zdrojový kód.
- Nepřepisuj funkční ADR čísla — jdi sekvenčně.
- Nevkládej do dokumentace věci, které jsi si vymyslel. Když nevíš, napiš TODO.

Až budeš hotov, napiš mi souhrn:
- Které soubory jsi vytvořil/upravil
- Kolik ADR jsi vygeneroval a čeho se týkají
- Kde máš TODO pro mě
- Co bys doporučil jako další krok
```

---

## Prompt 3 — Kontrola a cleanup (volitelný)

Po review a ruční úpravě můžeš pustit ještě tenhle úklidový prompt:

```
Projel jsem dokumentaci a ručně jsem upravil některé věci. Teď udělej finální check:

1. Ověř, že CLAUDE.md:
   - Je kratší než 150 řádků.
   - Obsahuje všechny sekce z template.
   - Odkazy v něm vedou na existující soubory.

2. Ověř, že každá složka v docs/ má README.md nebo alespoň jeden .md soubor.

3. Ověř, že není duplicita — stejná informace na dvou místech. Pokud ano, ponech jen na jednom
   a na druhém místě dej odkaz.

4. Ověř, že constitution.md neobsahuje pravidla, která kód porušuje. Pokud ano, upozorni mě —
   buď je kód špatně, nebo je pravidlo špatně.

5. Navrhni 3-5 míst, kde dokumentace má slepá místa (něco důležitého v kódu, co není nikde popsané).

Vypiš výsledek jako checklist s [OK] / [VARN] / [TODO].
```

---

## Tipy pro použití

**Rozděluj prompty.** Neposílej všechno najednou. LLM má omezenou pozornost i při velkém kontextu — tři menší kroky s tvou mezi-review fungují líp než jeden velký prompt.

**Review po každém kroku.** Po Promptu 1 zkontroluj, že LLM správně pochopil strukturu projektu. Po Promptu 2 projdi vygenerované soubory a upravuj, než commitneš.

**Commit na samostatné větvi.** Nepouštěj bootstrap na main. Dělej to v `docs/bootstrap` větvi a merguj až po review.

**Nemíchej bootstrap s feature prací.** Během bootstrapu nevyvíjej zároveň funkcionalitu — LLM by se snažil dělat obojí a nedělal by dobře ani jedno.

**Když LLM něco vymyslí:** pokud najdeš ve vygenerované dokumentaci něco, co je v kódu jinak, je to halucinace. Řekni LLM konkrétně: "Soubor X říká Y, ale v kódu vidím Z — oprav to." Ne: "oprav chyby".
