# Dictionary

* Unit = Apartment, Cabin, Common Area & Activity

* Device = Lock, Heating & Climate


# Focused endpoints:

* POST /booking - This creates a booking in Invite – Essentially the only endpoint you'll need, since Invite will automagically handle distribution of keys, etc.
Here you can use internal booking reference as parameter -> field: reference.

* GET /bookings/ref/{ref}/guests - Use this call to receive a list of guests in a specific booking. This endpoint is appropriate to use before you use Example #1 and #2, ref. internal booking reference.

* Use this call to get all locations, and then get/use Unit_ID from there:
https://api.stage.visitinvite.com/api-docs/#/Locations/get_locations__id__units
 
* When you have a Unit_ID then you can get devices/locks with this call:
https://api.stage.visitinvite.com/api-docs/#/Units/get_units__id__devices


# Examples:

1: Create Key:
POST /guests/{id}/operation/createKey
 
2: Delete Key:
POST /guests/{id}/operation/removeKey
 
3. Authentication happen via OAuth2 – Grant type = client_credentials:
POST /oauth2/token - (You will receive: «Client_ID» and «Client_Secret» from INTIN Support.)
