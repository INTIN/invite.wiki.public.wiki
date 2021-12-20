# About
In the time this doc is created there are three temperature device providers:
## 1. Sensibo
* Documentation: https://sensibo.github.io/#overview
* API:  https://sensibo.github.io/#servers
* The Customer account: https://home.sensibo.com/login
## 2. Millheat
* Documentation: https://api.millheat.com/share/apidocument
* Swagger: https://api.millheat.com/swagger-ui.html#/uds-controller
* Apps:
1. https://apps.apple.com/us/app/millheat-keep-warm-with-style/id1132498658
2. https://play.google.com/store/apps/details?id=com.millheat.heater&hl=en&gl=US
## 3. Raychem
* Documentation: https://api.senzthermostat.nvent.com/
* Swagger: https://api.senzthermostat.nvent.com/swagger/index.html
* The Customer account can be found here: https://id.senzthermostat.nvent.com/ (here is where the SENZ WIFI user will manage the connections –Accepting or refusing connections with Invite for instance. This will be done using their Login and Password that has been created when using the SENZ WIFI app to create the account).

# Authorization

* Sensibo - communication is based on an `API key`, more about it here: https://sensibo.github.io/#auth. To get `API key` signing in to the client account (https://home.sensibo.com/login) -> click left top icon -> "Create an API key" -> "ADD API KEY"
* Millheat - communication is based on an `access token`, more about it here: https://api.millheat.com/share/apidocument
* Raychem - communication is based on an `access token`, more about it here: https://api.senzthermostat.nvent.com/#oauth2concepts

# Temperature Team Settings
* `eco` - eco mode temperature,
* `comfort` - comfort mode temperature,
* `hibernation` - hibernation mode temperature (used when allowHibernation enabled),
* `allowHibernation` - whether to allow hibernation mode
* `winterModeEnbaled` - when enabled the comfort mode is set on `minHoursBeforeBookingToComfort * 2` before booking start time
* `hoursEcoToComfort` - minimum number of hours before booking to set `comfort` mode in case `eco` mode is set
* `hoursHibernationToComfort` - minimum number of hours before booking to set `comfort` mode in case `hibernation` mode is set

# DB
Tables that are related to the temperature API

## 1. `units_temperature`
* record is created when the first temperature device is added to a unit
* record is deleted when the last temperature device is removed from a unit

### Columns:
- `id`
- `unit_id` - is unique
- `mode` - linked to the `temperature_mode` table (eco | comfort | hibernation)
- `operation_started` - timestamp when an operation started (used in the queue that finishes operation after 3h)
- `operation` - linked to the `temperature_operation` table (off | cool | boost)
- `main_device_id` - id of the device that is used to get a unit temperature
- `degrees_unit` - C -> Celsius | F -> Fahrenheit

## 2. `temperature_mode`
Modes:
* eco
* comfort
* hibernation
### Columns:
- `id`
- `name`

## 3. `temperature_operation`
Operations:
* off
* cool
* boost
### Columns:
- `id`
- `name`

## 4. `bookings_temperature`
* record is created when a booking is created or updated on a unit with a temperature device
* record is deleted when the comfort mode on a unit is set, booking is updated, or deleted
### Columns:
- `id`
- `booking_id`

# How it works?
## Modes
* `Comfort` mode is set automatically by the queue that checks it every 60 seconds. Flow below:

![](https://user-images.githubusercontent.com/34909457/146569194-ad7b0371-a141-41c0-b917-21ed23856906.jpg)

***

* `Eco` mode is set automatically when a booking is created, updated, or deleted. Flow below:

![](https://user-images.githubusercontent.com/34909457/146569207-36ec1fe4-6384-4622-addc-8e46cd59829a.jpg)

* `Hibernation` mode is set ONLY manually

***

## Operations
Set by the API:
* `boost` +3 degrees to the current mode temperature
* `cool` -3 degrees to the current mode temperature

Operation finishes automatically after 3 hours (`finishTemperatureOperations` queue checks it every 60 seconds)