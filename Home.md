
# Automat na mince – konzolová aplikace v C#

## 1. Popis problému a zadání

Cílem projektu je vytvořit jednoduchou konzolovou aplikaci v programovacím jazyce C#, která simuluje automat na mince.

Uživatel si může zobrazit nabídku produktů, vybrat požadovaný produkt, potvrdit nákup a zaplatit pomocí mincí. Automat kontroluje správnost vstupů a umožňuje zrušit nákup nebo platbu.

### 1.1 Cíl projektu

Cílem je vytvořit funkční program, který bude jednoduchý na používání a bude správně reagovat na běžné i nesprávné vstupy uživatele.

### 1.2 Požadavky na výslednou aplikaci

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

### 1.3 Omezení aplikace

Program je vytvořen jako konzolová simulace. Nepracuje se skutečnými penězi ani fyzickým automatem.

Nabídka produktů a jejich ceny jsou předem nastavené v programu.

Aplikace neobsahuje správu skladových zásob ani statistiky prodeje.

---

## 2. Rozbor řešení a plán vývoje

Projekt byl vytvářen postupně. Nejdříve vznikla základní funkční verze programu a následně byly přidávány další funkce a kontroly vstupů.

### 2.1 Použité principy programování

| Princip | Využití v projektu |
|---|---|
| Proměnné | Ukládání vstupů uživatele a zaplacené částky. |
| Pole | Uložení názvů produktů a jejich cen. |
| Podmínky | Kontrola správnosti vstupů a průběhu nákupu. |
| Cykly | Opakování hlavního menu, výběru produktu a platby. |
| Metody | Rozdělení programu na menší a přehlednější části. |
| Switch | Vyhodnocení možností menu a potvrzení nákupu. |
| TryParse | Bezpečné převádění textového vstupu na číslo. |

### 2.2 Plán vývoje

| Etapa | Obsah | Stav |
|---|---|---|
| 1 | Vytvoření základního menu a nabídky produktů. | Dokončeno |
| 2 | Výběr produktu a platba mincemi. | Dokončeno |
| 3 | Komentáře a potvrzení nákupu. | Dokončeno |
| 4 | Úpravy metod, kontrol vstupů a zjednodušení podmínek. | Dokončeno |
| 5 | Závěrečné testování a dokončení dokumentace. | Probíhá |

### 2.3 Průběh vývoje

Program byl vytvářen postupně. Po každé důležitější změně byla ověřena jeho funkčnost.

Během vývoje byly opakované části kódu rozděleny do samostatných metod. Bylo také upraveno zpracování vstupů a vyhodnocování jednotlivých možností pomocí konstrukce `switch`.

Jednotlivé změny byly ukládány do GitHub repozitáře pomocí samostatných commitů.

### 2.4 Průběh nákupu

Základní průběh nákupu:

1. Spuštění programu.
2. Zobrazení hlavního menu.
3. Výběr možnosti nákupu.
4. Zobrazení nabídky produktů.
5. Výběr produktu.
6. Potvrzení nebo zrušení nákupu.
7. Vložení mincí.
8. Kontrola vložených mincí.
9. Dokončení platby nebo její zrušení.
10. Zobrazení výsledku a návrat do hlavního menu.

### 2.5 Použité metody

Program obsahuje několik samostatných metod:

| Metoda | Účel |
|---|---|
| `ZobrazitChybu()` | Zobrazení chybové zprávy červenou barvou. |
| `ZobrazitNabidku()` | Zobrazení dostupných produktů a jejich cen. |
| `VybratProdukt()` | Výběr produktu a kontrola zadaného čísla. |
| `PotvrditNakup()` | Potvrzení nebo zrušení nákupu. |
| `Zaplatit()` | Zpracování platby, kontrola mincí a výpočet vrácené částky. |

---

## 3. Implementace programu

Program je vytvořen v jazyce C# jako konzolová aplikace.

### 3.1 Datové struktury

Pro uložení produktů a jejich cen používáme dvě jednorozměrná pole:

```csharp
string[] produkty = { "Voda", "Cola", "Cokolada", "Chipsy" };
int[] ceny = { 15, 25, 20, 30 };
```

První pole obsahuje názvy produktů a druhé pole obsahuje jejich ceny.

Obě pole mají stejné pořadí. Díky tomu můžeme pomocí stejného indexu získat název produktu i jeho cenu.

| Index | Produkt | Cena |
|---|---|---|
| 0 | Voda | 15 Kč |
| 1 | Cola | 25 Kč |
| 2 | Cokolada | 20 Kč |
| 3 | Chipsy | 30 Kč |

### 3.2 Hlavní menu

Hlavní menu umožňuje uživateli vybrat jednu ze tří možností:

1. Zobrazit nabídku.
2. Koupit produkt.
3. Ukončit program.

Menu je umístěno v cyklu `while`, takže se po dokončení jednotlivých operací znovu zobrazí.

Pro vyhodnocení volby používáme konstrukci `switch`.

```csharp
switch (volba)
{
    case "1":
        ZobrazitNabidku(produkty, ceny);
        break;

    case "2":
        // Zahajeni nakupu
        break;

    case "3":
        konec = true;
        break;

    default:
        ZobrazitChybu("Neplatna volba!");
        break;
}
```

### 3.3 Výběr produktu

Výběr produktu zajišťuje metoda `VybratProdukt()`.

Nejprve se zobrazí nabídka produktů. Uživatel zadá číslo produktu.

Program kontroluje:

- Zda uživatel zadal číslo.
- Zda číslo odpovídá některému produktu.
- Zda uživatel nezvolil možnost zrušení nákupu.

Pro kontrolu číselného vstupu používáme `int.TryParse()`.

Pokud je vstup nesprávný, program zobrazí chybovou zprávu a umožní uživateli zadat hodnotu znovu.

Při zrušení výběru metoda vrátí hodnotu `-1`.

### 3.4 Potvrzení nákupu

Po výběru produktu program zobrazí jeho název a cenu.

Uživatel má dvě možnosti:

- 1 – pokračovat k platbě.
- 2 – zrušit nákup.

Metoda `PotvrditNakup()` používá cyklus `while` a konstrukci `switch`.

Metoda vrací hodnotu `true`, pokud uživatel chce pokračovat, nebo `false`, pokud chce nákup zrušit.

### 3.5 Platba mincemi

Platbu zajišťuje metoda `Zaplatit()`.

Automat přijímá následující mince:

- 1 Kč
- 2 Kč
- 5 Kč
- 10 Kč
- 20 Kč

Program si ukládá celkovou vloženou částku do proměnné `zaplaceno`.

```csharp
int zaplaceno = 0;
```

Platba probíhá v cyklu `while`, který pokračuje, dokud vložená částka nedosáhne ceny produktu.

Při každém kroku program zobrazí, kolik peněz ještě zbývá zaplatit.

Pokud uživatel vloží nepovolenou minci, program zobrazí chybovou zprávu a požádá o nový vstup.

Zadáním čísla 0 může uživatel platbu zrušit. Program následně zobrazí částku, kterou vrací.

Pokud uživatel zaplatí více, než je cena produktu, automat vypočítá přeplatek:

```csharp
zaplaceno - cena
```

Po úspěšném dokončení platby program zobrazí potvrzení nákupu a vrácenou částku.

### 3.6 Ošetření chybných vstupů

Kontrola vstupů je důležitou součástí programu.

Používáme například:

- `string.IsNullOrWhiteSpace()` – kontrola prázdného vstupu.
- `int.TryParse()` – kontrola, zda lze vstup převést na celé číslo.
- Podmínky `if` – kontrola rozsahu a správnosti hodnot.
- `switch` – vyhodnocení jednotlivých možností.

Při nesprávném zadání program nespadne, ale zobrazí chybovou zprávu a umožní uživateli pokračovat.

### 3.7 Opakované používání programu

Hlavní menu je umístěno v cyklu `while`.

Díky tomu může uživatel po dokončení nebo zrušení nákupu pokračovat v používání automatu.

Program se ukončí až po výběru možnosti 3.

---

## 4. Uživatelská příručka

### 4.1 Spuštění programu

Program spustíme ve Visual Studio Code pomocí příkazu:

```bash
dotnet run
```

Po spuštění se zobrazí uvítací zpráva a hlavní menu automatu.

### 4.2 Hlavní menu

Uživatel má na výběr tři možnosti:

1. Zobrazit nabídku – zobrazí dostupné produkty a jejich ceny.
2. Koupit produkt – zahájí výběr produktu a nákup.
3. Konec – ukončí program.

### 4.3 Výběr produktu

Po zvolení možnosti nákupu se zobrazí nabídka:

| Číslo | Produkt | Cena |
|---|---|---|
| 1 | Voda | 15 Kč |
| 2 | Cola | 25 Kč |
| 3 | Cokolada | 20 Kč |
| 4 | Chipsy | 30 Kč |

Uživatel zadá číslo požadovaného produktu.

Zadáním čísla 0 může nákup zrušit.

### 4.4 Potvrzení nákupu

Po výběru produktu program zobrazí jeho název a cenu.

Uživatel může pokračovat k platbě nebo nákup zrušit.

### 4.5 Platba mincemi

Automat přijímá mince v hodnotě 1, 2, 5, 10 a 20 Kč.

Program průběžně zobrazuje, kolik peněz ještě zbývá zaplatit.

Zadáním čísla 0 lze platbu zrušit. V takovém případě program zobrazí vracenou částku.

Při úspěšné platbě program vypočítá případný přeplatek a zobrazí potvrzení nákupu.

### 4.6 Ukončení programu

Program ukončíme výběrem možnosti 3 v hlavním menu.

---

## 5. Testování programu

Program je potřeba ověřit pomocí různých vstupů, aby bylo možné zkontrolovat správnost jeho funkcí.

### 5.1 Testovací scénáře

| Test | Vstup | Očekávaný výsledek |
|---|---|---|
| Zobrazení nabídky | 1 | Zobrazí se všechny produkty a ceny. |
| Zahájení nákupu | 2 | Zobrazí se nabídka produktů. |
| Platný výběr | 1 | Vybere se voda. |
| Neplatný výběr | abc | Zobrazí se chybová zpráva. |
| Číslo mimo rozsah | 8 | Zobrazí se chybová zpráva. |
| Zrušení výběru | 0 | Nákup se zruší. |
| Potvrzení nákupu | 1 | Program pokračuje k platbě. |
| Zrušení nákupu | 2 | Nákup se zruší. |
| Platná mince | 10 | Částka se přičte k zaplaceným penězům. |
| Neplatná mince | 3 | Zobrazí se chybová zpráva. |
| Zrušení platby | 0 | Platba se zruší a peníze se vrátí. |
| Přeplatek | Vložení vyšší částky | Program vypočítá vrácenou částku. |
| Prázdný vstup | Enter | Zobrazí se chybová zpráva. |
| Ukončení programu | 3 | Program se ukončí. |

### 5.2 Příklad běžného průběhu

Příklad nákupu vody za 15 Kč:

```text
Vitejte v automatu na mince!

==============================
       AUTOMAT NA MINCE
==============================

1. Zobrazit nabidku
2. Koupit produkt
3. Konec

Vyber moznost: 2

--- NABIDKA ---

1. Voda - 15 Kc
2. Cola - 25 Kc
3. Cokolada - 20 Kc
4. Chipsy - 30 Kc

Vyber cislo produktu: 1

Vybral sis: Voda
Cena: 15 Kc

1. Pokracovat k platbe
2. Zrusit nakup

Vyber moznost: 1

Zbyva zaplatit: 15 Kc
Vloz minci: 10

Zbyva zaplatit: 5 Kc
Vloz minci: 5

Platba uspesna!
Vracena castka: 0 Kc
Dekujeme za nakup!
```

### 5.3 Příklad chybného vstupu

Pokud uživatel zadá neplatný vstup, program zobrazí chybovou zprávu a umožní opakovat zadání.

Příklad:

```text
Vyber cislo produktu: abc

Musis zadat cislo!
Zkus to znovu nebo zadej 0 pro zruseni.
```

### 5.4 Dokumentace testování

Následující snímky obrazovky dokumentují funkčnost programu při běžném používání i při zadání nesprávných vstupů.

**Obrázek 1 – Hlavní menu programu**

Zobrazení hlavního menu po spuštění aplikace.
<img width="706" height="408" alt="image" src="https://github.com/user-attachments/assets/d1506907-daea-4283-8b4b-ce7f1df3adb3" />


**Obrázek 2 – Nabídka produktů**

Zobrazení dostupných produktů a jejich cen.
<img width="325" height="241" alt="image" src="https://github.com/user-attachments/assets/227e2ffb-bdfb-4813-aa05-e5988c07155a" />


**Obrázek 3 – Výběr a potvrzení produktu**

Ukázka výběru produktu a potvrzení nákupu.
<img width="520" height="290" alt="image" src="https://github.com/user-attachments/assets/00aa4e63-61d8-4d9e-8f2a-4832d0a7e3ad" />

**Obrázek 4 – Úspěšná platba**

Ukázka vložení mincí, dokončení platby a zobrazení vrácené částky.
<img width="442" height="295" alt="image" src="https://github.com/user-attachments/assets/6997f107-be3d-4bd9-914a-636a780e1eb4" />

**Obrázek 5 – Chybné zadání**

Ukázka reakce programu na nesprávný vstup, například zadání textu místo čísla nebo nepovolené mince.
<img width="366" height="689" alt="image" src="https://github.com/user-attachments/assets/e1cc8a42-fe8c-4851-9912-672e22020982" />

**Obrázek 6 – Zrušení nákupu nebo platby**

Ukázka zrušení nákupu nebo platby a vrácení vložených peněz.
<img width="287" height="578" alt="image" src="https://github.com/user-attachments/assets/a97fc53f-951e-4840-a9f9-a4b37de11ee1" />
<img width="450" height="505" alt="image" src="https://github.com/user-attachments/assets/92d4a990-2b29-421f-839f-593eccea143a" />

---

## 6. Závěr projektu

Cílem projektu bylo vytvořit konzolovou aplikaci v jazyce C#, která simuluje automat na mince.

Program umožňuje zobrazit nabídku produktů, vybrat produkt, potvrdit nákup a zaplatit pomocí povolených mincí.

Během vývoje byly procvičeny základní programovací konstrukce jazyka C#, zejména proměnné, pole, podmínky, cykly, metody a konstrukce `switch`.

Důležitou součástí projektu bylo také ošetření chybných vstupů pomocí `int.TryParse()` a dalších kontrol.

Program byl postupně upravován a jeho změny byly ukládány do GitHub repozitáře pomocí commitů.

Výsledkem je jednoduchá konzolová aplikace, která splňuje stanovené požadavky projektu.
