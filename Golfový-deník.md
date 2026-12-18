# ⛳ Golfový deník – dokumentace

**Autorka:** Natálie Slabá
**Jazyk:** C# (.NET, konzolová aplikace)

---

## 1. Popis problému a zadání

Hraju golf a po každém kole si zapisuju, kolik jsem potřebovala ran. Chtěla jsem mít program, který mi z těch čísel rychle řekne, jak se mi daří.

**Co program řeší:**
- uloží počty ran z **1 až 100 golfových kol**, které zadám,
- najde **nejlepší výsledek** – v golfu je lepší méně ran, takže nejlepší je **minimum** – a vypíše, ve kterém kole padl,
- spočítá **aritmetický průměr** ze všech kol,
- najde **nejhorší výsledek** (maximum) a jeho kolo,
- porovná průměr s **parem 72** (běžný par 18jamkového hřiště),
- vykreslí **barevný graf** počtu ran v každém kole.

**Omezení programu:**
- počet kol musí být celé číslo **od 1 do 100**,
- počet ran v jednom kole musí být celé číslo **od 55 do 110**,
- data se neukládají do souboru – po ukončení programu se ztratí.

---

## 2. Rozbor řešení (algoritmizace)

### Hlavní myšlenka

Celý program běží v cyklu `while`. Po každém průchodu se zeptá, jestli ho chci spustit znovu. V jednom průchodu program:

1. načte počet kol (kontrola pomocí `TryParse` a rozsahu),
2. postupně načte počet ran v každém kole a uloží je do pole,
3. vypíše evidenci všech kol,
4. jedním průchodem pole najde minimum, maximum a spočítá součet (z něj průměr),
5. vykreslí barevný graf.

### Vývojový diagram

```mermaid
flowchart TD
    A([Start]) --> B[Vymazání konzole, hlavička]
    B --> C[/Načti počet kol n/]
    C --> D{Je to číslo<br>od 1 do 100?}
    D -- ne --> E[Červená chybová hláška] --> C
    D -- ano --> F[Vytvoř pole myRounds o velikosti n]
    F --> G[/Načti počet ran v i-tém kole/]
    G --> H{Je to číslo<br>od 55 do 110?}
    H -- ne --> I[Červená chybová hláška] --> G
    H -- ano --> J[Ulož do myRounds i]
    J --> K{Zadána<br>všechna kola?}
    K -- ne --> G
    K -- ano --> L[Výpis evidence]
    L --> M[Najdi minimum, maximum, součet a průměr]
    M --> N[Výpis výsledků]
    N --> O[Vykresli barevný graf]
    O --> P[/Chceš znovu? a = ano/]
    P -- a --> B
    P -- cokoli jiného --> Q([Konec])
```

### Použité datové struktury a proměnné

| Proměnná | Typ | Co obsahuje |
|---|---|---|
| `myRounds` | `int[]` (jednorozměrné pole) | počty ran v jednotlivých kolech; `myRounds[0]` je 1. kolo, `myRounds[1]` je 2. kolo atd. |
| `n` | `int` | počet kol (velikost pole) |
| `lowerBound`, `upperBound` | `int` | povolený rozsah ran v jednom kole (55 a 110) |
| `min`, `max` | `int` | nejmenší a největší počet ran |
| `posMin`, `posMax` | `int` | index (pozice) prvního minima a maxima v poli |
| `soucet` | `int` | součet všech ran |
| `prumer` | `double` | průměrný počet ran (s desetinnými místy) |
| `par` | `int` | par hřiště (72) pro srovnání |
| `again` | `string` | odpověď, jestli spustit program znovu |

Index v poli začíná od 0, ale kola číslujeme od 1, proto všude vypisuju `i + 1` (a `posMin + 1`, `posMax + 1`).

### Klíčové části kódu

**Ošetření vstupu (`TryParse` + kontrola rozsahu)** – dokud nezadám správné číslo, program se ptá znovu a nespadne:

```csharp
int n;
while(!int.TryParse(Console.ReadLine(), out n) || n < 1 || n > 100)
{
    Console.ForegroundColor = ConsoleColor.Red;
    Console.Write("Nezadali jste celé číslo od 1 do 100. Zadejte počet kol znovu: ");
    Console.ResetColor();
}
```

**Načtení kol do pole** – cyklem `for` projdu všechna kola a každé zkontroluju:

```csharp
for (int i = 0; i < myRounds.Length; i++)
{
    Console.Write($"Počet ran v {i + 1}. kole: ");
    int rany;
    while(!int.TryParse(Console.ReadLine(), out rany) || rany < lowerBound || rany > upperBound)
    {
        // chybová hláška
    }
    myRounds[i] = rany;
}
```

**Hledání minima, maxima a součtu** – na začátku si myslím, že minimum i maximum je první kolo. Pak procházím pole, přičítám rány do součtu a když najdu menší (větší) číslo, zapamatuju si ho i s pozicí:

```csharp
for (int i = 0; i < n; i++)
{
    soucet += myRounds[i];

    if (myRounds[i] > max)
    {
        max = myRounds[i];
        posMax = i;
    }

    if (myRounds[i] < min)
    {
        min = myRounds[i];
        posMin = i;
    }
}
```

**Průměr** – součet vydělím počtem kol. Musím použít `(double)`, jinak by C# dělil celočíselně a zahodil desetinná místa:

```csharp
double prumer = (double)soucet / n;
```

**Více kol se stejným výsledkem** – nejlepší (nebo nejhorší) výsledek může padnout ve více kolech, proto pole projdu ještě jednou a vypíšu všechna kola, kde `myRounds[i] == min`.

**Graf** – každé kolo je jeden řádek. Délka sloupce je `počet ran − 50`, aby se graf vešel na obrazovku. Barvu volím podle výsledku:

```csharp
if (myRounds[i] == min)          Console.ForegroundColor = ConsoleColor.Green;   // nejlepší
else if (myRounds[i] == max)     Console.ForegroundColor = ConsoleColor.Red;     // nejhorší
else if (myRounds[i] < prumer)   Console.ForegroundColor = ConsoleColor.Cyan;    // pod průměrem
else                             Console.ForegroundColor = ConsoleColor.Yellow;  // nad průměrem
```

---

## 3. Uživatelská příručka a ukázky běhu

### Spuštění

1. Otevřít složku projektu ve VS Code.
2. V terminálu (`Ctrl + ;`) napsat `dotnet run`.

### Ovládání

1. Zadejte, **kolik kol** chcete zapsat (1–100), a potvrďte Enterem.
2. Postupně zadejte **počet ran v každém kole** (55–110), každé potvrďte Enterem.
3. Program vypíše evidenci, nejlepší a nejhorší výsledek, průměr a barevný graf.
4. Na konci napište `a` a Enter pro nové spuštění. Cokoli jiného program ukončí.

### Ukázka běžného chodu
<img width="1026" height="515" alt="beh-1 png" src="https://github.com/user-attachments/assets/a172e76b-0758-40f0-a9cc-062d5af3bfce" />

<img width="867" height="547" alt="beh-2 png" src="https://github.com/user-attachments/assets/650a0dad-8f4f-481e-a53c-3632828e553e" />

### Ukázka zachycení chybného vstupu

Když zadám text místo čísla nebo číslo mimo rozsah (např. `150` kol nebo `30` ran), program nespadne, ale červeně napíše chybu a zeptá se znovu.
<img width="700" height="480" alt="chyba png" src="https://github.com/user-attachments/assets/68eee272-3c19-48ff-a2fd-3f5f3d7bf6fa" />

