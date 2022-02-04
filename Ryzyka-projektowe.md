# Uzyskanie dostępu do danych przez nieuprawione osoby: 

Jest to poważny problem, gdyż gracze kasyna cenią sobie prywatność. Aplikacja postawiona jest na serwerach innej firmy, dlatego występuję ryzyko wycieku danych. Błędnie udostępnione zapytanie sql lub backup bazy który dostał by się  w niepowołane ręce także zagrozi poufności zgormadzonych danych.  

# Ryzyka:
* Złamanie hasła dostępu 
* Zapisywanie loginu i hasła cyfrowo/analogowo 
* Przekazanie loginu i hasła przez użytkownika osobie trzeciej 
* Ryzyka prawne 
* Awarie dostawców sieci 
* Problemy z dostępnością do zasobów chmurowych 
* Zbyt małe zainteresowanie aplikacją 
* Zagrożenia ludzkie (błąd w wykonywanej pracy, odejście znaczącego pracownika) 
* Zagrożenie spowodowane atakiem na środowisko(DDoS, malware, bruteforce) 

# Zapobieganie: 
* Serwer postawiony na środowisku azure microsoft uważnym wśród administratorów za najbezpieczniejszym dostępny na rynku.  
* Zasada silnego hasła: 
* * minimum 8 znaków 
* * minimum 1 wielkiej litery 
* * minimum 1 małej litery 
* * minimum jednego znaku specjalnego 
* Dla kont technicznych wprowadzona podwójna autoryzacja  
* Wymuszona zmiana hasła po upływie 30 dni od poprzedniej zmiany 
* System pamięta 10 haseł wstecz 
* Zastosowanie protokołu szyfrowania danych 
* Wdrożenie certyfikatu SSL 
* Wydzielenie komórki prawnej w firmie 
* Podpisanie umowy świadczenia usług z dwoma dostawcami sieci (jeden-światłowód, drugi-radiowo) 
* Przeznaczenie części budżetu na marketing 
* Wydzielenie komórki security 