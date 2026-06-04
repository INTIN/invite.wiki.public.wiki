# Salto Space

## Setting Up Communication Between Invite and Salto Space

For communication between Invite and Salto Space to work, the Salto Space server must be accessible from the internet once the setup is complete.

### Tasks an Installer Can Assist With

#### Verify That the SHIP Module Is Enabled on the Salto Space Server

* Log in through the Salto Space web interface.
* Navigate to **System → System Settings → SHIP Server**.
* If the **SHIP Server** option is not available under System Settings, the module must be ordered from Salto.

#### Enable HTTPS/TLS in ProAccess Space Configurator

To ensure secure communication between Invite and Salto Space, enabling HTTPS/TLS is recommended.

* Open **ProAccess Space Configurator** on the Salto Space server.
* Select the **Service Ports** tab.
* Check **Use HTTPS**.
* If no valid certificate is available in the dropdown list:

  * Click the **Self-Signed** button to create a certificate.
  * Select the newly created certificate from the list.
* Return to **Service Properties**.
* Restart the service:

  * Click **Stop** and wait until the service has stopped.
  * Then click **Start**.

#### Open Port 8100

* Open port **8100** in the Windows Firewall on the Salto Space server.

### Tasks That Must Be Performed by the IT Provider

* Create a domain name or assign a static public IP address that Invite can use to access the Salto Space server.
* Ensure that Salto Space is accessible from the internet on port **8100**.
* Configure any required NAT/port forwarding and firewall rules.
* If IP filtering or firewall rules are used, the following IP addresses must be whitelisted:

  * 52.51.108.115 (AWS Ireland)
  * 54.217.126.11 (AWS Ireland)
  * 18.200.112.98 (AWS Ireland)
  * 62.50.172.213 (Invite office)

### Information That Must Be Sent to Invite

Once the setup is complete, we require the following information:

* The domain name or public IP address of the Salto Space server.
* A Salto Space user account with access to the web interface, so that Invite can log in when needed.

### Important Before Sending Information to Invite

Before notifying Invite that the setup is complete, the customer or IT provider must verify that Salto Space is accessible from the internet using the provided domain name or public IP address. This helps avoid delays caused by incomplete configurations.

A simple way to test this is to disconnect a mobile phone from Wi-Fi and open the domain name or public IP address in a web browser. If the Salto Space login page is displayed, the service is accessible from the internet.

### Create an Invite User in Salto Space

Create a dedicated user account for Invite in Salto Space with the necessary permissions for support and integration.

It is important that the account is configured so that the password must be changed at first login.

To add a new operator:

* Navigate to **System → Operators**.
* Click **Add** in the lower-right corner.
* Complete the required fields.
* Check **Change password at next login**.
* Send the username and password to Invite.
