# Troubleshooting ECHONET Lite notifications before reporting an integration bug

> Moved from [issue #274](https://github.com/scottyphillips/echonetlite_homeassistant/issues/274),
> originally posted by **@nao-pon** on 2026-09-22. See the issue for discussion.

If an ECHONET Lite device can be read by Home Assistant, but state changes are not received immediately, the problem may not be in the integration itself.

I recently had a case where one Home Assistant instance could communicate with ECHONET Lite devices normally using polling, but it did not receive any ECHONET Lite notification (`INF`, ESV `0x73` / decimal `115`) packets.

At first, this looked like a regression in the integration because changing the integration version appeared to affect the behavior. However, the real problem turned out to be on the local network side.

## What to check first

ECHONET Lite notifications are normally sent as IPv4 multicast traffic to:

```text
224.0.23.0:3610
```

Before reporting a notification problem as an integration bug, it is useful to check whether these multicast packets actually reach the Home Assistant host.

I used **Advanced SSH & Web Terminal 24.1.5**:

https://github.com/hassio-addons/app-ssh

A useful command is:

```bash
tcpdump -ni end0 'dst host 224.0.23.0 and udp dst port 3610'
```

Replace `end0` if your Home Assistant system uses a different network interface.

For example, on a working Home Assistant system I could see packets such as:

```text
192.168.1.204.3610 > 224.0.23.0.3610
192.168.0.49.xxxx > 224.0.23.0.3610
192.168.0.75.xxxx > 224.0.23.0.3610
```

These came from multiple ECHONET Lite devices, including a smart meter, water heater, and air conditioner.

On the affected Home Assistant system, no packets to `224.0.23.0:3610` were received at all, even though normal unicast ECHONET Lite communication still worked.

## Also check multicast membership

These commands can help confirm that the Home Assistant host has joined the ECHONET Lite multicast group:

```bash
ip maddr show dev end0
```

You should normally see:

```text
inet 224.0.23.0
```

You can also check:

```bash
cat /proc/net/igmp
```

For `224.0.23.0`, Linux may show:

```text
001700E0
```

In my case, the affected Home Assistant host was correctly joined to `224.0.23.0`, but the multicast packets still did not reach the network interface.

This means that simply confirming multicast group membership is not enough. `tcpdump` is very useful because it shows whether the packets actually arrive at the host.

## What fixed it

I physically changed the LAN connections while testing. After reconnecting the Ethernet cables, multicast traffic began reaching both Home Assistant systems normally.

It is therefore possible that simply unplugging and reconnecting the LAN cable would have been enough to recover the multicast forwarding state.

The exact network component responsible was not identified, so I would not describe this as a confirmed bug in a particular switch, router, or mesh system. However, the behavior strongly suggested a temporary multicast / IGMP forwarding problem somewhere in the Layer 2 network.

## How to interpret the result

A simple troubleshooting rule is:

```text
No ECHONET Lite INF packets visible in tcpdump
    → Check the LAN, switches, mesh Wi-Fi, IGMP/multicast forwarding, etc.

ECHONET Lite INF packets are visible in tcpdump,
but Home Assistant does not update
    → The integration or pychonet becomes a much stronger suspect.
```

This distinction is important because polling can continue to work perfectly even when multicast notifications are completely blocked.

## Note about the SSH add-on

The commands above were tested with **Advanced SSH & Web Terminal 24.1.5**.

Older versions of this add-on did not include the `tcpdump` command, so users following these instructions with an older version may need to update the add-on first.

## Additional note

When checking Home Assistant debug logs, do not rely only on a line containing:

```text
Push notification
```

A normal polling response (`Get_Res`, ESV `0x72`) may also lead to internal notification-related processing.

To confirm that a real ECHONET Lite notification was received, look for:

```text
ESV: 115
```

which is ECHONET Lite `INF` (`0x73`).

## Related discussion

- A similar topic was raised earlier in [#215](https://github.com/scottyphillips/echonetlite_homeassistant/issues/215) (noted by @sayurin in the original issue).
- See also [Polling Behaviour](https://github.com/scottyphillips/echonetlite_homeassistant/blob/master/README.md#polling-behaviour) in the README for how the integration behaves when multicast is unreliable.