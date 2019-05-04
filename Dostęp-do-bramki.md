# Dostę do urządzenia możliwy jest na kilka sposobów

## 1. Dostęp w do urządzenia w lokalnej sieci: 

### Pierwszy to dostęp do aplikacji za pomocą przeglądarki WWW.
Na urządzeniu działa aplikacja, która umożliwia kontrolowanie i używanie systemu z dowolnego urządzenia, które posiada przeglądarkę internetową. Bramka rozgłasza swoje usługi w sieci lokalnej za pomocą mechanizmu Multicast DNS (Zeroconf/Avahi/Bonjour). 

W przypadku systemów firmy Apple, Multicast DNS jest wspierany “fabrycznie” przez usługę Bonjour, w przypadku Linuxa, obsługę zapewnia Avahi które jest automatycznie zainstalowane we wszystkich popularnych dystrybucjach. Aby otrzymać tę samą funkcjonalność w Windows, musimy zainstalować Bonjour dla Windows ze strony apple.com
Żeby uruchomić aplikację, przejdź w przeglądarce na adres: http://[[sensor.internal_ip_address.state]]:8180 
 
Jeśli Twoja przeglądarka posiada funkcję wejścia głosowego to możesz też wydawać polecenia do systemu głosowo za pomocą przeglądarki. Do tego konieczne jest szyfrowanie, adres: https://[[sensor.internal_ip_address.state]]:8123


### Dostęp do plików na urządzeniu za pomocą serwera FTP

Na urządzeniu działa serwer ftp, umożliwiający np. przesyłanie do systemu plików audio. Serwer dostępny jest na porcie 1024. Adres serwera to: ftp://[[sensor.internal_ip_address.state]]:1024


### Możliwy jest też dostęp do konsoli systemu

Na urządzeniu działa też serwer ssh, na porcie 8022. 
Dostep do konsoli możliwy jest bezpośrednio z aplikacji. 
Można też połączyć się z konsolą systemu z dowolnego klienta SSH, w tym celu należy pobrać autoryzowany klucz [klucz ssh](http://[[sensor.internal_ip_address.state]]:8180/local/id_rsa_ais)
a następnie w konsoli wpisać: ssh ais-dom.local -p 8022 -i <ścieżka do klucza> 

## 2. Dostęp do urządzenia z Internetu

Możesz skonfigurować dostęp do Twojej lokalnej bramki przez Internet. Dzięki temu będziesz mógł sterować automatyką w swoim domu (także głosowo) nie tylko w swojej lokalnej sieci, ale też z dowolnego miejsca z dostępem do Internetu.

Każde urządzenie posiada swój unikalny identyfikator, jest on losowo generowany przy pierwszym uruchomieniu i pozostaje stały przez cały okres użytkowania urządzenia. Gdy włączysz dostęp z Internetu, otwieramy połączenie TCP pomiędzy Twoim urządzeniem a naszym serwerem i tworzymy na serwerze unikalny (na bazie identyfikatora urządzenia), publicznie dostępny adres URL. Adres ten pełni funkcję proxy - wszystkie wywołania do naszego serwera adresowane identyfikatorem bramki przekazujemy do lokalnie działającego serwera na Twoim urządzeniu.

### Uwaga! Gdy włączasz dostęp z Internetu do swojej bramki to w celu zachowania większego bezpieczeństwa, automatycznie blokujemy możliwość łatwego logowania do aplikacji działającej na urządzeniu. Dodatkowo zalecamy włączenie modułu uwierzytelniania wieloskładnikowego.

**Gdy włączysz dostęp z Internetu** to aplikacja będzie osiągalna pod unikalnym adresem https://[[sensor.ais_secure_android_id_dom.state]].paczka.pro

**Jeżeli przed restartem urządzenia dostęp z Internetu był włączony to po restarcie automatycznie go odnawiamy.** 
