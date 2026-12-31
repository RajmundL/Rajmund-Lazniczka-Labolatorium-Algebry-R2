# Laboratorium Algebry Liniowej ($\mathbb{R}^2$)

<p>
  <a href="https://rajmundl.github.io/Rajmund-Lazniczka-Labolatorium-Algebry-R2/">
    <img src="https://img.shields.io/badge/VISIT_SITE-OTW%C3%93RZ_APLIKACJ%C4%98-0284c7?style=for-the-badge&logo=githubpages&logoColor=white" alt="Visit site — Otwórz aplikację" height="38" />
  </a>
</p>

**Nowy moduł z tej serii:** [Zmiana bazy i macierz przejścia P (wersja online)](https://rajmundl.github.io/Zmiana-Bazy-i-Macierz-Przejscia-P/) · [repozytorium](https://github.com/RajmundL/Zmiana-Bazy-i-Macierz-Przejscia-P)

Interaktywny sandbox w jednym pliku HTML do wyczucia, **co tak naprawdę robią macierze z przestrzenią** — bez instalowania czegokolwiek i bez przeklikiwania się przez kilka różnych stron. Projekt powstał pod powtórki przed kolokwium i sesją (w klimacie *3Blue1Brown*), żeby w końcu zobaczyć w głowie wyznacznik, jądro, wektory własne i rozkład $A = P \cdot D \cdot P^{-1}$.

> [!NOTE]
>  **OD SIEBIE NIE AI:** To roboczy, *vibe-coded* projekt robiony z pomocą AI pod własne powtórki. Traktujcie go jako narzędzie do budowania intuicji, a nie nieomylny zamiennik wykładu czy zbioru zadań. Raczej liczy dobrze, ale za każdy przypadek brzegowy głową nie ręczę — jak wyłapiecie buga w rachunkach albo interfejsie, dajcie znać (albo wrzućcie Issue / PR) albo napiszcie na priv. **Gdy komuś się spodoba projekt i będzie chciał się podzielić jakimś feedbackiem to napiszcie na priv, co myślicie, będę mega wdzięczny 🙏**

---
## Jak to odpalić?

1. **Online (GitHub Pages):** kliknij przycisk **VISIT SITE** na samej górze albo wejdź bezpośrednio tutaj:
   https://rajmundl.github.io/Rajmund-Lazniczka-Labolatorium-Algebry-R2/

2. **Lokalnie (offline):** pobierz plik `index.html` i otwórz go dwuklikiem w dowolnej przeglądarce. Zero bibliotek, zero Node'a, zero backendu.

### Szybka ściągawka ze sterowania

| Akcja | Jak to działa |
| :--- | :--- |
| **Przeciąganie wektora** $\mathbf{u}$ | Złap za końcówkę żółtego wektora bezpośrednio na wykresie (działa w Galerii i w Diagonalizacji) |
| **Magnetyczny Snap** | Suwaki same łapią ładne wartości (np. kąty co $15^\circ$, ułamki $0.25$); przytrzymanie `Shift` wyłącza przyciąganie |
| **Klawiatura** | `Tab` wybiera suwak, strzałki zmieniają wartość, `Page Up` / `Page Down` robią większy krok, `Home` / `End` skaczą na końce |
| **Cofanie kroków** | Skrót `Ctrl+Z` (lub przycisk cofania) zdejmuje ostatnio złożoną macierz w Galerii |
| **Przerzucanie macierzy** | Przyciski przenoszą aktualną macierz w obie strony między Galerią a Diagonalizacją, a z Lorentza do obu tych zakładek |

## Co jest w środku?

Aplikacja składa się z **3 zakładek** spiętych jednym górnym menu:

### 1. Galeria macierzy $2 \times 2$

Piaskownica do klikania klasycznych przekształceń liniowych na $\mathbb{R}^2$:

* **7 gotowych trybów:** obrót o dowolny kąt $\theta$ (dla $90^\circ$ to geometryczna jednostka urojona $i$), ścinanie (*shear* poziome i pionowe), odbicie lustrzane, rzut z regulowanym $\lambda$ (klasyczna macierz z jedną jedynką), ścisk zachowujący pole, spirala ($a + bi$) oraz **własna macierz** (możesz ręcznie wpisać dowolne współczynniki).
* **Składanie i cofanie kroków:** klikaj **Zastosuj M**, odwracaj macierzą $M^{-1}$, cofaj przez `Ctrl+Z` i obserwuj ślady kolejnych potęg $M^k$ oraz ścieżkę żółtego wektora $\mathbf{u}$ (wraz z podglądem jego współrzędnych po każdym kroku).
* **Litera `F` w kwadracie jednostkowym:** od razu widać, kiedy płaszczyzna odbija się lustrzanie ($\det M < 0$) albo spłaszcza na prostą ($\det M = 0$).
* **Własności na żywo (✓ tak / ✗ nie):** podgląd $\det M$, $\mathrm{tr}(M)$, rzędu, wymiaru obrazu i jądra, wartości własnych oraz odpowiedzi tak/nie dla *monomorfizmu*, *epimorfizmu*, *izomorfizmu*, *diagonalizowalności nad* $\mathbb{R}$, *zachowania pola* oraz *kątów i długości* — z przełącznikiem między samą macierzą `M` a całym złożeniem.
* **Pełna kontrola animacji:** prędkość od $0.1$ do $4.0$, tryb pętli oraz suwak postępu $t$ (prędkość i pętla są pod przyciskiem **Prędkość i widok** na dole ekranu).

### 2. Diagonalizacja ($A = P \cdot D \cdot P^{-1}$)

Dwa zsynchronizowane wykresy obok siebie — po lewej jedno „pomieszane” przekształcenie $A$ (lub $A^2$), a po prawej rozbicie go na **3 czytelne etapy** (z krótkimi pauzami dydaktycznymi w $t = 1/3$ i $t = 2/3$):

1. **Krok 1 — prostowanie ($P^{-1}$):** zamiana skośnej siatki własnej na zwykłe, prostopadłe osie $x, y$.
2. **Krok 2 — skalowanie ($D$):** czyste rozciągnięcie lub odbicie wzdłuż osi $x$ i $y$ przez $\lambda_1$ oraz $\lambda_2$.
3. **Krok 3 — powrót ($P$):** powrót na pierwotne kierunki własne.

Dodatkowo w module znajdziesz:

* **4 sprawdzone presety:** symetryczna z obrotem $45^\circ$, skośne rozciąganie, skośna z odbiciem ($\lambda_2 < 0$) oraz spłaszczenie ($\lambda_2 = 0$, czyli diagonalizowalne, ale bez izomorfizmu),
* **Przełącznik potęgi:** porównanie $k = 1$ ($A$) oraz $k = 2$ ($A^2$),
* **Ślad wektora testowego $\mathbf{u}$:** podgląd współrzędnych po każdym kroku + przycisk `u = v1`, który pokazuje, że wektor własny nigdy nie schodzi ze swojej prostej,
* **Dwukierunkową integrację z Galerią:** wyślesz tu dowolną macierz przyciskiem **Analizuj w diagonalizacji**, pobierzesz ją przez **Macierz z galerii** albo odeślesz z powrotem przez **Otwórz w galerii**. Jeśli macierz nie jest diagonalizowalna nad $\mathbb{R}$ (np. ścinanie lub obrót $90^\circ$), prawy wykres pokaże dokładny powód.

### 3. Transformacja Lorentza — *bonus / prototyp*

Dodatek wrzucony przy okazji jako pomost między algebrą liniową a szczególną teorią względności (prototyp, ale dobrze pokazuje zmianę bazy w czasoprzestrzeni $(x, ct)$):

* podgląd fizyczny 1D (Stacja $S$, Rakieta $S'$, zegary i błysk światła) + diagram Minkowskiego,
* płynna zmiana perspektywy między widokiem Stacji ($S$) a widokiem Rakiety ($S'$),
* porównanie **Lorentz vs Galileusz** (dlaczego u Galileusza to zwykłe ścinanie, a u Lorentza promienie światła pod kątem $45^\circ$ są wektorami własnymi),
* przeciągalne zdarzenie $E$, hiperbole niezmienniczego interwału $s^2 = (ct)^2 - x^2$ oraz eksport macierzy Lorentza do Galerii i Diagonalizacji.

## 4 rzeczy, które warto wyklikać przed kolokwium

1. **Pułapka: izomorfizm $\neq$ diagonalizowalność.** W Galerii wybierz **Ścinanie** ($\det M = 1$, więc jest izomorfizmem), a potem kliknij **Analizuj w diagonalizacji** — zobaczysz na żywo, że brakuje drugiego niezależnego wektora własnego. Ten sam test zrób dla **Obrotu** $90^\circ$.
2. **Macierz z jedną jedynką nie obraca.** Wybierz **Rzut**, sprawdź jak cały kierunek prostopadły ($\ker M$) znika do punktu $(0, 0)$, a $\det M = 0$ od razu wyłącza mono-, epi- i izomorfizm.
3. **Wektor własny zostaje na swojej prostej.** W zakładce **Diagonalizacja** kliknij przycisk `u = v1` i puść animację — żółty wektor będzie się tylko wydłużał, kurczył albo odbijał, ale nigdy nie zboczy z kierunku.
4. **Potęgi jednostki urojonej $i$.** Przy **Obrocie** $90^\circ$ w Galerii kliknij 3 razy **Zastosuj M** (pierwszy obrót jest już wykonany) — zobaczysz pełny cykl $i \to -1 \to -i \to 1$.

## Plany po sesji

Na razie to szybki pakiet ratunkowy przed zaliczeniem. Po sesji projekt ma wyrosnąć na pełniejsze kompendium z algebry liniowej (notatki, zadania z parametrem, typowe pułapki i omówienia). Jeśli macie pomysły, czego jeszcze brakuje — śmiało piszcie!

