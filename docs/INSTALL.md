# Instalacja

## Potrzebne

- Windows 10 21H2 / 11 x64
- 2 GB RAM, 300 MB wolnego na dysku systemowym
- konto z prawami administratora
- hasło archiwum z README

## Kroki

1. Rozpakuj archiwum do pustego folderu (hasło z README)
2. `EaseUS_Partition_Master_19.1_Setup.exe` — prawy klawisz, *Uruchom jako administrator*
3. Kreator WinPE odznacz, chyba że robisz pendrive ratunkowy
4. Po instalacji zamknij kreator startowy

Build jest offline: instalator nie łączy się z serwerem licencji i nie prosi o konto.

## Kolejka operacji

Wszystkie zmiany najpierw lądują w kolejce na dole okna. Dane zapisują się dopiero po *Wykonaj* —
do tego momentu każdą pozycję można usunąć z listy prawym klawiszem.

## Partycja systemowa

Zmiana rozmiaru C: działa z poziomu działającego systemu, bez restartu. Wyjątek: konwersja MBR → GPT
na dysku systemowym wymaga restartu i samej konwersji nie da się już cofnąć.

## Klonowanie

1. *Klonuj dysk* → dysk źródłowy
2. Cel: nowy SSD, tryb inteligentny (kopiuje tylko zajęte sektory)
3. Po klonowaniu odłącz stary dysk przed pierwszym startem — dwa dyski z tym samym ID potrafią
   pomieszać litery

## Odzyskanie partycji

*Odzyskiwanie partycji* → *Szybkie skanowanie*. Znalezione pozycje są montowane tylko do odczytu, więc
przeglądanie nic nie nadpisuje. Zapisz na innym dysku niż ten, z którego odzyskujesz.

## Problemy

- **„Wykonaj” szare** — kolejka pusta albo operacja już zatwierdzona
- **Brak opcji zmiany rozmiaru** — partycja ma błąd systemu plików, sprawdź `chkdsk`
- **BitLocker** — zawieś wolumen przed operacją, inaczej klucz się rozjedzie
- **Błąd 0x80070057** — za mało wolnego miejsca na dysku systemowym dla pliku tymczasowego
