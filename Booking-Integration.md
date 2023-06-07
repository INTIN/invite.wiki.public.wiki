
Our preferred method of integration is through webhooks.

## Integration
We will provide you with an url and a token
`https://api.prod.visitinvite.com/webhooks/:webhookid/:token`


## Payload
When a booking is created, updated or deleted you can make a POST request to the webhook endpoint with a payload that contains details of the booking.


***

We need the following details:

**Booking id**

The unique id of the booking. Used for referencing eventual updates.

**Room id**

An unique reference to the room that is booked.

**Start date**

The date and time for when the booking starts. ISO date and time format.

**End date**

The date and time for when booking ends. ISO date and time format.

**Guest name**

The name of the guest. This is preferred but can be omitted.

**Guest phone number**

The phone number where we can send access codes. This should include the country calling code.

**Guest email address**

The email address where we can send access codes. This is preferred but can be omitted.

***

And the following details are nice to have:

**Payment details**

Payment details like order balance and payment status.