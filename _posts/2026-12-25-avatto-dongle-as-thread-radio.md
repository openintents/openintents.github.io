---
title: "Turn the AVATTO Zigbee Dongle into a Thread Radio"
subheadline: "Smart home"
teaser: "The AVATTO GW70-MQTT is sold as a Zigbee stick, but its chip can speak Thread as well. Here is how to flash it and use it with Home Assistant on umbrelOS."
categories: Projects
image:
  title: avatto-thread-dongle.png
  thumb: avatto-thread-dongle-thumb.png
style: "article table { width: 100%; } article .highlight pre, article .highlight code { background: #3E3E3E; color: #fff; } article .highlight pre { padding: 15px; } article .highlight code { border: 0; padding: 0; }"
---
Inside the small USB stick is a Texas Instruments CC2652P radio. It comes with Zigbee firmware. With different firmware it works with **Thread**, the network that many new Matter devices use.

## Zigbee or Thread?

The dongle can only do one of them at a time. The IKEA GRILLPLATS plug shows the difference:

| | Zigbee | Thread |
|---|---|---|
| **Dongle** | Works as it is | Needs new firmware |
| **Home Assistant** | ZHA or Zigbee2MQTT | Border router and Matter |
| **Plug: on and off** | Yes, [unofficially][z2m] | Yes |
| **Plug: energy readings** | No | Yes |

{% include alert info='<strong>Zigbee is enough for you?</strong> Then plug the dongle in, add it to Home Assistant and skip the rest.' %}

## 1. Flash the Thread firmware

AVATTO's web flasher could not start the bootloader on our stick. The buttons inside the case can.

1. Download the [Thread firmware][firmware] and install [uv][uv].
2. Unplug the dongle, open the case and find the buttons **K1** and **RST**.
3. Plug it back in. Hold **K1**, tap **RST**, then release K1.
4. Run this command in the folder with the firmware:

```
uvx --with intelhex --from git+https://github.com/JelmerT/cc2538-bsl \
  cc2538-bsl -p /dev/ttyUSB0 -e -w -v \
  CC1352P2_CC2652P_launchpad_ot_rcp_2026_1_1.hex
```

The dongle is ready when you see `Verified`. If the command can't connect, repeat step 3. Then close the case and screw the antenna back on.

{% include alert warning='Flashing replaces the Zigbee firmware, and opening the case may void the warranty.' %}

## 2. Set up umbrelOS

Plug the dongle into your Umbrel and install two apps: [OpenThread Border Router][otbr-app] and [Matter Server][matter-app]. Open the border router app and enter these settings:

| Setting | Value |
|---|---|
| **Radio** | Silicon Labs CP2102 |
| **Baud rate** | 460800 |
| **Hardware flow control** | Off |
| **Auto-flash RCP firmware** | No |

Your phone reaches Thread devices through the Umbrel, so the Umbrel has to forward IPv6 traffic. Ours did not. Open the umbrelOS terminal in the advanced settings and run this once:

```
H=/home/umbrel/umbrel/custom-hooks/pre-start
if sudo test -e "$H"; then echo "Hook already exists"; else
sudo mkdir -p "$(dirname "$H")"
sudo tee "$H" >/dev/null <<'EOF'
#!/bin/sh
# Let the OpenThread Border Router pass IPv6 traffic to Thread devices
N=/proc/sys/net/ipv6/conf
IF=$(ip route show default | awk '{print $5; exit}')
[ "$(cat "$N/$IF/accept_ra")" = 1 ] && echo 2 > "$N/$IF/accept_ra"
echo 1 > "$N/all/forwarding"
EOF
sudo chmod 755 "$H" && sudo "$H"
fi
cat /proc/sys/net/ipv6/conf/all/forwarding
```

The last line should be `1`. The script also runs after every restart, which needs umbrelOS 1.7.3 or newer. If you already have a startup hook, add the four lines from `N=` to `echo 1` to it instead.

## 3. Connect Home Assistant

1. Add the [OpenThread Border Router][ha-otbr] integration with the REST address shown in the Umbrel app.
2. Add the [Matter][ha-matter] integration.
3. In the [Thread][ha-thread] settings, make the new network your preferred network.

## 4. Add a device

1. Share the Thread network with your phone. In the Home Assistant app on Android, go to **Settings → Companion app → Troubleshooting** and select **Sync Thread credentials**.
2. Reset the GRILLPLATS plug: hold its button for about 10 seconds until the LED flashes red and stops.
3. Turn on Bluetooth, choose **Add device** in the app and scan the Matter code.

Switch the plug on, and its page in Home Assistant shows the power it measures.

## Good to know

- **No access to `/dev/ttyUSB0`?** Add your user to the `dialout` group and log in again.
- **"Your device requires a Thread border router"?** Your phone does not know the network yet. Sync the Thread credentials again.
- **Stuck at "Checking connectivity to Thread network"?** Check that the forwarding value is `1` and that IPv6 is turned on in your router.
- **Weak signal?** Use a USB extension cable to move the dongle away from the computer.
- **Keep your network private.** The REST address has no password, so anyone on your local network can read the Thread credentials.
- **Back to Zigbee?** Repeat the first part with the [Zigbee firmware][zigbee-firmware].

Thanks to [Koenkk][koenkk] for the Thread firmware and to [Jelmer Tiete][bsl] for the flash tool.

[z2m]: https://www.zigbee2mqtt.io/devices/E2435_E2491.html
[firmware]: https://raw.githubusercontent.com/AVATTO-smart/AVATTO_GW_firmware/main/ti/ot_rcp/CC1352P2_CC2652P_launchpad_ot_rcp_2026_1_1.hex
[zigbee-firmware]: https://github.com/AVATTO-smart/AVATTO_GW_firmware/tree/main/ti/coordinator
[uv]: https://docs.astral.sh/uv/
[otbr-app]: https://apps.umbrel.com/app/openthread-border-router
[matter-app]: https://apps.umbrel.com/app/matter-server
[ha-otbr]: https://www.home-assistant.io/integrations/otbr/
[ha-matter]: https://www.home-assistant.io/integrations/matter/
[ha-thread]: https://www.home-assistant.io/integrations/thread/
[koenkk]: https://github.com/Koenkk/OpenThread-TexasInstruments-firmware
[bsl]: https://github.com/JelmerT/cc2538-bsl
