# Diagram sekwencji UML: dokument → zaufany magazyn → odpowiedź

Przykład: operator dokłada nowe wyniki badań, przetwarza je, weryfikuje i scala, a potem pyta o nie przez klienta MCP albo agenta. Opis projektu: [README](README.md).

```mermaid
sequenceDiagram
    autonumber
    actor O as Operator
    participant RAW as :SuroweDokumenty
    participant SP as :StructuralPipeline
    participant OCR as :Ocr
    participant C as :CacheOCR
    participant DV as :DoclingAppleVision
    participant CFG as :Config
    participant CL as :ClaudeHaiku
    participant P as :PendingAliases
    participant SN as :MigawkaKandydat
    participant R as :Report
    participant RP as :Raporty
    participant T as :ZaufanyMagazyn
    participant MC as :KlientMCP
    participant M as :McpServer
    participant AG as :Agent
    participant SDK as :ClaudeAgentSDK
    participant AO as :OdpowiedziAgenta

    Note over O,AO: Etap 1: OCR, standaryzacja, migawka-kandydat

    O->>RAW: skopiuj dokument do data/raw/structural/
    O->>SP: uv run python src/structural_pipeline.py
    SP->>CFG: odczytaj aliases.yml, units.yml
    CFG--)SP: aliasy, panele, jednostki
    SP->>RAW: pobierz listę PDF-ów i obrazów
    RAW--)SP: wszystkie dokumenty z folderu
    alt folder jest pusty albo nie istnieje
        SP--)O: brak dokumentów, kod wyjścia 1
    else są dokumenty
        loop każdy dokument
            SP->>OCR: ocr_markdown(dokument)
            OCR->>C: sprawdź data/interim/structural-ocr/
            C--)OCR: zapisany markdown albo brak
            opt brak markdownu w cache
                OCR->>DV: convert(dokument), pl-PL, pełny OCR
                DV--)OCR: markdown
                OCR->>C: zapisz markdown
            end
            OCR--)SP: markdown
            alt mniej niż 500 znaków
                SP-)O: ODRZUCONY, nieczytelny OCR
            else co najmniej 500 znaków
                SP->>SP: parse_document: rekordy, nieznane nazwy, wątpliwe wiersze
                alt brak rekordów i brak nieznanych nazw
                    SP-)O: SPRAWDŹ RĘCZNIE, nierozpoznany format
                else coś rozpoznano albo oznaczono
                    SP-)O: liczba rekordów i nieznanych nazw
                end
            end
        end
        SP->>SN: zapisz data/store/YYYY-MM-DD-structural.ndjson
        opt są dokumenty odrzucone, nierozpoznane albo wiersze bez wyniku
            SP-)O: lista do ręcznego sprawdzenia
        end
        alt są nieznane nazwy
            SP->>P: odczytaj propozycje z poprzednich przebiegów
            P--)SP: nazwa → kod
            loop każda nieznana nazwa
                opt nazwa nie ma jeszcze propozycji
                    alt 9 cyfr z rzędu, ponad 60 znaków albo ponad 8 słów
                        SP->>SP: kod = NEEDS_REVIEW, bez wywołania modelu
                    else nazwa nie wygląda na dane osobowe
                        SP->>CL: claude -p --model haiku (nazwa markera, panel)
                        CL--)SP: tekst odpowiedzi albo błąd
                        alt pojedynczy token o kształcie kodu
                            SP->>SP: kod = token
                        else proza, pusta odpowiedź, błąd albo timeout 60 s
                            SP->>SP: kod = NEEDS_REVIEW
                        end
                    end
                    SP->>P: zapisz propozycję w data/pending/aliases.yml
                end
            end
            SP->>P: zapisz tylko propozycje dla nazw nadal nieznanych
            SP--)O: migawka + propozycje do zatwierdzenia, kod wyjścia 0
        else wszystkie nazwy zmapowane
            SP--)O: migawka, brak nieznanych markerów, kod wyjścia 0
        end
    end

    Note over O,AO: Etap 2: człowiek w pętli, aliasy i scalenie

    opt są propozycje aliasów
        O->>P: przeczytaj propozycje
        P--)O: nazwa → proponowany kod
        O->>CFG: przenieś zatwierdzone wpisy do config/aliases.yml
        O->>SP: uruchom pipeline ponownie (etap 1)
        SP--)O: migawka z uwzględnieniem nowych aliasów
    end

    O->>R: uv run python src/report.py (ścieżka migawki)
    R->>SN: odczytaj rekordy
    SN--)R: rekordy
    alt brak rekordów
        R--)O: brak rekordów, kod wyjścia 1
    else są rekordy
        R->>CFG: odczytaj marker_labels.yml
        CFG--)R: polskie etykiety
        R->>RP: zapisz data/reports/YYYY-MM-DD-trendy.md, tryb KANDYDAT
        R--)O: ścieżka raportu, kod wyjścia 0
        O->>RP: porównaj raport z oryginałami (kolumna Źródło)
        RP--)O: treść raportu
        opt dane poprawne
            O->>T: scal migawkę ręcznie ze structural-backfill.ndjson
        end
    end

    opt raport z zaufanego magazynu
        O->>R: uv run python src/report.py
        R->>T: odczytaj rekordy
        T--)R: rekordy
        opt są rekordy
            R->>CFG: odczytaj marker_labels.yml
            CFG--)R: polskie etykiety
            R->>RP: zapisz data/reports/YYYY-MM-DD-trendy.md, tryb zaufany magazyn
        end
        R--)O: ścieżka raportu albo brak rekordów
    end

    Note over O,AO: Etap 3: odczyt przez serwer MCP (stdio)

    opt pytanie przez Claude Desktop albo Inspector
        O->>MC: pytanie o wyniki
        alt trend jednego markera
            MC->>M: tools/call get_marker_trend(identyfikator)
            M->>CFG: odczytaj marker_labels.yml
            CFG--)M: kody i etykiety
            alt identyfikator rozpoznany
                M->>T: odczytaj rekordy
                T--)M: rekordy
                M--)MC: status ok, serie pogrupowane po jednostce
            else identyfikator nierozpoznany
                M--)MC: status not_found, podpowiedzi
            end
        else porównanie markerów
            MC->>M: tools/call compare_markers(identyfikatory)
            M->>T: odczytaj rekordy
            T--)M: rekordy
            loop każdy identyfikator
                M->>CFG: odczytaj marker_labels.yml
                CFG--)M: kody i etykiety
                alt identyfikator rozpoznany
                    M->>M: marker_series: serie po jednostce
                else identyfikator nierozpoznany
                    M->>M: not_found z podpowiedziami
                end
            end
            M--)MC: niezależny wynik dla każdego identyfikatora
        else katalog markerów
            MC->>M: resources/read markers://catalog
            M->>CFG: odczytaj marker_labels.yml
            CFG--)M: kody i etykiety
            M--)MC: lista kod: etykieta
        else najnowszy raport
            MC->>M: resources/read report://latest
            M->>RP: znajdź ostatni plik .md według nazwy
            RP--)M: treść albo brak pliku
            M--)MC: treść raportu albo komunikat o braku raportów
        else szablon zapytania
            MC->>M: prompts/get porownaj_markery(marker1, marker2)
            M--)MC: gotowy tekst zapytania
        end
        MC--)O: odpowiedź
    end

    Note over O,AO: Etap 4: odczyt przez agenta

    opt pytanie przez agenta
        O->>AG: uv run python src/agent.py (zapytanie)
        AG->>SDK: query(zapytanie, bez narzędzi wbudowanych, tylko MCP)
        SDK->>M: uruchom src/mcp_server.py przez stdio
        loop każde wywołanie narzędzia przez model
            SDK->>M: get_marker_trend albo compare_markers
            M->>CFG: odczytaj marker_labels.yml
            CFG--)M: kody i etykiety
            M->>T: odczytaj rekordy
            T--)M: rekordy
            M--)SDK: serie albo not_found z podpowiedziami
        end
        SDK--)AG: ResultMessage z tekstem odpowiedzi
        AG->>AO: zapisz data/agent/YYYY-MM-DD-slug.md, przy kolizji nazwy z licznikiem
        AG--)O: ścieżka pliku, kod wyjścia 0
    end
```
