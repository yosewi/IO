# Diagram sekwencji — UC-02 Porównanie dwóch okrążeń

Diagram pokazuje realizację przypadku użycia [UC-02](use-cases/UC-02-compare-laps.md) w module Coaching: gracz prosi w czacie o porównanie dwóch okrążeń, model językowy zleca wywołanie narzędzia `compare_laps`, a narzędzie pobiera porównanie z modułu analizy.

![Diagram sekwencji UC-02](https://www.plantuml.com/plantuml/svg/RPE_JiCm4CPtFyMf4qYjX93QeGCggX0B58OYHdHDBEhMjIF78OedL57n0YnL7wChMvCNuKdm7nfIjHcYsBxxxlVTEODKezBPWXEYcUOKdeQTYqluUV-2HwbssroWO1JYVBUDfY3dgbnLtxJwW1mYWn6ZX62afO9RXP4XYHLZ4KjGQ6WD3UeMO0h3AUh3etiPKmwpScsAkSmB7-Nt3iD6g4ovZeqbYEJ27j4NZadgmyTIyYFHh5e22kJC1Crh-rsaB2N4yq7doiFqQtEpsfEpsGK6FMU8lQ6cWPkujqlqV3QpqAubROXHK4Wr4pfh0sUsaI3sl2GOxDJrdejSLajRhkdZhDk6tlb_1MUfVp82kOQ76XJ1LhCCit9bv-0Gx23WrJb40lPnGavmR_-qtn1RkwrxvNRt2syXSDrXClHeB9N21yNqT78et_0ks1oI-ZeXeJobC6BK2DV3vWHuDe4eYqqHEdjApYrlb9AAK14VZISKgmU1HvCOArfjoa-GSI9pHjsmWeIDy9VaJuCrYG7vH49UpB3QM4n7EgcMja96IACB_i8CB9RxeNu1)

```plantuml
@startuml

title UC-02 — Porównanie dwóch okrążeń w czacie

actor Gracz
participant "Czat" as Chat
participant "Model językowy" as Model
participant "Narzędzie compare_laps" as Tool
participant "Moduł analizy" as Analysis

Gracz -> Chat: Porównaj okrążenie 5 i 6
activate Chat

Chat -> Model: Pytanie, dane stintu, lista narzędzi
Model --> Chat: Wywołaj compare_laps(5, 6)

Chat -> Tool: compare_laps(5, 6)

alt Okrążenia istnieją w stincie gracza
    Tool -> Analysis: Porównaj okrążenia
    activate Analysis
    Analysis --> Tool: LapComparison
    deactivate Analysis
    Tool --> Chat: Wynik porównania
else Nieznane okrążenie lub cudzy stint
    Tool --> Chat: ToolError
end

Chat -> Model: Wynik narzędzia
Model --> Chat: Treść odpowiedzi
Chat --> Gracz: Wyniki porównania albo wyjaśnienie błędu

deactivate Chat
@enduml
```

### Uczestnicy

| Uczestnik | Odpowiedzialność | Klasa w kodzie |
|-----------|------------------|----------------|
| Gracz | Zadaje pytanie w czacie | — |
| Czat | Przekazuje pytanie do modelu, wykonuje zlecone narzędzia, zwraca odpowiedź | `StintChatSession` (z `FunctionInvokingChatClient`) |
| Model językowy | Decyduje, które narzędzie wywołać, i pisze odpowiedź | `IChatClient` |
| Narzędzie `compare_laps` | Sprawdza okrążenia gracza i zwraca wynik porównania | `DataTools` |
| Moduł analizy | Porównuje dwa okrążenia | `IAnalysisModule` (obecnie atrapa) |

### Jak odczytać scenariusz

1. Gracz prosi w czacie o porównanie okrążeń 5 i 6.
2. Czat przekazuje pytanie modelowi, a model zleca wywołanie `compare_laps`.
3. Jeśli okrążenia istnieją w stincie gracza, narzędzie pobiera porównanie z modułu analizy i zwraca wynik.
4. Jeśli okrążenia nie ma albo stint należy do kogoś innego, narzędzie zwraca `ToolError`.
5. Model na podstawie wyniku pisze odpowiedź: wyniki porównania albo wyjaśnienie błędu.

---

## Decyzje projektowe

### 1. Skąd narzędzie wie, czyje okrążenia porównuje?

**Problem:** Model sam generuje argumenty narzędzia. Gdyby podawał też identyfikator kierowcy, mógłby sięgnąć po cudze dane.

**Alternatywy:** Model podaje `driverId` i `stintId` albo tylko numery okrążeń, a resztę narzędzie bierze z kontekstu sesji.

**Wybór:** Model podaje tylko numery okrążeń. Kierowca i stint pochodzą z kontekstu sesji czatu (`ToolContext`, decyzja D4).

**Uzasadnienie i konsekwencje:** Model nie widzi identyfikatora kierowcy, więc nie może go podmienić. Konsekwencja: każda sesja czatu musi mieć własny kontekst.

---

### 2. Jak zgłaszać błąd narzędzia?

**Problem:** Gracz może zapytać o okrążenie, którego nie ma (scenariusz alternatywny).

**Alternatywy:** Rzucić wyjątek i przerwać odpowiedź albo zwrócić błąd jako zwykły wynik narzędzia.

**Wybór:** Błąd jako zwykły wynik (`ToolError`). Nieznane okrążenie i cudzy stint dają ten sam błąd.

**Uzasadnienie i konsekwencje:** Model może poprawić wywołanie albo wyjaśnić graczowi problem, a rozmowa trwa dalej. Ten sam błąd nie zdradza, czy cudzy stint istnieje. Konsekwencja: treść odpowiedzi zależy od modelu, więc trzeba ją sprawdzać w ewaluacji czatu.

---

### 3. Kto decyduje o wywołaniu porównania?

**Problem:** Dane do porównania trzeba dostarczyć modelowi. Można to zrobić z góry albo na żądanie.

**Alternatywy:** Czat sam dołącza porównania okrążeń do każdego pytania (push) albo model wywołuje narzędzie, gdy uzna to za potrzebne (pull).

**Wybór:** Pull: model sam wywołuje `compare_laps`.

**Uzasadnienie i konsekwencje:** Do modelu trafiają tylko dane potrzebne do danego pytania, a nie wszystkie możliwe porównania. Konsekwencja: odpowiedź trwa dłużej (dodatkowe zapytanie do modelu), a model może nie wywołać narzędzia, gdy powinien.
