## Model Domenowy (Analiza Telemetrii i Inżynieria Wyścigowa)

Model opisuje domenę analizy jazdy na torze wyścigowym, łączącą surowe dane telemetryczne z diagnostyką techniki kierowcy oraz zachowania pojazdu. 

### Główne obszary modelu:
* **Struktura sesji i toru:** Hierarchia przejazdów (`Driver` $\rightarrow$ `Session` $\rightarrow$ `Stint` $\rightarrow$ `Lap`) osadzona w kontekście konkretnego obiektu (`Track` podzielony na zakręty `Corner`), auta (`Car`), jego ustawień (`CarSetup`) oraz warunków pogodowych (`TrackWeather`).
* **Telemetria:** Zbieranie próbek w czasie rzeczywistym (`TelemetrySample`) oraz agregacja danych w podziale na poszczególne zakręty (`CornerTelemetry`), z możliwością bezpośredniego zestawiania okrążeń (`LapComparison`).
* **Diagnostyka przejazdu:** Analiza wydajności w każdym zakręcie (`CornerDiagnostic`) przez porównanie przejazdów z okrążeniem referencyjnym, wyliczanie strat czasowych w poszczególnych fazach zakrętu (`PhaseLoss` dla `Braking`, `TurnIn`, `Apex`, `Exit`), wykrywanie błędów kierowcy (`DetectedAnomaly`, `RecurringMistake`), ocenę stanu opon (`TireDiagnostic`) oraz identyfikację problemów z prowadzeniem pojazdu (`HandlingObservation`).
* **Rekomendacje:** Generowanie wskazówek trenerskich (`CoachingFeedback`) i korekt ustawień auta (`SetupRecomendation`) w oparciu o bazę wiedzy oraz reguły inżynieryjne (`SetupRule`, `DriveTechiniqueDocument`).

### Diagram klas

```mermaid
classDiagram
    class Session
    class Track
    class Corner
    class Stint
    class Lap
    class Sector
    class CornerTelemetry
    class CornerDiagnostic
    class PhaseLoss
    class DetectedAnomaly
    class TireDiagnostic
    class CornerPhase {
        <<enumeration>>
        Braking
        TurnIn
        Apex
        Exit
    }
    class Wheel{
        <<enumeration>>
        FrontRight
        FrontLeft
        RearRight
        RearLeft
    }
    class DrivingAnomaly{
        <<enumeration>>
    }
    class CarSymptom{
        <<enumeration>>
    }
    class HandlingObservation
    class Driver
    class Car
    class RecurringMistake
    class TelemetrySample
    class LapComparison
    class CarSetup
    class TrackWeather
    class SetupParameter
    class BaselineSetup
    class CoachingFeedback
    class SetupRecommendation
    class SetupRule
    class DriveTechiniqueDocument
    class ChatSession

    Session --> "1" Track : odbywa sie na
    Track "1" *-- "1..*" Corner : sklada sie z
    Session "1" *-- "1..*" Stint : sklada sie z
    Stint "1" *-- "1..*" Lap : sklada sie z
    Lap "1" *-- "1..*" CornerTelemetry : zawiera
    CornerTelemetry --> "1" Corner : dotyczy
    Stint "1" *-- "0..*" CornerDiagnostic : analizuje
    CornerDiagnostic --> "1" Corner : dotyczy
    CornerDiagnostic "1" --> "1" CornerTelemetry : średnie
    CornerDiagnostic "1" --> "1" CornerTelemetry : referencja
    CornerDiagnostic "1" *-- "1..4" PhaseLoss
    CornerDiagnostic "1" *-- "0..*" DetectedAnomaly : bledy kierowcy
    PhaseLoss --> "1" CornerPhase : dotyczy
    DetectedAnomaly --> "1" CornerPhase
    Stint "1" *-- "1..4" TireDiagnostic 
    TireDiagnostic --> "1" Wheel
    DetectedAnomaly --> "1" DrivingAnomaly
    CornerDiagnostic --> "0..1" DrivingAnomaly : przyczyna źródłowa
    TireDiagnostic --> "0..*" CarSymptom : problemy z oponami
    Stint "1" *-- "0..*" HandlingObservation : problemy z autem
    HandlingObservation --> "1" CarSymptom
    HandlingObservation --> "1" CornerPhase
    HandlingObservation --> "1..*" Corner
    Driver "1" *-- "0..*" Session
    Session --> "1" Car
    Driver "1" *-- "0..*" RecurringMistake : powtarza bledy
    RecurringMistake --> "1" Corner
    RecurringMistake --> "1" DrivingAnomaly : typ bledu
    Lap "1" *-- "1..*" TelemetrySample
    LapComparison --> "2" Lap : porownuje
    Stint "1" *-- "0..1" CarSetup : ustawienia auta
    Stint "1" --> "1" TrackWeather
    CarSetup "1" *-- "1..*" SetupParameter : sklada sie z
    BaselineSetup --> "1" Car : dla auta
    BaselineSetup --> "1" Track : na tor
    BaselineSetup --> "1" TrackWeather
    Driver "1" --> "0..*" CoachingFeedback
    CoachingFeedback --> "0..1" Stint
    Driver "1" --> "0..*" ChatSession
    ChatSession "1" --> "0..*" CoachingFeedback
    CoachingFeedback "1" *-- "0..1" SetupRecommendation
    SetupRecommendation "1" --> "1" SetupRule
    CoachingFeedback "1" --> "0..*" DriveTechiniqueDocument
    BaselineSetup --|> CarSetup
    Track "1" --> "3" Sector : dzieli sie na
    Sector "1" --> "1..*" Corner
    SetupRecommendation "0..*" --> "0..1" HandlingObservation
    SetupRecommendation "0..*" --> "0..1" CarSetup
    CoachingFeedback "0..*" --> "0..*" RecurringMistake
```