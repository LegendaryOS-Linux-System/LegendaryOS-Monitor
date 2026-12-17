# LegendaryOS Monitor

Monitor systemowy napisany **w całości w H#** — GUI z biblioteki [`gui`](libs/gui) (bit.io), archiwa `.hlib` obsługiwane
przez **oficjalne hlib API** (`bit -> hlib`), budowany przez **Bit.hk / bit**.

| Zakładka | Co pokazuje |
|---|---|
| Przegląd | CPU, RAM, swap, load average, liczba procesów, historia 60 próbek, obciążenie każdego rdzenia |
| Procesy | tabela 40 najbardziej obciążających procesów, sortowanie po CPU lub pamięci |
| Dyski | partycje `/dev/*` z zajętością |
| Sieć | prędkość pobierania/wysyłania i liczniki per interfejs, wykres pobierania |
| Biblioteki hlib | skan archiwów `.hlib` i ich weryfikacja (`hlib::open` + `hlib::check_strict`) |

Przyciski w nagłówku: **Pauza**, **Odświeżanie** (1 / 2 / 5 s), **Motyw** (dark → nord → dracula → tokyo → light).

## Struktura

```
Bit.hk            manifest bit (lang => h#, zależności: gui, hlib)
src/main.h#       widoki, pętla zdarzeń, tryb --dump
src/sysinfo.h#    zbieranie danych z /proc (std, strview) — bez GUI
src/ui.h#         cienka warstwa nad `gui` (zarządzanie uchwytami fasady C-ABI)
src/libs.h#       hlib API: find / open / check_strict
libs/gui/         biblioteka gui (HackerScript, MIT) — dołączona, żeby projekt budował się bez sieci
```

## Wymagania

* H# (`h#` 1.1+) i `bit` w `PATH`, biblioteka standardowa H# zainstalowana (`/usr/lib/HackerOS/H#/std`)
* **Rust (`cargo`)** — `gui` jest napisane w HackerScript z natywną warstwą w Rust. `bit` buduje z niego fasadę C-ABI
  (`gui.hlib`), z której korzysta H#. Pierwsza budowa trwa kilka minut.
* domyślny cel H# to `x86_64-unknown-linux-musl`: `rustup target add x86_64-unknown-linux-musl` i `musl-tools`
* statyczne `libzstd` i `libsodium` (`libzstd-dev libsodium-dev`) — wymaga ich `hlib`

```bash
bit install          # rejestruje libs/gui i instaluje hlib z indeksu bit
bit build            # → cache/build/release/legendaryos-monitor
./cache/build/release/legendaryos-monitor
```

Jeśli masz `gui` w indeksie bit, w `Bit.hk` możesz zamienić `path libs/gui` na `newest`.

## Uruchamianie

```
legendaryos-monitor            # okno GUI
legendaryos-monitor --dump     # jednorazowy zrzut tekstowy (bez GUI)
LOS_MONITOR_MAX_MB=256 legendaryos-monitor   # limit pamięci procesu przed automatycznym restartem (domyślnie 512)
```

GUI korzysta z Wayland lub X11. Do testów bez ekranu: `GUI_BACKEND=headless`.

## Uwagi techniczne (ważne)

* **Pliki `/proc` w H#**: `fs::read` zwraca `""` dla plików wirtualnych (rozmiar 0), więc dane są czytane przez
  `process::run_args("cat", …)`; `cat` dostaje maks. 63 argumenty, dlatego pliki `stat` procesów czytane są paczkami po 60.
* **Pamięć**: środowisko H# nie zwalnia stringów, a `str::split` kopiuje resztę tekstu przy każdym tokenie.
  Parsowanie jest więc zrobione na `std -> strview` (bez alokacji), a mimo to proces powoli rośnie (rząd dziesiątek KB
  na odświeżenie). Aktualne zużycie widać w nagłówku („monitor …”); po przekroczeniu `LOS_MONITOR_MAX_MB` monitor
  uruchamia nową instancję i kończy starą. Domyślne odświeżanie to 2 s, a procesy czytane są tylko na zakładce „Procesy”.
* **Fasada `gui`**: każde wywołanie zwraca nowy uchwyt (klon). `src/ui.h#` zwalnia argumenty po użyciu — przy
  pisaniu własnych widoków korzystaj z `ui::*`, a nie bezpośrednio z `Element_*`. `List_Message_get` zwraca uchwyt
  współdzielony z listą, więc zwalnia się tylko listę.
* Tabela procesów jest własna (`ui::table_of`) — `table()` z `gui` centruje komórki w przycisku wiersza.

## Licencja

Kod monitora: Apache-2.0 (patrz `LICENSE`). `libs/gui`: MIT (patrz `libs/gui/LICENSE`).
