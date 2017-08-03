# Podsumowanie
Przed praktykami zdockeryzowane były serwisy Scalarm-Mongo, Scalarm-Redis oraz Scalarm Experiment Manager.

W ramach praktyk zostały zdockeryzowane Experiment Supervisor, Data Explorer oraz Simulation Manager(worker).
Przygotowany został także docker-compose, który łączy wszystkie usługi. Dzięki niemu można sprawdzić czy przygotowane obrazy działają poprawnie.

## Sposób uruchowienia docker-compose

### Konfiguracja

Praktycznie cała konfiguracja siedzi teraz w pliku summer-internship-2017/environment.env. Secretsy i inne pliki konfiguracyjne korzystają ze zmiennych środowiskowych tam zawartych. Tam też są podane porty.

Pliki konfiguracyjne poszczególnych modułów zawarte są w katalogu summer-internship-2017/config i połączone są z kontenerami za pomocą volume'ów w docker-compose.yml.

Uwaga: Obecnie wszystko jest na HTTPS!

### Obrazy
Experiment Manager: https://hub.docker.com/r/scalarm/scalarm_experiment_manager

Experiment Supervisor: https://hub.docker.com/r/scalarm/scalarm_experiment_supervisor

Data Explorer: https://hub.docker.com/r/scalarm/scalarm_data_explorer

Simulation Manager: https://hub.docker.com/r/scalarm/scalarm-simulation-manager

### Komendy krok po kroku
```bash
## instalacja dockera i zaleznosci
sudo apt update
sudo apt install -y language-pack-pl apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu \n: 1500210373:0; $(lsb_release -cs) \n: 1500
210374:0; stable"
sudo apt update
sudo apt install -y docker-ce docker-compose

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
# żeby zobaczyć, czy  czy data explorer jest zarejestrowany i dziala, nalezy sprawdzić w GUI i zobaczyć czy pod Analysis znajduje się Further analysis...
# w razie błędów należy sprawdzić logi kontenerów
```

### Jak sprawdzić czy Worker działa poprawnie?
```
# należy podążać za instrukcjami z oficjalnej strony Scalarm'a 
# https://docs.cyfronet.pl/pages/viewpage.action?pageId=16023704
# jest tak podany przykład symulowanego wyżarzania, który można uprościć, tak, by mógł się wykonać jak najszybciej(w celech testowych)
# należy edytować następujące pliki
# executor.py
# ----------------------------------
#!/usr/bin/env python2.6
print "Hello World"
# ----------------------------------
# output_reader.py
# ----------------------------------
#!/usr/bin/env python2.6
import json, os
results = { "status": "ok", "results": { "min_energy": "hello world" } }
with open('output.json', 'wb+') as f:
    f.write(json.dumps(results))
# ----------------------------------
# po uruchomieniu eksperymentu worker będzie chciał pobrać losowy eksperyment do wykonania, dlatego najlepiej wcześniej usunąć wszystkie poprzednie
# zarówno niewykonane, jak i wykonane
# Uwaga: warto dodać, że docker-compose.yml jest stworzony głównie do celów testowych działania zdockeryzowanej aplikacji
# dlatego dla przykładu został stworzony 1 worker
#
# po poprawnym wykonaniu eksperymentu pasek postępu zmieni kolor na zielony
```

### Rzeczy, które nie zostały zrobione do końca: 

Data Explorer został zdockeryzowany, jednak nie działa poprawnie.
Przyczyną jest problem z autoryzacją. 

