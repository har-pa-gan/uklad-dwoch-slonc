# Układ Dwóch Słońc — moduł do Foundry VTT

Mapa układu planetarnego (orbity, dwa słońca, sfery kryształowe, magiczne mgławice,
trasy lotu statków) do śledzenia na żywo przez cały stół. Ty jako Mistrz Gry sterujesz
wszystkim z jednego panelu; gracze widzą mapę na bieżąco, w swoim własnym oknie gry —
bez odświeżania, bez proszenia Cię o zrzut ekranu.

## ⚠️ Zanim zaczniesz — bądź świadomy ograniczeń

Zbudowałem i przetestowałem to najdokładniej, jak mogłem — łącznie z symulacją dwóch
osobnych klientów (GM i gracza) współdzielących wspólny stan, żeby sprawdzić, czy
synchronizacja na żywo faktycznie działa. **Nie mam jednak dostępu do prawdziwego
Foundry VTT i nie mogłem tego uruchomić w Twojej realnej instalacji.** Foundry
regularnie zmienia swoje API między wersjami, więc jest szansa, że coś będzie
wymagało poprawki po pierwszym realnym teście. Celowo unikałem najbardziej
zmiennych części API Foundry (m.in. klasy Application i haka
`getSceneControlButtons`) właśnie po to, by zminimalizować to ryzyko — moduł
opiera się wyłącznie na bardzo stabilnych podstawach (`Hooks`, `game.settings`,
`game.user.isGM`) i własnym, niezależnym panelu wstrzykiwanym na stronę.

Jeśli coś nie zadziała: otwórz konsolę przeglądarki (F12 → zakładka Console),
skopiuj czerwone błędy zaczynające się od „Układ Dwóch Słońc” i wklej mi je —
naprawię.

## Instalacja (ręczna, z pliku)

Foundry nie ma mnie w oficjalnym katalogu modułów, więc instalacja jest ręczna:

1. Rozpakuj załączony plik `uklad-dwoch-slonc-foundry-module.zip`.
2. Skopiuj cały folder `uklad-dwoch-slonc` (ten ze środka archiwum, zawierający
   `module.json`) do folderu `Data/modules/` swojej instalacji Foundry.
   - Jeśli hostujesz Foundry sam: to podfolder `Data/modules/` obok `Data/worlds/`.
   - Jeśli używasz usługi hostingowej (np. The Forge): zwykle jest tam panel do
     ręcznego wgrywania plików modułu — poszukaj opcji „upload” / „manual install”.
3. Uruchom ponownie Foundry (albo odśwież stronę administracyjną modułów).
4. Wejdź w swój świat → **Ustawienia gry → Zarządzaj modułami** i zaznacz
   „Układ Dwóch Słońc — Kartograf Dzikiej Przestrzeni”.
5. Zapisz i odśwież.

## Jak używać

- Po wczytaniu świata, w prawym dolnym rogu ekranu pojawi się okrągły przycisk 🪐.
- **Ty (GM)** klikasz go i widzisz dokładnie ten sam panel, co w tej rozmowie —
  wszystkie zakładki, edycję orbit/ciał/sfer/mgławic/tras lotu, cofanie zmian,
  chronometr symulacji.
- **Gracze** klikają ten sam przycisk 🪐 i widzą tylko mapę na żywo — bez edycji,
  bez zakładek — plus status sfer kryształowych. Aktualizuje się automatycznie,
  gdy Ty coś zmienisz (ok. sekundę po edycji, tyle wynosi opóźnienie autozapisu).
- Dane są wspólne dla całego świata Foundry (zapisane po stronie serwera), więc
  przetrwają zamknięcie przeglądarki i będą czekać przy następnej sesji.
- Tylko Ty (GM) możesz zapisywać zmiany — próba edycji przez gracza jest
  blokowana już po stronie modułu.

## Co dalej

Jeśli chcesz, żeby przycisk 🪐 był w innym miejscu, żeby otwierało się to
automatycznie przy starcie sesji, albo żeby dodać to do paska narzędzi scen
zamiast pływającego przycisku — powiedz, dopracujemy to razem po tym, jak
zobaczysz, jak działa w praktyce.
