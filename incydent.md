# Dziennik incydentu — lab07 (namespace `radoslaw`)

**Zgłoszenie:** Użytkownicy piszą, że menu ładuje się bardzo wolno, a czasem dostają błąd.

## Stan przed startem (Zanim zaczniesz)

- Pipeline `Kantyna CI/CD` na `main`: ostatni przebieg zielony — run 45824455346 („web: nowa stopka (#2)”, 2026-11-26 12:57 UTC)
- Helm release `kantyna` w `radoslaw`: rewizja 9, `deployed`
- Narzędzia: Claude Code, `kubectl` (kontekst → namespace `radoslaw`), Grafana z dashboardem z lab05
- Szablony: `docs/prompts/komunikat-incydentu.md`, `docs/prompts/diagnoza.md`, `docs/prompts/post-mortem.md`
- Runbooki: `app/runbooks/`

## Dziennik

| Godzina | Hipoteza (AI / ja) | Komenda / zapytanie | Wynik | Status |
|---|---|---|---|---|
| 15:29 | — (wykrycie, start osi czasu) | `setup/check.sh` | **8/11**: ❌ `kantyna-orders-api` gotowe 0/2; ❌ menu przez web (exit 1); ❌ zamówienie przez web (exit 1). Web, payments, worker, postgres i Service OK | objaw |
| 15:30 | — (dashboard lab05) | dashboard „radoslaw — Kantyna demo” (uid `a7f85t`) | Panele filtrują `namespace="demo"`, nie `radoslaw`, więc pokazują dane z innego namespace. Zapytania z dashboardu puszczone ręcznie dla `radoslaw` (wiersze niżej) | uwaga |
| 15:30 | — | `sum(rate(http_requests_total{namespace="radoslaw",status=~"5.."}[5m])) / sum(rate(http_requests_total{namespace="radoslaw"}[5m]))` | **5xx ≈ 33%** wszystkich żądań; 500 na `/api/menu` (~0,025 req/s) i `/api/orders` (~0,021 req/s); `/readyz` 503 (~0,26 req/s) | objaw |
| 15:30 | — | `histogram_quantile(0.95, sum by (le, route) (rate(http_request_duration_seconds_bucket{namespace="radoslaw"}[5m])))` | **p95 = 10 s** (górny kubełek histogramu, czyli ≥10 s) dla `/api/menu`, `/api/menu/search`, `/api/orders`, `/readyz`. `/healthz` i `/api/orders/{id}` ~5 ms | objaw |
| 15:30 | — | `container_memory_working_set_bytes{namespace="radoslaw",container="orders-api"}` | ~64 MiB na pod (limit 384Mi), bez śladu wycieku pamięci | objaw (negatywny) |
| 15:30 | — | `ALERTS{namespace="radoslaw",alertstate="firing"}` | brak aktywnych alertów | objaw |
| 15:30 | — | `kubectl get pods -o wide`, `kubectl get events` | Oba pody orders-api `0/1 Running`, 0 restartów. `Readiness probe failed: /readyz context deadline exceeded` (timeout 3 s), x25 w ciągu ~3m43s, czyli **od ~15:26**. Pody mają 43 min (rollout ~14:47, RS `f888556cb` → `9f7d6b88f`) | objaw |
| 15:30 | — | `kubectl describe deploy kantyna-orders-api` / `helm list` | Deployment ma revision 7, obraz `orders-api:ed58989…`. Helm release ma rewizję 9 z 2026-11-26 12:58 UTC. Rollout o ~14:47 był po ostatnim wdrożeniu z pipeline'u, więc ktoś zmienił Deployment poza nim (do sprawdzenia w diagnozie) | objaw |
| 15:31 | — (porządki w obserwowalności) | `gcx dashboards update a7f85t` / `rapj5tl` | Zapytania w dashboardach „radoslaw — Kantyna demo” (9) i „Radoslaw - recznie” (1) przepięte z `namespace="demo"` na `namespace="radoslaw"`. Kopie sprzed zmiany są w scratchpadzie sesji | zrobione |

**Start incydentu (wykrycie): 15:29 CET.** Pierwszy sygnał na klastrze: readiness `orders-api` zaczęło padać ~15:26 CET.

**Pierwsze objawy:**
1. `check.sh` 8/11: menu i zamówienia przez web nie działają.
2. Oba pody `orders-api` są NotReady, bo `/readyz` nie odpowiada w 3 s. Brak restartów, czyli liveness (`/healthz`) przechodzi.
3. ~33% odpowiedzi to 5xx (500 na `/api/menu` i `/api/orders`).
4. p95 ≥ 10 s na endpointach, które odpytują bazę (`/api/menu*`, `/api/orders`, `/readyz`). `/healthz` jest szybkie.
5. Pamięć normalna, brak aktywnych alertów.
6. Deployment zmieniony ~14:47 poza pipeline'em.
7. Dashboard z lab05 patrzy na namespace `demo`, nie na `radoslaw`.

## 2. Pierwszy komunikat

### Prompt (szablon `docs/prompts/komunikat-incydentu.md`)

```text
Na podstawie notatek z incydentu napisz komunikat dla zespołów (kanał zespołu Kantyny).
Notatki:
- Oś czasu (CET, 2026-11-27): ~15:26 pierwsze sygnały problemu w serwisie zamówień; 15:29 wykrycie przez test kontrolny; 15:30 potwierdzenie objawów w metrykach.
- Objawy: menu ładuje się bardzo wolno (95% żądań trwa 10 s lub dłużej), część żądań kończy się błędem: około 1/3 odpowiedzi to błędy serwera. Dotyczy wyświetlania menu, wyszukiwania w menu i składania zamówień. Test kontrolny: menu i zamówienie przez stronę nie działają.
- Co działa: strona się otwiera, płatności, przetwarzanie zamówień w tle i baza danych są uruchomione; nie widać problemu z pamięcią; podgląd istniejącego zamówienia odpowiada szybko.
- Co zrobiono: potwierdzono objawy w metrykach i stanie usług, poprawiono dashboard tak, żeby pokazywał właściwe środowisko. Diagnoza w toku; przyczyna niepotwierdzona. Zauważyliśmy zmianę konfiguracji serwisu zamówień ok. 14:47 poza standardowym procesem wdrożeń; sprawdzamy, czy ma związek.
- Następna aktualizacja: 16:00 CET albo wcześniej, jeśli coś się zmieni.
Ograniczenia: bez żargonu, bez spekulacji o przyczynie, jeśli nie jest potwierdzona;
bez nazw wewnętrznych hostów i danych klientów.
Format: 5 zdań: co się dzieje · od kiedy · wpływ · co robimy · kiedy następna aktualizacja.
```

### Komunikat (po mojej poprawce)

_(wkleić tutaj)_

## 3. Diagnoza z AI

Runbooki: `app/runbooks/KantynaHighLatencyP95.md`, `app/runbooks/KantynaDBPoolExhausted.md`

### Prompt (szablon `docs/prompts/diagnoza.md`) — wykonany przez drugiego agenta (tylko odczyt)

```text
Jesteś SRE. Środowisko: EKS 1.36 (serwer v1.36.5, nody v1.36.1), namespace radoslaw, komponent orders-api (obraz orders-api:ed58989…, Deployment revision 7), zależności: postgres 17 i payments.
Objaw: menu ładuje się bardzo wolno, a czasem użytkownik dostaje błąd. Zbierz dane komendami read-only (kubectl get/describe/logs, zapytania do Prometheus/Loki przez gcx). Zredaguj sekrety przed analizą.
Dane (15:29–15:30 CET):
- setup/check.sh 8/11: orders-api 0/2 gotowe; menu i zamówienie przez web nie działają
- oba pody orders-api: 0/1 Running, 0 restartów; Readiness /readyz context deadline exceeded (timeout 3 s), od ~15:26
- 5xx ≈ 33%: 500 na /api/menu i /api/orders, 503 na /readyz
- p95 ≥ 10 s: /api/menu, /api/menu/search, /api/orders, /readyz; /healthz i /api/orders/{id} ~5 ms
- pamięć orders-api ~64 MiB/pod (limit 384Mi); brak aktywnych alertów
- rollout orders-api ~14:47 (RS f888556cb → 9f7d6b88f), Helm release ostatnio 2026-11-26 12:58 UTC (rewizja 9)
Już sprawdziłem: web, payments, worker, postgres działają, Service mają endpointy. Błąd pojawia się przy wywołaniu orders-api.
Zadanie: podaj 3 najbardziej prawdopodobne hipotezy, od najbardziej prawdopodobnej.
Ograniczenia: proponuj tylko komendy read-only. Nie proponuj jeszcze poprawki.
Jeśli brakuje danych, napisz, jakiej komendy potrzebujesz, zamiast zgadywać.
Format: tabela | hipoteza | dowód z danych powyżej | komenda weryfikująca |.
```

### Hipotezy i dowody

| Godzina | Hipoteza (AI / ja) | Komenda / zapytanie | Wynik | Status |
|---|---|---|---|---|
| 15:37 | **H1 (AI, sprawdzone przeze mnie 15:38):** flaga `db_pool_leak` włączona ręcznie w ConfigMap wyczerpuje pulę DB | `kubectl get cm kantyna-flags -o jsonpath='{.data.flags\.json}'` + `--show-managed-fields`; `helm get values kantyna -a`; `grep db_pool_leak app/deploy/helm/kantyna/values.yaml` | Na klastrze `db_pool_leak: true`, `slow_menu_query: true`; managedFields: `kubectl-patch Update 2026-11-27T14:23:29Z` (15:23:29 CET). Helm (rev 9) i repo: obie `false`. Klaster rozjechał się z repo | **potwierdzona** |
| 15:37 | H1 (dowód z metryki) | `db_pool_connections_in_use{namespace="radoslaw"}` (zakres 14:15–14:36Z, krok 1m) | 0 zajętych do 15:25 CET, 10/10 na obu podach od ~15:27 CET; `db_pool_size` = 10. O 15:38 nadal 10/10 | **potwierdzona** |
| 15:37 | H1 (dowód z logów) | `kubectl logs <pod> \| grep PoolTimeout` | `psycopg_pool.PoolTimeout: couldn't get a connection after 30.00 sec` od 15:26:25 CET (csqcs) i 15:26:50 CET (zl6jx); traceback `get_menu` → `fetch_menu`; `/readyz` czeka na połączenie dłużej niż 3 s probe'a, więc pod jest NotReady | **potwierdzona** |
| 15:37 | H1 (kod) | `app/orders-api/app/main.py:147`, `app/orders-api/app/db.py:215` | Przy `db_pool_leak` 30% wywołań `/api/menu` robi `getconn()` bez zwrotu połączenia. Pula 10 i timeout 30 s tłumaczą objawy: wolne są endpointy z bazą, a `/healthz` (bez bazy) szybkie | **potwierdzona** |
| 15:37 | **H2 (AI, sprawdzone 15:38):** ruch z loadgena wdrożonego ręcznie przyspieszył wyciek | `kubectl get deploy kantyna-loadgen --show-managed-fields`; `helm get values -a` | Utworzony 14:23:28Z (15:23:28 CET), sekundę przed patchem flag, przez `kubectl-client-side-apply`, etykieta `aiops/lab: lab07`. W Helmie `loadgen.enabled: false`. ~1 rps × 30% wycieków na `/api/menu` = pula pusta w ~3 min | **współprzyczyna** (sam ruch bez flagi nie zajmuje puli) |
| 15:37 | H3 (ja, z pkt 1): rollout orders-api o 14:47 poza pipeline'em zmienił konfigurację | `kubectl get rs <76fbd96c45/f888556cb/9f7d6b88f> -o yaml` + diff; managedFields Deploymentu | Specyfikacje różnią się tylko adnotacją `restartedAt` (`kubectl rollout restart`). Obraz, env, probe'y i limity bez zmian. Pula zdrowa przez ~40 min po restarcie | **odrzucona** |
| 15:37 | H1b (AI): `slow_menu_query` spowalnia menu | latencja per route 15:25–15:26 CET | Flaga włączona tym samym patchem, ale średnie `/api/menu` przed wyczerpaniem puli to 2–9 ms. Jej wpływu nie da się teraz oddzielić | **niepewna**, ale jest rozjazdem z repo |
| 15:38 | Obserwacja (AI, sprawdzone): czemu nie było alertów | `kubectl get prometheusrule` | `No resources found`; w Helmie `prometheusRule.enabled: false`. Alertów `KantynaDBPoolExhausted` i `KantynaHighLatencyP95` nie ma w tym namespace | luka w wykrywaniu (akcja do post-mortem) |

**Przyczyny potwierdzone:**
1. `db_pool_leak=true` ustawione `kubectl patch` w `kantyna-flags` o 15:23:29 CET, poza repo i pipeline'em. Pula wyczerpana od ~15:27.
2. Współprzyczyna: loadgen wdrożony ręcznie o 15:23:28 CET.
3. Rozjazd bez zmierzonego wpływu: `slow_menu_query=true`.

**Nie sprawdzono:** kto wykonał patch i apply (potrzebny audit log EKS), osobny wpływ `slow_menu_query`, `pg_stat_activity` (wymaga `exec`, zabronione).

## 4. Mitygacja i naprawa

| Godzina | Hipoteza (AI / ja) | Komenda / zapytanie | Wynik | Status |
|---|---|---|---|---|
| 15:40 | Mitygacja (AI, wykonane bez wyraźnej decyzji użytkownika; zostawione po rozmowie) | `kubectl patch cm kantyna-flags --type merge --patch-file <treść flags.json z helm get manifest>` | ConfigMap identyczny co do bajtu z wersją z Helma (`db_pool_leak`/`slow_menu_query` = false). Wyciek się zatrzymał, ale wyciekłe połączenia dalej zajmują pulę (10/10). Wartość równa Helmowi, więc SSA w pipelinie nie zgłosi konfliktu z `kubectl-patch` | zrobione |
| 15:41 | Restart orders-api ręcznie (AI) | `kubectl rollout restart deploy/kantyna-orders-api` | **Odrzucone przez użytkownika.** Decyzja: naprawa tylko przez repo i pipeline | nie wykonano |
| 15:43 | Naprawa (AI + ja: wybór wariantu, przegląd `git diff`) | commit `0037322`: `db.ping()` z timeoutem puli `DB_READY_TIMEOUT_S` = 2 s (krótszy niż probe 3 s), testy `/readyz` | Push na `main`. Nowy obraz → nowe pody orders-api (pusta pula), `helm upgrade` wdraża flagi z repo. Testy lokalnie nie były uruchamiane (brak Pythona 3.12), sprawdziło je CI | zrobione |
| 15:45 | Przebieg pipeline'u | https://github.com/PanRadziu/aiops-praktyka/actions/runs/46018657102 | **success**: testy orders-api i payments, build x4, wdrożenie do EKS. Bez konfliktu SSA | zrobione |
| 15:46 | Stan po wdrożeniu | `kubectl get pods`; flagi z CM; `db_pool_connections_in_use{namespace="radoslaw"}` | Nowe pody orders-api `6fb84b95d5-*` 1/1 Ready, 0 restartów; `db_pool_leak`/`slow_menu_query` = false; pula na nowych podach 0/10 (serie 10/10 to stare, usunięte pody) | zrobione |

## 5. Weryfikacja

| Godzina | Hipoteza (AI / ja) | Komenda / zapytanie | Wynik | Status |
|---|---|---|---|---|
| 15:47 | — | `setup/check.sh` | **SUKCES: 11/11** (orders-api 2/2, menu i zamówienie przez web działają) | zrobione |
| 15:53 | — (stabilność 5 min, okno 15:47–15:53 vs 15:15–15:23) | `gcx metrics query … --from/--to --step 1m`: odsetek 5xx (`rate[1m]`), p95 `/api/menu` i `/api/orders`, ruch per route, `db_pool_connections_in_use`, pamięć orders-api | **5xx: 0** w każdej minucie (przed: 0). **p95** `/api/menu` 4,75 ms, `/api/orders` 24 ms (w incydencie ≥10 s). **Pula DB: 0/10** na obu nowych podach (przed: 0; w incydencie 10/10). **Pamięć** 58–62 MiB (przed 59–60). Ruch po: `/api/menu` 0,5–0,9 req/s, `/api/orders` 0,2–0,3 req/s | zrobione |
| 15:53 | Uwaga (AI) | jw. | Przed 15:23 nie było ruchu na `/api/*` (loadgen wdrożony 15:23:28), więc dla p95 nie ma punktu odniesienia „sprzed incydentu”. Najbliższy zdrowy pomiar pod ruchem to 15:25–15:26: średnia `/api/menu` 2–9 ms (z raportu diagnozy). Obecne wartości są w tym zakresie | uwaga |
| 15:53 | — | `setup/check.sh` | **SUKCES: 11/11** (drugi raz, po 5 min) | zrobione |

**Koniec incydentu (usługa przywrócona i stabilna): 15:53 CET.** Wpływ: ~15:26–15:45 CET (~19 min). Menu i zamówienia niedostępne lub bardzo wolne.
