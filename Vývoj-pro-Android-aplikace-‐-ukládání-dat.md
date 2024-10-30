Každá z těchto možností má své specifické výhody a nevýhody, a proto je vhodné vybrat řešení podle typu dat, které aplikace ukládá, a požadované bezpečnosti a přístupnosti.

# SharedPreferences
* Slouží k ukládání jednoduchých dat, jako jsou klíč-hodnota páry (např. nastavení uživatele).
* Ideální pro malé objemy dat, které mají přetrvat i po zavření aplikace.
* Příklady: Ukládání hodnot – Funkce `saveUserLanguage` ukládá zvolený jazyk uživatele, zatímco `saveUserTheme` ukládá preferenci tématu (tmavé nebo světlé).


# Interní úložiště (Internal Storage)

* Data jsou uložena v interní paměti zařízení, dostupná pouze aplikaci.
* Bezpečné, protože ostatní aplikace nemají přístup.
* Použití pro citlivá data, jako jsou uživatelská data nebo nastavení aplikace.
* Příklady: Ukládání dat – Funkce `saveToFile` uloží textový řetězec do souboru v interním úložišti pod daným názvem `filename`. Data jsou přepsána pokaždé, když se tato funkce zavolá s tímto názvem.

# Externí úložiště (External Storage)

* Úložiště na SD kartě nebo v interní paměti zařízení, ke kterému mají přístup i jiné aplikace.
* Používá se pro data, která mohou být sdílena s ostatními aplikacemi, například obrázky nebo soubory ke stažení.
* Musí se požádat o povolení od uživatele (pro Android 6.0 a vyšší).
* Příklady: Ukládání dat – Funkce `saveToExternalFile` ukládá textový obsah do souboru v adresáři `Downloads` externího úložiště.

# SQLite Databáze

* Vestavěná relační databáze pro Android, vhodná pro složitější strukturovaná data.
* Umožňuje provádět SQL dotazy pro ukládání, aktualizaci a vyhledávání dat.
* Ideální pro aplikace, které potřebují pracovat s velkými objemy dat, jako jsou kontakty nebo zprávy.
* Příklady: Vytvoření tabulky – V metodě `onCreate` je vytvořena tabulka `Users` s poli `id`, `name` a `age`.

# Room (knihovna od Googlu nad SQLite)

* Nadstavba nad SQLite, která usnadňuje správu databáze.
* Nabízí zjednodušený způsob práce s databází díky použití anotací a automatické konverzi datových objektů.
* Doporučeno pro aplikace, které potřebují robustní a efektivní databázové řešení.
* Příklady: `exampleUsage` demonstruje vložení a načtení uživatele pomocí coroutines.

# Content Providers

* Umožňují sdílení dat mezi aplikacemi.
* Používají se hlavně pro přístup k systémovým datům, jako jsou kontakty, média nebo kalendář.
* Aplikace si mohou vytvořit vlastní Content Providery pro sdílení svých dat s ostatními aplikacemi.
* Příklady: Vkládání dat – Funkce `insertUser` vkládá nového uživatele do `Content Provideru`. Používá `ContentValues` pro nastavení hodnot jména a e-mailu, které se uloží do tabulky `users`.

# Cloudové úložiště

* Data jsou uložena na serverech, například pomocí Firebase nebo vlastních backend řešení.
* Umožňuje synchronizaci dat mezi více zařízeními.
* Doporučeno pro aplikace, které chtějí nabízet zálohy nebo synchronizaci uživatelských dat online.
* Příklady: `exampleFirebaseUsage` demonstruje přidání nového uživatele a načítání seznamu všech uživatelů z Firebase.
