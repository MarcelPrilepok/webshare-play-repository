# Webshare Play pre Kodi

[Stiahnuť repozitár a pozrieť návod](https://marcelprilepok.github.io/webshare-play-repository/)

1. V Kodi otvor **Doplnky → Inštalovať zo súboru ZIP** a vyber stiahnutý súbor `repository.webshare-play-1.0.0.zip`.
2. Vyber **Inštalovať z repozitára → Webshare Play Repository → Video doplnky → Webshare Play**. Ak máš staršiu inštaláciu zo ZIP, v detaile doplnku otvor **Verzie** a zvoľ verziu z tohto repozitára.
3. Od verzie 0.12.1 Webshare Play po štarte skontroluje aj aktualizácie nainštalovaného doplnku Titulky.com SK/CZ. V **Nastavenia → Informácie** spustíš aj ručnú kontrolu. Ak chceš každú inštaláciu potvrdiť, v **Nastavenia Kodi → Systém → Doplnky → Aktualizácie** zvoľ iba upozornenia bez inštalácie.
4. Ak v profile Kodi chýba katalóg, doplnok automaticky vytvorí prázdny. Existujúci katalóg aj vlastná cesta k databáze zostanú zachované.
5. Súkromný súbor `webshare-katalog.sqlite3` môžeš kedykoľvek načítať cez **Nastavenia → Katalóg → Aktualizovať obsah zo súboru**. Pri importe ponechaj cestu k databáze prázdnu.

## Titulky.com SK/CZ

V Kodi 20 a novšom spolupracujú Webshare Play od verzie 0.11.1 a Titulky.com SK/CZ od verzie 0.1.8. Keď otvoríš vyhľadávanie titulkov, doplnok skúsi dostupné anglické, slovenské a české názvy z katalógu. Zohľadní rok filmu alebo sériu a epizódu seriálu. Každú verziu titulkov zobrazí iba raz. Ak zadáš vlastný názov, vyhľadá ho samostatne.

V Kodi otvor **Doplnky → Inštalovať z repozitára → Webshare Play Repository → Titulky → Titulky.com SK/CZ**. Ak už máš doplnok zo ZIP, v časti **Verzie** vyber vydanie z Webshare Play Repository. Inštalátor repozitára stačí použiť raz.

Počas prehrávania otvor **Titulky → Stiahnuť titulky**, vyber službu a konkrétne titulky. Vyhľadávanie spúšťaš ručne. Ak Kodi nemá na sťahovanie vybranú češtinu ani slovenčinu, doplnok ponúkne oba jazyky. Pre súbory vyžadujúce prihlásenie zadaj vlastný účet Titulky.com v nastaveniach titulkového doplnku. Heslo sa ukladá lokálne v profile Kodi. Ak Titulky.com po prekročení denného limitu zobrazia obrázok CAPTCHA, opíš kód na klávesnici Kodi a potvrď ho. Tlačidlom Späť zadávanie zrušíš. Pri opakovanej výzve môžeš skúsiť nový obrázok. Od verzie 0.1.5 je kód predvolene zväčšený o 60 %. Ak sú okraje kódu orezané, v nastaveniach Titulky.com SK/CZ vypni voľbu Zväčšiť obrázok CAPTCHA. Od verzie 0.1.6 doplnok pri vyhľadávaní filmov rozpozná aj názvy s príponami ako [4k 2160p][Esp]. Pri ručnom hľadaní stačí zadať názov filmu a prípadne rok.

Od verzie 0.1.9 sú titulky zoradené podľa zhody s prehrávaným súborom a doplnok prehľadá aj ďalšie strany výsledkov. Rozpozná názvy s číslom na konci, napríklad Blade Runner 2049, dvojepizódy S02E05E06 a titulky v kódovaní UTF-16.

Verziu doplnku Titulky.com SK/CZ nájdeš v jeho nastaveniach v časti Informácie. Tlačidlom História zmien otvoríš prehľad všetkých vydaní aj bez internetu.

Od verzie 0.11.0 si Webshare Play zapamätá posledné ručne stiahnuté textové titulky pre konkrétny súbor filmu alebo epizódy. Pri ďalšom spustení aj pri pokračovaní ich načíta a zapne z profilu Kodi. Iná verzia videa má samostatný výber. Nové titulky vyberieš cez **Titulky → Stiahnuť titulky**. Nahradia predchádzajúce až po stiahnutí. Vypnutie titulkov počas prehrávania nezmaže uložený súbor.

Titulky z obdobia pred aktualizáciou treba vybrať ešte raz. Kópie zostávajú v priečinku `titulky` v profile doplnku na danom zariadení. Nie sú súčasťou zdieľaného katalógu. Doplnok sám nevyhľadáva ani nesťahuje titulky.

## kopilotTV

Prehliada filmy a seriály z vlastného účtu IPTV typu Xtream Codes podľa hodnotenia, roku, žánru a hercov. V Kodi otvor **Doplnky → Inštalovať z repozitára → Webshare Play Repository → Video doplnky → kopilotTV**. V nastaveniach vyplň adresu servera, meno, heslo a vlastný kľúč TMDB. Potom cez **Nastavenia → Katalóg → Načítať katalóg zo súboru** načítaj svoj súkromný katalóg.

Tento produkt používa TMDB API, ale nie je schválený ani certifikovaný spoločnosťou TMDB.

Repozitár obsahuje iba doplnky a súbory na ich distribúciu. Súkromný katalóg, prihlasovacie údaje a kľúče doň nepatria. Na prehrávanie použi vlastný účet Webshare. Na vyhľadávanie nových titulov v katalógu nastav vlastný kľúč TMDB.

Používaj iba obsah, ku ktorému máš oprávnený prístup.
