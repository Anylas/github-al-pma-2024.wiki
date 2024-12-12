# **🎄 Vánoční Adventní Kalendář 🎁**

Popis aplikace: Aplikace, která stimuluje fyzický adventní kalendář, který mají děti jako okénka s čokoládou, nebo nějakými věcmi na každý den od 1 do 24 prosince před příchodem Ježíška. 

Tato aplikace bude obsahovat např. tyto aktivity: 
- Vánoční citát.
- Krátkou kolední melodii.
- Obrázek vánoční dekorace.
- Rychlý recept na vánoční cukroví.
- Fyzické aktivity (dřepy, kotrmelce, apod.)

## Funkce aplikace:

1. Hlavní obrazovka:

Mřížka s 24 políčky (pro každý den adventu).
Políčka se odemykají pouze v aktuální den.

2. Obsah políčka:
- Text (např. vánoční citát nebo tip na sváteční pohodu).
- Obrázky (vánoční stromeček, dárky apod.).
- Zvuková stopa (krátký vánoční zvonek nebo část koledy).

3.Zábavné doplňky
- Možnost sdílet obsah na sociálních sítích (např. sdílení citátu).
- Animace při odemykání políčka (např. vločky nebo blikající světla).

4. Přídavné doplňky 
- Uložení stavu- lokální ukládání (SharedPreferences) pro sledování, která políčka už byla otevřena.

## Struktura aplikace

1. Hlavní obrazovka:
- RecyclerView se zobrazením mřížky (např. GridLayoutManager).
- Každá buňka představuje jedno políčko kalendáře.
- Kliknutím na buňku se spustí animace a zobrazí detail.¨

2. Detailní obrazovka
- Dialog nebo nová aktivita zobrazující obsah políčka.
- Možnost přehrát zvuk, zobrazit obrázek nebo text.

3. Zdroje obsahu:
- Texty: Uložte citáty a tipy v strings.xml nebo jednoduchém JSON souboru.
- Obrázky: Skladujte v res/drawable.
- Zvuky: Uložte ve formátu MP3/WAV v res/raw.

## Implementační kroky

1. Hlavní obrazovka
- Implementovat RecyclerView s GridLayoutManager (např. 4x6 mřížka).
- U každé položky kontrola datumu a zobrazení políčko jako zamčené (např. šedá barva), pokud není aktuální.
Otevírání políčka:

Kliknutím na dostupné políčko zobrazíte obsah.
Zamčené políčko zobrazí toast s hláškou „Ještě není čas!“.
Uložení stavu:

Použijte SharedPreferences pro ukládání stavu otevřených políček.
Vánoční doplňky:

Přidejte animace: Např. animace sněhových vloček pomocí knihovny Lottie.
Zvuky: Použijte MediaPlayer k přehrání krátkých melodií.

# Postup vzniku aplikace

1. Vytvoření projektu v Android Studiu:
- Otevřít Android Studio a zvolit New Project.
- Vybrat Empty New Activity.
