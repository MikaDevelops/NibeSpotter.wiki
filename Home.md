Welcome to the NibeSpotter wiki!

This project aims to extract data from Nordpool free public API to store hourly electricity prices to a database.

Database can be used to give commands to Nibe heating system.

# Main features of application

## Back-end

Back-end program should be able to fetch automatically data daily after 1400 CEST from Nordpool and save hourly prices into database with date information.

Back-end program should provide stored data upon queries from front-end program. Back-end program gives parameters through Nibe API to installed heating system (water heater / heater unit) after it has calculated settings against the price data. An algorithm should be able to count reasonable parameter values with user set parameters for focus (comfort or costs savings).

History data should be stored.

## Front-end

Front-end should provide view to data and settings. Settings can be changed in reasonable threshold. User must be authenticated.