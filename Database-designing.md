# Main features of application

## Back-end

Back-end program should be able to fetch automatically data daily after 1400 CEST from Nordpool and save hourly prices into database with date information.

Back-end program should provide stored data upon queries from front-end program. Back-end program gives parameters through Nibe API to installed heating system (water heater / heater unit) after it has calculated settings against the price data. An algorithm should be able to count reasonable parameter values with user set parameters for focus (comfort or costs savings).

History data should be stored.

## Front-end

Front-end should provide view to data and settings. Settings can be changed in reasonable threshold. User must be authenticated.

# Attributes

## Spot price

- Start time of price period
- End time of price period
- Price for time period
- Currency

## Weather information

- Temperature
- Wind
- Time of observation
- Location

## Nibe

- Measured room temperature
- Measured household hot water temperature
- Air fan speed mode
- Household hot water mode setting
- Measured outdoor temperature
- Target room temperature

# Entity relation diagram


# Relational schema

