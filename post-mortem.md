# Post-mortem: wolne menu i błędy w Kantynie (namespace `radoslaw`), 2026-11-27

> **Jak czytać ten dokument**
> - 🤖 **AI**: szkic napisany przez agenta (Claude Code) na podstawie `incydent.md`, prompt z `docs/prompts/post-mortem.md` (na końcu).
> - ⚠️ **bez dowodu w dzienniku**: zdanie AI, którego nie potwierdza żaden wiersz w `incydent.md` (wniosek, szacunek albo założenie).
> - ✍️ **JA**: moje poprawki i uzupełnienia. Wpisuję je w miejsca oznaczone `✍️ JA:`; poprawione zdania AI przekreślam (`~~…~~`), zamiast je kasować.
>
> Formuła blameless: przyczyny to luki w systemie i procesie, nie błędy ludzi.

**Status:** szkic 🤖 · **Autor szkicu:** AI · **Przegląd:** ✍️ JA: _(imię, data)_

## Podsumowanie 🤖

27.11.2026 od ~15:26 do 15:45 CET serwis zamówień (`orders-api`) w namespace `radoslaw` był niedostępny lub bardzo wolny. Menu i składanie zamówień zwracały błędy albo odpowiadały po ≥10 s.

**Co się stało:** o 15:23:29 w ConfigMap `kantyna-flags` ręcznie (`kubectl patch`, poza repo i pipeline'em) włączono przełączniki `db_pool_leak` i `slow_menu_query`. Pierwszy z nich powoduje, że część wywołań `/api/menu` nie oddaje połączenia do bazy. Przy ruchu z loadgena, wdrożonego ręcznie sekundę wcześniej, pula połączeń (10) wyczerpała się w ~3 minuty. Health check `/readyz` czekał na połączenie dłużej niż probe kubeleta, więc oba pody wypadły z Service.

**Jak naprawiono:** commit `0037322` przeszedł przez pipeline i wdrożył flagi z repo (`false`). Pody orders-api zostały wymienione, a pula zwolniona. `/readyz` dostał krótki timeout puli. Usługa była stabilna od 15:47, incydent zamknięto o 15:53.

✍️ JA:

## Wpływ 🤖

| Co | Wartość | Źródło w dzienniku |
|---|---|---|
| Czas wpływu | ~15:26–15:45 CET (~19 min) | readiness od ~15:26 (events); nowe pody Ready 15:45 |
| Odsetek błędów 5xx | ~33% wszystkich odpowiedzi (15:30) | zapytanie 5xx, pkt 1 |
| Czas odpowiedzi | p95 ≥ 10 s dla `/api/menu`, `/api/menu/search`, `/api/orders` | zapytanie p95, pkt 1 |
| Dostępność funkcji | menu i zamówienie przez web nie działały (`check.sh` 8/11) | pkt 1 |
| Utracone zamówienia, liczba użytkowników | **brak danych** | ⚠️ nie mierzone; ruch pochodził z loadgena |
| Utrata danych | ⚠️ brak przesłanek (zamówienie jest zapisywane dopiero po akceptacji płatności, w jednej transakcji, wg architektury). Nie weryfikowane na danych | — |

✍️ JA:

## Oś czasu (CET) 🤖

| Godzina | Zdarzenie | Typ |
|---|---|---|
| 14:45:57, 14:46:44 | Dwa `kubectl rollout restart` orders-api (rev 6, 7), bez zmian w specyfikacji | fakt (diff RS); niezwiązane z incydentem |
| 15:23:28 | Ręczne wdrożenie loadgena (`kubectl-client-side-apply`, etykieta `aiops/lab: lab07`; w Helmie `loadgen.enabled: false`) | fakt (managedFields) |
| 15:23:29 | `kubectl patch` ConfigMap `kantyna-flags`: `db_pool_leak: true`, `slow_menu_query: true` (repo i Helm: `false`) | fakt (managedFields) |
| ~15:26:05 | Pierwszy `ReadTimeout` loadgena na `/api/menu` | fakt (log loadgena, raport diagnozy) |
| 15:26:25 | Pierwszy `PoolTimeout ... 30.00 sec` w orders-api; `/readyz` zaczyna przekraczać timeout probe'a (3 s) | fakt (logi, events) |
| ~15:27 | Pula DB 10/10 na obu podach; oba pody NotReady | fakt (metryka) |
| **15:29** | **Wykrycie**: `setup/check.sh` 8/11 (ręczne sprawdzenie, nie alert) | fakt |
| 15:30 | Objawy w metrykach: 5xx ~33%, p95 ≥ 10 s. Dashboard z lab05 patrzył na namespace `demo` | fakt |
| 15:31 | Dashboardy przepięte na namespace `radoslaw` | fakt |
| 15:37–15:38 | Diagnoza (agent, tylko odczyt) i moja weryfikacja: przyczyna to flagi w ConfigMap | fakt |
| 15:40:51 | Mitygacja: ConfigMap przywrócony do treści z Helma (`kubectl patch`). Wyciek zatrzymany, pula nadal pełna | fakt |
| 15:41 | Ręczny restart orders-api odrzucony; decyzja: naprawa wyłącznie przez repo | fakt |
| 15:43 | Commit `0037322` na `main` (hardening `/readyz`) | fakt |
| 15:45 | Pipeline [46018657102](https://github.com/PanRadziu/aiops-praktyka/actions/runs/46018657102) zielony; Helm rev 10; nowe pody orders-api Ready | fakt |
| 15:47 | `check.sh` 11/11 | fakt |
| **15:53** | **Koniec**: 5 min stabilnie (5xx 0, p95 menu 4,75 ms, pula 0/10), `check.sh` 11/11 | fakt |

✍️ JA:

## Przyczyna źródłowa 🤖

**Bezpośrednia (potwierdzona):** przełącznik awaryjny `db_pool_leak` włączony na klastrze. Dowody w dzienniku, pkt 3:
- ConfigMap i managedFields,
- metryka `db_pool_connections_in_use` 0 → 10/10,
- logi `PoolTimeout`,
- kod `main.py:147` i `db.py:215`.

**Czynnik współprzyczynowy (potwierdzony):** ruch z loadgena przyspieszył wyczerpanie puli. Bez flagi ten sam ruch puli nie zajmuje.

**Czynnik wzmacniający (potwierdzony w kodzie):** `/readyz` brał połączenie z tej samej puli z domyślnym timeoutem 30 s, a probe ma 3 s. Wyczerpana pula od razu wyłączała oba pody z ruchu (pełna niedostępność zamiast częściowej degradacji). Brak restartów (liveness OK) oznaczał też, że pula sama się nie zwalniała.

**Luki w systemie i procesie:**
1. **Konfiguracja runtime da się zmienić z pominięciem repo.** `kubectl patch` na ConfigMap przeszedł bez przeglądu i bez śladu w git. Rozjazd klaster ↔ repo nie był niczym wykrywany.
2. **Brak alertów.** W namespace nie ma PrometheusRule (`prometheusRule.enabled: false`). Alerty `KantynaDBPoolExhausted` i `KantynaHighLatencyP95` z runbooków nie istnieją. Wykrycie było ręczne, ~3 min po pierwszych błędach.
3. **Dashboard pokazywał zły namespace** (`demo`). W pierwszych minutach nie było czym potwierdzić objawów bez ręcznych zapytań.
4. **Readiness zależny od współdzielonej puli bez krótkiego timeoutu.** Naprawione w `0037322`.

⚠️ `slow_menu_query`: włączona tym samym patchem, ale jej wpływu nie da się oddzielić od wyczerpania puli (dziennik: status „niepewna”). Nie jest uznana za przyczynę.

✍️ JA:

## Co zadziałało 🤖

- `setup/check.sh` szybko i jednoznacznie pokazał, co nie działa.
- managedFields (`--show-managed-fields`) dały dokładny czas i narzędzie każdej ręcznej zmiany.
- Metryka `db_pool_connections_in_use` i logi JSON z tracebackiem prowadziły prosto do przyczyny. Runbook `KantynaDBPoolExhausted` opisywał dokładnie te objawy.
- Diagnoza przez osobnego agenta w trybie tylko do odczytu, z weryfikacją jego dowodów przed wpisaniem do dziennika.
- Pipeline: naprawa przez commit, testy w CI, wdrożenie w ~2 min. Przywrócenie ConfigMap do wartości identycznej z Helmem uniknęło konfliktu server-side apply z `kubectl-patch`.

✍️ JA:

## Co nie zadziałało 🤖

- Brak alertów: incydent wykryto ręcznie.
- Dashboard z lab05 filtrował namespace `demo`.
- Mitygacja (patch ConfigMap o 15:40) została wykonana przez AI, zanim padła decyzja, że zmiany idą wyłącznie przez repo. To kolejna ręczna zmiana na klastrze. W ConfigMap nadal widać `kubectl-patch` jako współwłaściciela pola `flags.json`.
- Restart (mitygacja z runbooka) nie był możliwy bez ręcznej zmiany, więc przywrócenie działania czekało na pełny przebieg pipeline'u (~5 min od decyzji).
- Testów naprawy nie dało się uruchomić lokalnie (brak Pythona 3.12, brak dostępu do rejestrów obrazów). Sprawdziło je dopiero CI.
- ⚠️ Pierwszy komunikat (pkt 2) ma gotowy prompt, ale w dzienniku nie ma wysłanej wersji, więc nie wiadomo, czy i kiedy poszedł.

✍️ JA:

## Akcje

Propozycje 🤖. Właściciela i termin ustawia ✍️ JA, i ✍️ JA dopisuje własne akcje.

| # | Akcja | Typ | Właściciel | Termin |
|---|---|---|---|---|
| 1 | Włączyć PrometheusRule w namespace (`--set prometheusRule.enabled=true` w `ci.yml`; samo `values.yaml` nie wystarczy przy `--reuse-values`) i sprawdzić, że `KantynaDBPoolExhausted` się odpala | zapobiegawcza (wykrywanie) | ✍️ | ✍️ |
| 2 | Wykrywanie rozjazdu klaster ↔ repo: krok w pipeline albo cron `helm diff upgrade` / porównanie `kantyna-flags` z renderem Helma, z alertem | zapobiegawcza | ✍️ | ✍️ |
| 3 | Ograniczyć ręczne `kubectl patch/apply` na `kantyna-flags` i Deploymentach (RBAC albo polityka Kyverno z lab04b: zmiany tylko przez rolę CI) | zapobiegawcza | ✍️ | ✍️ |
| 4 | Dashboard: zmienna `$namespace` zamiast wpisanego na sztywno namespace | zapobiegawcza | ✍️ | ✍️ |
| 5 | Alert na włączone przełączniki awaryjne (np. metryka/etykieta z aktualnymi flagami) | zapobiegawcza | ✍️ | ✍️ |
| 6 | Runbook `KantynaDBPoolExhausted`: dopisać krok „sprawdź `kantyna-flags` i managedFields” na początek diagnozy | proces | ✍️ | ✍️ |
| ✍️ | | | | |

## Pytania otwarte 🤖

1. Kto i po co wykonał `kubectl patch` i wdrożył loadgena o 15:23? managedFields nie pokazują użytkownika; potrzebny audit log EKS. ⚠️ Etykieta `aiops/lab: lab07` sugeruje zaplanowany scenariusz ćwiczenia, ale to niepotwierdzone.
2. Czy `slow_menu_query` miało mierzalny wpływ? Wymagałoby testu z samą tą flagą.
3. Ile połączeń widział Postgres (`pg_stat_activity`)? Niesprawdzone, bo wymaga `kubectl exec`.
4. Czy loadgen ma zostać w namespace? Jest spoza Helma, a `helm upgrade` go nie usuwa.
5. Czy zostawić `kubectl-patch` jako współwłaściciela pola w ConfigMap, czy uporządkować?

✍️ JA:

---

<details>
<summary>Prompt użyty do szkicu (szablon <code>docs/prompts/post-mortem.md</code>)</summary>

```text
Przygotuj szkic post-mortem w formule bez szukania winnych (blameless).
Dane: plik incydent.md (oś czasu, wyniki komend i zapytań, hipotezy ze statusami,
mitygacja, commit 0037322, przebieg 46018657102, weryfikacja 15:47–15:53).
Ograniczenia: rozdziel fakty od hipotez; nie wymyślaj zdarzeń spoza danych;
przyczyny opisuj jako luki w systemie i procesie, a nie błędy ludzi.
Oznacz każde zdanie, którego nie potwierdza wiersz w dzienniku.
Format: Podsumowanie · Wpływ · Oś czasu (tabela) · Przyczyna źródłowa · Co zadziałało ·
Co nie zadziałało · Akcje (właściciel, termin) · Pytania otwarte.
```
</details>
