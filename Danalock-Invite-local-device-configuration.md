# About

This instruction will guide you by configuration Danalock lock device in Invite system local environment.

## What do you need?
### On Danalock side

* Danalock App on mobile phone
* Danalock account
* Danalock lock, pinpad, bridge devices assigned to your Danalock account.

### On Invite side

In Invite system, you will need team, location, user (admin)
All of these things can be created with script tools/cli

`yarn ts-node tools/cli --create team | user | location`



The most important things to integrate with Danalock are access data from Danalock. They work for the entire application. 

* client_id
* client_secret
* client_redirect_url


You need to store it in Database in public.device_provider table.

`INSERT INTO public.device_providers`
`("name", "type", health_url, api_url, authorize_url, access_token_url, client_id, client_secret, client_redirect_url, protocol)`
`VALUES('danalock', 1, 'https://api.danalock.com/domain/v1/roles', 'https://api.danalock.com', 'https://api.danalock.com/oauth2/authorize', 'https://api.danalock.com/oauth2/token', 'client_id', 'client_secret', 'client_redirect_url', 'bridge');`



# Creating of Team Credentials

Each team require access_token for authorization for each action performed between system Invite and Danalock. It is stored in **public.team_credentials** table.

_Tip: When creating a new credential make sure this table is empty._

1. Make sure your application works on port 8080
2. To create a new team credential you can use _tools/cli_

    `yarn ts-node tools/cli --create credentials`

3. Then select the following options:
* Select your team
* Select your admin user
* Type your user password
* Tie the credentials to entity: LOCATION
* Select device type: 1
* Select Protocol: bridge
* Select your location

4. Paste generated link in your browser on the **private cart**
5. Sign in to your Danalock account. After that, you should get _Tunnel invite.eu.ngrok.io not found_ message in a browser.
6. Replace redirect_url from _invite.eu.ngrok.io_ to _localhost:8080_ and protocol _https_ to _http_ and press enter. You should get a message: _Cannot GET /team_
7. **Team_credentials** record should be created in your database.
8. Access token should work for 12 hours.

# Fetching units with locks from Danalock

To get units from Danalock service you can use _tools/cli_

`yarn ts-node tools/cli --create units`


Then select the following options:
* Select your team
* Select your admin user
* Select your location
* Select type of units to load: ROOM
* Import units and locks from a Danalock account: Y
* Select Protocol: bridge
* Confirm: Y

 In a database in **public.units** and **public.devices** new records should be created.

# Final effects

From now on, you can control Danalock device by GUI or endpoint:

_http://localhost:8080/locks/[id]/operations/[unlock/lock]_


