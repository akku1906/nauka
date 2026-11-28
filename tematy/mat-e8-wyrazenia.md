---
id: mat-e8-wyrazenia
tytul: Wyrażenia algebraiczne i równania
przedmiot: Matematyka
tematyka: Wyrażenia algebraiczne i równania
klasa: 8
czas: 45 min
rodzaj: sprawdzian
wersja: 2026-11-28
---

# Kompendium

## Zanim zaczniesz: potęgi i znaki
Te trzy rzeczy wracają w każdym zadaniu tego działu:
- Mnożąc potęgi tej samej litery, **dodajemy wykładniki**: $x^2 * x^5 = x^7$, $a * a^3 = a^4$ (sama litera $a$ to $a^1$).
- Minus w nawiasie i bez nawiasu to co innego: $(-3)^2 = 9$, ale $-3^2 = -9$. Potęga ujemnej liczby: parzysta daje plus, nieparzysta minus: $(-1)^3 = -1$, $(-2)^4 = 16$.
- Znaki przy mnożeniu: minus razy minus daje plus, minus razy plus daje minus.

## 1. Jednomiany
**Wyrażenie algebraiczne** to zapis z liczb i liter połączonych znakami działań i nawiasami, np. $2x + 3$, $a^2b$.

**Jednomian** to liczba, litera albo iloczyn liczb i liter, np. $\frac{1}{5}$, $b$, $-2a^2$, $7x^3y^4$. Jednomian jest **uporządkowany**, gdy na początku stoi liczba (współczynnik), a po niej litery w kolejności alfabetycznej, każda tylko raz, z potęgą.

**Przykład 1.** Uporządkuj $3x^2 * (-2x^5)$.
1. Mnożymy liczby: $3 * (-2) = -6$.
2. Mnożymy litery: $x^2 * x^5 = x^7$.
3. Wynik: $-6x^7$.

**Przykład 2.** Uporządkuj $4b^2 * \frac{1}{2}a * (-3a{b})$.
1. Liczby: $4 * \frac{1}{2} * (-3) = -6$.
2. Litera $a$: $a * a = a^2$. Litera $b$: $b^2 * b = b^3$.
3. Wynik: $-6a^2b^3$. Litery alfabetycznie: najpierw $a$, potem $b$.

## 2. Suma algebraiczna i redukcja wyrazów podobnych
**Suma algebraiczna** to jednomiany połączone dodawaniem i odejmowaniem, np. $3a^2 - b^2 + 1$. Każdy jednomian bierzemy razem ze znakiem przed nim.

**Wyrazy podobne** mają te same litery w tych samych potęgach. Różnić się mogą tylko liczbą z przodu. Dodawać i odejmować wolno tylko wyrazy podobne: to jest **redukcja wyrazów podobnych**.

| podobne | niepodobne |
|---|---|
| $5x^2$ i $-x^2$ | $3x^2$ i $3x$ (inna potęga) |
| $4x{y}$ i $-5y{x}$ (kolejność liter nie gra roli) | $x^2y$ i $x{y}^2$ (potęgi przy innych literach) |
| $7$ i $-2$ (same liczby) | $2a$ i $2b$ (inne litery) |

**Przykład 3.** Uprość $4x{y} - 3x^2 + 5x^2 - 5y{x} + 2$.
1. Wyrazy z $x^2$: $-3x^2 + 5x^2 = 2x^2$.
2. Wyrazy z $x{y}$ (bo $y{x} = x{y}$): $4x{y} - 5x{y} = -x{y}$.
3. Same liczby: $2$.
4. Wynik: $2x^2 - x{y} + 2$.

> Przy redukcji zmienia się tylko liczba z przodu. Litery i potęgi zostają takie same: $-3x^2 + 5x^2 = 2x^2$, a nie $2x^4$.

## 3. Wartość liczbowa wyrażenia
Kroki: najpierw uprość wyrażenie, potem wstaw liczby **w nawiasach**, na końcu licz w kolejności działań.

**Przykład 4.** Oblicz wartość $4x{y} - 3x^2 + 5x^2 - 5y{x} + 2$ dla $x = 3$ i $y = -2$.
1. Po uproszczeniu (przykład 3): $2x^2 - x{y} + 2$.
2. Wstawiamy w nawiasach: $2 * 3^2 - 3 * (-2) + 2$.
3. Liczymy: $2 * 9 + 6 + 2 = 26$.

**Przykład 5.** Oblicz $-a^2 + 2a$ dla $a = -3$.

$$ -(-3)^2 + 2 * (-3) = -9 - 6 = -15 $$

> Najczęstszy błąd: $-a^2$ dla $a = -3$ to $-9$, nie $9$. Najpierw potęga liczby w nawiasie, potem minus sprzed niej.

## 4. Opuszczanie nawiasów
- **Plus przed nawiasem:** opuszczamy nawias i nie zmieniamy znaków.
- **Minus przed nawiasem:** opuszczamy nawias i zmieniamy znak **każdego** wyrazu w środku na przeciwny.

**Przykład 6.** $-5z^2 + (6z - 4z^2 + 3)$
1. Plus przed nawiasem, znaki zostają: $-5z^2 + 6z - 4z^2 + 3$.
2. Redukcja: $-9z^2 + 6z + 3$.

**Przykład 7.** $6t^2 - (-2t + 5t^2 - 9)$
1. Minus przed nawiasem, każdy znak w środku zmieniamy: $6t^2 + 2t - 5t^2 + 9$.
2. Redukcja: $t^2 + 2t + 9$.

> Minus przed nawiasem zmienia znak wszystkich wyrazów, nie tylko pierwszego. Ostatnie $-9$ też staje się $+9$.

## 5. Jednomian razy suma, suma przez liczbę
Jednomian mnożymy przez **każdy** wyraz sumy:

$$ a(b + c) = a{b} + a{c} $$

$$ a(b - c) = a{b} - a{c} $$

**Przykład 8.** $-3z(2z - 4z^2 + 7)$
1. $-3z * 2z = -6z^2$.
2. $-3z * (-4z^2) = +12z^3$.
3. $-3z * 7 = -21z$.
4. Wynik, uporządkowany od najwyższej potęgi: $12z^3 - 6z^2 - 21z$.

**Przykład 9.** $3b - 4(-3b + 10)$. Mnożymy przez $-4$ razem z minusem:

$$ 3b - 4(-3b + 10) = 3b + 12b - 40 $$

$$ = 15b - 40 $$

Sumę dzielimy przez liczbę (różną od 0), dzieląc przez nią **każdy** wyraz. Kreska ułamkowa to też dzielenie.

**Przykład 10.** $(-18c + 36) : (-6) = 3c - 6$, bo $-18c : (-6) = 3c$ i $36 : (-6) = -6$.

**Przykład 11.**

$$ \frac{32a^3 - 16a^2 + 3}{8} = 4a^3 - 2a^2 + \frac{3}{8} $$

## 6. Mnożenie sum algebraicznych
Każdy wyraz pierwszej sumy mnożymy przez każdy wyraz drugiej, potem redukujemy:

$$ (a + b)(c + d) = a{c} + a{d} + b{c} + b{d} $$

**Przykład 12.** $(3x^2 - 6x)(2x - 1)$
1. $3x^2 * 2x = 6x^3$ oraz $3x^2 * (-1) = -3x^2$.
2. $-6x * 2x = -12x^2$ oraz $-6x * (-1) = +6x$.
3. Razem: $6x^3 - 3x^2 - 12x^2 + 6x$ $= 6x^3 - 15x^2 + 6x$.

**Przykład 13.** Kwadrat sumy to iloczyn dwóch takich samych nawiasów:

$$ (2s - 1)^2 = (2s - 1)(2s - 1) $$

$$ = 4s^2 - 2s - 2s + 1 $$

$$ = 4s^2 - 4s + 1 $$

> Uwaga: $(x + 3)^2$ to **nie** $x^2 + 9$. Po wymnożeniu: $x^2 + 3x + 3x + 9 = x^2 + 6x + 9$.

**Przykład 14.** Minus przed iloczynem: $-(m - n)(3m + 2n)$. Najpierw mnożymy nawiasy, dopiero potem zmieniamy znaki:
1. $(m - n)(3m + 2n)$ $= 3m^2 + 2m{n} - 3m{n} - 2n^2$ $= 3m^2 - m{n} - 2n^2$.
2. Minus zmienia każdy znak: $-3m^2 + m{n} + 2n^2$.

## 7. Zapisywanie wyrażeń
| opis | wyrażenie |
|---|---|
| liczba o 5 większa od $x$ / o 5 mniejsza | $x + 5$ / $x - 5$ |
| liczba 3 razy większa od $x$ / 3 razy mniejsza | $3x$ / $\frac{x}{3}$ |
| 20 % liczby $x$ | $0,2x$ |
| liczba o 20 % większa od $x$ / o 20 % mniejsza | $1,2x$ / $0,8x$ |
| trzy kolejne liczby całkowite | $n$, $n + 1$, $n + 2$ |
| liczby poprzedzające $k$ | $k - 1$, $k - 2$, $k - 3$ |
| kolejne liczby parzyste | $2n$, $2n + 2$, $2n + 4$ |
| kolejne liczby nieparzyste | $2n + 1$, $2n + 3$, $2n + 5$ |
| kolejne wielokrotności 7 | $7k$, $7k + 7$, $7k + 14$ |
| liczba dwucyfrowa: $a$ dziesiątek, $b$ jedności | $10a + b$ |
| ta sama liczba z przestawionymi cyframi | $10b + a$ |
| liczba trzycyfrowa: $s$ setek, $d$ dziesiątek, $j$ jedności | $100s + 10d + j$ |

**Przykład 15 (uzasadnianie).** Uzasadnij, że suma kwadratów dwóch kolejnych liczb naturalnych podzielnych przez 3 dzieli się przez 9.
1. Liczby: $3n$ i $3n + 3$.
2. Suma kwadratów: $(3n)^2 + (3n + 3)^2$ $= 9n^2 + 9n^2 + 18n + 9$ $= 18n^2 + 18n + 9$.
3. Wyłączamy 9 przed nawias: $9(2n^2 + 2n + 1)$. To 9 razy liczba naturalna, więc dzieli się przez 9.

**Przykład 16 (figury).** Prostokąt ma boki $3a - 6$ i $5a + 8$. Obwód: $2(3a - 6) + 2(5a + 8)$ $= 6a - 12 + 10a + 16$ $= 16a + 4$. Kwadrat o tym samym obwodzie ma bok $(16a + 4) : 4 = 4a + 1$, a pole:

$$ (4a + 1)^2 = 16a^2 + 4a + 4a + 1 $$

$$ = 16a^2 + 8a + 1 $$

## 8. Równanie i jego rozwiązanie
**Równanie** to dwa wyrażenia połączone znakiem $=$, z co najmniej jedną literą (niewiadomą). Mamy lewą stronę $L$ i prawą $P$. Liczba **spełnia równanie** (jest jego rozwiązaniem), gdy po jej wstawieniu $L = P$.

**Przykład 17.** Czy $-1$ spełnia równanie $(x - 1)(x + 2) = x(3 + x)$?
1. $L$ $= (-1 - 1)(-1 + 2)$ $= (-2) * 1$ $= -2$.
2. $P = (-1) * (3 - 1) = (-1) * 2 = -2$.
3. $L = P$, więc tak: $-1$ jest rozwiązaniem.

## 9. Rozwiązywanie równań krok po kroku
Równanie zamieniamy na prostsze, równoważne. Wolno:
- dodać albo odjąć to samo po obu stronach,
- pomnożyć albo podzielić obie strony przez tę samą liczbę **różną od zera**.

Przenosząc wyraz na drugą stronę, zmieniamy jego znak (to właśnie odjęcie go po obu stronach).

**Plan:** 1) opuść nawiasy, 2) pozbądź się ułamków, 3) niewiadome na lewą stronę, liczby na prawą, 4) zredukuj, 5) podziel przez liczbę przy $x$, 6) sprawdź.

**Przykład 18.** Rozwiąż $2x - 3(4 - x) = 6x - 5$.

$$ 2x - 12 + 3x = 6x - 5 $$

$$ 5x - 12 = 6x - 5      | +12, -6x $$

$$ 5x - 6x = -5 + 12 $$

$$ -x = 7      | * (-1) $$

$$ x = -7 $$

Sprawdzenie: $L$ $= 2 * (-7) - 3 * (4 + 7)$ $= -14 - 33$ $= -47$, $P = 6 * (-7) - 5 = -47$. Zgadza się.

**Przykład 19.** Gdy $x^2$ jest po obu stronach, skraca się. Rozwiąż $3x(2x - 3) - 5 = 6x(x - 1) + 10$.

$$ 6x^2 - 9x - 5 = 6x^2 - 6x + 10      | -6x^2 $$

$$ -9x - 5 = -6x + 10      | +6x, +5 $$

$$ -3x = 15      | : (-3) $$

$$ x = -5 $$

**Przykład 20.** Ułamek dziesiętny: $12x - 3(5 - 2x) = 0,5(38x + 4)$.

$$ 12x - 15 + 6x = 19x + 2 $$

$$ 18x - 19x = 2 + 15 $$

$$ -x = 17,   x = -17 $$

## 10. Równania z ułamkami
Mnożymy **obie strony, każdy wyraz** przez wspólny mianownik. Licznik ułamka zawsze bierzemy w nawias.

**Przykład 21.** Rozwiąż $\frac{x + 1}{2} - \frac{x - 3}{5} = 2$.
1. Wspólny mianownik to 10. Mnożymy każdy wyraz przez 10: $5(x + 1) - 2(x - 3) = 20$.
2. Nawiasy (minus zmienia oba znaki): $5x + 5 - 2x + 6 = 20$.
3. Redukcja: $3x + 11 = 20$, czyli $3x = 9$, $x = 3$.
4. Sprawdzenie: $\frac{4}{2} - \frac{0}{5} = 2$. Zgadza się.

> Minus przed ułamkiem dotyczy całego licznika: $-\frac{x - 3}{5} * 10 = -2(x - 3) = -2x + 6$. Bez nawiasu wyszłoby $-6$ i zły wynik.

**Przykład 22.** Rozwiąż $\frac{-x - 3}{5} = \frac{x + 6}{4} + 2x$.
1. Mnożymy przez 20, także wyraz $2x$: $4(-x - 3) = 5(x + 6) + 40x$.
2. $-4x - 12 = 5x + 30 + 40x$, czyli $-4x - 12 = 45x + 30$.
3. $-4x - 45x = 30 + 12$, czyli $-49x = 42$.
4. $x = \frac{42}{-49} = -\frac{6}{7}$.

## 11. Ile rozwiązań ma równanie?
| wynik po uproszczeniu | ile rozwiązań |
|---|---|
| $x = 3$ | jedno |
| fałsz bez $x$, np. $-3 = 2$ | żadnego: równanie **sprzeczne** |
| prawda bez $x$, np. $-12 = -12$ | każda liczba: równanie **tożsamościowe** |

**Przykład 23.** $(x + 1)(x - 3) = x^2 - 2(x - 1)$
1. $x^2 - 3x + x - 3 = x^2 - 2x + 2$, czyli $x^2 - 2x - 3 = x^2 - 2x + 2$.
2. Odejmujemy $x^2$ i dodajemy $2x$: $-3 = 2$. Fałsz: równanie **sprzeczne**.

**Przykład 24.** $6(2\frac{1}{6}x - 2) = -2(6 - 6,5x)$
1. $2\frac{1}{6} = \frac{13}{6}$, więc lewa strona to $13x - 12$. Prawa: $-12 + 13x$.
2. $13x - 12 = -12 + 13x$, po odjęciu $13x$: $-12 = -12$. Prawda: równanie **tożsamościowe**.

## 12. Zadania tekstowe: pięć kroków
1. **Analiza:** oznacz literą jedną nieznaną wielkość, a pozostałe zapisz za jej pomocą.
2. **Równanie:** znajdź w treści dwie rzeczy równe sobie.
3. **Rozwiązanie** równania.
4. **Sprawdzenie z treścią** zadania (nie z równaniem, bo równanie mogło być źle ułożone).
5. **Odpowiedź** pełnym zdaniem, z jednostką.

**Przykład 25 (wymiary).** Długość prostokątnego czytnika jest o 9 cm większa niż szerokość, a obwód ma 46 cm.
1. $a$ to szerokość, $a + 9$ to długość.
2. $2a + 2(a + 9) = 46$.
3. $4a + 18 = 46$, $4a = 28$, $a = 7$. Długość: $7 + 9 = 16$.
4. $2 * 7 + 2 * 16 = 46$. Zgadza się.
5. Odp. Czytnik ma 7 cm na 16 cm.

**Przykład 26 (dwa rodzaje biletów).** Bilet normalny kosztuje 36 zł, ulgowy 18 zł. Sprzedano 128 biletów za 3834 zł. Ile było ulgowych?
1. $x$ to liczba biletów normalnych, $128 - x$ ulgowych.
2. $36x + 18(128 - x) = 3834$.
3. $36x + 2304 - 18x = 3834$, $18x = 1530$, $x = 85$. Ulgowych: $128 - 85 = 43$.
4. $36 * 85 + 18 * 43$ $= 3060 + 774$ $= 3834$. Zgadza się.
5. Odp. Sprzedano 43 bilety ulgowe.

**Przykład 27 (zabraknie albo zostanie).** Jeśli każdy uczestnik wycieczki wpłaci 95 zł, zabraknie 52 zł. Jeśli wpłaci 100 zł, zostanie 78 zł. Ilu jest uczestników?
1. $x$ to liczba uczestników. Koszt wycieczki to wpłaty plus brakująca kwota: $95x + 52$. Albo wpłaty minus nadwyżka: $100x - 78$.
2. Koszt jest ten sam: $95x + 52 = 100x - 78$.
3. $95x - 100x = -78 - 52$, $-5x = -130$, $x = 26$.
4. $95 * 26 + 52 = 2522$ i $100 * 26 - 78 = 2522$. Zgadza się.
5. Odp. Jest 26 uczestników.

**Przykład 28 (cyfry).** W liczbie dwucyfrowej cyfra jedności jest o 2 mniejsza od cyfry dziesiątek. Gdy do tej liczby dodamy jej cyfrę dziesiątek, otrzymamy 82. Jaka to liczba?
1. $x$ to cyfra dziesiątek, $x - 2$ cyfra jedności. Liczba to $10x + (x - 2) = 11x - 2$.
2. $11x - 2 + x = 82$.
3. $12x = 84$, $x = 7$. Liczba: $75$.
4. $75 + 7 = 82$, a $5$ jest o 2 mniejsze od $7$. Zgadza się.

**Przykład 29 (wiek).** Tosia jest o 3 lata młodsza od Michasi, razem mają 21 lat. Ile lat temu Michasia była 2 razy starsza od Tosi?
1. Michasia $m$, Tosia $m - 3$: $2m - 3 = 21$, więc $m = 12$, Tosia ma 9 lat.
2. $t$ lat temu obie były o $t$ lat młodsze: $12 - t = 2(9 - t)$.
3. $12 - t = 18 - 2t$, czyli $t = 6$.
4. 6 lat temu: Michasia 6 lat, Tosia 3 lata. $6 = 2 * 3$. Zgadza się.

## 13. Procenty w równaniach
Procent to setna część: $p% = \frac{p}{100}$. Zamieniamy go od razu na ułamek dziesiętny.

| opis | zapis |
|---|---|
| 35 % liczby $x$ | $0,35x$ |
| 325 % liczby $x$ | $3,25x$ |
| o 100 % więcej niż $x$ | $x + x = 2x$ |
| cena $x$ po podwyżce o 16 % | $1,16x$ |
| cena $x$ po obniżce o 15 % | $0,85x$ |
| obniżka o 20 %, potem podwyżka o 10 % | $1,1 * 0,8x = 0,88x$ |

**Przykład 30.** 35 % liczby $x$ to 22,4. Oblicz $x$.

$$ 0,35x = 22,4      | : 0,35 $$

$$ x = \frac{22,4}{0,35} = \frac{2240}{35} = 64 $$

**Przykład 31 (diagram).** Na diagramie kołowym: 73 % płaci przez aplikację, 8 % w banku, reszta na poczcie. Na poczcie płaci 57 osób. Ile osób ankietowano?
1. Na poczcie: $100% - 73% - 8% = 19%$, czyli $0,19x$.
2. $0,19x = 57$, $x = \frac{57}{0,19} = \frac{5700}{19} = 300$.

**Przykład 32 (różnica).** Chłopcy to 45 % uczniów, dziewcząt jest o 52 więcej. Ilu jest uczniów?
1. Dziewczęta: $100% - 45% = 55%$, czyli $0,55x$. Chłopcy: $0,45x$.
2. $0,45x + 52 = 0,55x$, $52 = 0,1x$, $x = 520$.

**Przykład 33 (dwie zmiany ceny).** Cenę piłki obniżono o 20 %, a potem podwyższono o 10 %. Teraz kosztuje 176 zł. Jaka była cena początkowa?
1. Po obniżce: $0,8x$. Po podwyżce: $1,1 * 0,8x = 0,88x$.
2. $0,88x = 176$, $x = \frac{17600}{88} = 200$ zł.
3. Sprawdzenie: $200 * 0,8 = 160$, $160 * 1,1 = 176$. Zgadza się.

> Procentów kolejnych zmian nie dodajemy. Obniżka o 20 % i podwyżka o 10 % to nie obniżka o 10 %, tylko o 12 % ($0,88$). Druga zmiana liczy się od nowej ceny.

**Przykład 34 (cena przed obniżką).** Po obniżce o 12 % sweter kosztuje 132 zł. Ile kosztował wcześniej?

$$ 0,88x = 132,   x = 150 $$

Cena przed obniżką: 150 zł.

> Nie liczymy 12 % ze 132 zł. Te 12 % liczono od ceny starej, której jeszcze nie znamy.

**Przykład 35 (lokata i kredyt).** Wpłata 10 000 zł, po roku na lokacie jest 10 780 zł. Oprocentowanie $x%$:

$$ 10000 + \frac{x}{100} * 10000 = 10780 $$

$$ 100x = 780 $$

$$ x = 7,8 $$

Odp. 7,8 %. Kredyt na 9,6 % rocznie, po roku oddano 27 400 zł: $1,096x = 27400$, więc pożyczono $x = 25000$ zł.

**Przykład 36 (stężenie).** Masa substancji = stężenie razy masa roztworu. Ilość soli się nie zmienia, gdy dolewamy wodę albo ją odparowujemy.
- Dolano $x$ g wody do 200 g solanki 9 %, stężenie spadło do 6 %: $0,09 * 200 = 0,06(200 + x)$, $18 = 12 + 0,06x$, $x = 100$ g.
- Odparowano $x$ g wody z 800 g roztworu 15 %, wyszło 16 %: $0,15 * 800 = 0,16(800 - x)$, $120 = 128 - 0,16x$, $x = 50$ g.
- Zmieszano 150 g roztworu 5 % z $x$ g roztworu 8 %, wyszło 6 %: $7,5 + 0,08x = 0,06(150 + x)$, $0,02x = 1,5$, $x = 75$ g.

## Najczęstsze błędy
- $-3x^2 + 5x^2 = 2x^2$, nie $2x^4$: przy redukcji potęgi się nie zmieniają.
- $3x^2$ i $3x$ to wyrazy niepodobne, nie łączymy ich.
- Minus przed nawiasem zmienia znak **każdego** wyrazu w nawiasie.
- $(a + b)^2 ≠ a^2 + b^2$: mnożymy nawias przez nawias.
- Mnożąc równanie przez wspólny mianownik, mnożymy też wyrazy bez ułamka, a licznik bierzemy w nawias.
- Kolejnych zmian procentowych nie dodajemy, tylko mnożymy: $0,8 * 1,1 = 0,88$.
- Wynik zadania tekstowego sprawdzamy z treścią i piszemy odpowiedź.

# Zadania

## Jednomian uporządkowany [1 pkt] {quiz #w01}
Postać uporządkowana jednomianu $-3a^2b * 4a{b}^3$ to:
- [x] $-12a^3b^4$
- [ ] $-12a^2b^3$
  > Tu pomnożono wykładniki. Przy mnożeniu potęg tej samej litery wykładniki dodajemy: $a^2 * a = a^3$, $b * b^3 = b^4$.
- [ ] $12a^3b^4$
  > Zgubiony znak: $-3 * 4 = -12$.
- [ ] $a^3b^4$
  > Tu liczby dodano: $-3 + 4 = 1$. Współczynniki jednomianu mnożymy.

### Rozwiązanie
Liczby: $-3 * 4 = -12$. Litery: $a^2 * a = a^3$, $b * b^3 = b^4$. Wynik: $-12a^3b^4$.

## Wyrazy podobne [1 pkt] {pf #w02}
Oceń, czy podane jednomiany są wyrazami podobnymi.
- [P] $3x^2y$ i $-x^2y$
- [F] $2x{y}^2$ i $2x^2y$
- [P] $5a{b}$ i $-b{a}$
- [F] $4x$ i $4x^2$

### Rozwiązanie
Podobne mają te same litery w tych samych potęgach. $2x{y}^2$ i $2x^2y$ mają potęgę 2 przy różnych literach, a $4x$ i $4x^2$ różnią się potęgą. Kolejność liter nie gra roli: $b{a} = a{b}$.

## Uprość i oblicz [2 pkt] {luka #w03}
Uprość wyrażenie $3x^2 - 2x{y} + x^2 + 5x{y}$, a następnie oblicz jego wartość dla $x = -2$ i $y = 3$.

Po redukcji: ___[4] $x^2 +$ ___[3] $x{y}$

Wartość wyrażenia: ___[-2]

### Rozwiązanie
$3x^2 + x^2 = 4x^2$, $-2x{y} + 5x{y} = 3x{y}$. Wartość: $4 * (-2)^2 + 3 * (-2) * 3$ $= 16 - 18$ $= -2$.

## Minus przed nawiasem [1 pkt] {quiz #w04}
Po opuszczeniu nawiasu i redukcji wyrażenie $6t^2 - (-2t + 5t^2 - 9)$ ma postać:
- [x] $t^2 + 2t + 9$
- [ ] $t^2 - 2t - 9$
  > Tu nie zmieniono znaków. Minus przed nawiasem zmienia znak każdego wyrazu w nawiasie.
- [ ] $t^2 + 2t - 9$
  > Znak zmieniono tylko przy części wyrazów. Ostatnie $-9$ też zmienia się na $+9$.
- [ ] $11t^2 + 2t + 9$
  > $5t^2$ po zmianie znaku to $-5t^2$, więc $6t^2 - 5t^2 = t^2$.

### Rozwiązanie
$6t^2 + 2t - 5t^2 + 9 = t^2 + 2t + 9$.

## Jednomian razy suma [1 pkt] {luka #w05}
Zapisz $-4x(2x^2 - 3x + 5)$ w postaci sumy algebraicznej i podaj liczby stojące przy kolejnych potęgach (razem ze znakiem).

przy $x^3$: ___[-8]   przy $x^2$: ___[12]   przy $x$: ___[-20]

### Rozwiązanie
$-4x * 2x^2 = -8x^3$, $-4x * (-3x) = 12x^2$, $-4x * 5 = -20x$. Razem: $-8x^3 + 12x^2 - 20x$.

## Suma przez liczbę [1 pkt] {luka #w06}
Zapisz $(12a - 18b + 6) : (-6)$ w postaci sumy algebraicznej i podaj liczby stojące przy literach (razem ze znakiem) oraz wyraz bez litery.

przy $a$: ___[-2]   przy $b$: ___[3]   bez litery: ___[-1]

### Rozwiązanie
Każdy wyraz dzielimy przez $-6$: $12a : (-6) = -2a$, $-18b : (-6) = 3b$, $6 : (-6) = -1$. Wynik: $-2a + 3b - 1$.

## Mnożenie sum [1 pkt] {quiz #w07}
Iloczyn $(2x - 3)(x + 4)$ jest równy:
- [x] $2x^2 + 5x - 12$
- [ ] $2x^2 - 12$
  > Pomnożono tylko pierwsze wyrazy i ostatnie wyrazy. Trzeba każdy przez każdy: brakuje $2x * 4 = 8x$ i $-3 * x = -3x$.
- [ ] $2x^2 + 11x - 12$
  > Zły znak przy $-3 * x$: to $-3x$, więc $8x - 3x = 5x$.
- [ ] $2x^2 + 5x + 1$
  > Liczby dodano zamiast pomnożyć: $-3 * 4 = -12$.

### Rozwiązanie
$2x * x + 2x * 4 - 3 * x - 3 * 4$ $= 2x^2 + 8x - 3x - 12$ $= 2x^2 + 5x - 12$.

## Pułapki przy nawiasach [1 pkt] {pf #w08}
Oceń, czy równość jest prawdziwa dla każdej liczby.
- [F] $(x + 3)^2 = x^2 + 9$
- [P] $(x + 3)^2 = x^2 + 6x + 9$
- [P] $-(a - b) = b - a$
- [F] $2(x + 5) = 2x + 5$

### Rozwiązanie
$(x + 3)^2$ $= (x + 3)(x + 3)$ $= x^2 + 3x + 3x + 9$ $= x^2 + 6x + 9$, więc pierwsza równość jest fałszywa. $-(a - b) = -a + b = b - a$. $2(x + 5) = 2x + 10$, bo mnożymy każdy wyraz.

## Zapisz wyrażeniem [2 pkt] {pary #w09}
Dopasuj opis do wyrażenia.
| opis | wyrażenie |
|---|---|
| liczba o 5 większa od $x$ | $x + 5$ |
| liczba 5 razy większa od $x$ | $5x$ |
| 20 % liczby $x$ | $0,2x$ |
| liczba o 20 % większa od $x$ | $1,2x$ |
| liczba parzysta następna po $2n$ | $2n + 2$ |
| liczba dwucyfrowa: $a$ dziesiątek, $b$ jedności | $10a + b$ |

### Rozwiązanie
O 20 % większa to $x + 0,2x = 1,2x$. Kolejne liczby parzyste różnią się o 2. W liczbie dwucyfrowej cyfra dziesiątek jest warta 10 razy więcej: $10a + b$.

## Czy liczba spełnia równanie? [1 pkt] {quiz #w10}
Która liczba spełnia równanie $3(x - 2) = x + 4$?
- [x] $5$
- [ ] $1$
  > $L = 3 * (1 - 2) = -3$, $P = 1 + 4 = 5$. Nie jest równe.
- [ ] $-5$
  > $L = 3 * (-7) = -21$, $P = -1$. Nie jest równe.
- [ ] $3$
  > $L = 3 * 1 = 3$, $P = 7$. Nie jest równe.

### Rozwiązanie
Dla $x = 5$: $L = 3 * 3 = 9$, $P = 5 + 4 = 9$. $L = P$.

## Równanie krok po kroku [1 pkt] {kolejnosc #w11}
Ułóż kroki rozwiązania równania $3x - 2(5 - x) = 7x + 4$.
1. $3x - 10 + 2x = 7x + 4$
2. $5x - 10 = 7x + 4$
3. $5x - 7x = 4 + 10$
4. $-2x = 14$
5. $x = -7$

### Rozwiązanie
Opuszczamy nawias (minus razy minus daje plus), redukujemy, przenosimy, dzielimy przez $-2$. Sprawdzenie: $L = -21 - 2 * 12 = -45$, $P = -49 + 4 = -45$.

## Równanie z ułamkami [1 pkt] {luka #w12}
Rozwiąż równanie $\frac{x + 5}{3} = \frac{x - 1}{2}$.

$x =$ ___[13]

### Rozwiązanie
Mnożymy przez 6: $2(x + 5) = 3(x - 1)$, $2x + 10 = 3x - 3$, $-x = -13$, $x = 13$. Sprawdzenie: $\frac{18}{3} = 6$ i $\frac{12}{2} = 6$.

## Minus przed ułamkiem [1 pkt] {quiz #w13}
Rozwiązaniem równania $\frac{2x - 1}{4} - \frac{x + 2}{3} = \frac{1}{6}$ jest liczba:
- [x] $6,5$
- [ ] $-1,5$
  > Minus przed ułamkiem dotyczy całego licznika: $-4(x + 2) = -4x - 8$, a nie $-4x + 8$.
- [ ] $13$
  > Doszło się do $2x = 13$, ale trzeba jeszcze podzielić przez 2.
- [ ] $11,5$
  > Prawa strona po pomnożeniu to $\frac{1}{6} * 12 = 2$, a nie 12.

### Rozwiązanie
Mnożymy przez 12: $3(2x - 1) - 4(x + 2) = 2$, $6x - 3 - 4x - 8 = 2$, $2x = 13$, $x = 6,5$.

## Ile rozwiązań? [1 pkt] {pary #w14}
Dopasuj równanie do liczby jego rozwiązań.
| równanie | rozwiązania |
|---|---|
| $2(x + 3) = 2x + 6$ | nieskończenie wiele (tożsamościowe) |
| $2(x + 3) = 2x + 5$ | żadnego (sprzeczne) |
| $2(x + 3) = x + 6$ | dokładnie jedno |

### Rozwiązanie
Pierwsze: $2x + 6 = 2x + 6$, po odjęciu $2x$ zostaje $6 = 6$, prawda. Drugie: $6 = 5$, fałsz. Trzecie: $2x + 6 = x + 6$ daje $x = 0$.

## Trójkąt równoramienny [2 pkt] {luka #w15}
Ramiona trójkąta równoramiennego mają długości $4x - 3$ i $2x + 5$, a podstawa $x + 6$ (w cm).
<svg viewBox="0 0 260 150" style="width:100%;max-width:260px" xmlns="http://www.w3.org/2000/svg">
<g stroke="currentColor" fill="none" stroke-width="2">
<polygon points="20,120 240,120 130,20"/>
</g>
<g fill="currentColor" font-size="15" text-anchor="middle">
<text x="48" y="62">4x − 3</text>
<text x="214" y="62">2x + 5</text>
<text x="130" y="142">x + 6</text>
</g>
</svg>

$x =$ ___[4]

Obwód trójkąta: ___[36] cm

### Rozwiązanie
Ramiona są równe: $4x - 3 = 2x + 5$, $2x = 8$, $x = 4$. Ramiona: $13$ cm, podstawa: $10$ cm. Obwód: $13 + 13 + 10 = 36$ cm.

## Wymiary prostokąta [2 pkt] {luka #w16}
Obwód prostokąta wynosi 50 cm. Jeden bok jest o 7 cm dłuższy od drugiego.

Krótszy bok: ___[9] cm, dłuższy bok: ___[16] cm

### Rozwiązanie
$x$ to krótszy bok, $x + 7$ dłuższy. $2x + 2(x + 7) = 50$, $4x + 14 = 50$, $x = 9$. Dłuższy: $16$ cm. Sprawdzenie: $2 * 9 + 2 * 16 = 50$.

## Bilety: równanie [1 pkt] {quiz #w17}
Bilet normalny do muzeum kosztuje 24 zł, a ulgowy 15 zł. Jednego dnia sprzedano 50 biletów za 1020 zł. Przez $x$ oznaczamy liczbę biletów **ulgowych**. Które równanie opisuje tę sytuację?
- [x] $24(50 - x) + 15x = 1020$
- [ ] $24x + 15(50 - x) = 1020$
  > To równanie pasuje, gdy $x$ to liczba biletów normalnych. Tu $x$ to ulgowe, więc ulgowe kosztują $15x$.
- [ ] $24 * 50 + 15x = 1020$
  > Normalnych nie było 50: wszystkich biletów było 50, więc normalnych jest $50 - x$.
- [ ] $24x + 15x = 1020$
  > Nie wykorzystano tego, że biletów było razem 50.

### Rozwiązanie
Ulgowych jest $x$, normalnych $50 - x$. Przychód: $24(50 - x) + 15x = 1020$.

## Bilety: odpowiedź [1 pkt] {luka #w18}
Bilet normalny do muzeum kosztuje 24 zł, a ulgowy 15 zł. Sprzedano 50 biletów za 1020 zł. Ile było biletów każdego rodzaju?

Sprzedano ___[20] biletów ulgowych i ___[30] biletów normalnych.

### Rozwiązanie
$1200 - 24x + 15x = 1020$, $-9x = -180$, $x = 20$. Normalnych: $50 - 20 = 30$. Sprawdzenie: $30 * 24 + 20 * 15$ $= 720 + 300$ $= 1020$ zł.

## Procent liczby [1 pkt] {luka #w19}
45 % liczby $x$ jest równe 27. Oblicz $x$.

$x =$ ___[60]

### Rozwiązanie
$0,45x = 27$, $x = \frac{27}{0,45} = \frac{2700}{45} = 60$.

## Procenty: prawda czy fałsz [1 pkt] {pf #w20}
Oceń prawdziwość zdań.
- [F] Po dwóch obniżkach ceny o 10 % cena spadła łącznie o 20 %.
- [F] Po podwyżce o 10 % i obniżce o 10 % cena jest taka sama jak na początku.
- [P] Cena $x$ po obniżce o 15 % to $0,85x$.
- [P] Liczba o 30 % większa od $x$ to $1,3x$.

### Rozwiązanie
Dwie obniżki o 10 %: $0,9 * 0,9 = 0,81$, czyli spadek o 19 %. Podwyżka i obniżka o 10 %: $1,1 * 0,9 = 0,99$, cena jest o 1 % niższa niż na początku.

## Dwie zmiany ceny [1 pkt] {quiz #w21}
Cenę kurtki obniżono o 25 %, a później podwyższono o 20 %. Teraz kurtka kosztuje 270 zł. Ile kosztowała na początku?
- [x] $300$ zł
- [ ] $283,50$ zł
  > Procenty dodano ($-25% + 20% = -5%$) i doliczono 5 % do 270 zł. Zmiany mnożymy: $0,75 * 1,2 = 0,9$.
- [ ] $337,50$ zł
  > Uwzględniono tylko obniżkę: $270 : 0,8$. Obie zmiany razem to $0,9x$.
- [ ] $324$ zł
  > Doliczono 20 % do 270 zł. Szukamy ceny przed zmianami, więc dzielimy: $270 : 0,9$.

### Rozwiązanie
$1,2 * 0,75x = 0,9x$. $0,9x = 270$, $x = 300$ zł. Sprawdzenie: $300 * 0,75 = 225$, $225 * 1,2 = 270$.

## Lokata [1 pkt] {luka #w22}
Pan Jan wpłacił 12 000 zł na roczną lokatę. Po roku miał na niej 12 540 zł. Jakie było oprocentowanie lokaty?

Oprocentowanie: ___[4,5] %

### Rozwiązanie
Odsetki: $12540 - 12000 = 540$ zł. $\frac{x}{100} * 12000 = 540$, $120x = 540$, $x = 4,5$.

## Solanka [1 pkt] {quiz #w23}
Do 300 g solanki o stężeniu 10 % dolano wodę i stężenie spadło do 6 %. Ile gramów wody dolano?
- [x] $200$ g
- [ ] $500$ g
  > 500 g to masa nowego roztworu. Wody dolano $500 - 300 = 200$ g.
- [ ] $12$ g
  > Policzono 4 % z 300 g. Stężenie nie odejmuje się tak: sól zostaje ta sama, 30 g.
- [ ] $180$ g
  > Sprawdź: $30 = 0,06(300 + x)$ daje $300 + x = 500$.

### Rozwiązanie
Soli jest $0,1 * 300 = 30$ g i tyle zostaje. $0,06(300 + x) = 30$, $300 + x = 500$, $x = 200$ g.

## Działki [1 pkt] {quiz #w24}
Działka pana Romana jest kwadratem o boku $x$. Działka pana Henryka jest prostokątem o długości o 20 % większej i szerokości o 20 % mniejszej niż bok działki pana Romana. Czy działki mają równe pola?
- [x] Nie, bo $1,2x * 0,8x = 0,96x^2 < x^2$.
- [ ] Tak, bo $1,2x + 0,8x = 2x$.
  > To suma dwóch boków, a więc połowa obwodu. Obwody są równe, ale pole liczymy mnożąc boki.
- [ ] Tak, bo jeden bok zwiększono, a drugi zmniejszono o tyle samo procent.
  > Procenty liczą się iloczynem: $1,2 * 0,8 = 0,96$, a nie 1.
- [ ] Nie, bo $1,2x * 0,8x > x^2$.
  > $1,2 * 0,8 = 0,96$, czyli mniej niż 1. Pole prostokąta jest mniejsze.

### Rozwiązanie
Pole prostokąta: $1,2x * 0,8x = 0,96x^2$, czyli o 4 % mniej niż pole kwadratu.

## Wycieczka [3 pkt]
Wychowawczyni zbiera pieniądze na wycieczkę. Jeśli każdy uczestnik wpłaci 80 zł, zabraknie 120 zł. Jeśli każdy wpłaci 86 zł, zostanie 30 zł. Ilu jest uczestników i ile kosztuje wycieczka? Zapisz analizę, równanie, sprawdzenie i odpowiedź.
[odp: 9]

### Rozwiązanie
$x$ to liczba uczestników. Koszt: $80x + 120$ albo $86x - 30$.

$80x + 120 = 86x - 30$, $-6x = -150$, $x = 25$.

Koszt: $80 * 25 + 120 = 2120$ zł. Sprawdzenie: $86 * 25 - 30 = 2150 - 30 = 2120$ zł.

Odp. Uczestników jest 25, a wycieczka kosztuje 2120 zł.

Punktacja: 1 pkt za równanie, 1 pkt za $x = 25$, 1 pkt za koszt 2120 zł ze sprawdzeniem.

## Widokówki [3 pkt]
Ania ma o 25 % więcej widokówek niż Basia, a Celina o 10 mniej niż Ania. Razem mają 340 widokówek. Ile widokówek ma każda z dziewcząt?
[odp: 9]

### Rozwiązanie
$x$ to liczba widokówek Basi. Ania: $1,25x$, Celina: $1,25x - 10$.

$x + 1,25x + 1,25x - 10 = 340$, $3,5x = 350$, $x = 100$.

Basia ma 100, Ania $1,25 * 100 = 125$, Celina $125 - 10 = 115$. Sprawdzenie: $100 + 125 + 115 = 340$.

Punktacja: 1 pkt za zapis wielkości przez $x$, 1 pkt za równanie i $x = 100$, 1 pkt za wszystkie trzy liczby.

## Uzasadnij [2 pkt]
Uzasadnij, że suma trzech kolejnych liczb parzystych dzieli się przez 6.
[odp: 6]

### Rozwiązanie
Kolejne liczby parzyste: $2n$, $2n + 2$, $2n + 4$, gdzie $n$ to liczba całkowita.

Suma: $2n + 2n + 2 + 2n + 4$ $= 6n + 6$ $= 6(n + 1)$.

To 6 razy liczba całkowita $n + 1$, więc suma dzieli się przez 6.

Punktacja: 1 pkt za zapis liczb i sumy $6n + 6$, 1 pkt za wyłączenie 6 i wniosek.

# Fiszki
- {#wf01} Jednomian uporządkowany :: najpierw liczba, potem litery alfabetycznie, każda raz, z potęgą, np. $-6a^2b^3$
- {#wf02} $x^2 * x^5$ :: $x^7$ (wykładniki dodajemy)
- {#wf03} Wyrazy podobne :: te same litery w tych samych potęgach, np. $4x{y}$ i $-5y{x}$
- {#wf04} $-3x^2 + 5x^2$ :: $2x^2$ (potęga się nie zmienia)
- {#wf05} Minus przed nawiasem :: opuszczamy nawias i zmieniamy znak każdego wyrazu w środku
- {#wf06} $a(b - c)$ :: $a{b} - a{c}$
- {#wf07} $(a + b)(c + d)$ :: $a{c} + a{d} + b{c} + b{d}$
- {#wf08} $(x + 3)^2$ :: $x^2 + 6x + 9$, nie $x^2 + 9$
- {#wf09} $-a^2$ dla $a = -3$ :: $-9$
- {#wf10} Kolejne liczby parzyste i nieparzyste :: $2n$, $2n + 2$ oraz $2n + 1$, $2n + 3$
- {#wf11} Liczba dwucyfrowa, $a$ dziesiątek, $b$ jedności :: $10a + b$
- {#wf12} Równanie sprzeczne :: po uproszczeniu fałsz, np. $-3 = 2$: żadnego rozwiązania
- {#wf13} Równanie tożsamościowe :: po uproszczeniu prawda, np. $0 = 0$: każda liczba jest rozwiązaniem
- {#wf14} Równanie z ułamkami :: mnożymy każdy wyraz przez wspólny mianownik, licznik w nawias
- {#wf15} Cena $x$ po obniżce o 15 % :: $0,85x$
- {#wf16} Obniżka o 20 %, potem podwyżka o 10 % :: $0,8 * 1,1 = 0,88$, czyli cena spada o 12 %
- {#wf17} Masa soli w roztworze :: stężenie razy masa roztworu, np. 9 % z 200 g to 18 g
- {#wf18} Pięć kroków zadania tekstowego :: analiza, równanie, rozwiązanie, sprawdzenie z treścią, odpowiedź
