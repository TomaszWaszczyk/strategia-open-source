# Strategia open source dla samorządów i firm

Nazywam się **Tomasz Waszczyk**. Jestem inżynierem oprogramowania i architektem systemów. Chcę wprowadzać strategię open source do samorządów i do firm: od decyzji, co warto zmienić, po działające wdrożenie.

Jeśli rozważasz taki krok w swoim urzędzie lub firmie, napisz: **tomasz_waszczyk@icloud.com**

## Dlaczego open source

Open source to oprogramowanie, którego kod wolno używać, sprawdzać, zmieniać i rozpowszechniać na warunkach otwartej licencji.

- **Niezależność od dostawcy.** Usługi może świadczyć wiele firm, a zmiana wykonawcy nie musi oznaczać zmiany systemu.
- **Kontrola nad danymi.** Sam wybierasz, gdzie działa system: na własnym serwerze, u lokalnego dostawcy czy w chmurze.
- **Przejrzystość.** Kod można poddać niezależnemu audytowi, zamiast polegać tylko na zapewnieniach producenta.
- **Otwarte standardy.** Łatwiej połączyć systemy i odzyskać dane po latach.
- **Koszty pod kontrolą.** Zwykle nie ma opłat za każde stanowisko, więc budżet może iść na wdrożenie, szkolenia i wsparcie.
- **Wspólny dorobek.** Poprawka zrobiona dla jednej gminy lub firmy może służyć wszystkim.

### O czym trzeba uczciwie powiedzieć

Open source nie jest darmowy ani bezpieczny sam z siebie. Kosztują migracja, szkolenia i utrzymanie, a aktualizacji ktoś musi pilnować. Czasem program specjalistyczny wymaga konkretnego pakietu i lepiej go na razie zostawić. Dobra strategia wskazuje także to, czego nie zmieniać.

### Przykład: Szlezwik-Holsztyn

Administracja tego niemieckiego landu przechodzi na open source. Według [komunikatu rządu landu](https://www.schleswig-holstein.de/DE/landesregierung/ministerien-behoerden/I/_startseite/Artikel2025/IV/251204_cds_digitale_souveraenitaet) z grudnia 2025 r.:

- LibreOffice działa na prawie 80% stanowisk, nie licząc administracji podatkowej,
- na Open-Xchange przeniesiono prawie 44 000 skrzynek pocztowych,
- oszczędności na licencjach przekroczyły 15 mln euro, a na 2026 r. zaplanowano 9 mln euro jednorazowych inwestycji,
- około 20% stanowisk nadal częściowo zależało od Microsoft Office z powodu programów specjalistycznych.

## Jak wygląda strategia

1. **Rozpoznanie.** Spis programów, umów, kosztów i zależności.
2. **Priorytety.** Co zmienić najpierw, co później, a czego nie ruszać.
3. **Pilotaż.** Mała grupa użytkowników, jasne mierniki i plan powrotu.
4. **Wdrożenie.** Migracja danych, integracje i szkolenia.
5. **Utrzymanie.** Aktualizacje, kopie zapasowe, wsparcie i dokumentacja, która pozwala zmienić wykonawcę.

| | Samorządy | Firmy |
|---|---|---|
| Główny cel | niezależność, ciągłość usług dla mieszkańców, jawność wydatków | niższe ryzyko uzależnienia od dostawcy, elastyczność, koszty |
| Na co uważać | zamówienia publiczne, dostępność cyfrowa, interoperacyjność | zgodność licencji, zwłaszcza przy własnych produktach, i koszt przestojów |
| Dodatkowy krok | udostępnianie własnych rozwiązań innym urzędom | zasady korzystania z open source i współpracy z projektami |

## Od czego można zacząć

Te obszary Ministerstwo Cyfryzacji wskazało dla samorządów w [zapowiedzi grantów](https://www.gov.pl/web/cyfryzacja/juz-wkrotce-granty-na-wdrozenia-open-source-w-jst--za-nami-dzien-otwartych-technologii) z 13 listopada 2026 r. Sprawdzają się też jako punkt wyjścia w firmach. Przykłady oprogramowania są moje i nie stanowią listy zatwierdzonej w naborze.

| Obszar | Przykłady |
|---|---|
| Pakiety biurowe | LibreOffice, Collabora Online |
| Poczta i kalendarze | Thunderbird, Postfix, Dovecot |
| Wideokonferencje i komunikatory | Jitsi Meet, Element (Matrix) |
| Przechowywanie plików | Nextcloud |
| Rozwiązania backendowe | Linux, PostgreSQL, Keycloak |

## Granty dla samorządów

Trwa nabór FERC 2.4 na pilotażowe wdrożenia open source w samorządach, z budżetem 12,5 mln zł. Wniosek składa w nim Centrum Projektów Polska Cyfrowa, a granty dla samorządów mają być kolejnym krokiem. Szczegóły, źródła i lista przygotowań: **[nabor-ferc-2.4.md](nabor-ferc-2.4.md)** (stan na 30 grudnia 2026 r.).

## Doświadczenie

- **Architektura systemów:** platforma telematyczna w AWS, przetwarzająca dane GPS z tysięcy urządzeń, z izolacją danych wielu klientów (OIDC/JWT, RBAC, PostgreSQL RLS).
- **EY:** Lead Software Engineer, architektura wewnętrznej platformy dużych modeli językowych.
- **relayr:** Fullstack Developer, platforma przemysłowego internetu rzeczy.
- **Bombardier Transportation:** Frontend Developer i Scrum Master, przebudowa aplikacji analitycznej dla transportu.
- **Wykształcenie:** magister informatyki, Politechnika Śląska.
- **Technologie:** TypeScript, Node.js, NestJS, Java, React, PostgreSQL, Terraform, AWS, Docker, Linux/Debian, GitHub Actions.

## Kontakt

- E-mail: tomasz_waszczyk@icloud.com
- LinkedIn: [tomaszwaszczyk](https://www.linkedin.com/in/tomaszwaszczyk)
- GitHub: [TomaszWaszczyk](https://github.com/TomaszWaszczyk)

---

To prywatne opracowanie. Repozytorium nie jest powiązane z CPPC, Ministerstwem Cyfryzacji ani programem FERC i nie zastępuje oficjalnych dokumentów naboru.
