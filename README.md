# Deck Studio — instalare pas cu pas
Prototip independent, în limba română. Nu include codul sau materialele originale ale site-ului de referință.

## 1. Test local
Dezarhivează. Instalează Python 3 dacă nu îl ai. Deschide terminalul în folderul cu index.html și rulează `python -m http.server 8000` (Windows: `py -m http.server 8000`). Deschide http://localhost:8000. Nu deschide index.html direct prin dublu clic, deoarece folosește module JavaScript. Editorul funcționează fără Supabase. Datele rămân în browser; exportă periodic JSON.

## 2. Publicare GitHub Pages
1. Intră pe https://github.com și creează un repository public, de exemplu deck-studio.
2. Add file > Upload files. Încarcă fișierele din folder (index.html trebuie să fie la rădăcină), apoi Commit changes.
3. Settings > Pages > Build and deployment > Deploy from a branch. Selectează main și /(root), apoi Save.
4. Așteaptă publicarea și deschide adresa afișată, de regulă https://UTILIZATOR.github.io/deck-studio/.

## 3. Supabase
1. Creează un cont pe https://supabase.com și un proiect nou.
2. În SQL Editor > New query, copiază integral setup.sql și apasă Run o singură dată, într-un proiect nou.
3. În Project Settings / API Keys (sau Connect), copiază Project URL și cheia publică anon/publishable. NU folosi service_role sau secret key.
4. În GitHub, editează config.js și introdu cele două valori între ghilimele. Commit changes.
5. În Supabase Authentication > URL Configuration, setează Site URL la adresa GitHub Pages și adaugă aceeași adresă în Redirect URLs. Pentru test local adaugă http://localhost:8000/.
6. Verifică Authentication > Providers > Email: autentificarea prin email trebuie activată. Pentru utilizare reală configurează SMTP propriu dacă serviciul implicit limitează trimiterea.

## 4. Utilizare
Creează o prezentare, adaugă slide-uri, apasă Editare. Opțiunile de vot se scriu câte una pe rând. Notițele rămân locale și nu sunt trimise participanților. Folosește săgețile, Fullscreen, Spotlight și Timer. Export/Import transferă prezentările ca JSON. Pentru sesiuni, apasă Cont / conectare, introdu emailul, deschide linkul primit în același browser, apoi apasă Sesiune și copiază linkul. Deschide linkul pe alt dispozitiv. Schimbă slide-ul și votează; verifică numărătoarea pe ecranul gazdei. Închide sesiunea la final.

## 5. Limite și securitate
Acesta este un MVP static, JavaScript nativ, nu React. Designul este original, inspirat de prezentări interactive, nu o copie pixel-perfect. Prezentările sunt stocate local, nu sincronizate în cloud. Supabase sincronizează slide-ul activ și voturile. Sesiunile sunt publice pentru citire la nivel API; voturile sunt anonime, modificabile și nu sunt protejate împotriva manipulării. Nu folosi date confidențiale, personale sau evaluări oficiale. Pentru producție sunt necesare politici de acces mai stricte, autentificarea participanților, limitare de trafic și teste. Nu există dashboard administrativ separat, export PPTX/PDF, timer sincronizat sau fereastră separată de prezentator. Testul online necesită propriul proiect Supabase și nu a fost executat aici.
