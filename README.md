# Restauratorska radiona Davor Štampalija

Web aplikacija za restauraciju klasičnih automobila (npr. VW Buba): podaci vozila, fotografije interijera i eksterijera, procjena stanja po zonama i procjena troška pomoću Google Gemini, popis dijelova s poveznicama na EU trgovine (eBay.de, Google Shopping, Kiesow, Paruzzi, CSP, BBT). Motor i mehanika nisu dio procjene.

## Korištenje
1. Otvorite aplikaciju (GitHub Pages).
2. U „Gemini i kopija” upišite svoj Gemini API ključ (https://aistudio.google.com/apikey) i odaberite model.
3. Dodajte vozilo, fotografije i pokrenite analizu.

Podaci i fotografije spremaju se samo u pregledniku na tom uređaju (IndexedDB); ključ se sprema u pregledniku i šalje samo Googleu. Za prijenos na drugo računalo koristite izvoz/uvoz kopije.

Preporuka: u Google AI Studiju / Google Cloud konzoli ograničite ključ na adresu ove stranice (HTTP referrer).
