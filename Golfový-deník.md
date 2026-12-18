<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⛳ Golfový deník – dokumentace</h1>
<p><strong>Autorka:</strong> Natálie Slabá<br><strong>Jazyk:</strong> C# (.NET, konzolová aplikace)</p>
<hr>
<h2>1. Popis problému a zadání</h2>
<p>Hraju golf a po každém kole si zapisuju, kolik jsem potřebovala ran. Chtěla jsem mít program, který mi z těch čísel rychle řekne, jak se mi daří.</p>
<p><strong>Co program řeší:</strong></p>
<ul>
<li>uloží počty ran z <strong>1 až 100 golfových kol</strong>, které zadám,</li>
<li>najde <strong>nejlepší výsledek</strong> – v golfu je lepší méně ran, takže nejlepší je <strong>minimum</strong> – a vypíše, ve kterém kole padl,</li>
<li>spočítá <strong>aritmetický průměr</strong> ze všech kol,</li>
<li>najde <strong>nejhorší výsledek</strong> (maximum) a jeho kolo,</li>
<li>porovná průměr s <strong>parem 72</strong> (běžný par 18jamkového hřiště),</li>
<li>vykreslí <strong>barevný graf</strong> počtu ran v každém kole.</li>
</ul>
<p><strong>Omezení programu:</strong></p>
<ul>
<li>počet kol musí být celé číslo <strong>od 1 do 100</strong>,</li>
<li>počet ran v jednom kole musí být celé číslo <strong>od 55 do 110</strong>,</li>
<li>data se neukládají do souboru – po ukončení programu se ztratí.</li>
</ul>
<hr>
<h2>2. Rozbor řešení (algoritmizace)</h2>
<h3>Hlavní myšlenka</h3>
<p>Celý program běží v cyklu <code>while</code>. Po každém průchodu se zeptá, jestli ho chci spustit znovu. V jednom průchodu program:</p>
<ol>
<li>načte počet kol (kontrola pomocí <code>TryParse</code> a rozsahu),</li>
<li>postupně načte počet ran v každém kole a uloží je do pole,</li>
<li>vypíše evidenci všech kol,</li>
<li>jedním průchodem pole najde minimum, maximum a spočítá součet (z něj průměr),</li>
<li>vykreslí barevný graf.</li>
</ol>
<h3>Vývojový diagram</h3>
<pre><code class="language-mermaid">flowchart TD
    A([Start]) --&gt; B[Vymazání konzole, hlavička]
    B --&gt; C[/Načti počet kol n/]
    C --&gt; D{Je to číslo&lt;br&gt;od 1 do 100?}
    D -- ne --&gt; E[Červená chybová hláška] --&gt; C
    D -- ano --&gt; F[Vytvoř pole myRounds o velikosti n]
    F --&gt; G[/Načti počet ran v i-tém kole/]
    G --&gt; H{Je to číslo&lt;br&gt;od 55 do 110?}
    H -- ne --&gt; I[Červená chybová hláška] --&gt; G
    H -- ano --&gt; J[Ulož do myRounds i]
    J --&gt; K{Zadána&lt;br&gt;všechna kola?}
    K -- ne --&gt; G
    K -- ano --&gt; L[Výpis evidence]
    L --&gt; M[Najdi minimum, maximum, součet a průměr]
    M --&gt; N[Výpis výsledků]
    N --&gt; O[Vykresli barevný graf]
    O --&gt; P[/Chceš znovu? a = ano/]
    P -- a --&gt; B
    P -- cokoli jiného --&gt; Q([Konec])
</code></pre>
<h3>Použité datové struktury a proměnné</h3>

Proměnná | Typ | Co obsahuje
-- | -- | --
myRounds | int[] (jednorozměrné pole) | počty ran v jednotlivých kolech; myRounds[0] je 1. kolo, myRounds[1] je 2. kolo atd.
n | int | počet kol (velikost pole)
lowerBound, upperBound | int | povolený rozsah ran v jednom kole (55 a 110)
min, max | int | nejmenší a největší počet ran
posMin, posMax | int | index (pozice) prvního minima a maxima v poli
soucet | int | součet všech ran
prumer | double | průměrný počet ran (s desetinnými místy)
par | int | par hřiště (72) pro srovnání
again | string | odpověď, jestli spustit program znovu


<p>Index v poli začíná od 0, ale kola číslujeme od 1, proto všude vypisuju <code>i + 1</code> (a <code>posMin + 1</code>, <code>posMax + 1</code>).</p>
<h3>Klíčové části kódu</h3>
<p><strong>Ošetření vstupu (<code>TryParse</code> + kontrola rozsahu)</strong> – dokud nezadám správné číslo, program se ptá znovu a nespadne:</p>
<pre><code class="language-csharp">int n;
while(!int.TryParse(Console.ReadLine(), out n) || n &lt; 1 || n &gt; 100)
{
    Console.ForegroundColor = ConsoleColor.Red;
    Console.Write("Nezadali jste celé číslo od 1 do 100. Zadejte počet kol znovu: ");
    Console.ResetColor();
}
</code></pre>
<p><strong>Načtení kol do pole</strong> – cyklem <code>for</code> projdu všechna kola a každé zkontroluju:</p>
<pre><code class="language-csharp">for (int i = 0; i &lt; myRounds.Length; i++)
{
    Console.Write($"Počet ran v {i + 1}. kole: ");
    int rany;
    while(!int.TryParse(Console.ReadLine(), out rany) || rany &lt; lowerBound || rany &gt; upperBound)
    {
        // chybová hláška
    }
    myRounds[i] = rany;
}
</code></pre>
<p><strong>Hledání minima, maxima a součtu</strong> – na začátku si myslím, že minimum i maximum je první kolo. Pak procházím pole, přičítám rány do součtu a když najdu menší (větší) číslo, zapamatuju si ho i s pozicí:</p>
<pre><code class="language-csharp">for (int i = 0; i &lt; n; i++)
{
    soucet += myRounds[i];

    if (myRounds[i] &gt; max)
    {
        max = myRounds[i];
        posMax = i;
    }

    if (myRounds[i] &lt; min)
    {
        min = myRounds[i];
        posMin = i;
    }
}
</code></pre>
<p><strong>Průměr</strong> – součet vydělím počtem kol. Musím použít <code>(double)</code>, jinak by C# dělil celočíselně a zahodil desetinná místa:</p>
<pre><code class="language-csharp">double prumer = (double)soucet / n;
</code></pre>
<p><strong>Více kol se stejným výsledkem</strong> – nejlepší (nebo nejhorší) výsledek může padnout ve více kolech, proto pole projdu ještě jednou a vypíšu všechna kola, kde <code>myRounds[i] == min</code>.</p>
<p><strong>Graf</strong> – každé kolo je jeden řádek. Délka sloupce je <code>počet ran − 50</code>, aby se graf vešel na obrazovku. Barvu volím podle výsledku:</p>
<pre><code class="language-csharp">if (myRounds[i] == min)          Console.ForegroundColor = ConsoleColor.Green;   // nejlepší
else if (myRounds[i] == max)     Console.ForegroundColor = ConsoleColor.Red;     // nejhorší
else if (myRounds[i] &lt; prumer)   Console.ForegroundColor = ConsoleColor.Cyan;    // pod průměrem
else                             Console.ForegroundColor = ConsoleColor.Yellow;  // nad průměrem
</code></pre>
<hr>
<h2>3. Uživatelská příručka a ukázky běhu</h2>
<h3>Spuštění</h3>
<ol>
<li>Otevřít složku projektu ve VS Code.</li>
<li>V terminálu (<code>Ctrl + ;</code>) napsat <code>dotnet run</code>.</li>
</ol>
<h3>Ovládání</h3>
<ol>
<li>Zadejte, <strong>kolik kol</strong> chcete zapsat (1–100), a potvrďte Enterem.</li>
<li>Postupně zadejte <strong>počet ran v každém kole</strong> (55–110), každé potvrďte Enterem.</li>
<li>Program vypíše evidenci, nejlepší a nejhorší výsledek, průměr a barevný graf.</li>
<li>Na konci napište <code>a</code> a Enter pro nové spuštění. Cokoli jiného program ukončí.</li>
</ol>
<h3>Ukázka běžného chodu</h3>
<p><a href="https://claude.ai/chat/images/beh-1.png">Zadání kol</a></p>
<p><a href="https://claude.ai/chat/images/beh-2.png">Výsledky a graf</a></p>
<h3>Ukázka zachycení chybného vstupu</h3>
<p>Když zadám text místo čísla nebo číslo mimo rozsah (např. <code>150</code> kol nebo <code>30</code> ran), program nespadne, ale červeně napíše chybu a zeptá se znovu.</p>
<p><a href="https://claude.ai/chat/images/chyba.png">Chybný vstup</a></p></body></html><!--EndFragment-->
</body>
</html>
