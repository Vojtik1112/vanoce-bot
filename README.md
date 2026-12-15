# 🎄 Vánoční Bot & Live Dashboard (v6.1)

Automatizační Node.js klient a živý webový dashboard pro minihru **Vánoční soutěž** na `projekts.spst.cz`. Navržen pro spolehlivý dlouhodobý běh na Linux VPS s důrazem na matematickou optimalizaci, přirozené chování a bezpečné sledování statistik i mimo školní intranet.

---

## ✨ Hlavní funkce

### 📈 Matematická optimalizace
* **Frozen Cookies ROI algoritmus (`WaitTime + PaybackTime`):** Průběžně vyhodnocuje celý obchod a vybírá budovu s nejkratší kombinací doby čekání a návratnosti při zohlednění hodinového stropu klikání (`10 000 kliků/hod`).
* **Golden Bank Reserve & Auto-Cap Discovery:** Zlatý perníček vyplácí **15 % z aktuální banky**. Bot udržuje inteligentní rezervu, automaticky detekuje případný strop odměny serveru (ukládá do `memory.json`) a veškerý přebytek nad rezervou okamžitě investuje do pasivního CPS.
* **Golden Bank Hold:** 45 sekund před příchodem zlatého perníčku pozastaví nákupy, aby maximalizoval +15% bonus z plné banky.
* **Automatický Endgame:** Jakmile se nová budova nestihne do konce soutěže zaplatit (nebo v posledních 16 hodinách), přepne 100 % produkce do nákupu bonusových hlasů. V posledních 2 hodinách soutěže uvolní celou rezervu.
* **Automatické hlasování:** Průběžně odevzdává běžné i bonusové hlasy zvolenému projektu, takže nepropadá hodinová regenerace běžných hlasů (`1/hod`, max `5`).

### 🛡️ Bezpečné a přirozené chování (Stealth)
* **Lidské klikací vlny:** Střídá aktivní bloky (2–5 min) a AFK pauzy (3–7 min) s náhodným hodinovým limitem (4 600–6 800 kliků) – bezpečně pod limity serveru (`600/min` a `10 000/hod`).
* **Noční klid (`Europe/Prague`):** Mezi `00:00` a `05:00` českého času (s drobnou denní odchylkou) bot nekliká, nehlasuje ani nechytá zlaté perníčky – nechává péct pouze pasivní pomocníky.
* **Přirozená reakce a lokální simulace:** Cukroví a odpočty běží lokálně v paměti (nulový spam prázdných požadavků). Na zlaté perníčky reaguje s lidskou prodlevou `2,4–5,6 s`.
* **Automatický Cookie Jar:** Průběžně ukládá aktualizované `Set-Cookie` hlavičky ze serveru, aby relace nevypršela.

### ⚙️ Stabilita na VPS & Live Dashboard
* **Single-Instance zámek (`flock`):** Kernelový zámek garantuje, že nikdy neběží dvě instance bota najednou.
* **Crontab Watchdog & `STOP` zámek:** Automatická kontrola každých 5 minut s respektováním ručního vypnutí nebo detekce diskvalifikace.
* **Jednotný UTF-8 log (`audit.log`):** Veškeré události, nákupy, odměny i minutové statusy s českým časem a UTF-8 BOM.
* **Přístup odkudkoliv (mimo intranet):** Čistý jednosměrný export veřejných statistik (`status.json` + posledních 120 řádků `audit.log`) přes GitHub Gist API do statického dashboardu na GitHub Pages – bez otevírání portů nebo tunelů do interní sítě.

---

## 📁 Struktura souborů

### Na VPS (`~/bot` a `~/public_html`)
```text
~/bot/
├── bot.js          # Hlavní Node.js engine bota (v6.1)
├── start.sh        # Spuštění / restart bota (se zámkem flock)
├── stop.sh         # Zastavení bota a pozastavení watchdoga (vytvoří STOP)
├── watchdog.sh     # Hlídač spouštěný z crontabu každých 5 minut
├── memory.json     # Uložený zjištěný strop zlatého perníčku
├── bot.lock        # Kernelový lock soubor (flock)
└── audit.log       # Symlink -> ~/public_html/audit.log

~/public_html/
├── index.html      # Živý webový dashboard (intranet)
├── status.json     # Atomicky zapisovaná live data pro dashboard
├── audit.log       # Jednotný diagnostický log (UTF-8 s BOM)
└── .htaccess       # Nastavení UTF-8 a zákazu cachování
```

### Na GitHub Pages (tento repozitář)
```text
├── index.html      # Statický dashboard čtoucí data z GitHub Gist API
└── README.md       # Tato dokumentace
```

---

## 🚀 Ovládání na VPS

| Akce | Příkaz |
| :--- | :--- |
| **Spuštění / Restart** | `~/bot/start.sh` |
| **Úplné zastavení (včetně crontabu)** | `~/bot/stop.sh` |
| **Sledování živého logu** | `tail -f ~/bot/audit.log` |
| **Kontrola běžící instance** | `pgrep -af "bot/bot.js"` |
| **Kontrola syntaxe po úpravě** | `node -c ~/bot/bot.js` |
| **Kontrola crontabu** | `crontab -l` |

---

## ⚙️ Přehled konfigurace (`CONFIG` v `bot.js`)

| Parametr | Význam |
| :--- | :--- |
| `CSRF` / `COOKIE` | Přihlašovací relace z prohlížeče *(nikdy nenahrávat do Gitu!)* |
| `PROJECT_ID` | ID projektu pro automatické odesílání hlasů (např. `19`) |
| `CONTEST_END` | Přesné datum a čas ukončení soutěže |
| `ENDGAME_HOURS` | Počet hodin před koncem, kdy bot přejde 100 % do hlasů (`16`) |
| `PAYBACK_RATIO` | Max. podíl zbývajícího času, za který se musí budova zaplatit (`0.72`) |
| `GOLDEN_HOLD_SEC` | Kolik vteřin před zlatým perníčkem držet banku (`45`) |
| `GOLDEN_DISCOVER_MULT` | Násobek CPS pro hledání stropu zlatého perníčku (`4500`) |
| `GIST_ID` / `GIST_TOKEN` | Údaje pro jednosměrný export na GitHub Gist *(volitelné)* |

---

## 🌍 Zobrazení dashboardu mimo intranet (GitHub Pages)

1. Na [gist.github.com](https://gist.github.com) vytvoř tajný Gist se souborem `status.json` (obsah `{}`) a zkopíruj jeho **Gist ID**.
2. V nastavení GitHubu vygeneruj Personal Access Token (Classic) s oprávněním **pouze `gist`**.
3. Doplň `GIST_ID` a `GIST_TOKEN` do `~/bot/bot.js` na VPS a spusť `~/bot/start.sh`.
4. V tomto repozitáři zapni **Settings $\rightarrow$ Pages** (`main` branch). Dashboard je pak dostupný z jakékoliv sítě (mobilní data / domov) a automaticky načítá aktuální data i `audit.log` z Gistu.

> 💡 Dashboard umí načíst i libovolné jiné Gist ID pomocí URL parametru: `?gist=<GIST_ID>`.

---

## 🔒 Bezpečnostní poznámka

* Soubor `bot.js` ani žádné přihlašovací údaje (`COOKIE`, `CSRF`, `GIST_TOKEN`) **nikdy nenahrávejte do veřejného repozitáře**.
* Na GitHub Gist se exportují výhradně anonymní herní statistiky (`status.json` a `audit.log`).
* Po skončení soutěže doporučujeme vygenerovaný GitHub token v nastavení účtu zneplatnit (Revoke).
