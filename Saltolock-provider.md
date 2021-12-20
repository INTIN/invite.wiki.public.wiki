# About
This doc descripts integration with Saltolock provider.
## 1. Links
* Documentation: https://saltoks.com/developers/connect
* API: https://clp-accept-user.my-clay.com/swagger/index.html
* Web app: https://app-accept.saltoks.com/
* Android app: https://drive.google.com/file/d/1YxwtbY-jkP5KRP9knryK04cf8Tz-yWIn/view?usp=sharing
* IOS app: https://testflight.apple.com/join/VKuY1F77


# Authorization
Communication with the Saltolock is done using the access token.

![salto auth schema](https://user-images.githubusercontent.com/77112537/144407427-cb8e58f2-9ad2-4703-bc32-9dc38f6f55c2.png)

* PKCE description: https://auth0.com/docs/authorization/flows/call-your-api-using-the-authorization-code-flow-with-pkce#refresh-tokens
* Salto auth doc: https://saltoks.com/developers/connect/authorization-code-flow

VerifierCode is temporarily stored in `access_tokens` table.

# Products

* `saltolock_wall_reader_pin` - lock with keypad
* `saltolock_escutcheon` - lock without keypad 
* `saltolock_iq` - hub for salto devices

# DB

## 1. `devices`
Table to store devices.

### Columns:

- `id`
- `unit_id` - is unique
- `type` - type of device
- `settings` - settings json for specific device
- `product` - Reference to product table
- `team_id` - Reference to team table

## 2. `devices_link`

Table to connect devices. In this case lock and IQ.

### Columns:
- `main_device_id`
- `sub_device_id`

# How it works?
## Creating a device

- To create a Salto lock for a unit, an IQ device must be added.

- To add an IQ device, a user needs to provide an IQ `pin` and `OTP` generated in the Saltolock mobile app. 
Then a `secret` is got from Salto system and stored in IQ settings json with `pin`.

- TO create a Salto lock it is necessary to provide `iqDeviceId`.

## Operations
### Unlock
To perform the unlock operation you first need to generate an OTP (One time password) on the Invite side.
 The algorithm uses data from the IQ settings assigned to a given lock.

### Booking

The following steps must be completed for booking (on the Salto system side):
- Creating an access group.
- Creating users for each guest (without email confirmation).
- Creating pins for each user. (In the Salto system users have pins, not devices).
- Add users to created access group.
- Add locks from the booking unit to the access group.

