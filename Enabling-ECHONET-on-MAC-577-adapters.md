# Enabling ECHONET on MAC-577IF-E and MAC-577IF2-E adapters (global)

> Moved from [issue #226](https://github.com/scottyphillips/echonetlite_homeassistant/issues/226),
> originally posted by **@mafredri** on 2025-08-11. See the issue for discussion.

Since this can enable a much larger audience for this project (global), here is a method to enable ECHONET for MAC-577IF-E and MAC-577IF2-E adapters running application version 37.00 or newer. Older versions may also be supported, but that has not been tested.

While researching in https://github.com/ncaunt/meldec/issues/2, we discovered that ECHONET could be enabled via the `/smart` endpoint. We also found that the encryption key for the endpoint is usually the factory default (for all devices analyzed so far).

As such, enabling ECHONET is a matter of running the following command:

```shell
curl -H 'Content-Type: text/xml' -d '<?xml version="1.0" encoding="UTF-8"?><ESV>7WVvmfhMYzGVi70nyFhmKEy9Jo3Hg3994vi9y1kEgDFWd/1ch9RWDUgY4HgsvMHFvP93fQ30AvEJCNcd0GTwPID0F8V5eyMVj/qAQCXFqYrRtJh8MIpm2/h7jZ2SsPj0</ESV>' "http://${ip}/smart"
```

Replace `${ip}` with the IP of your adapter.

If successful, your should see a response like this:

```xml
<?xml version="1.0" encoding="UTF-8"?><ESV>[encrypted content]</ESV>
```

Once that is done, you should almost immediately be able add your device assuming HA and the device is on the same network and same subnet.

If the above command does not work, it's possible the encryption key on your device has changed. In that case it may be possible to expose it by dumping the flash or enabling debug logging (please consult the linked issue). At that point you can use another tool like `melsmart` from my meltools repo to enable ECHONET with your custom key.

**NOTE:** If connected to MELCloud, the adapter will report home that ECHONET is enabled, so if you opt to do this, it may be a good idea to block the adapter from the internet via firewall rules or some other method.

---

As a POC, here's my MAC-577IF-E adapter (Finland) added to HA via this component:

<img width="506" height="633" alt="Image" src="https://github.com/user-attachments/assets/67b2f15c-25e2-4db4-9cee-9569becb04bf" />

## Community confirmations (from the original issue)

- **@tegola** (2025-09-30): also works with the **MAC-587IF-E** — confirmed with two ducted units (PEAD-M50JA2 internal units, PUZ-ZM50VKA external units), both added to Home Assistant.
- **@PhilipTS** (2026-03-08): tested on three MSZ/MUZ-BT35VG and one MSZ/MUZ-BT50VG (MAC-577IF-E) in Europe/Greece — all working; integrated with MELCloud and ECHONET simultaneously.
- **@oh5lep** (2026-08-17, open question): MSZ-FT25VGK works with the MAC-577IF2-E adapter, but a **MAC-587IF-E** fails to respond to UDP/3610 packets from Home Assistant even though the curl command returns the expected string and ping succeeds. No resolution recorded so far — follow up in the issue if you have findings.

The unlock command is also summarized in the [README](https://github.com/scottyphillips/echonetlite_homeassistant/blob/master/README.md#enabling-hidden-echonet-support-on-additional-mitsubishi-adaptors) ("Enabling Hidden ECHONET Support on Additional Mitsubishi Adaptors").