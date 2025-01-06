# **🎄 Vánoční Adventní Kalendář 🎁**

## Úvod
Aplikace, která stimuluje fyzický adventní kalendář, který mají děti jako okénka s čokoládou, nebo nějakými věcmi na každý den od 1 do 24 prosince před příchodem Ježíška. Každý den je možné odemknout nové okénko dle aktuálního dne v prosinci. Aolikace zahrnuje vizuální a zvukové efekty.

Tato aplikace bude obsahovat např. tyto aktivity: 
- (Nejenom) vánoční citát,
- Koledu či vánoční muziku,
- Obrázek vánoční dekorace,
- Fyzické aktivity 

## Funkce aplikace:

1. Hlavní obrazovka:
- Mřížka s 24 políčky (pro každý den adventu).
- Políčka se odemykají pouze v aktuální den.

2. Obsah políčka:
- Text (např. vánoční citát nebo tip na sváteční pohodu).
- Obrázky (vánoční stromeček, dárky apod.).
- Zvuková stopa (vánoční muzika nebo část koledy).

3. Zábavné doplňky
- Animace při odemykání políčka (např. vločky nebo blikající světla).


## Klíčové funkce aplikace

1. Zobrazení adventního kalendáře:
- RecyclerView je použit k zobrazením mřížky kalendáře s 24 dny.
- Pro každý den je možné definovat unikátní obsah jako je citát, animace, obrázky, hudba
- Každá buňka představuje jedno políčko kalendáře.
- Kliknutím na buňku s číslem se spustí `dialog_content` ve kterém je k vidění obsah.

2. Odemknutí okének dle data
- Aplikace kontroluje aktuální datum pomocí třídy `Calendar`.
- Okénka jsou odemčena pouze tehdy, pokud je měsíc prosinec a aktuální den je roven nebo větší než číslo okénka.
 
![image](https://github.com/user-attachments/assets/1b51c44f-1b58-4299-bbf8-77ffd4a65fc6)

3. Přehrávání hudby
- Používá se třída `MediaPlayer` k přehrávání zvuků uložených ve složce `res/raw`.
- Tlačítka pro přehrání/zastavení hudby se zobrazují jen pro vybrané dny

4. Dialogové okno s obsahem dne
- Při kliknutí na okénko se zobrazí dialog s citátem, obrázkem, animací či ovládáním hudby

## Přidání zdrojů do projektu
1. Přidání obrázků
- Umístění obrázků do složky `res/drawable`
- Pojmenovat soubory popisně, abychom věděli jasně, jaký je tento obrázek (např. `present` a `present1`)
- použijeme obrázky v kódu:
![image](https://github.com/user-attachments/assets/b0455c44-2a1d-4b0e-87fe-b3311e7acfa8)

2. Přidání hudby
- Stáhneme si požadovanou hudbu ve formátu MP3/WAV
- Umístíme zvukové soubory do složky `res/raw`
- Pojmenuje tyto zvukové soubory (např. `song1`, `valasi`)
- Použijeme v kódu:
![image](https://github.com/user-attachments/assets/3d5ba6fd-3db8-4648-a9fd-68802d48f45d)

3. Práce s animacemi
Animovaný vánoční stromek je definován jako `AnimationDrawable`
- Jednotlivé snímky animace se musí vložit do složky `drawable`
- Dále se vytvoří XML soubor, konkrétně v této aplikace `tree_animation.xml` a to ve složce `drawable`:
![image](https://github.com/user-attachments/assets/73b1d6c2-e665-420f-bb7f-fa319ceb261c)

- použijeme animaci:

![image](https://github.com/user-attachments/assets/99c0beff-ecfb-4949-8b59-4f4aa27c5885)

4. Citáty v dialogovém okénku
- Texty je nutno uložit v `strings.xml`

## Omezování funkcionalit na prosinec
Aby se aplikace aktivovala pouze v prosinci, používáme následující logiku:

![image](https://github.com/user-attachments/assets/4cb56dfd-3548-450a-a0ce-ec49c405439a)

## Klíčové soubory
### MainActivity
Obsahuje hlavní logiku pro správu kalendáře a zobrazení obsahu dne.

### DayItem
Třída reprezentuje jeden den v kalendáři. Obsahuje atributy jako:
- `day` - číslo dne
- `content` - citát nebo text
- `soundResId` - ID zvuku
- `showTree`, `showPresent` - logické hodnoty pro zobrazení jednotlivých prvků

### layout/dialog_content.xml
Definuje vzhled dialogového okna pro jednotlivé dny. Obsahuje obrázky, texty a ovládací prvky.
Layout je vytvořen pomocí `LinearLayout` s několika podřízenými komponentami.
Jsou zde hlavní prvky jako je:
- Vánoční stromek
- Dáreček 1 a 2
- Valaši
- Různé obrázky (úklid, Štedrý den, Merry X-mas)
- Citáty a texty pro jednotlivé dny

Každý prvek je reprezentován samostatným `ImageView` a vlastním `id`.
Jejich viditelnost je řízena pomocí přes příkazy jako `showValasi`, `showWish` či `showPresent` v `MainActivity`.
Pro všechny citáty je použito `id/quoteTextView`v `dialog_content.xml`
Textová oblast je dynamicky načtena z pole `quotes` a přiřazena podle aktuálního pole v `MainActivity`. Dále byly vytvořeny tlačítka `přehrát` a `zastavit`. Mají dynamickou viditelnost- tzn. že se zobrazují pouze specifické dny. K tomu slouží `android:visibility="gone"`.

### MainActivity - Dynamické řízení dialogu
Zobrazení dialogu pomocí `showDayContent(dayItem: DayItem)`

**Kroky**
1. Spuštení `dialog_content.xml`

![image](https://github.com/user-attachments/assets/aa1c4440-91f4-42c5-9628-8e394cb2b1ea)
- tento layout je připojen jako poheld k dialogu

2. Přístup k prvkům layoutu
- pomocí `findViewById` jsou získany reference na jednotlivé komponenty

3. Dynamické nastavování viditelnosti
Každý den v kalendáři má specifický obsah, který je určen přes parametry v objektu `DayItem`. Na základě těchto hodnot se nastavuje viditelnost a obsah komponent.

![image](https://github.com/user-attachments/assets/61542424-d2c3-4ef9-92eb-7d178f263be5)

- Pokud je stromek pro daný den aktivní (`showTree`), nastaví se animace a viditelnost na `VISIBLE`.
- V opačném případě se skryje (`GONE`).

4. Nastavení textu citátu
- `quoteTextView.text = dayItem.content`
- Text citátu je přiřazen podle hodnoty `content` objektu `DayItem`.

5. Přidání tlačítek pro přehrávání hudby

![image](https://github.com/user-attachments/assets/31c8c0dd-1615-4386-bd28-c70a9a0648f2)

- Viditelnost tlačítek: Zobrazuje se pouze pro dny s nastaveným zvukovým souborem (`soundResId`).

6. Zobrazení dialogu

![image](https://github.com/user-attachments/assets/7e44a5fd-4ed6-4702-8157-b9d38345b52a)

- Po kliknutí na tlačítko "Zavřít" se dialog zavře a hudba se zastaví.
- Po kliknutí na tlačítko "Sdílet" se vyvolá metoda `ShareContent`, která umožní sdílení obsahu v dalších aplikacích (ale pouze text).

Metoda `shateContent`

![image](https://github.com/user-attachments/assets/dc12779b-0036-4877-8473-0bbb70595015)
- typ obsahu nastaven na `text/plain` a tzn. že sdílený obsah je textový
- obsah dne (`content`) je vložen do záměru pomocí `Intent.EXTRA_TEXT`
- pomocí `Intent.createChooser` se uživateli zobrazí seznam aplikací, které mohou obsah sdílet.

7. Hudba- přehrávání a zastavení
Hudba je implementována pomocí třídy `MediaPlayer`

![image](https://github.com/user-attachments/assets/c4370b78-75a3-44e2-b304-20ccd0788698)
- přehrávání hudby: vytvoří se nový objekt `MediaPlayer` a spustí přehrávání

![image](https://github.com/user-attachments/assets/5dac5955-10fa-4fcb-b16d-1306085dccc6)
- aktuální přehrávač se zastaví a uvolní se zdroje 


### DayItem
Aby prezentace dat a logiky jednotlivých dnů fungovala správně, je potřeba správně nastavit DayItem. To je datová třída, která slouží k reprezentaci jednotlivých dnů v adventní aplikaci. Obsahuje vlastnosti, které popisují stav, obsah a specifické vlastnosti jednotlivých dnů v kalendáři, kdy se mají jaké prvky zobrazovat apod.
V této třídě se musí použít všechny `val` příkazy, které byly použity v `MainActivity`. `Val` označuje, že tyto vlastnosti objektu jsou neměnné. To je např. `showPresent`, `showUklid`, `showWish` nebo `showValasi`. Dále se nastaví také neměnná vlastnost/proměnná pro `day`, `isUnlocked`, `content` a `soundResId`. V kontextu třídy `DayItem` to znamená, že hodnoty těchto vlastností se nastaví při vytvoření instance a nelze je později změnit. 






