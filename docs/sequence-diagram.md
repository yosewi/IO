# Diagram sekwencji — UC-02 Porównanie dwóch okrążeń

Diagram pokazuje realizację przypadku użycia [UC-02](use-cases/UC-02-compare-laps.md) przez czat z asystentem AI (FR-02, FR-05): gracz prosi o porównanie dwóch okrążeń, model językowy zleca wywołanie narzędzia porównania, a narzędzie pobiera wynik z modułu analizy.

![Diagram sekwencji UC-02](https://www.plantuml.com/plantuml/svg/TLExRi8m5Dtz5LTChGHILGa6XeesGvU-1ghEbzWg1cD7YTF8cIfKr1_eWlWCLZQI7-cNr7OW3OLcoCC-FlUSSsy6YSPOfpD1YEPQC7WEEXUNyFt-1KygtgupYP8peDbs7Ov1JUDYKMvO-G4PX3c6d162eLOntCOOvYIoP3pa4KeDhI17tG9C81YZFjowLvG9c1JBt4nLPZpAhnt27Z3EYoNDhOAeLeCD6VxWK2bnH9-MSq29WkSL-xLzDmbF2F5AeNFbPVLhcvEQrXdk0eUUiyRVKBFA0N5tTz0hjIUDTk6qWQ9aa6WkTTe6mMsa8FVAIMMrKzTxCPagvxPSrCYt4UnPjmszyzzYpjrfbLXZKMXuRApdeDchWWHdxc7RanAmbwDobFii_g7rsDfw7PnRtNzuFvMoEum2DRFnyqH93wBizE6gV2C8oQVDlX8c4lR7XzqiDzBOsTCUU8heffmN2zhVOPb36i8aFMfOLR5k3HxrPXYpSbLyWgAHoZXpxQieBCAFpOw37umZYf62p4omNDbUkdQEhA8bJGbfHE57Q61bkP_j1m00)

```plantuml
@startuml

title UC-02 — Porównanie dwóch okrążeń w czacie

actor Gracz
participant "Czat" as Chat
participant "Model językowy" as Model
participant "Narzędzie porównania okrążeń" as Tool
participant "Moduł analizy" as Analysis

Gracz -> Chat: Porównaj okrążenie 5 i 6
activate Chat

Chat -> Model: Pytanie, dane stintu, lista narzędzi
Model --> Chat: Wywołaj porównanie okrążeń (5, 6)

Chat -> Tool: Porównaj okrążenia (5, 6)

alt Okrążenia z tego samego toru
    Tool -> Analysis: Porównaj okrążenia
    activate Analysis
    Analysis --> Tool: LapComparison
    deactivate Analysis
    Tool --> Chat: Wynik porównania
else Okrążenia z różnych torów
    Tool --> Chat: Błąd: różne tory
end

Chat -> Model: Wynik narzędzia
Model --> Chat: Treść odpowiedzi
Chat --> Gracz: Wyniki porównania albo wyjaśnienie błędu

deactivate Chat
@enduml
```

### Uczestnicy

| Uczestnik | Odpowiedzialność | Powiązanie z modelem domenowym |
|-----------|------------------|--------------------------------|
| Gracz | Zadaje pytanie w czacie | `Driver` |
| Czat | Przekazuje pytanie do modelu, wykonuje zlecone narzędzia, zwraca odpowiedź | `ChatSession` |
| Model językowy | Decyduje, które narzędzie wywołać, i pisze odpowiedź | — |
| Narzędzie porównania okrążeń | Sprawdza wybrane okrążenia i zwraca wynik porównania | — |
| Moduł analizy | Porównuje dwa okrążenia zakręt po zakręcie | `Lap`, `CornerTelemetry`, `LapComparison` |

### Jak odczytać scenariusz

1. Gracz prosi w czacie o porównanie okrążeń 5 i 6.
2. Czat przekazuje pytanie modelowi, a model zleca wywołanie narzędzia porównania okrążeń.
3. Jeśli okrążenia są z tego samego toru, narzędzie pobiera porównanie z modułu analizy i zwraca wynik.
4. Jeśli okrążenia są z różnych torów (scenariusz alternatywny 1b z UC-02), narzędzie zwraca błąd.
5. Model na podstawie wyniku pisze odpowiedź: wyniki porównania albo wyjaśnienie, dlaczego porównanie nie jest możliwe.

---

## Decyzje projektowe

### 1. Skąd narzędzie wie, czyje okrążenia porównuje?

**Problem:** Model językowy sam generuje argumenty narzędzia. Gdyby podawał też identyfikator gracza, mógłby przez pomyłkę sięgnąć po okrążenia innego gracza.

**Alternatywy:** Model podaje identyfikator gracza i sesji razem z numerami okrążeń albo podaje tylko numery okrążeń, a gracza i stint narzędzie bierze z bieżącej rozmowy.

**Wybór:** Model podaje tylko numery okrążeń. Gracz i stint pochodzą z bieżącej rozmowy (`ChatSession` należy do jednego `Driver`).

**Uzasadnienie i konsekwencje:** Model nie widzi identyfikatora gracza, więc nie może go podmienić, a narzędzie zawsze działa na danych właściciela rozmowy. Konsekwencja: każda rozmowa musi być powiązana z graczem i stintem, o który pyta.

---

### 2. Jak zgłaszać błąd narzędzia?

**Problem:** Gracz może poprosić o porównanie okrążeń z różnych torów (scenariusz 1b) albo o okrążenie, które nie istnieje.

**Alternatywy:** Rzucić wyjątek i przerwać odpowiedź albo zwrócić błąd jako zwykły wynik narzędzia.

**Wybór:** Błąd jako zwykły wynik narzędzia, przekazywany z powrotem do modelu.

**Uzasadnienie i konsekwencje:** Model może poprawić wywołanie albo wyjaśnić graczowi problem własnymi słowami, a rozmowa trwa dalej. Konsekwencja: treść odpowiedzi zależy od modelu, więc trzeba sprawdzać, czy poprawnie przekazuje błąd graczowi.

---

### 3. Kto decyduje o wywołaniu porównania?

**Problem:** Dane do porównania trzeba dostarczyć modelowi. Można to zrobić z góry albo na żądanie.

**Alternatywy:** Czat sam dołącza porównania okrążeń do każdego pytania albo model wywołuje narzędzie, gdy uzna to za potrzebne.

**Wybór:** Model sam wywołuje narzędzie porównania okrążeń.

**Uzasadnienie i konsekwencje:** Do modelu trafiają tylko dane potrzebne do danego pytania, a nie wszystkie możliwe porównania. Konsekwencja: odpowiedź wymaga dodatkowego zapytania do modelu, co trzeba zmieścić w limicie 10 sekund (NFR-02), a model może nie wywołać narzędzia, gdy powinien.
