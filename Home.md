
# Automat na mince – konzolová aplikace v C#

## 1. Popis problému a zadání

Cílem projektu je vytvořit jednoduchou konzolovou aplikaci v programovacím jazyce C#, která simuluje automat na mince.

Uživatel si může zobrazit nabídku produktů, vybrat požadovaný produkt, potvrdit nákup a zaplatit pomocí mincí. Automat kontroluje správnost vstupů a umožňuje zrušit nákup nebo platbu.

### Cíl projektu

Cílem je vytvořit funkční program, který bude jednoduchý na používání a bude správně reagovat na běžné i nesprávné vstupy uživatele.

### Požadavky na výslednou aplikaci

- Zobrazení hlavního menu.
- Zobrazení nabídky produktů a jejich cen.
- Výběr produktu podle čísla.
- Kontrola správnosti zadaného čísla.
- Možnost potvrdit nebo zrušit nákup.
- Platba pomocí mincí v hodnotě 1, 2, 5, 10 a 20 Kč.
- Kontrola platnosti vložených mincí.
- Možnost zrušit platbu.
- Vrácení vložených peněz při zrušení platby.
- Výpočet a zobrazení vrácené částky při přeplatku.
- Možnost opakovaného používání programu.

### Omezení aplikace

Program je vytvořen jako konzolová simulace. Nepracuje se skutečnými penězi ani fyzickým automatem. Nabídka produktů a jejich ceny jsou předem nastavené v programu.

Aplikace neobsahuje správu skladových zásob ani statistiky prodeje.

---

## 2. Rozbor řešení a plán vývoje

Projekt byl vytvářen postupně. Nejprve vzniklo základní menu a nabídka produktů. Poté byla doplněna možnost nákupu, výběr produktu, potvrzení nákupu a platba mincemi.

Jednotlivé části programu byly postupně upravovány a testovány.

### 2.1 Použité principy programování

| Princip | Využití v projektu |
|---|---|
| Proměnné | Ukládání ceny, vložených peněz a volby uživatele |
| Pole | Ukládání názvů produktů a jejich cen |
| Podmínky `if` | Kontrola správnosti vstupu |
| Cyklus `while` | Opakování menu a platby |
| Cyklus `for` | Zobrazení nabídky produktů |
| `switch` | Vyhodnocení volby v menu a potvrzení nákupu |
| Metody | Rozdělení programu na menší části |
| `TryParse` | Bezpečné převedení textového vstupu na číslo |

### 2.2 Plán vývoje

| Etapa | Obsah | Stav |
|---|---|---|
| 1 | Základní menu a nabídka produktů | Hotovo |
| 2 | Výběr produktu a platba mincemi | Hotovo |
| 3 | Potvrzení nákupu a komentáře v kódu | Hotovo |
| 4 | Úpravy metod a kontrola vstupů | Hotovo |
| 5 | Závěrečné testování a dokumentace | Probíhá |

### 2.3 Průběh nákupu

1. Uživatel otevře hlavní menu.
2. Vybere možnost nákupu.
3. Zvolí produkt z nabídky.
4. Program zobrazí název a cenu produktu.
5. Uživatel potvrdí nebo zruší nákup.
6. Pokud nákup potvrdí, začne platba.
7. Program kontroluje vložené mince.
8. Po zaplacení zobrazí případnou vrácenou částku.
9. Program se vrátí do hlavního menu.

### 2.4 Použité metody

| Metoda | Účel |
|---|---|
| `ZobrazitChybu()` | Zobrazení chybové zprávy |
| `ZobrazitNabidku()` | Zobrazení produktů a cen |
| `VybratProdukt()` | Výběr produktu uživatelem |
| `PotvrditNakup()` | Potvrzení nebo zrušení nákupu |
| `Zaplatit()` | Zpracování platby |
