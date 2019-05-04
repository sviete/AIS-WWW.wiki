## Dostęp w do urządzenia w lokalnej sieci możliwy jest na kilka sposobów: 

### Pierwszy to dostęp do aplikacji za pomocą przeglądarki WWW.
Na urządzeniu działa aplikacja, która umożliwia kontrolowanie i używanie systemu z dowolnego urządzenia, które posiada przeglądarkę internetową. Bramka rozgłasza swoje usługi w sieci lokalnej za pomocą mechanizmu Multicast DNS (Zeroconf/Avahi/Bonjour). 

W przypadku systemów firmy Apple, Multicast DNS jest wspierany “fabrycznie” przez usługę Bonjour, w przypadku Linuxa, obsługę zapewnia Avahi które jest automatycznie zainstalowane we wszystkich popularnych dystrybucjach. Aby otrzymać tę samą funkcjonalność w Windows, musimy zainstalować Bonjour dla Windows ze strony apple.com
Żeby uruchomić aplikację, przejdź w przeglądarce na adres: http://ais-dom.local:8180
 
Jeśli Twoja przeglądarka posiada funkcję wejścia głosowego to możesz też wydawać polecenia do systemu głosowo za pomocą przeglądarki. Do tego konieczne jest szyfrowanie, adres: https://ais-dom.local:8123


### Dostęp do plików na urządzeniu za pomocą serwera FTP

Na urządzeniu działa serwer ftp, umożliwiający np. przesyłanie do systemu plików audio. Serwer dostępny jest na porcie 1024. Domyślny adres serwera to: ftp://ais-dom.local:1024


### Możliwy jest też dostęp do konsoli systemu

Na urządzeniu działa też serwer ssh, na porcie 8022. 
Dostep do konsoli możliwy jest bezpośrednio z aplikacji. 
Można też połączyć się z konsolą systemu z dowolnego klienta SSH, w tym celu należy pobrać autoryzowany klucz dostępny w aplikacji webowej a następnie w konsoli wpisać: ssh ais-dom.local -p 8022 -i <ścieżka do klucza> 



 
