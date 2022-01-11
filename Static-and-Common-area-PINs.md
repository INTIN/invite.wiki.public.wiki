# About
- milestone: https://github.com/INTIN/invite.backend/milestone/30

# Database
Tables that are related to the temperature API

## Table: `clusters`
### Columns:
- `allow_static_pins` - boolean
- `static_pins_slots` - jsonb in format:
```
{
  "1": {
    "to": "2022-01-28T23:00:00.000Z",
    "pin": "8437bfff37f1d8ef6f4fad8dd194ef4a",
    "from": "2022-01-08T23:00:00.000Z",
    "name": "PIN_001",
    "slotNumber": 1
  },

  ...,

  "5": {
    "to": "",
    "pin": "",
    "from": "",
    "name": ""
  }
}
```

# Endpoints
- GET: `/clusters/{clusterId}` -> to get static pins
- POST: `/clusters/{id}/staticPins` -> to set static pins
- PATCH: `/locations/{id}` -> to change allow static pins in all clusters in the location

# Set PIN
## Limitations
- danalock - allows to set only 20 pin codes per lock, that is why slots 1-5 are reserved for static PINs
- saltolock - disallow to set a specific pin code

## Static pin (slot 1-4)

These PINs are designed for staff personnel. The PINs are set (for max 3 months) on all devices from units which are directly connected with the cluster. When the codes are set, they are send to recipients defined in the `phoneNumbers` property in the request body.

Default SMS part: `A new pin for: {clusterName} has been set. New pin: 111333.`

![Static pin diagram](https://user-images.githubusercontent.com/22988131/148962685-1c5ea6bc-4670-45da-8a85-a0a93e32b563.jpg)

## Common area pin (slot 5)

These PINs are designed for guests. The PINs are set (for max 3 months) only on devices from units with `COMMON_AREA` type which are directly connected with the cluster. If the `sendCommonPinToActiveBookings` property is defined as `true` in the request body, the code is send to connected guests.

![Common area pin diagram](https://user-images.githubusercontent.com/22988131/148962653-2fd6a99a-570a-4e12-a6b2-4ea993c75ac2.jpg)

# Static PINs in SMS for guests
Default SMS part: `Common area pins are listed below: {locationName}: 333111, {clusterName}: 123123.`

PINs are listed for a default cluster (as location), for a cluster that contains the unit and for parent clusters. 

You can disable common area PINs in SMS by setting the `attachCommonPinCodesToNewBookings` general team option to `false`.

**NB!
PINs are listed only for Common area (slot 5)**