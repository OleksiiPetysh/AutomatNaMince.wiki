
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


---

## 3. Implementace programu

Program je napsán v programovacím jazyce C#. Jednotlivé části programu jsou rozděleny do metod, které zajišťují konkrétní úkoly. Díky tomu je program přehlednější a jednodušší na úpravu.

### 3.1 Datové struktury

Pro uložení produktů a jejich cen používáme dvě jednorozměrná pole.

```csharp
string[] produkty = { "Voda", "Cola", "Cokolada", "Chipsy" };
int[] ceny = { 15, 25, 20, 30 };
```

Pole `produkty` obsahuje názvy produktů a pole `ceny` obsahuje jejich ceny.

Obě pole mají stejné pořadí. Například produkt na indexu 0 je Voda a jeho cena na stejném indexu je 15 Kč.

| Index | Produkt | Cena |
|---|---|---|
| 0 | Voda | 15 Kč |
| 1 | Cola | 25 Kč |
| 2 | Cokolada | 20 Kč |
| 3 | Chipsy | 30 Kč |

### 3.2 Hlavní menu

Hlavní menu zobrazuje tři možnosti:

1. Zobrazit nabídku.
2. Koupit produkt.
3. Ukončit program.

Pro opakované zobrazování menu používáme cyklus `while`. Výběr uživatele vyhodnocujeme pomocí příkazu `switch`.

### 3.3 Výběr produktu

Výběr produktu zajišťuje metoda `VybratProdukt()`.

Metoda zobrazí nabídku a požádá uživatele o zadání čísla produktu.

Pomocí `int.TryParse()` kontroluje, zda uživatel zadal číslo. Následně ověřuje, zda se číslo nachází v rozsahu nabídky.

Uživatel může zadáním čísla 0 nákup zrušit.

### 3.4 Potvrzení nákupu

Metoda `PotvrditNakup()` umožňuje uživateli rozhodnout, zda chce pokračovat k platbě, nebo nákup zrušit.

Používáme příkaz `switch`:
- Volba 1 znamená pokračování k platbě.
- Volba 2 znamená zrušení nákupu.

Metoda vrací hodnotu `true` nebo `false`.

### 3.5 Platba mincemi

Platbu zajišťuje metoda `Zaplatit()`.

Uživatel může vložit mince v hodnotě 1, 2, 5, 10 a 20 Kč.

Proměnná `zaplaceno` uchovává celkovou vloženou částku. Cyklus `while` pokračuje, dokud není dosažena požadovaná cena.

Pokud uživatel zadá 0, platba se zruší a program zobrazí částku, která se vrací.

Pokud uživatel zaplatí více, než produkt stojí, program vypočítá vrácenou částku.

### 3.6 Ošetření chybových vstupů

Program kontroluje vstupy uživatele na několika místech.

Používáme například:
- `string.IsNullOrWhiteSpace()` pro kontrolu prázdného vstupu.
- `int.TryParse()` pro kontrolu číselného vstupu.
- Podmínky pro kontrolu rozsahu čísla produktu.
- `switch` pro kontrolu povolených možností.

Při nesprávném vstupu program zobrazí chybovou zprávu a umožní uživateli zadat hodnotu znovu.


---

## 4. Uživatelská příručka a testování

### 4.1 Spuštění programu

Program spustíme v terminálu pomocí příkazu:

```bash
dotnet run
```

Po spuštění se zobrazí uvítací zpráva a hlavní menu.

### 4.2 Návod k použití

1. Spusťte program.
2. V hlavním menu vyberte možnost 1 pro zobrazení nabídky.
3. Pro nákup vyberte možnost 2.
4. Zadejte číslo požadovaného produktu.
5. Zkontrolujte název a cenu produktu.
6. Potvrďte nákup volbou 1 nebo jej zrušte volbou 2.
7. Při platbě vkládejte povolené mince: 1, 2, 5, 10 nebo 20 Kč.
8. Po zaplacení program zobrazí případnou vrácenou částku.
9. Pro ukončení programu vyberte možnost 3.

### 4.3 Testovací scénáře

Při testování ověřujeme správné fungování programu a jeho reakce na nesprávné vstupy.

| Test | Vstup | Očekávaný výsledek |
|---|---|---|
| Zobrazení nabídky | 1 | Zobrazí se produkty a ceny |
| Zahájení nákupu | 2 | Otevře se výběr produktu |
| Platný výběr | 1 | Vybere se Voda |
| Neplatný výběr | 9 | Zobrazí se chybová zpráva |
| Text místo čísla | abc | Zobrazí se chybová zpráva |
| Zrušení výběru | 0 | Nákup se zruší |
| Potvrzení nákupu | 1 | Pokračuje se k platbě |
| Zrušení nákupu | 2 | Nákup se zruší |
| Neplatná mince | 7 | Mince je odmítnuta |
| Zrušení platby | 0 | Vložené peníze se vrátí |
| Přeplatek | Částka vyšší než cena | Zobrazí se vrácená částka |
| Ukončení programu | 3 | Program se ukončí |

### 4.4 Ukázka správného průběhu

Příklad nákupu vody za 15 Kč:

```text
Vybral sis: Voda
Cena: 15 Kc

1. Pokracovat k platbe
2. Zrusit nakup
Vyber moznost: 1

Zbyva zaplatit: 15 Kc
Vloz minci (1, 2, 5, 10, 20) nebo 0 pro storno: 20

Platba uspesna!
Vracena castka: 5 Kc
Dekujeme za nakup!
```

### 4.5 Ukázka nesprávného vstupu

Pokud uživatel zadá neplatné číslo produktu nebo nepovolenou minci, program zobrazí chybovou zprávu a umožní opakovat zadání.

Příklad:

```text
Vyber cislo produktu: abc
Musis zadat cislo!
Zkus to znovu nebo zadej 0 pro zruseni.
```

Skutečné snímky obrazovky z testování budou doplněny po ověření programu.
