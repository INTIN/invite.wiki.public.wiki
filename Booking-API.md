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
 
3: Authentication happen via OAuth2 – Grant type = client_credentials:
POST /oauth2/token - (You will receive: «Client_ID» and «Client_Secret» from INTIN Support.)

# Postman examples:

**1:** **Auth Login** ->> **POST:** https://api.stage.visitinvite.com/auth/login
- body example: `{"email": "customer@visitinvite.com", "password": "1234"}`

![image](https://user-images.githubusercontent.com/10920839/153892260-125be9b8-3403-4509-811b-80a48182dcfe.png)

**2:** Retrieve the Authorization value from "Cookies".
- NB! The **Token** expires after 2 hours!

![image](https://user-images.githubusercontent.com/10920839/153893816-3b1f159d-e3ed-4458-8fa1-9160b8b0bce6.png)

**3:** Authorization - Create Location ->> **POST:** https://api.stage.visitinvite.com/locations
- Use the Authorization value from Step #2 ->> Go to "**Authorization**" and choose Type: "Bearer Token" ->> Enter value.

![image](https://user-images.githubusercontent.com/10920839/153895257-7654be3d-6ca9-471c-922d-c014543c489b.png)

**4:** Create Location ->> Following the same setup as on Step #3

![image](https://user-images.githubusercontent.com/10920839/153896376-d2ef6c6d-37e9-45ef-a694-660edd6dec4c.png)

**5:** Retrieve location data ->> **GET** (same call - different type)

![image](https://user-images.githubusercontent.com/10920839/153896879-e5188c8b-7e61-4b81-a93f-dfc057e58001.png)

With **Bearer Token** attached you should have no issues w/creating any **Locations/Units/Devices/Bookings, etc.**

For any other requests please send us an e-mail at: tech@visitinvite.com