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

## Cable

CAT plugs into the rear **REMOTE** jack. That jack is CI-V and needs an Icom CI-V interface: a CT-17, a USB CI-V cable, or the CI-V side of a Digirig. A Kenwood or Yaesu CAT cable on that jack will not get an answer.

## VarAC frequency control

Open **Settings → RIG control and VARA Configurations**.

- Frequency control: **CAT**
- Rig: **IC-706MKIIG**
- Port: the CI-V adapter’s COM port
- **19200**, parity **None**, **8** data bits, **1** stop bit
- DTR **Low**, RTS **Low**

Click **TEST**. The dial should move.

If it does not:

- Another program already has the port, usually VARA’s own CAT. Leave CAT disabled inside VARA HF. VarAC is the only program that should open that COM port.
- The rig entry in `VarAC_Cat_command.ini` is a plain IC-706 or MKII. Those entries send address `48` or `4E`. Use the entry whose commands start with `FEFE58E0`. Current command files are at [varac-hamradio.com/rig-control-file](https://www.varac-hamradio.com/rig-control-file). Put the file in the VarAC folder.
- The plug is in the DATA, ACC, or mic jack instead of REMOTE.

OmniRig 1.x can supply frequency control instead of VarAC’s built-in CAT. VarAC does not support OmniRig 2. Use rig **IC-706MKIIG**, address **58**, 19200 8N1, and set OmniRig’s timeout to 100 ms.

## PTT

### Digirig, or any interface that keys with RTS

- PTT configuration: **DTR/RTS**
- Same COM port as CI-V
- Type: **RTS**
- Hardware flow control off

RTS Low at idle is receive. RTS is asserted only while transmitting. If the radio goes into transmit as soon as VarAC opens and stays there, the idle level is backwards.

### SignaLink, or another interface that keys from audio

CAT is only the separate CI-V cable. The SignaLink keys the radio when VARA sends audio. Set the SignaLink delay just high enough that the start of each transmission is not clipped. VarAC’s PTT test will not key this interface, because that test sends no audio. The frequency test is the CAT test.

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
