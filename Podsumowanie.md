## Podsumowanie
Przed praktykami zdockeryzowane były serwisy Scalarm-Mongo, Scalarm-Redis oraz Scalarm Experiment Manager.

W ramach praktyk zostały zdockeryzowane Experiment Supervisor, Data Explorer oraz Simulation Manager(worker).
Przygotowany został także docker-compose, który łączy wszystkie usługi. Dzięki niemu można sprawdzić czy przygotowane obrazy działają poprawnie.

Sposób uruchowienia docker-compose

### Konfiguracja

Praktycznie cała konfiguracja siedzi teraz w pliku summer-internship-2017/environment.env. Secretsy i inne pliki konfiguracyjne korzystają ze zmiennych środowiskowych tam zawartych. Tam też są podane porty.

Uwaga: by uruchomić supervisora to trzeba oprócz konfiguracji skopiować pliki summer-internship-2017/config/certs/<server.key, server.crt> do katalogu config w supervisorze. Tak samo z data explorerem. To jest potrzebne do uruchomienia SSL. (zostało to zawarte w docker-compose.yml przy pomocy volume

Uwaga: Obecnie wszystko jest na HTTPS!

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

## repo praktyki
git clone https://github.com/Scalarm/summer-internship-2017.git

### RECZNIE!
## zmiana MTU dla clouda cyfronetu - w pliku: systemd/system/multi-user.target.wants/docker.service
## powinna byc linijka: ExecStart=/usr/bin/dockerd -H fd:// --mtu=1400

## uruchamianie docker compose
cd ~/summer-internship-2017
# profilaktyczne czyszczenie
./scripts/clean_dockers.sh
./scripts/kill_scalarm.sh
# uruchamianie
source ./scripts/load_env.sh
./scripts/start_env.sh
# teraz mozna na przyklad sprawdzic logi:
docker logs -f scalarm-experiment-manager
# i czekac az zakonczy sie  generowanie assetow railsowych
# nastepnie mozna przetestowac np.
curl -k https://localhost:3000/status.json
# dodawanie usera: tak jak wczesniej pokazywalem, trzeba wejsc na dockera i wykonac odpowiedni skrypt, np.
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
./scripts/register_service.sh experiment_supervisors localhost:3002
# zeby sprawdzic czy supervisor poprawnie jest zarejestrowany i dziala, stworzyc w GUI nowy eksperyment i zobaczyc czy w Experiment Type da sie wybrac Automatic (oprocz Manual)
# jesli tego nie ma - spradzic logi experiment managera po wejsciu na ta strone, powinien byc jakis wpis z nazwa "Experiment Supervisors" czy cos takiego
# oczywiscie majac zdockeryzowanego experiment managera, supervisor na localhoscie nam nie zadziala, bo jest na wirtualce a nie na dockerze, wiec trzeba poustawiac odpowiednie adresy
```