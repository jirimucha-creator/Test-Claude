# PRD – Osobní katalog receptů

**Verze:** 1.0
**Datum:** 2026-04-24
**Autor:** Jiří Mucha

---

## 1. Přehled produktu

Osobní katalog receptů je veřejně dostupná webová aplikace, ve které si registrovaní uživatelé spravují vlastní soukromou sbírku receptů. Uživatelé mohou recepty přidávat, upravovat, mazat, filtrovat, vyhledávat a volitelně sdílet jednotlivé recepty veřejným read-only odkazem.

### 1.1 Cíl produktu

Poskytnout jednoduchý, rychlý a přehledný nástroj pro digitalizaci osobní kuchařky. Aplikace má být použitelná jak na desktopu při psaní receptů, tak na mobilu při vaření v kuchyni.

### 1.2 Cílová skupina

- Domácí kuchaři a kuchařky, kteří si chtějí organizovat své oblíbené recepty
- Rodiny sdílející vybrané recepty mezi sebou
- Uživatelé hledající alternativu k papírovým kuchařkám a nepřehledným poznámkám v telefonu

### 1.3 Klíčové přínosy

- Centrální úložiště osobních receptů dostupné odkudkoli
- Rychlé vyhledávání a filtrování
- Možnost sdílet vybrané recepty s ostatními
- Nulové / minimální provozní náklady (free tier)

---

## 2. Uživatelé a role

| Role | Popis |
|------|-------|
| **Anonymní návštěvník** | Může zobrazit landing page, přihlásit se, zaregistrovat se a prohlížet veřejně sdílené recepty (přes přímý odkaz). |
| **Přihlášený uživatel** | Má plný přístup ke své soukromé sbírce – přidávání, editace, mazání, filtrování, vyhledávání, sdílení. |

V MVP není role administrátora.

---

## 3. Funkční požadavky

### 3.1 Registrace a autentizace

- **Registrace:** email + heslo
- **Ověření emailu:** po registraci se odešle email s ověřovacím odkazem; dokud uživatel neověří email, nemůže se přihlásit (případně má omezené funkce – bude upřesněno v implementaci)
- **Přihlášení:** email + heslo
- **Odhlášení**
- **Obnova zapomenutého hesla:** uživatel zadá email → obdrží odkaz pro nastavení nového hesla (odkaz s omezenou platností)
- **Bezpečnost:**
  - Hesla hashovaná (bcrypt / argon2)
  - Sessions přes JWT (nebo session cookie)
  - Rate limiting na přihlašování a registraci
  - Minimální požadavky na heslo (délka, složitost)

### 3.2 Správa receptů (CRUD)

Uživatel může ve své sbírce:

- **Vytvořit** nový recept
- **Zobrazit** detail receptu
- **Upravit** existující recept
- **Smazat** recept (s potvrzením)
- **Zobrazit seznam** všech svých receptů

### 3.3 Datový model receptu

Každý recept obsahuje následující pole:

| Pole | Typ | Povinné | Poznámka |
|------|-----|---------|----------|
| Název | text | ano | |
| Kategorie | enum/text | ano | Jedna kategorie (předdefinovaná nebo vlastní) |
| Ingredience | seznam položek | ano | Každá položka: název + množství + jednotka |
| Postup přípravy | text (multiline) | ano | Podporuje odřádkování / kroky |
| Doba přípravy | číslo (minuty) | ne | |
| Doba vaření | číslo (minuty) | ne | |
| Počet porcí | číslo | ne | |
| Fotka | obrázek | ne | Jedna fotka, uložená na Cloudflare R2 |
| Štítky (tagy) | seznam | ne | Předdefinované + vlastní |
| Poznámky | text (multiline) | ne | |
| Zdroj | text / URL | ne | Odkaz na web nebo název kuchařky |
| Hodnocení | 1–5 hvězdiček | ne | |
| Oblíbené | boolean | ne | Označení „srdíčkem" |
| Veřejný | boolean | ne | Určuje, zda je recept dostupný přes sdílecí odkaz |
| Datum vytvoření / úpravy | datetime | auto | Systémově generované |

### 3.4 Kategorie a štítky

- **Kategorie:** kombinace předdefinovaného seznamu a vlastních.
  - Předdefinované (příklady): Předkrm, Polévka, Hlavní jídlo, Příloha, Salát, Dezert, Pečivo, Nápoj, Omáčka, Snídaně, Svačina
  - Uživatel může přidat vlastní kategorii
- **Štítky:** stejný princip – předdefinované (např. vegetariánské, veganské, bezlepkové, rychlé, letní, zimní, dětské) + možnost přidávat vlastní
- Vlastní kategorie/štítky jsou viditelné pouze pro daného uživatele

### 3.5 Vyhledávání

- Full-text vyhledávání **podle názvu receptu** a **podle ingrediencí**
- Výsledky se zobrazují v reálném čase nebo po potvrzení (debounced input)
- Vyhledávání funguje v kombinaci s filtry a řazením

### 3.6 Filtry

Uživatel může filtrovat svou sbírku podle:

- **Kategorie** (jedna nebo více)
- **Doba přípravy** (např. do 15 / 30 / 60 minut, nebo vlastní rozsah)
- **Hodnocení** (např. 4+ hvězdičky)

Filtry lze kombinovat.

### 3.7 Řazení

Seznam receptů lze řadit podle:

- **Název** (A–Z / Z–A)
- **Hodnocení** (nejvyšší / nejnižší)
- **Doba přípravy** (nejkratší / nejdelší)

### 3.8 Fotky

- **Jedna fotka na recept**
- Upload přes formulář receptu
- Ukládání na **Cloudflare R2**
- Automatická optimalizace (resize, komprese) – přes Cloudflare Images nebo Workers
- Podporované formáty: JPG, PNG, WebP
- Limit velikosti uploadu (např. 5 MB)
- Zobrazení thumbnailu v seznamu, plné velikosti v detailu

### 3.9 Sdílení receptu

- Uživatel může v detailu receptu přepnout přepínač **„Veřejný"**
- U veřejného receptu je k dispozici **unikátní read-only URL** (např. `/public/{slug}` nebo `/share/{token}`)
- Veřejný odkaz je dostupný **bez přihlášení**
- Stránka veřejného receptu zobrazuje recept v read-only režimu (bez editace, bez osobních poznámek vlastníka – **poznámky jsou privátní** a na veřejné stránce se nezobrazují)
- Uživatel může kdykoli recept zneveřejnit – odkaz přestane fungovat

### 3.10 Uživatelský účet

- Zobrazení profilu (email)
- Změna hesla
- (Volitelně v další verzi) Smazání účtu a všech dat

---

## 4. Nefunkční požadavky

### 4.1 Responzivita

- **Plně responsivní design** – rovnocenný zážitek na desktopu a mobilu
- Mobile-friendly ovládání při vaření (čitelné fonty, dostatečně velké tap targety)

### 4.2 Výkon

- First Contentful Paint < 2 s na běžném mobilním připojení
- Seznam receptů s filtry/vyhledáváním reaguje do 300 ms
- Fotky servírovány přes Cloudflare CDN

### 4.3 Dostupnost

- Target uptime 99 %+ (závislé na SLA Cloudflare free tieru)

### 4.4 Bezpečnost

- HTTPS všude (Cloudflare zajišťuje)
- Hashovaná hesla
- Ochrana proti CSRF, XSS, SQL injection
- Rate limiting (Cloudflare Workers / KV)
- Každý uživatel vidí pouze svá data (row-level izolace v DB dotazech)

### 4.5 Přístupnost (a11y)

- Sémantický HTML
- Alt texty u obrázků
- Klávesová navigace
- Dostatečný kontrast

### 4.6 Lokalizace

- MVP: **čeština**
- Struktura aplikace připravená na snadné přidání dalších jazyků

---

## 5. Technický stack

Veškeré komponenty byly vybrány s cílem **minimálních / nulových nákladů** (free tier) a jednoho ekosystému (Cloudflare).

| Vrstva | Technologie | Poznámka |
|--------|-------------|----------|
| **Frontend** | Next.js (React) | SSR / SSG kde to dává smysl; Tailwind CSS pro styly |
| **Hosting FE** | Cloudflare Pages | Zdarma, automatický deploy z Gitu |
| **Backend / API** | Cloudflare Workers | Free tier 100 000 req/den |
| **Databáze** | Cloudflare D1 (SQLite serverless) | Free tier 5 GB + 5M reads/den |
| **Úložiště obrázků** | Cloudflare R2 | 10 GB zdarma, bez egress poplatků |
| **Autentizace** | Vlastní (email/heslo, JWT) nebo Better Auth / Lucia Auth | Běží na Workers |
| **Transakční emaily** | Resend (free 3k/měsíc) nebo MailChannels přes Workers | Pro ověření emailu a reset hesla |
| **DNS / CDN / TLS** | Cloudflare | Zdarma |
| **Monitoring** | Cloudflare Analytics | Zdarma |

**Odhadované provozní náklady pro MVP: 0 Kč / měsíc** (mimo ceny vlastní domény, ~150–300 Kč / rok).

---

## 6. UX / Klíčové obrazovky

1. **Landing page** – popis aplikace, CTA na registraci / přihlášení
2. **Registrace** – email, heslo, potvrzení hesla
3. **Ověření emailu** – informační stránka + zpracování ověřovacího odkazu
4. **Přihlášení** – email, heslo, odkaz „Zapomenuté heslo"
5. **Reset hesla** – zadání emailu → nové heslo
6. **Dashboard / Moje recepty** – seznam receptů s vyhledávacím polem, filtry, řazením a tlačítkem „Nový recept"
7. **Detail receptu** – všechny informace, tlačítka Upravit / Smazat / Sdílet (toggle veřejný)
8. **Formulář receptu** – vytvoření i editace (stejný formulář)
9. **Veřejný recept** – read-only zobrazení pro anonymní návštěvníky
10. **Profil / Nastavení účtu** – změna hesla

---

## 7. Mimo rozsah MVP

Tyto funkce nejsou součástí první verze a budou zvažovány v dalších iteracích:

- Sociální vrstva (feed, follow, komentáře, like)
- Kopírování cizích receptů do vlastní sbírky
- Více fotek na recept (galerie, kroky)
- Import/export receptů (JSON, PDF tisk)
- Plánovač jídel na týden
- Nákupní seznam generovaný z vybraných receptů
- Škálování porcí (automatický přepočet množství)
- Mobilní aplikace (nativní)
- Podpora dalších jazyků
- Administrátorská role
- OAuth přihlášení (Google, Apple…)
- Vyhledávání podle postupu / poznámek

---

## 8. Milníky

| # | Milník | Popis |
|---|--------|-------|
| M1 | Setup projektu | Next.js + Cloudflare Pages + D1 + R2, CI/CD |
| M2 | Autentizace | Registrace, ověření emailu, přihlášení, reset hesla |
| M3 | CRUD receptů | Formulář, detail, seznam, mazání |
| M4 | Fotky | Upload na R2, zobrazení |
| M5 | Kategorie a štítky | Předdefinované + vlastní |
| M6 | Vyhledávání, filtry, řazení | |
| M7 | Veřejné sdílení receptu | Toggle + read-only stránka |
| M8 | Responzivita a polish | Mobile testing, a11y, drobná UX vylepšení |
| M9 | Launch MVP | Produkční doména, monitoring |

---

## 9. Metriky úspěchu

- Počet registrovaných uživatelů
- Počet aktivních uživatelů týdně (WAU)
- Průměrný počet receptů na uživatele
- Počet veřejně sdílených receptů
- Retence uživatelů (30 dní)
- Core Web Vitals v zelených hodnotách

---

## 10. Otevřené otázky

- Konkrétní poskytovatel pro odesílání emailů (Resend vs. MailChannels) – rozhodnout při implementaci M2
- Zda povolit přihlášení před ověřením emailu (s omezenou funkcionalitou) nebo blokovat úplně
- Formát sdílecího odkazu – čitelný slug vs. náhodný token (trade-off mezi UX a bezpečností „obscurity")
- Limit na počet receptů / storage na uživatele (ochrana proti zneužití free tieru)
