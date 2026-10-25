## Rozmowa

- wideo i dźwięk w siatce do 4 osób, wskaźnik mówiącego, przypinanie kafelka, pełny ekran (dwuklik)
- udostępnianie ekranu (w aplikacji desktopowej: wybór ekranu lub okna)
- czat i przesyłanie plików bezpośrednio między uczestnikami (do 2 GB, z kontrolą przepływu; przeciągnij i upuść)
- reakcje (👍 ❤️ 😂 😮 👏 🎉 – przycisk lub R, potem 1–6) unoszące się nad kafelkiem, także na nakładce w grze
- podnoszenie ręki, wyciszanie, wyłączanie kamery (zwalnia urządzenie), wybór mikrofonu, kamery i głośnika
- kamera i mikrofon włączają się dopiero po dołączeniu i wyłączają po rozłączeniu; podgląd przed rozmową na żądanie
- nagrywanie lokalne całej rozmowy (kompozycja kafelków i miks dźwięku → plik `.webm`)
- statystyki połączenia (opóźnienie, straty, trasa) i wskaźnik jakości na kafelkach
- hasło pokoju, link z zaproszeniem, skróty klawiszowe (M, V, S, H, C, R, P)
- obraz w obrazie (przeglądarka: Chrome, Edge) – małe okno z kamerami zawsze na wierzchu, z przyciskami mikrofonu,
  kamery i rozłączenia; przycisk lub P, a w Chrome/Edge otwiera się samo po przejściu do innej karty
- na telefonie rozmówca zajmuje cały ekran, a własna kamera to małe okienko w rogu (przeciągnij w inny róg, dotknij,
  żeby zamienić widoki); pasek przycisków chowa się sam, a rzadziej używane opcje i przełączenie kamery przód/tył
  są pod „⋯”
- [[Nakładka na grę]] (aplikacja desktopowa) – małe kamery współgraczy nad grą, skróty działające w grze
- profil jakości „Gra” – dźwięk studyjny (opcjonalnie z usuwaniem echa), kamera 1080p, kodowanie sprzętowe i limit
  wysyłania, zob. [[Jakość i profil Gra]]

## Gospodarz pokoju

Gospodarzem (👑) jest osoba, która założyła pokój; gdy wyjdzie, rola przechodzi na kolejną osobę. Gospodarz może:

- wyciszyć kogoś albo wszystkich,
- usunąć kogoś z pokoju (powrót zablokowany na 10 minut – po identyfikatorze sesji i adresie IP),
- przekazać rolę gospodarza,
- zablokować pokój dla nowych osób.

Uprawnienia egzekwuje serwer, a nie tylko interfejs.

## Niezawodność i prywatność

- rozmowa przetrwa awarię serwera – trwające połączenia bezpośrednie działają dalej, a klient sam wraca i wznawia sesję
- hybryda P2P/SFU – przy 2 osobach obraz płynie bezpośrednio, przy słabszych łączach pokój sam przechodzi przez serwer
  (lub ręcznie: Ustawienia → Połączenie); wskaźnik P2P/SFU na pasku rozmowy
- [[Szyfrowanie end-to-end]] także przez serwer – serwer przekazuje obraz i dźwięk, których nie może odczytać;
  kody bezpieczeństwa do porównania głosem

## Interfejs

- po polsku i angielsku – automatycznie według języka systemu lub przeglądarki, zmiana w ustawieniach zaawansowanych
  lobby; aplikacja desktopowa (menu, okna dialogowe, okienko aktualizacji) idzie za wyborem
- Ustawienia pogrupowane w tematy: Urządzenia, Jakość, Połączenie, Pokój, Nakładka i skróty, O aplikacji
- Pomoc – skrócona instrukcja obsługi: przycisk w Ustawieniach, stopka lobby albo klawisz F1
- PWA (instalowalna z przeglądarki, działa offline jako „powłoka”) i [[Aplikacja desktopowa]] z automatycznymi
  aktualizacjami

## Ograniczenia

- Ok. 10–20% sieci (NAT symetryczny, firmowe zapory) wymaga serwera TURN – w trybie lokalnym aplikacji desktopowej go nie ma.
- Certyfikat w trybie lokalnym (sieć LAN) jest generowany przez aplikację i wymaga jednorazowej akceptacji w przeglądarce.
- Czat nie jest przechowywany – kto dołączy później, nie widzi historii.
- Nakładka na grę jest widoczna nad grami w trybie „pełny ekran w oknie” (bez ramek), a nie w wyłącznym pełnym ekranie.
