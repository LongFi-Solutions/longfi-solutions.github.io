# Extreme Networks Platform ONE Passpoint Conversion — Basic Settings

For support, contact [support@longfisolutions.com](mailto:support@longfisolutions.com).

## High-level steps

1. [Deploy the local RadSecProxy VM](#local-radsecproxy-vm)
2. [RADIUS settings](#radius)
3. [Configure the SSID in the Network Policy](#configuring-the-ssid-in-the-network-policy)
4. [Supplemental CLI](#supplemental-cli)

## Local RadSecProxy VM

Your AP vendor and WLAN controller platform don't support RadSec natively, so you'll deploy a
local radsecproxy. It converts clear-text UDP RADIUS into TLS-encrypted RadSec. You'll need the
certificates LongFi sent in your onboarding and activation emails. Our public GitHub repository
explains how to set up the local radsecproxy:

<https://github.com/LongFi-Solutions/longfi-radsecproxy>

The repository includes a setup script that prompts you for a new shared secret. It also gives
exact commands, plus examples of using `scp` to copy the scripts from your workstation to the new
virtual machine and build the project. **Save the new shared secret.** You'll need it to
configure RADIUS in your WLAN controller. The README also has troubleshooting examples, a
command cheat sheet, and a fetch utility that shows whether your deployment is working.

## RADIUS

With the local radsecproxy deployed, configure RADIUS using your new VM's IP address on your
local network.

| Setting | Value |
|---|---|
| Authentication Server | Your local radsecproxy VM's IP address |
| Authentication Port | 1812 |
| Accounting Server | The same local radsecproxy VM IP address |
| Accounting Port | 1813 |
| RadSec | Disabled |
| Shared Secret | The secret you set in the radsecproxy setup script |

Save the shared secret when you run the setup script. You'll enter it as the shared secret on the
RADIUS server in your WLAN controller.

## Configuring the SSID in the Network Policy

Most of the Passpoint settings are configured with the Supplemental CLI. The SSID settings it
doesn't handle are configured as follows:

1. On the left menu, under **Configuration**, click on **Network Policies → Add Network Policy**.
<img width="887" height="655" alt="image" src="https://github.com/user-attachments/assets/779da94c-63fa-430e-b25c-e8c9a7fefa21" />

2. Enable only **Wireless** and add the **Policy Name** and click **Next**.
<img width="1322" height="648" alt="image" src="https://github.com/user-attachments/assets/177cf4d3-0465-414b-ba8a-5e1f830ece63" />

3. Click on the + sign under **Wireless Networks** to create a new SSID.
<img width="1335" height="470" alt="image" src="https://github.com/user-attachments/assets/36568ee8-bac8-4c99-b52a-f6e2ac412f4e" />

4. Set **Name (SSID)** to `LongFi-Passpoint`. Use exactly this name in the `ssid` line of the
   [Supplemental CLI](#supplemental-cli).
   <!-- TODO: confirm whether a name with a space works in the CLI if quoted, e.g. ssid "LongFi Passpoint" -->
   <!-- TODO: confirm the CLI ssid line uses Name (SSID), not Broadcast Name -->

5. Set **Broadcast Name** to `LongFi Passpoint` or any name you like (e.g. `Company Name Passpoint`).

   > **Note:** The SSID name doesn't matter for Passpoint/Hotspot 2.0. Devices decide whether to
   > connect from the Passpoint/Hotspot 2.0 information the AP advertises in its beacons and in
   > 802.11u (ANQP) responses, such as the roaming consortium OIs, NAI realms, and domain names.
   > In this guide, all of that is configured by copying and pasting the
   > [Supplemental CLI](#supplemental-cli).

6. Under **Broadcast SSID Using**, disable 2.4 GHz. 2.4 GHz isn't voice grade, and most modern
   devices use it only as a last resort. Enabling it can also make devices move between 2.4 GHz
   and 5 or 6 GHz, causing brief disconnections and poor roaming between APs, even when 5 or
   6 GHz is available.
7. Enable 5 GHz. If your hardware supports 6 GHz and it meets your requirements, enable it as well.

<img width="1320" height="448" alt="image" src="https://github.com/user-attachments/assets/22f4401b-9967-4ce5-b8da-ea0a3692d917" />


8. Scroll down to **SSID Usage**.
9. Under **SSID Authentication**, select **Enterprise**.
10. Leave the **Hotspot** setting **Disabled**. The Supplemental CLI enables it.
11. Under **Key Management**, select **WPA3-802.1X**.

    > **Note:** 6 GHz requires WPA3. If your APs don't support 6 GHz, you may want to use
    > WPA2-802.1X or transition mode to support legacy clients.

12. You may enable **Transition Mode** if it applies. Check with your vendor, industry best
    practices, and your organization's requirements to confirm the best settings for your
    environment.

<img width="1285" height="658" alt="image" src="https://github.com/user-attachments/assets/0182a0ed-d946-4524-9b56-bfe0961bbc73" />

13. Scroll down to **Authentication Settings**.

### Configuring RADIUS for the Passpoint SSID

1. Under **Authentication Settings → Authenticate via RADIUS Server → Default RADIUS Server
   Group**, click **+** to add a new RADIUS server.
<img width="1291" height="359" alt="image" src="https://github.com/user-attachments/assets/cc38faf0-59db-47f8-8482-995d01e9dcc5" />
   
2. Set the RADIUS server group **NAME**, e.g. `Passpoint-RADIUS`.
3. Add a description.
4. On the **External RADIUS Server** tab, click **+** to add a new RADIUS server.
<img width="1260" height="646" alt="image" src="https://github.com/user-attachments/assets/967cc318-ced8-4768-858c-30c986d0f30c" />

   
5. In the pop-up window, name the RADIUS server. You're starting with the local radsecproxy and
   will switch to RadSec later, so use a name such as `Passpoint-Local-RadSecProxy`. You can add
   another server, such as `Passpoint-RadSec`, later.
6. Add a description.
7. Under **Type**, choose **Standard**.
<img width="1204" height="630" alt="image" src="https://github.com/user-attachments/assets/36fa582e-65e2-4b88-a78b-37d2ab4929bc" />

8. Under **IP/Host Name**, set the IP address of the VM you deployed for the local radsecproxy.
   1. If you haven't created that IP object yet, click **+**. In the pop-up window, name the IP
      object, e.g. `Passpoint-Local-RadSecProxy-IPs`.
   2. Under **IP Address**, add the radsecproxy VM's IP address (or several, for HA/failover).
   3. At the bottom right, click **Save IP Object**.
<img width="1207" height="499" alt="image" src="https://github.com/user-attachments/assets/3af9536f-d825-4613-b2c8-f4ea394c0ada" />


9. You're returned to the **New RADIUS Server** window.
10. Select the new IP object under **IP/Host Name**.
11. Under **Server Type**, enable **Authentication** and use port **1812**.
12. Under **Server Type**, enable **Accounting** and use port **1813**.
13. Under **Shared Secret**, enter the shared secret you set in the radsecproxy VM setup script.
    (If you set the secret here first, save it. You'll need it when you deploy the VM.)

<img width="1205" height="629" alt="image" src="https://github.com/user-attachments/assets/d0d4b66f-ebd4-4c06-93f8-77fca9c8231a" />


14. Click **Save External RADIUS**.
15. You're returned to the **Configure RADIUS Servers** window.
16. Under **External RADIUS Server**, make sure the new RADIUS server is selected, then click
    **Save RADIUS**.
17. You're returned to the SSID window and its **Authentication Settings**.
18. For **Default RADIUS Server Group**, click **Select** and choose the new RADIUS server.

<img width="1267" height="656" alt="image" src="https://github.com/user-attachments/assets/7ba64c16-4bf4-4629-adc8-cf09f065e173" />


### Finalize the SSID settings

The last SSID settings this guide covers are the **User Access Settings**.

1. Scroll down to **User Access Settings**.
2. Under **Default User Profile**, select the VLAN for Passpoint Wi-Fi users (or a VLAN group,
   dynamic VLAN pooling, etc.).
3. You may need to click **+** to create a new VLAN or group.

   > **Recommendation:** You can use an existing guest Wi-Fi VLAN, but we recommend a separate
   > one. It's easier to manage, and it makes logging, analytics, and monitoring of Passpoint
   > users, traffic, and policies simpler. Give it a larger DHCP pool than usual with a shorter
   > lease time, since many users are transient and may connect only briefly.

4. Apply any other SSID settings your network requires, then click **Save**.
5. Apply any other settings you need, assign SSIDs with Classification Rules, and apply the
   Supplemental CLI.

<img width="1320" height="767" alt="image" src="https://github.com/user-attachments/assets/20680b41-efda-48f5-8199-39c1f1a4886d" />


## Supplemental CLI

All of the required Passpoint/Hotspot 2.0 settings can be configured with the Supplemental CLI.
Whether to apply it at the Network Policy, AP group, or device level depends on your organization
and workflow.

Before applying it, replace the placeholders:

| Placeholder | Replace with |
|---|---|
| `<YOUR-VENUE-NAME-HERE>` | Your venue name, with no spaces (e.g. `BusinessName`) |
| `<YOUR-SSID-NAME-HERE>` | The **Name (SSID)** from step 3 above (e.g. `LongFi-Passpoint`) |
| `<YOUR-NAS-ID-HERE>` | The NAS-ID LongFi provided. **It must be unique to each site.** |

The Supplemental CLI template is the following:

> no hotspot profile LongFi-HS20
> hotspot profile LongFi-HS20
> hotspot profile LongFi-HS20 anqp-domain-id 1
> hotspot profile LongFi-HS20 network-type 2 access-internet
> hotspot profile LongFi-HS20 ip-type ipv4 3 ipv6 0
> hotspot profile LongFi-HS20 wan-metrics link-up symmetric link-speed 1000000
> hotspot profile LongFi-HS20 operator-name LONGFISOLUTIONS:US language-code eng
> hotspot profile LongFi-HS20 venue group 1 type 7
hotspot profile LongFi-HS20 venue-name <YOUR-VENUE-NAME-HERE> language-code eng
hotspot profile LongFi-HS20 domain-name longfisolutions.com
hotspot profile LongFi-HS20 domain-name freedomfi.com
hotspot profile LongFi-HS20 domain-name attwifi.com
hotspot profile LongFi-HS20 domain-name wlan.mnc410.mcc310.3gppnetwork.org
hotspot profile LongFi-HS20 domain-name wlan.mnc280.mcc310.3gppnetwork.org
hotspot profile LongFi-HS20 domain-name wlan.mnc150.mcc310.3gppnetwork.org
hotspot profile LongFi-HS20 domain-name wlan.mnc100.mcc313.3gppnetwork.org
hotspot profile LongFi-HS20 roaming-oi F4F5E8F5F4
hotspot profile LongFi-HS20 roaming-oi 2A2F830000
hotspot profile LongFi-HS20 nai-realm longfisolutions.com encoding-type 0
hotspot profile LongFi-HS20 nai-realm longfisolutions.com eap-method 13
hotspot profile LongFi-HS20 nai-realm longfisolutions.com eap-method 13 auth-method 5 inner-auth 6
hotspot profile LongFi-HS20 nai-realm freedomfi.com encoding-type 0
hotspot profile LongFi-HS20 nai-realm freedomfi.com eap-method 13
hotspot profile LongFi-HS20 nai-realm freedomfi.com eap-method 13 auth-method 5 inner-auth 6
hotspot profile LongFi-HS20 nai-realm hellohelium.com encoding-type 0
hotspot profile LongFi-HS20 nai-realm hellohelium.com eap-method 13
hotspot profile LongFi-HS20 nai-realm hellohelium.com eap-method 13 auth-method 5 inner-auth 6
hotspot profile LongFi-HS20 nai-realm wlan.mnc410.mcc310.3gppnetwork.org encoding-type 0
hotspot profile LongFi-HS20 nai-realm wlan.mnc410.mcc310.3gppnetwork.org eap-method 18
hotspot profile LongFi-HS20 nai-realm wlan.mnc410.mcc310.3gppnetwork.org eap-method 18 auth-method 5 inner-auth 1
hotspot profile LongFi-HS20 nai-realm wlan.mnc410.mcc310.3gppnetwork.org eap-method 18 auth-method 5 inner-auth 2
hotspot profile LongFi-HS20 nai-realm wlan.mnc280.mcc310.3gppnetwork.org encoding-type 0
hotspot profile LongFi-HS20 nai-realm wlan.mnc280.mcc310.3gppnetwork.org eap-method 18
hotspot profile LongFi-HS20 nai-realm wlan.mnc280.mcc310.3gppnetwork.org eap-method 18 auth-method 5 inner-auth 1
hotspot profile LongFi-HS20 nai-realm wlan.mnc280.mcc310.3gppnetwork.org eap-method 18 auth-method 5 inner-auth 2
hotspot profile LongFi-HS20 nai-realm wlan.mnc150.mcc310.3gppnetwork.org encoding-type 0
hotspot profile LongFi-HS20 nai-realm wlan.mnc150.mcc310.3gppnetwork.org eap-method 18
hotspot profile LongFi-HS20 nai-realm wlan.mnc150.mcc310.3gppnetwork.org eap-method 18 auth-method 5 inner-auth 1
hotspot profile LongFi-HS20 nai-realm wlan.mnc150.mcc310.3gppnetwork.org eap-method 18 auth-method 5 inner-auth 2
hotspot profile LongFi-HS20 nai-realm wlan.mnc100.mcc313.3gppnetwork.org encoding-type 0
hotspot profile LongFi-HS20 nai-realm wlan.mnc100.mcc313.3gppnetwork.org eap-method 18
hotspot profile LongFi-HS20 nai-realm wlan.mnc100.mcc313.3gppnetwork.org eap-method 18 auth-method 5 inner-auth 1
hotspot profile LongFi-HS20 nai-realm wlan.mnc100.mcc313.3gppnetwork.org eap-method 18 auth-method 5 inner-auth 2
hotspot profile LongFi-HS20 3gpp-info country-code 310 network-code 410
hotspot profile LongFi-HS20 3gpp-info country-code 310 network-code 280
hotspot profile LongFi-HS20 3gpp-info country-code 310 network-code 150
hotspot profile LongFi-HS20 3gpp-info country-code 313 network-code 100
ssid <YOUR-SSID-NAME-HERE> hotspot-profile LongFi-HS20
aaa attribute NAS-Identifier <YOUR-NAS-ID-HERE>

> **Note:** The first line, `no hotspot profile LongFi-HS20`, removes any existing profile with
> that name so the profile is rebuilt from scratch each time the CLI is applied.
