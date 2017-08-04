# Podsumowanie
Przed praktykami zdockeryzowane były serwisy Scalarm-Mongo, Scalarm-Redis oraz Scalarm Experiment Manager.

W ramach praktyk zostały zdockeryzowane Experiment Supervisor, Data Explorer oraz Simulation Manager(worker).
Przygotowany został także docker-compose, który łączy wszystkie usługi. Dzięki niemu można sprawdzić czy przygotowane obrazy działają poprawnie.

W obecnej instalacji usługi Experiment Supervisor oraz Data Explorer nie działają poprawnie, więcej informacji o tym w Dalsze Prace.
## Sposób uruchomienia docker-compose

### Konfiguracja

Pliki konfiguracyjne poszczególnych modułów zawarte są w katalogu summer-internship-2017/config i połączone są z kontenerami za pomocą volume'ów w docker-compose.yml. Znaczna część konfiguracji opiera się na zmiennych środowiskowych umieszczonych w pliku environment.env.

Uwaga: Wszystkie usługi scalarma mają skonfigurowaną pumę, tak aby wystawiała HTTPS (bez proxy ngnix).

### Obrazy
Experiment Manager: https://hub.docker.com/r/scalarm/scalarm_experiment_manager

Experiment Supervisor: https://hub.docker.com/r/scalarm/scalarm_experiment_supervisor

Data Explorer: https://hub.docker.com/r/scalarm/scalarm_data_explorer

Simulation Manager: https://hub.docker.com/r/scalarm/scalarm_simulation_manager


### Architektura
![systems_architecture](https://raw.githubusercontent.com/Scalarm/summer-internship-2017/architecture/scalarm.png)


### Instalacja docker-compose

Instalacja przeznaczona jest dla Ubuntu 16.

```bash
## instalacja dockera i zaleznosci
sudo apt update
sudo apt install -y language-pack-pl apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu \n: 1500210373:0; $(lsb_release -cs) \n: 1500
210374:0; stable"
sudo apt update
sudo apt install -y docker-ce docker-compose
```

### Uruchamianie systemu
```bash
## pobranie repozytorium summer-internship-2017 
git clone https://github.com/Scalarm/summer-internship-2017.git

## zmiana brancha na docker-compse
git checkout docker-compose

## uruchamianie docker compose
cd ~/summer-internship-2017
# profilaktyczne czyszczenie
./scripts/clean_dockers.sh
./scripts/kill_scalarm.sh
# uruchamianie
source ./scripts/load_env.sh
./scripts/start_env.sh
# sprawdzanie logów:
docker logs -f scalarm-experiment-manager
# Uwaga: w taki sam sposób można sprawdzać logi wszystkich kontenerów
docker logs -f <container_name/container_id>
# i czekac az zakonczy sie  generowanie assetow railsowych
# nastepnie mozna przetestowac np.
curl -k https://localhost:3000/status.json
# żeby zobaczyć czy serwisy Experiment Managera, Supervisora oraz Data Explorera już są gotowe można uruchomić skrypt
./scripts/check_status.sh
# dodawanie usera (by zalogowac się do Scalarma przez BasicAuth): 
docker exec scalarm-experiment-manager bash -c 'source /usr/local/rvm/scripts/rvm && rails c'
# i tam wykonac: u = ScalarmUser.new(login: 'scalarm'); u.password = 'scalarm'; u.save
# lub wejsc jakos inaczej do tej konsoli railsowej

## polaczenie do innych uslug scalarma
# sluza do tego skrypty information service, sa one w katalogu scripts/
# powiedzmy, ze chcemy dodac experiment supervisora
# listowanie zarejestrowanych:
./scripts/list_services.sh experiment_supervisors
# jesli tablica jest niepusta to trzeba usunac wszystkie wpisy, dla kazdego wpisu:
./scripts/deregister_service.sh experiment_supervisors <adres>
# nastepnie dodajemy poprawne wpisy, np.
./scripts/register_service.sh experiment_supervisors <adres konktenera>:3002
# aby pobrać adres kontenera należy wpisać komende 
docker inspect <container_name/container_id>
# zeby sprawdzic czy supervisor poprawnie jest zarejestrowany i dziala, stworzyc w GUI nowy eksperyment i zobaczyc czy w Experiment Type da sie wybrac Automatic (oprocz Manual)
# żeby zobaczyć, czy  czy data explorer jest zarejestrowany i dziala, nalezy sprawdzić w GUI i zobaczyć czy pod Analysis znajduje się Further analysis... (obecnie nie działa, opisane poniżej)
# w razie błędów należy sprawdzić logi kontenerów
```
### Jak stworzyć eksperyment testowy?
Należy podążać za instrukcjami z oficjalnej strony Scalarm'a [dokumentacja](https://docs.cyfronet.pl/pages/viewpage.action?pageId=16023704).
Jest tam podany przykład symulowanego wyżarzania. Na potrzeby testów uprościliśmy ten przykład. 
Zamiast archiwum podanego w powyższym tutorialu należy użyć [Simulation Files](https://github.com/Scalarm/summer-internship-2017/tree/example_simulation/example_simulation). Znajdują się tutaj zmodyfikowane i jedynie niezbędne pliki, z tego też powodu nie trzeba podawać żadnych parametrów podczas tworzenia eksperymentu.
Po uruchomieniu eksperymentu Worker będzie pobierał losowy eksperyment do wykonania, dlatego najlepiej wcześniej usunąć wszystkie poprzednie (zarówno niewykonane, jak i wykonane).

Uwaga: docker-compose.yml jest stworzony głównie do celów testowych działania zdockeryzowanej aplikacji dlatego dla przykładu został stworzony jeden worker.


### Jak sprawdzić czy Worker działa poprawnie?
Po uruchomieniu docker-compose oraz stworzeniu eksperymentu testowego Worker powinien pobrać eksperyment do wykonania oraz wchodzące w jego skład poszczególne symulacje (w przypadku testowym jest jedna symulacja).
Po poprawnym wykonaniu eksperymentu pasek postępu zmieni kolor na zielony.
Jeśli tak się nie stanie, należy wejść do kontenera Workera 
```
docker exec -it <container_name> bash
```
lub zobaczyć logi kontenera:
```
docker logs -f <container_name>
```
Uwaga: standardowo w config.json Workera zaznaczone jest, by Worker pobierał dowolny eksperyment, można to zmienić (np. w GUI jest opcja pobrania m. in. tego pliku - opcja Download Simulation Manager)


## Zawartość repozytorium [summer-internship-2017](https://github.com/Scalarm/summer-internship-2017)

* environment.env - Zawiera zmienne środowiskowe, z których korzystają pliki konfiguracyjne modułów (puma.rb, secret.yml)

* docker-compose.yml - Plik konfiguracyjny docker compose'a, przez który uruchamiane są skonteneryzowane usługi systemu scalarm

* Dockerfiles - Katalog zawierający pliki Dockerfile wszystkich modułów, zawierające instrukcje potrzebne Dockerowi do automatycznego budowania obrazów. Katalog ten zawiera wyniki pracy praktyk wakacyjnych 2017. Aktualne pliki Dockerfile znajdują się pod adresami: [Experiment Supervisor](https://github.com/Scalarm/scalarm_experiment_supervisor/blob/master/Dockerfile) [Data Explorer](https://github.com/Scalarm/scalarm_data_explorer/blob/master/Dockerfile) [Simulation Manager](https://github.com/Scalarm/scalarm_simulation_manager_go/blob/master/Dockerfile)

* config/*/config - Katalogi zawierające pliki konfiguracyjne modułów (puma.rb, secret.yml)

* config/certs - Katalog zawierający certyfikaty pozwalające na korzystanie z protokołu https

* Skrypty w katalogu scripts (skrypty powinny być uruchamiane z katalogu summer-internship-2017):

  * check_status.sh - Służy do sprawdzenia, czy usługi scalarma działają / zostały prawidłowo podłączone

  * clean_dockers.sh - Wyłącza działające w tym momencie kontenery i czyści volumes

  * make_user.rb - Tworzy użytkownika w systemie scalarm (login: scalarm, hasło: scalarm)

  * load_env.sh - Wczytuje zmienne środowiskowe z pliku environment.env. Należy uruchamiać komendą "source ./scripts/load_env.sh"

  * start_env.sh - Uruchamia wszystkie usługi scalarma przez docker compose'a

  * Skrypty dotyczące Information Service:

    * list_services.sh [USŁUGA] - Za pomocą Informatnion Service wypisuje adresy podłączomych usług

    * register_service.sh [USŁUGA] [ADRES] - Rejestruje adres usługi

    * deregister_service.sh [USŁUGA] [ADRES] - Usuwa adres usługi

      Gdzie USŁUGA to np. "experiment_supervisors", "data_explorers"

## Dalsze prace

### Usługi

W obecnej formie fragmenty interfejsu graficznego, dostarczane przez dodatkowe usługi działające na różnych domenach, są pobierane za pomocą AJAX-a. Ponieważ przeglądarki zabraniają przesyłania ciastek AJAX-em między domenami, Data Explorer i Experiment Supervisor nie są w stanie poprawnie zadziałać. 

Rozwiązaniem tego problemu może być spięcie wszystkich tych rozproszonych usług serwerem Ngnix. Przykładową konfigurację Ngnix'a można znaleźć [tutaj](https://github.com/Scalarm/scalarm).

### Kontenery

Obecnie kontenery są budowane na czystych obrazach centos:7, przez co przy każdym automatycznym budowaniu, przy zmianie głównego repozytorium przez Travisa, wszystkie zależności ściągane są od nowa. Należy stworzyć bazowe obrazy zawierające wszystkie potrzebne zależności i to na nich budować nowe wersje scalarma.
