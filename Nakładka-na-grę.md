Tylko w [[Aplikacja desktopowa|aplikacji desktopowej]]. Małe kamery współgraczy w rogu ekranu, nad grą: nazwa,
podświetlenie mówiącego, znacznik wyciszenia i reakcje; osoba z wyłączoną kamerą zajmuje tylko wąski pasek. Gdy Twój
mikrofon jest wyciszony, nad kafelkami świeci czerwony znacznik.

## Obsługa

- **przycisk nakładki** w pasku rozmowy;
- **skróty działające w grze** (aktywne tylko w trakcie rozmowy):
  - Ctrl+Shift+O – pokaż/ukryj nakładkę,
  - Ctrl+Shift+M – wycisz/włącz mikrofon (krótki sygnał dźwiękowy potwierdza zmianę),
  - Ctrl+Shift+H – zminimalizuj/przywróć okno rozmowy;
- skróty zmienisz w Ustawieniach → Nakładka i skróty: kliknij skrót i naciśnij nową kombinację (Ctrl, Alt lub Win
  z klawiszem albo sam klawisz F1–F24; skrót zajęty przez inny program jest odrzucany);
- tam też: monitor, róg ekranu, rozmiar, krycie (zapamiętywane) oraz opcja „pokazanie nakładki minimalizuje okno
  rozmowy, ukrycie je przywraca” (działa przy ręcznym przełączaniu, nie przy automatycznym otwarciu na początku rozmowy).

## Jak to działa

- Nakładka to osobne okno: przezroczyste, zawsze na wierzchu, nie przechwytuje myszy ani klawiatury i nigdy nie zabiera
  grze fokusu; okno ma dokładnie rozmiar swojej zawartości.
- Nie ingeruje w proces gry (żadnego wstrzykiwania do DirectX/Vulkan), więc nie koliduje z systemami anti-cheat. Ceną
  jest to, że widać ją nad grami w trybie „pełny ekran w oknie” (bez ramek), a nie w wyłącznym pełnym ekranie.
- Pokazuje te same strumienie co okno rozmowy (okno tej samej strony) – bez dodatkowego dekodowania i ruchu sieciowego.
  Każdy strumień jest dekodowany raz, niezależnie od liczby okien, które go wyświetlają; samo rysowanie obrazu w oknie
  rozmowy schowanym za grą to ok. 0,5% CPU (pomiar: 3 osoby).
