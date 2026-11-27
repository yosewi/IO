# Diagram stanów - cykl życia Okrążenia (`Lap`)

Diagram przedstawia cykl życia pojedynczego okrążenia `Lap`  - od momentu przekroczenia linii startu aż po udostępnienie przetworzonych danych do analizy albo oznaczenie okrążenia jako nieważnego.

```plantuml
@startuml
[*] --> Nagrywane : przecięcie linii startu

state Nagrywane
state Zarejestrowane
state Przetwarzane
state Gotowe
state Nieważne

Nagrywane --> Nieważne : zjazd do pit lane, wyjście z sesji lub utrata połączenia
Nagrywane --> Zarejestrowane : przecięcie linii mety
Zarejestrowane --> Przetwarzane : zakończenie stintu lub sesji
Przetwarzane --> Gotowe : zakończenie przetwarzania [dane kompletne]
Przetwarzane --> Nieważne : błąd przetwarzania [dane niekompletne]

Gotowe --> [*]
Nieważne --> [*]
@enduml
```

---

## Decyzje projektowe

### 1. Czy „Najlepsze okrążenie (PB)” powinno być osobnym stanem?

**Problem:** W wymaganiach system wyróżnia najlepsze okrążenie gracza na danym torze i samochodzie ze wszystkich jego sesji. Dodatkowo różne tryby gry w symulatorze przesyłają w pakietach telemetrii jedynie PB z bieżącej sesji (np. wyścig, time trial) albo nie przesyłają go wcale. Musimy zdecydować, czy najlepsze okrążenie ma być osobnym stanem.

**Alternatywy:** Wprowadzić osobny stan `Najlepsze` z przejściem powrotnym do `Gotowe` po pobiciu rekordu albo pozostawić okrążenie w stanie `Gotowe` i wyznaczać najlepsze okrążenie dynamicznie (i oznaczać flagą/ trzymać wskaźnik)

**Wybór:** Brak osobnego stanu `Najlepsze` - okrążenie pozostaje w stanie `Gotowe`, a najlepsze okrążenie jest wyznaczane  na podstawie czasów ważnych okrążeń gracza ze wszystkich sesji.

**Uzasadnienie i konsekwencje:** Bycie najlepszym okrążeniem wynika z porównania go ze wszystkimi pozostałymi okrążeniami gracza na danym torze i samochodzie. Uniezależnia to również system od różnic między trybami gry w symulatorze. Rezygnacja ze stanu `Najlepsze` upraszcza maszynę stanów i eliminuje konieczność cofania stanu starszych obiektów po każdym nowym rekordzie. Konsekwencją jest potrzeba wyznaczania najlepszego okrążenia przy zapisie nowego okrążenia w stanie `Gotowe`.

---

### 2. Czy po unieważnieniu okrążenia w trakcie jazdy kontynuować rejestrację telemetrii?

**Problem:** W trakcie przejazdu symulator może wysłać flagę unieważnienia okrążenia (np. za ścięcie zakrętu lub wyjazd poza limity toru). Trzeba zdecydować, czy system powinien mimo to rejestrować próbki telemetrii aż do linii mety, czy natychmiast przerwać zapis.

**Alternatywy:** Kontynuować nagrywanie próbek do końca okrążenia albo natychmiast przerwać zapis telemetrii i zrobić przejście do stanu `Nieważne`.

**Wybór:** Natychmiastowe przerwanie nagrywania i przejście do stanu `Nieważne` (kolejne nagrywanie rozpocznie się dopiero dla nowego obiektu `Lap` po ponownym przecięciu linii startu).

**Uzasadnienie i konsekwencje:** Ścięcie jednego zakrętu często sztucznie zwiększa prędkość wyjściową na kolejną prostą i kolejny zakręt, przez co telemetria z reszty okrążenia staje się niemiarodajna do analizy techniki jazdy.  Przerwanie zapisu ogranicza także zużycie zasobów podczas jazdy i nie obciąża późniejszego przetwarzania. Konsekwencją tej decyzji jest brak pełnej telemetrii dla okrążeń nieważnych - nie nadają się one do porównywania zakręt po zakręcie.

---

### 3. Kiedy wykonywać przetwarzanie telemetrii na zakręty?

**Problem:** Podczas jazdy symulator wysyła surowe próbki (`TelemetrySample`), natomiast analiza wymagają pogrupowanej telemetrii w podziale na zakręty (`CornerTelemetry`). Jednocześnie musimy pilnować wykorzystania zasobów sprzętowych gracza, aby nie odczuwał działania programu.

**Alternatywy:** Agregować dane na bieżąco w trakcie jazdy (od razu po przekroczeniu linii mety), agregować je dopiero „na żądanie” podczas otwierania analizy przez gracza albo rozdzielić zapis surowych próbek od przetwarzania po zakończeniu stintu/sesji.

**Wybór:** Wprowadzenie stanów `Zarejestrowane` oraz `Przetwarzane` - po przecięciu linii mety ważne okrążenie czeka z zapisanymi surowymi próbkami, a agregacja na `CornerTelemetry` uruchamia się dopiero po zakończeniu stintu.

**Uzasadnienie i konsekwencje:** Odłożenie obliczeń na moment po zakończeniu jazdy chroni płynność symulatora wyścigowego, a wcześniejsze przygotowanie przed przejściem do stanu `Gotowe` umożliwia szybkie renderowanie mapy 2D i porównań. Konsekwencja: szczegółowe wyniki analizy okrążenia nie są dostępne w trakcie trwania stintu, a system musi obsłużyć przypadek niekompletnych danych podczas przetwarzania.
