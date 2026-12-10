# Bezpieczeństwo MyLife App

## Zgłaszanie luk
Napisz prywatnie przez GitHub: **Security → Report a vulnerability** w repozytorium `alekw2608-cyber/mylife`. Nie publikuj szczegółów luki w otwartym zgłoszeniu. Odpowiadam w ciągu 7 dni.

## Model zagrożeń
Aplikacja działa w całości w przeglądarce. Nie ma serwera aplikacji, bazy danych, panelu `/admin`, kont ani logowania po stronie serwera, więc nie ma czego atakować przez typowe ścieżki (`/admin`, `/wp-login`, `/.env`, `/phpmyadmin`). Strona 404 jest neutralna. Dane leżą na urządzeniu użytkownika, opcjonalnie szyfrowane hasłem (PBKDF2-SHA-256, 600 000 iteracji, AES-256-GCM). Jedyne połączenia sieciowe: aktualizacja plików aplikacji, opcjonalna synchronizacja z OneDrive użytkownika (zakres tylko folder aplikacji), mapa OpenStreetMap i pogoda Open-Meteo.

## Zabezpieczenia
- Content-Security-Policy: skrypt dopuszczony wyłącznie po skrócie SHA-256 (bez `unsafe-inline` i `unsafe-eval`), `object-src 'none'`, `base-uri 'none'`, `frame-src 'none'`, `form-action 'self'`, lista dozwolonych adresów połączeń.
- Wstrzyknięty kod i atrybuty `onclick=` / `onerror=` nie wykonują się; naruszenia trafiają do dziennika diagnostycznego.
- Blokada osadzania w ramce (clickjacking).
- Odrzucanie adresów `javascript:`, `vbscript:` i `data:text/html` we wszystkich tworzonych elementach.
- Import kopii zapasowej: usuwanie kluczy `__proto__` i `constructor.prototype` (zatrucie prototypów).
- Eksport CSV: neutralizacja formuł (`=`, `+`, `-`, `@`).
- Ochrona hasła: blokada na minutę po 4 błędnych hasłach (także po przeładowaniu strony), automatyczna blokada po opuszczeniu aplikacji (ustawienie), opcjonalnie biometria (WebAuthn).
- Service worker zapisuje tylko poprawne odpowiedzi tego samego pochodzenia; obce ścieżki dostają 404.
- Linki zewnętrzne z `rel="noopener noreferrer"`; brak zewnętrznych skryptów i czcionek.

## Testy
`tests/security.js` (CSP, wstrzyknięcia, prototypy, URL, CSV, ramka, trasy, złośliwa kopia), `tests/xss.js`, `tests/lockout.js`, `tests/kdf.js`.
