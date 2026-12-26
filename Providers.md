# Providers

Where trvl's results come from, as of version 1.37.0. The full tables, with protocols, coverage and starting prices, are in [docs/PROVIDERS.md](https://github.com/MikkoParkkola/trvl/blob/main/docs/PROVIDERS.md); they are kept with the code, so they are the ones to trust when the two differ.

The default flight, hotel and ground searches need no personal API key. When a source fails, the answer names it and gives the reason.

## Flights

| Source | When it is asked |
|---|---|
| Google Flights, Kiwi, Skiplagged | every plain flight search |
| Ryanair, Wizz Air | `--provider ryanair`, `--provider wizzair` |
| Air France–KLM, Transavia | on request, with your own API credential |
| easyJet, Vueling, Norwegian | on request, and only with an address you set yourself: their public sites block programs |

**Google Flights has limits.** trvl reads Google's public results page, at most one page every 25 seconds for each user. Google sometimes answers with a refusal or a robot check instead of fares. trvl then says so, leaves Google Flights alone for up to 15 minutes, and shows fares from the other sources. The date views (`trvl dates`) do not ask Google at all.

## Hotels

A plain search asks 13 sources: Google Hotels, Trivago, Booking.com (through your browser session), Agoda, HomeToGo, and eight sites for longer stays: Anyplace, Uniplaces, Wunderflats, HousingAnywhere, Landing, Spotahome, Flatio and Blueground. The longer-stay sites show up for stays of a calendar month or more.

Airbnb is built in but off. `trvl providers enable airbnb` switches it on after you confirm a notice about Airbnb's terms.

Prices in a plain hotel search are for finding candidates. Assistants should use `search_accommodations`, which checks actual rooms against the number of guests, the room type, the budget and the cancellation terms.

## Trains, buses and ferries

| Kind | Providers |
|---|---|
| Rail | Eurostar, Deutsche Bahn, ÖBB, VR, NS, Renfe, Trenitalia, Italo, Trainline (which also sells SNCF), European Sleeper, Snälltåget |
| Bus, or bus and rail | FlixBus, RegioJet |
| Timetables without fares | Transitous, Swiss public transport |
| Ferry | Tallink, Viking Line, Eckerö Line, Stena Line, Finnlines, DFDS, Ferryhopper |

Baolau covers trains, buses and ferries in eight Asian countries. It is asked only when you name it: `--provider baolau`.

Airport transfers add taxi estimates. Rental cars come from Skyscanner Car Hire and need a `SKYSCANNER_API_KEY`.

## Running trvl on a server

Many travel sites treat the addresses of cloud machines as robots, so the same search can return less from a server than from home. The README lists [what worked from a hosted machine](https://github.com/MikkoParkkola/trvl#if-you-run-trvl-on-a-cloud-server).
