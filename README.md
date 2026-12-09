# IC-706MKIIG CAT setup for VarAC

Frequency control for an Icom IC-706MKIIG from VarAC, plus the PTT wiring this radio actually needs.

VarAC can read and set the frequency over CI-V. The IC-706MKIIG command list has no transmit command, so this radio does not appear under VarAC’s CAT PTT list. Frequency and PTT are configured separately.

## Radio menu

Turn the radio off. Hold **LOCK** and press **POWER** to enter initial set mode. Step with **MENU**, change the value with the main dial, then power off and back on so the settings take effect.

| Item | Name | Set to |
| --- | --- | --- |
| 34 | CI-V ADDRES | `58H` |
| 35 | CI-V BAUD | `19200` |
| 36 | CI-V TRN | `OFF` |
| 37 | CI-V 731 | `OFF` |
| 29 | 9600 MODE | `1200` |

`58H` is the IC-706MKIIG address. The original IC-706 is `48H` and the IC-706MKII is `4EH`. A mismatched address means the radio ignores every command.

`Auto` baud often fails to lock to a USB adapter, so set both the radio and the software to `19200`.

Transceive (`CI-V TRN`) sends unsolicited frequency bursts that collide with VarAC polls. Leave it off.

`CI-V 731` must stay off so frequency data stays 5 bytes. On is only for linking to an IC-735.

`9600 MODE` at `1200` keeps the DATA jack on the SSB audio path that VARA HF uses.

Also turn speech compression and VOX off, select **USB** (this radio has no USB-D mode), and run about 20–30 W.

## REMOTE jack

The **REMOTE** jack is the CI-V port used for VarAC CAT. It is on the rear panel and is a **2-conductor 3.5 mm (1/8 in.)** jack.

| Contact | Signal |
| --- | --- |
| Tip | CI-V data |
| Sleeve | Ground |

The data line is a single-wire, open-collector bus. The radio pulls it up to about +5 V, and a connected device pulls it low to send. Idle is high. Levels are TTL, so the cable must be an Icom CI-V interface: a CT-17, a USB CI-V cable, or the CI-V lead on a Digirig.

Up to four CI-V radios can share that one wire through a CT-17. Each radio needs its own address. The MKIIG default is **58H**, and the computer’s address is **E0**.

Frames look like this:

```
FE FE 58 E0 <command> <data> FD
```

VarAC does not use a 13-pin DIN cable for CAT. The **13-pin DIN** is the **ACC** socket, a different rear-panel jack. It carries PTT, transmit audio, receive audio, ALC, and tuner signals. It does not carry CI-V. The 6-pin **DATA** jack can carry audio and PTT the same way. Frequency control stays on **REMOTE**.

## How to configure VarAC for CAT control

VarAC controls the IC-706MKIIG frequency over CI-V. PTT is a separate setting, because this radio has no CI-V transmit command and will not appear in the CAT PTT list.

Close WSJT-X, flrig, and any other program that might have the COM port open. In **VARA HF → Settings**, leave CAT off. VarAC is the program that should own the port.

1. Open **Settings → RIG control and VARA Configurations**.
2. Under **CAT Configuration**, choose **COM Port** and set:
   - **Port:** the CI-V adapter’s COM port
   - **Baud rate:** 19200
   - **Parity:** None
   - **Data bits:** 8
   - **Stop bits:** 1
   - **DTR:** L
   - **RTS:** L
3. Under **Frequency Control**, choose **CAT** and select **IC-706MKIIG**.
4. Set **Mode** to **USB**. This radio has no USB-D mode.
5. Leave **Offset Hz** at **0**.
6. Turn on **Read Freq. Every sec** if you want the VarAC frequency to follow the dial.
7. Click **TEST**. The radio’s frequency should change. The CAT test error log on that same window should stay empty.
8. Click **SAVE AND EXIT**.

If **IC-706MKIIG** is missing from the rig list, download the current CAT command file from [varac-hamradio.com/rig-control-file](https://www.varac-hamradio.com/rig-control-file) and place it in the VarAC install folder, then restart VarAC. The working entry’s commands start with `FEFE58E0`. An entry for the original IC-706 or the MKII uses address `48` or `4E`, and the MKIIG will ignore it.

If the frequency test does nothing, the usual causes are CAT still enabled inside VARA, the plug in a jack other than **REMOTE**, or the rig entry sending an address other than `58`.

OmniRig 1.x can supply frequency control instead of VarAC’s built-in CAT. VarAC does not support OmniRig 2. Use rig **IC-706MKIIG**, address **58**, 19200 8N1, and set OmniRig’s timeout to 100 ms.

## PTT

Frequency control and PTT are separate dropdowns on the same screen.

### Digirig, or any interface that keys with RTS

- **PTT Configuration:** **DTR/RTS**
- Same COM port as CI-V
- **Type:** **RTS**
- Hardware flow control off

Use **Test PTT ON** / **Test PTT OFF**. RTS stays low while receiving and is asserted only during transmit. If the radio goes into transmit as soon as VarAC opens and stays there, the idle level is backwards.

### SignaLink, or another interface that keys from audio

The interface keys from audio, so the PTT test will not key the radio. The frequency **TEST** is the CAT check. Set the SignaLink delay just high enough that the start of each transmission is not clipped.

### Which pin gets grounded

On the 13-pin ACC socket:

- Pin 3 **HSEND** keys HF and 6 m
- Pin 7 **VSEND** keys 2 m and 70 cm, with menu 30 **VSEND SEL** at its default

An HF-only cable will set the frequency on 2 m and then never transmit. Set **VSEND SEL** to **oFF** to make pin 3 key every band, or key pin 7 on VHF/UHF.

The 6-pin **DATA** jack is the cleaner audio connection:

| Pin | Signal |
| --- | --- |
| 1 | Audio in |
| 2 | Ground |
| 3 | PTT |
| 5 | Receive audio |

Grounding pin 3 transmits and takes the microphone out of the circuit. The REMOTE plug still has to be connected for CAT.
