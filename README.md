# CappyQRHunt – gra terenowa z kodami QR

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyQRHunt na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappyqrhunt/)

**Aplikacja: https://app.cappysoft.pl/CappyQRHunt/**

Narzędzie dla nauczyciela. Wpisujesz zagadki, drukujesz kartki z kodami i rozwieszasz je w szkole. Uczniowie skanują kody aparatem telefonu, a po dobrej odpowiedzi dostają literę hasła i wskazówkę, dokąd iść.

Otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować ani zakładać konta. Aplikacja działa po polsku i po angielsku.

## Co jest w środku

- **Zagadki:** do 16 stacji, obrazki na kartkach, kilka dobrych odpowiedzi i podgląd ekranu telefonu.
- **Wyrozumiałe sprawdzanie:** wielkie litery, polskie znaki i odstępy nie mają znaczenia, a „18” i „osiemnaście” to to samo.
- **Trasy:** każda drużyna może iść inną drogą, tak żeby nie spotykały się przy jednej stacji.
- **Wydruki:** stacje, karty drużyn, odpowiedzi dla opiekuna i wersja bez telefonów, z kopertami.
- **Plik z grą**, żeby zagrać ponownie albo podzielić się nią.

## Jak to działa bez serwera

Cała zagadka jest w kodzie QR, w części adresu po znaku `#`, której przeglądarka nie wysyła. Odpowiedź, litery i wskazówki są zaszyfrowane (PBKDF2 i AES-GCM). Otwiera je dopiero dobra odpowiedź. Krótkie odpowiedzi da się odgadnąć programem, więc to zabezpieczenie na potrzeby zabawy, nie sprawdzianu.

Do otwarcia strony stacji telefon potrzebuje internetu.

## Dane

Gry zostają w przeglądarce na komputerze nauczyciela. Telefon ucznia pamięta tylko zebrane litery i numer drużyny. Nic nie jest wysyłane.

## Testy

    node tools/test.js
    node tools/przegladarka.js

Drugi wymaga Chrome. `node tools/ogladanie.js` zapisuje zrzuty ekranów w `tools/out`.

Licencja MIT. © 2026 [CappySoft.pl](https://cappysoft.pl/)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyQRHunt/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
