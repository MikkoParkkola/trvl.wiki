# Commands

What people reach for most, checked against version 1.37.0. For the rest: `trvl --help` prints all 58 commands, each command has its own `--help`, and [docs/CLI.md](https://github.com/MikkoParkkola/trvl/blob/main/docs/CLI.md) is the complete guide.

Dates look like `2027-09-03` and airports are three-letter codes. `--format json` gives output for scripts, and `--currency EUR` converts prices.

| I want to | Try |
|---|---|
| fly one way | `trvl flights OSL LIS 2027-09-03` |
| fly there and back | `trvl flights OSL LIS 2027-09-03 --return 2027-09-10` |
| search several airports at once | `trvl flights LGW,STN MXP,BGY 2027-09-03` |
| find the cheapest day to leave | `trvl dates OSL LIS --from 2027-09-01 --to 2027-09-30` |
| find cheap days for a stay of 5 to 8 nights | `trvl dates OSL LIS --round-trip --min-duration 5 --max-duration 8` |
| see where it is cheap to go | `trvl explore OSL` |
| look for error fares and other published deals | `trvl deals --from OSL` |
| find places to stay | `trvl hotels "Lisbon" --checkin 2027-09-03 --checkout 2027-09-10` |
| see one hotel's rooms and terms | `trvl rooms "<hotel name>" --checkin 2027-09-03 --checkout 2027-09-10` |
| go by train, bus or ferry | `trvl ground Munich Verona 2027-09-03` |
| see trains only | `trvl ground Munich Verona 2027-09-03 --type train` |
| combine planes, trains and ferries | `trvl route Oslo Split --depart-after 2027-09-03` |
| get from the airport to the hotel | `trvl airport-transfer LIS "<hotel name>" 2027-09-03` |
| price flight and hotel together | `trvl trip OSL LIS --depart 2027-09-03 --return 2027-09-10` |
| visit several cities in the cheapest order | `trvl multi-city OSL --visit LIS,MAD,PMI --dates 2027-09-03,2027-09-20` |
| find ways to pay less | `trvl hacks OSL LIS 2027-09-03` |
| check an airline's bag rules | `trvl baggage DY` |

`trvl hotels` finds candidates. `trvl rooms` then shows what a room really costs and whether you can cancel it.

## Watching a price

`trvl watch add OSL LIS --depart 2027-09-03 --below 120` saves a watch, `trvl watch check` looks right away, and `trvl watch daemon --every 6h` keeps looking until you stop it. A drop is noticed only if a check runs while the price is low. Watching is experimental, so treat its price history as something you could lose.

## Preferences

`trvl prefs init` asks a few questions, such as your home airports and whether you travel with hand luggage only, and later searches use the answers. `trvl prefs` shows what is saved. It stays in `~/.trvl` on your machine.
