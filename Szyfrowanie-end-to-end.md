W trybie **P2P** obraz, dźwięk i kanały danych szyfruje sam WebRTC (DTLS-SRTP) – bezpośrednio między uczestnikami.

W trybie **SFU** serwer przekazuje strumienie, więc Tutaj szyfruje dodatkowo każdą zakodowaną klatkę obrazu i dźwięku
(WebRTC Encoded Transform, `RTCRtpScriptTransform`), zanim trafi do serwera:

- każdy uczestnik losuje własny klucz AES-256-GCM i przekazuje go pozostałym kanałem danych P2P (DTLS, poza serwerem);
  klucz nigdy nie idzie przez sygnalizację – wiadomości z kluczem przekazane przez serwer są ignorowane;
- gdy ktoś wychodzi (lub zostaje usunięty), pozostali zmieniają klucze (stary jeszcze przez chwilę odszyfrowuje klatki w drodze);
- w klatce zostają jawne tylko bajty, których potrzebuje SFU: nagłówek VP8, nagłówki NAL H.264 do pierwszego wycinka
  (reszta po zaszyfrowaniu jest „escapowana”, żeby nie powstał kod startu), bajt TOC Opusa – i one też są uwierzytelniane
  (AAD), więc nie da się ich podmienić; każda klatka ma losowy IV;
- odbiorca odrzuca każdą klatkę, której nie da się odszyfrować i uwierzytelnić – nic niezaszyfrowanego nie trafi do dekodera;
- nic niezaszyfrowanego nie wyjdzie do serwera: nadajnik startuje na zastępczej ścieżce, a prawdziwa kamera i mikrofon idą
  dopiero, gdy worker potwierdzi, że klatki faktycznie przechodzą przez szyfrowanie. Chromium po cichu pomija
  transformację przypisaną po negocjacji połączenia, dlatego Tutaj podpina ją wewnątrz negocjacji mediasoup-client
  (`addTransceiver` / zdarzenie `track`) i to weryfikuje; gdy się nie da – pokój wraca do P2P;
- klient bez obsługi szyfrowania (np. stara przeglądarka) trzyma pokój w P2P – serwer nie wybierze wtedy SFU.

## Kod bezpieczeństwa

Ustawienia → Połączenie, kolumna „Kod”: skrót obu odcisków certyfikatów DTLS danego połączenia P2P. Serwer sygnalizacji
teoretycznie mógłby podstawić własne certyfikaty (atak „man in the middle”) – wtedy kody po obu stronach się różnią.
Zgodny kod, porównany głosem, potwierdza, że klucze dotarły do właściwej osoby.

## Testy

`packages/client/test/frame.test.ts` (format klatki, ucieczka H.264, odrzucanie złych kluczy i zmian) oraz
`packages/e2e/tests/e2ee.spec.ts` (uczestnik bez kluczy nie widzi obrazu, rotacja kluczy, klient bez E2EE, kody,
awaria szyfrowania).
