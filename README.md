# EaseUS Partition Master 19.1 — pełna wersja na Windows

Zarządzanie dyskami bez oddzielnego bootowania: zmiana rozmiaru, scalanie, klonowanie i konwersja
partycji z poziomu systemu. Build offline, poprawka dołączona, aktywacja nie wymaga konta EaseUS.

<p align="center">
  <a href="https://github.com/BrandArbiterRampart/easeus-partition-master-pobierz/releases/latest">
    <img src="https://img.shields.io/badge/Pobierz-19.1-0f7bd2?style=for-the-badge&labelColor=0b1017&logo=windows&logoColor=white" alt="Pobierz EaseUS Partition Master 19.1" height="44">
  </a>
</p>

<p align="center"><code>hasło archiwum: Kq7tRmVx2B</code></p>


## Co robi

Zmiana rozmiaru partycji systemowej bez wchodzenia w WinPE to cały sens tej wersji. Sąsiednie
partycje przesuwają się same, dane zostają na miejscu, operacja trafia do kolejki i rusza dopiero po
zatwierdzeniu przez *Wykonaj*.

| Operacja | Partycja systemowa | Wymaga restartu |
|---|---|---|
| zmiana rozmiaru / przesunięcie | tak | nie |
| scalanie dwóch partycji | tak | nie |
| dzielenie partycji | tak | nie |
| klonowanie dysku na SSD | tak | nie |
| konwersja MBR ↔ GPT | tak | tak, przy dysku systemowym |
| odzyskanie usuniętej partycji | nie | nie |
| wyrównanie 4K | tak | nie |

Kolejka jest odwracalna: dopóki nie klikniesz *Wykonaj*, nic nie jest zapisywane na dysku.

## Wymagania

- Windows 10 21H2 / 11 x64, 2 GB RAM
- prawa administratora
- przy klonowaniu: docelowy SSD nie mniejszy niż zajęte dane źródła
- BitLocker wyłączony albo zawieszony na czas operacji

## Instalacja

1. Rozpakuj archiwum hasłem z góry
2. `EaseUS_Partition_Master_19.1_Setup.exe` jako administrator
3. Nie zaznaczaj „Zainstaluj WinPE”, jeśli nie robisz nośnika ratunkowego
4. Po instalacji nie uruchamiaj kreatora — licencja jest już wgrana w build

Szczegóły w [docs/INSTALL.md](docs/INSTALL.md).

## Nośnik ratunkowy

<details>
<summary>WinPE — kiedy i po co</summary>

Nośnik przydaje się tylko przy dysku, z którego system nie wstaje. Kreator zapisuje na pendrivie
środowisko z samym narzędziem; trzeba mieć pendrive 1 GB i zezwolić na formatowanie.

Po restarcie z nośnika litery dysków mogą się przesunąć — partycję systemową rozpoznajesz po rozmiarze
i etykiecie, nie po literze.
</details>

## Problemy

| Objaw | Przyczyna |
|---|---|
| „Wykonaj” nieaktywne | operacja wisi w kolejce, brak zatwierdzenia |
| Zmiana rozmiaru zablokowana | na partycji jest nieskończona operacja albo błąd systemu plików |
| Klonowanie kończy się na 99% | docelowy dysk mniejszy niż zajęte dane |
| Po konwersji MBR→GPT system nie wstaje | brak Partycji EFI, kreator jej nie tworzy za Ciebie |
| BitLocker zgłasza błąd klucza | wolumen nie został zawieszony przed operacją |

## Uwagi

- przed operacją na partycji systemowej zrób kopię — narzędzie działa poprawnie, ale prąd i tak bywa
  wyłączany w najgorszym momencie
- nie przenoś partycji systemowej na końcu dysku, jeśli na płycie jest stary BIOS
- po klonowaniu na większy SSD wolne miejsce nie powiększa się samo — dociągnij partycję ręcznie

## Suma kontrolna

```
SHA-256  9e0a6d1a814c1a872bd84da87874b60ea43125a7d46a2ff6bb65bb4f7e9461ad
```

## Historia

**19.1** — exFAT bez limitu rozmiaru, blokada konwersji przy brakującej partycji EFI, szybszy
kreator WinPE. Reszta w [CHANGELOG.md](CHANGELOG.md).
