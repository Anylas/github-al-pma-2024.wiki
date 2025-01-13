
# Dokumentace k aplikaci - Stájový asistent 🐴👤

## Úvod

Tato aplikace je určena pro správu koní, uživatelů a aktivit ve stáji. Umožňuje uživatelům přidávat nové koně, uživatele, a sledovat aktivity podle jednotlivých dní pomocí kalendáře. Databáze je implementována pomocí SQLite, což umožňuje efektivní správu dat přímo v aplikaci.

## 1. Struktura Databáze

Pro správu dat byla vytvořena SQLite databáze s názvem `DatabaseHorses`. Tato databáze obsahuje tři hlavní tabulky:

### **Tabulka pro koně** (`TABLE_HORSES`)
- **ID koně** (`COL_HORSE_ID`) – Unikátní identifikátor pro každého koně.
- **Jméno** (`COL_HORSE_NAME`) – Jméno koně.
- **Box** (`COL_HORSE_BOX`) – Číslo boxu, ve kterém se kůň nachází.
- **Věk** (`COL_HORSE_AGE`) – Věk koně.

### **Tabulka pro uživatele** (`TABLE_USERS`)
- **ID uživatele** (`COL_USER_ID`) – Unikátní identifikátor pro každého uživatele.
- **Jméno** (`COL_USER_NAME`) – Jméno uživatele.

### **Tabulka pro aktivity** (`TABLE_ACTIVITIES`)
Tabulka pro sledování aktivit (tato tabulka by měla být přidána v budoucnu pro lepší sledování aktivit jednotlivých uživatelů).

### 1.1 Vytvoření lokální databáze
### Rozdělení složek: Aplikace je rozdělena do dvou hlavních složek:
- ui_jezdci - Zde jsou uloženy všechny související funkce pro správu jezdců.
- ui_koně - Zde jsou uloženy všechny související funkce pro správu koní.
Databáze koní obsahuje tabulku `Horses` a databáze uživatelů obsahuje tabulku `Users`.

### 1.2 Adaptér `HorseAdapter`
Pro práci s dynamickými seznamy koní a uživatelů je třeba vytvořit adaptér `HorsesAdapter`, který bude propojen s UI a databází. Tento adaptér je přizpůsobený adaptér pro zobrazení koní. 
```kotlin
class HorsesAdapter(
    context: Context, 
    private val horses: List<String>
) : ArrayAdapter<String>(context, android.R.layout.simple_list_item_1, horses) {

    override fun getView(position: Int, convertView: View?, parent: ViewGroup): View {
        // Vytvoří nebo recykluje zobrazení pro položku seznamu
        val view = super.getView(position, convertView, parent)
        
        // Získá TextView z vytvořeného zobrazení
        val textView = view.findViewById<TextView>(android.R.id.text1)
        
        // Nastaví text z aktuálního seznamu koní
        textView.text = horses[position]
        
        return view
    }
}
```
### 1.3 Úprava v `AndroidManifest.xml`
Úpravy v manifestu byly nutné k registraci nových aktivit v aplikaci, aby byly správně propojeny s ostatními částmi. Ikona byla změněna pro lepší vizuální identitu aplikace, což zahrnuje například ikonku s motivem toastu a koně.

**a) přidané aktivity**
- Aktivity pro práci s koňmi: `HorsesDatabaseactivity`, `HorseDetailActivity`, `AddHorseActivity`.
- Aktivity pro správu uživatelů: `AddUserActivity`, `UserDatabaseactivity`.
- Další aktivity, které rozšiřují funkčnost aplikace: `SecondActivity` a `OveralDatabaseActivity`.

**b) Ikony aplikace**
- Nastavena vlastní ikona aplikace: `android:icon="@drawable/toast2"`

## 2. Popis hlavních 3 tříd a jejich funkcí

### **Třída `MainActivity`, `SecondActivity` a `OverallDatabaseActivity`**
### MainActivity 🐴👤
Hlavní aktivita aplikace, která slouží jako rozhraní pro navigaci mezi jednotlivými částmi aplikace.
- Přechod na databázi koní (`HorsesDatabaseActivity`).
- Přechod na databázi uživatelů (UsersDatabaseActivity`).
- Přidání nové aktivity prostřednictvím `SecondActivity`.
- Otevření přehledu aktivit v `OverallDatabaseActivity`.

### SecondActivity 🐴👤
Aktivita pro zadávání a ukládání nových aktivit, která umožňuje:
- Výběr data (omezeno na 2 dny zpět).
- Výběr koně a jezdce.
- Uložení nové aktivity do databáze.

### Overall Database Activity 🐴👤 
Tato aktivita slouží k zobrazení kalendáře a aktivit pro jednotlivé dny.

#### **Funkce:**
- **Zobrazení kalendáře**:
    Uživatel si může vybrat datum v kalendáři, což následně ovlivní seznam aktivit.

    ```kotlin
    calendarView.setOnDateChangeListener { _, year, month, dayOfMonth ->
        val selectedDate = "$dayOfMonth/${month + 1}/$year"
        showActivitiesForDate(selectedDate)
    }
    ```

- **Zobrazení aktivit pro vybraný den**:
    Po výběru data se načtou aktivity, které jsou zobrazeny uživateli.

    ```kotlin
    val activities = getActivitiesForDate(selectedDate)
    activitiesListView.adapter = ActivityAdapter(activities)
    ```

---
## 3. Popis tříd a jejich funkcí

### **Třída `DatabaseHorses`** 🐴🐴🐴

Tato třída slouží k práci s databází. Dědí od třídy `SQLiteOpenHelper` a obsahuje metody pro manipulaci s daty (vkládání, aktualizace, mazání, získávání).

#### **Metody třídy `DatabaseHorses`**: 

- **`onCreate(SQLiteDatabase db)`**  
Tato metoda je volána při prvním vytvoření databáze. Vytváří tabulky pro koně a uživatele pomocí SQL příkazů.

    ```sql
    CREATE TABLE IF NOT EXISTS horses (
        _id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,
        box INTEGER,
        age INTEGER
    );
    CREATE TABLE IF NOT EXISTS users (
        _id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT
    );
    ```

- **`addHorse(name: String, box: Int, age: Int)`**  
Tato metoda přidá nového koně do tabulky `horses`.

    ```kotlin
    val values = ContentValues()
    values.put(COL_HORSE_NAME, name)
    values.put(COL_HORSE_BOX, box)
    values.put(COL_HORSE_AGE, age)
    db.insert(TABLE_HORSES, null, values)
    ```

- **`getAllHorses()`**  
Tato metoda vrací seznam všech koní v databázi. Používá SQL příkaz `SELECT` pro získání všech záznamů.

    ```kotlin
    val cursor = db.query(TABLE_HORSES, null, null, null, null, null, null)
    ```

- **`addUser(name: String)`**  
Tato metoda přidá nového uživatele do tabulky `users`.

    ```kotlin
    val values = ContentValues()
    values.put(COL_USER_NAME, name)
    db.insert(TABLE_USERS, null, values)
    ```

- **`getAllUsers()`**  
Tato metoda vrací seznam všech uživatelů z databáze.

    ```kotlin
    val cursor = db.query(TABLE_USERS, null, null, null, null, null, null)
    ```

---

### **Třída Horses Database Activity (`HorsesDatabaseActivity`)** 🐴

Tato aktivita slouží pro zobrazení seznamu koní a přidávání nových koní.

#### **Funkce:**
- **Načítání seznamu koní**:
    Na začátku této aktivity se načítá seznam všech koní pomocí metody `getAllHorses()`, který je následně zobrazen v `ListView`.

    ```kotlin
    val horses = dbHelper.getAllHorses()
    val adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1, horses)
    horsesListView.adapter = adapter
    ```

- **Přidání nového koně**:
    Po kliknutí na tlačítko "Přidat koně" se otevře nová aktivita `AddHorseActivity`, kde uživatel zadá jméno koně, číslo boxu a věk.

    ```kotlin
    addHorseButton.setOnClickListener {
        val intent = Intent(this, AddHorseActivity::class.java)
        startActivity(intent)
    }
    ```

- **Kliknutí na koně**:
    Po kliknutí na konkrétního koně se otevře aktivita `HorseDetailActivity`, kde jsou zobrazeny podrobnosti o tomto koni.

    ```kotlin
    horsesListView.setOnItemClickListener { _, _, position, _ ->
        val horseName = horses[position]
        val intent = Intent(this, HorseDetailActivity::class.java)
        intent.putExtra("horse_name", horseName)
        startActivity(intent)
    }
    ```

---

### **Třída Horse Detail Activity (`HorseDetailActivity`)** 🐴

Tato aktivita zobrazuje detailní informace o konkrétním koni.

#### **Funkce:**
- **Zobrazení detailů o koni**:
    Na základě přijatého jména koně se zobrazí jeho podrobnosti, jako je jméno, číslo boxu a věk.

    ```kotlin
    val horseName = intent.getStringExtra("horse_name")
    val horseDetails = dbHelper.getHorseDetailsByName(horseName)
    ```

- **Možnosti pro úpravy a smazání**:
    Uživatel má možnost upravit nebo smazat koně. Smazání je realizováno pomocí metody `deleteHorseByName(name)`.

    ```kotlin
    dbHelper.deleteHorseByName(horseName)
    ```
---

### **Třída Add Horse Activity (`AddHorseActivity`)** 🐴

Tato aktivita slouží pro přidání nového koně do databáze.

#### **Funkce:**
- **Přidání koně**:
    Uživatel zadá jméno koně, číslo boxu a věk. Po kliknutí na tlačítko "Přidat" se tato data uloží do databáze.

    ```kotlin
    val name = nameEditText.text.toString()
    val box = boxEditText.text.toString().toInt()
    val age = ageEditText.text.toString().toInt()
    dbHelper.addHorse(name, box, age)
    ```
Do budoucna by byla přidána implementace v podobě zákazu duplicity jmen a boxů. 

---
### **Třída Horses (`Horses`)** 🐴
Pro práci s koňmi v databázi bylo nutné vytvořit datovou třídu `Horses`, která představuje jednotlivé záznamy koní v aplikaci. Tato třída usnadňuje práci s daty tím, že poskytuje strukturovaný způsob ukládání a přístupu k informacím o koních.

     ```kotlin
     package com.example.semestralproject.ui.horses

     data class Horse(
     val name: String,
     val box: Int,
     val age: Int
     )
     ```
---

### **Třída Users Database Activity (`UsersDatabaseActivity`)** 👤👤👤 

Tato aktivita zobrazuje seznam uživatelů a umožňuje jejich přidávání a mazání.

#### **Funkce:**
- **Načítání seznamu uživatelů**:
    Na začátku této aktivity se načítá seznam všech uživatelů z databáze.

    ```kotlin
    val users = dbHelper.getAllUsers()
    val adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1, users)
    usersListView.adapter = adapter
    ```

- **Přidání nového uživatele**:
    Po kliknutí na tlačítko "Přidat uživatele" se otevře aktivita `AddUserActivity`, kde uživatel zadá jméno.

    ```kotlin
    addUserButton.setOnClickListener {
        val intent = Intent(this, AddUserActivity::class.java)
        startActivity(intent)
    }
    ```

- **Mazání uživatele**:
    Po kliknutí na uživatele se zobrazí dialog s možností smazat uživatele.

    ```kotlin
    dialogBuilder.setPositiveButton("Vymazat") { _, _ ->
        deleteUser(userName)
    }
    ```

- **Smazání uživatele**:
    Uživatel je smazán z databáze na základě jeho jména.

    ```kotlin
    db.delete(TABLE_USERS, "${COL_USER_NAME} = ?", arrayOf(userName))
    ```

---

### **Třída Add User Activity (`AddUserActivity`)** 👤 

Tato aktivita slouží pro přidání nového uživatele do databáze.

#### **Funkce:**
- **Přidání uživatele**:
    Uživatel zadá jméno, které je následně uloženo do databáze.

    ```kotlin
    dbHelper.addUser(name)
    ```

---

## 4. Závěr

Tato aplikace je navržena tak, aby poskytovala kompletní řešení pro správu koní a uživatelů s pomocí databáze SQLite. Umožňuje uživatelům snadno přidávat, upravovat a mazat koně i uživatele, a zároveň sledovat jejich aktivity pomocí kalendáře. Pro další implemetace by byly určitě návrhy, jako je například vygenerování týdenního a měsíčního přehledu o aktivitě ve stáji, zabránit duplicitě jmen (u jezdců i u koní) a duplicitě boxů nebo např. aktualizace věku u koní s každým rokem. 

### Klíčové přínosy aplikace
- **Modularita**: Využití samostatných tříd a aktivit (například `Horse`, `AddUserActivity`) umožňuje snadnou údržbu a přidávání nových funkcionalit.
- **Přehledná práce s databází**: Implementace třídy `DatabaseHorses` centralizuje všechny operace s databází, což minimalizuje riziko chyb při práci s daty.
- **Uživatelský komfort**: Vylepšené uživatelské rozhraní obsahuje například možnost přidávat nebo mazat uživatele a koně, zobrazovat detaily záznamů a spravovat aktivity pomocí kalendáře.
- **Personalizace**: Aplikace obsahuje vlastní ikony a zajišťuje vizuální jednotnost celého projektu.

### Výzvy a jejich řešení
- **Dynamické seznamy**: Vytvoření vlastních adaptérů, jako je `HorsesAdapter`, umožnilo efektivní zobrazení seznamů s daty.
- **Kompatibilita a export aktivit**: Díky správným úpravám v `AndroidManifest.xml` byly všechny nové funkce a aktivity úspěšně integrovány.
- **Práce s datovými strukturami**: Třída `Horse` přináší přehledný způsob, jak uchovávat informace o jednotlivých koních.

### Možnosti dalšího rozvoje
Tato aplikace představuje silný základ pro další rozvoj. Mezi možnými vylepšeními jsou:
1. **Online synchronizace**: Umožnit synchronizaci dat mezi více zařízeními prostřednictvím cloudu.
2. **Rozšířená správa uživatelů**: Přidat možnost editace uživatelských údajů nebo rolí.
3. **Notifikace a připomínky**: Upozornit uživatele na důležité události, jako jsou narozeniny koní nebo plánované aktivity.
4. **Statistiky a přehledy**: Nabídnout pokročilé analýzy, například věkové rozložení koní nebo nejaktivnější uživatele.

