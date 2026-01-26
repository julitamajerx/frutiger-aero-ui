# Frutiger Areo UI

Głównym celem było odwzorowanie złożonych efektów wizualnych z lat 2000. (takich jak szkło, metal, połysk czy tekstury węglowe) przy użyciu wyłącznie czystego kodu CSS/SASS, bez nadużywania plików graficznych. Wybrana estetyka służyła zmierzeniu się z odtworzeniem skomplikowanych tekstur i kształtów, wykraczających poza wszechobecny dzisiaj flat design.

Kluczowe elementy projektu: 
- Organizacja stylów w SCSS: Projekt został podzielony na **moduły**, co ułatwia zarządzanie kodem. Do automatyzacji pracy wykorzystałam **Watch SCSS** oraz **Live Server**, co pozwalało na bieżący podgląd zmian.

- Efektywne wykorzystanie SASS:

  - Zmienne (**$variables**): Wszystkie kluczowe wartości (kolory, cienie, border radius) posiadają swoje zmienne, co pozwala na błyskawiczną podmianę motywu w całym projekcie.

  - **@mixin**: Logikę dla stanów hover i active przeniosłam do @mixin, aby uniknąć powtarzania kodu i zachować spójność interakcji.

  - Dziedziczenie (**@extend**): Każdy rodzaj przycisku posiada swój styl bazowy (core) oraz trzy rozmiary, które są rozszerzeniem wyglądu podstawowego.

- Stworzyłam niestandardowy wygląd paska przewijania (scrollbar thumb) za pomocą właściwości **webkit**, aby dopasować go do klimatu całego interfejsu.

- Responsywność (RWD): Zastosowałam układ **CSS Grid**, który automatycznie zwija się do jednej kolumny na urządzeniach mobilnych, dbając o czytelność komponentów.

### Co wynioslam z projektu?

Dzięki wybranemu stylowi mogłam znacząco pogłębić wiedzę z zakresu SASS oraz zaawansowanego stylowania w CSS. Projekt pozwolił mi w praktyce przetestować:

- Wielowarstwowe cienie: Łączenie box-shadow (zarówno wewnętrznych inset, jak i zewnętrznych), aby uzyskać efekt głębi i trójwymiarowości.

- Złożone gradienty: Praca z linear-gradient oraz kolorami rgba, co było kluczowe do oddania efektu połysku i przezroczystości.

Uważam tę wiedzę za szczególnie cenną w kontekście powracającej mody na estetykę Y2K oraz Frutiger Aero. Obserwowany obecnie wzrost popularności m.in. glassmorphismu pokazuje, że umiejętność tworzenia takich detali wizualnych jest coraz bardziej poszukiwana i pozwala tworzyć nowoczesne, wyróżniające się interfejsy.
