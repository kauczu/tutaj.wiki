Ustawienia jakości są w lobby („Urządzenia, jakość i ustawienia zaawansowane”) i w trakcie rozmowy (Ustawienia → Jakość).
Zmiany działają od razu, bez ponownego łączenia (w trybie SFU kodek obrazu zmienia się przy następnym przełączeniu trybu).

| | Rozmowa (domyślny) | Gra |
|---|---|---|
| Dźwięk | Opus 64 kb/s, redukcja echa, szumów i automatyczne wzmocnienie | **studyjny**: Opus stereo 160 kb/s, bez filtrów |
| Kamera | 720p, 30 kl/s | 1080p, 30 kl/s (jeśli kamera pozwala) |
| Limit wysyłania | brak (decyduje estymacja pasma) | 4 Mb/s – rozmowa nie zapcha łącza i nie podniesie pingu w grze |

**Dźwięk studyjny** najlepiej brzmi na słuchawkach. Gdy grasz na głośnikach, zaznacz **„Usuwanie echa”**: zostaje
stereo i 160 kb/s, bez redukcji szumów i automatycznej głośności, a rozmówcy nie usłyszą siebie. Dźwięku gry z głośników
to nie usuwa, a gdy mówicie jednocześnie, głos bywa chwilami ściszany. Wybór jest zapamiętywany i nie zmienia profilu.

## Wspólne dla obu profili

- **RED** (redundantne audio) w P2P i **FEC** Opusa – zgubiony pakiet nie powoduje dziury w dźwięku;
- **kodowanie sprzętowe**: gdy karta graficzna koduje H.264, obraz idzie w H.264 (procesor zostaje dla gry); można też
  wybrać H.264 lub VP8 ręcznie;
- przy przeciążeniu kamera traci rozdzielczość, a nie płynność;
- w aplikacji desktopowej okno rozmowy w tle (za grą) nie jest spowalniane;
- Ustawienia → Połączenie → „Wysyłasz: …” pokazuje bieżącą rozdzielczość, kodek (sprzętowo/programowo) i przepływności;
  znacznik **GPU** / **CPU** obok P2P/SFU na pasku rozmowy mówi, który koder faktycznie koduje teraz obraz kamery.

Gdy ktoś wysyła w wysokiej jakości (dźwięk studyjny lub 1080p), pokój z co najmniej 3 osobami od razu przechodzi na SFU –
kilka strumieni 1080p z jednego łącza to zbyt wiele dla typowego uploadu i dla pingu w grze.

## Szczegóły techniczne

- Wykrywanie kodera sprzętowego to krótka próba kodowania przez lokalne połączenie (Chromium zgłasza
  `mediaCapabilities.powerEfficient = false` nawet przy działającym NVENC). Koder ujawnia się dopiero po przechwyceniu
  kamery lub mikrofonu.
- Kodek wybiera każdy nadawca osobno (`RTCRtpEncodingParameters.codec`), niezależnie od preferencji rozmówcy.
- Router SFU ma H.264 w profilu baseline `42001f` – Chromium koduje `42e01f` tylko programowo (OpenH264).
- Przy przeciążeniu: `degradationPreference: maintain-framerate`.
- Stereo i wysoki bitrate Opusa w P2P wymagają parametrów `stereo=1`/`maxaveragebitrate` w SDP (`tuneOpusSdp`); docelowa
  przepływność jest ustawiana per nadawca (`RTCRtpSender.setParameters`), więc zmienia się bez renegocjacji.
- Usuwanie echa w dźwięku studyjnym to sam `echoCancellation: true` przy wyłączonych `noiseSuppression`
  i `autoGainControl` – Chromium zachowuje wtedy 2 kanały.
