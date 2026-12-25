# Toronto bike share

Answers questions about Toronto's bike share network from a snapshot of its stations: which one is nearest, how many bikes it has, and what changes when someone rents or returns one. Written in Python with no dependencies.

![Network summary and the nearest station to two locations](docs/demo.png)

## Try it

```bash
python3 bike_share.py
python3 bike_share.py 43.6426 -79.3871
```

The two numbers are a latitude and longitude. Without them it uses the University of Toronto Scarborough campus.

## What the functions do

- `get_nearest_station` finds the closest station by distance over the Earth's surface
- `get_station_info` and `get_column_sum` look up one station or total the whole network
- `get_stations_with_kiosks` lists the stations where you can pay by card. App-only stations have `SMART` in their name.
- `rent_bike` and `return_bike` update a station, and refuse when it has no bike or no free dock
- `upgrade_stations` adds bikes to stations below a size you choose

## Data

`stations.csv` is a past snapshot, not live data. Each row has the station's ID, name, latitude, longitude, capacity, bikes available and docks available. Bikes and docks do not always add up to the capacity, because broken ones are not counted.

## Tests

The examples in the docstrings are the tests. This prints nothing when they pass:

```bash
python3 -m doctest bike_share.py
```

## Credits

Assignment 2 of CSCA08, Introduction to Computer Science I, at the University of Toronto Scarborough (2022). The course supplied the starter code, the distance formula and the data, and its notice at the top of `bike_share.py` applies.
