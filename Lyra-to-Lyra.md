# Lyra to Lyra

**v0.25.25.** One Lyra on the shack PC runs the radio. A second copy of the same Lyra, on the computer you are sitting at, operates that radio over Tailscale. The away computer does not open a local radio. This build is on top of the v0.25.24 Sheliak release.

Installer: **[v0.25.25](https://github.com/N8SDR1/Lyra-SDR-cpp/releases/tag/v0.25.25)**. Install that build on **both** PCs. If this beta misbehaves, reinstall the GitHub **[v0.25.22](https://github.com/N8SDR1/Lyra-SDR-cpp/releases/tag/v0.25.22)** installer. Your settings stay. That build has no Lyra to Lyra. **v0.25.24 Sheliak** remains the previous public build.

This page is the operator steps for the beta. The browser page (Lyra Remote) is a different path and is not this link.

## The two computers

Both machines run the same Lyra binary.

- **Host** is the shack PC. The rig is connected there, and Lyra on that PC stays running on the radio. HPSDR stays on the shack network. The shack panel stays live. Host unkey, TX inhibit, and TX timeout still win. The host can **Drop desk**.
- **Desk** is the away PC (the laptop). It does not open a local radio. While it is attached, the header reads **Host rig**, the Tailscale name, and the rig label. Local **Start** is hidden. **Rig → Remote** is the checked radio. A connect attempt says *This desk uses the shack radio.* Detach before you start a radio on that computer.

## Tailscale

Use Tailscale personal on both machines, signed into the **same account**.

1. Create the account and install Tailscale from [tailscale.com/download](https://tailscale.com/download). The account step is also at [login.tailscale.com/start](https://login.tailscale.com/start).
2. Sign both computers in with the same personal account (a personal email such as Gmail). An address on your own domain starts an Enterprise trial.
3. Leave Tailscale running. Both machines should show in the Tailscale machines list. Lyra does not change the Tailscale Windows service.

On the shack, the read-only name on **Settings → Remote** is the MagicDNS name. Use **Copy**, then paste that name on the laptop.

Lyra listens only on that computer's Tailscale IPv4 address (the 100.64.0.0/10 range). A public IP is refused. A blank name is refused. A name that is not on the Tailscale mesh is refused. Leave Tailscale Funnel off. Do not port-forward. Do not publish a public IP.

One desk at a time. A second laptop is told the shack is busy.

Windows may ask to allow Lyra on private networks the first time, and again for the audio and spectrum ports. Allow private. Do not forward those ports. The three connections, all on the Tailscale address, are control **40111**, receiver and microphone audio **40112**, and spectrum **40113**.

## Where to click

Open **Settings → Remote**, group **Lyra to Lyra**. **Rig → Remote…** opens that page.

**On the shack**

- The read-only Tailscale name, **Copy**, **Allow desk**, and **Drop desk**.
- Turn **Allow desk** on after you copy the name. Until then, Lyra is waiting with the name ready to copy.
- **Drop desk** ends the laptop's session.
- **Start voice** stays grey on the shack. Voice is started from the laptop.

**On the laptop**

- Paste the shack name into the box whose placeholder is *Paste the shack Tailscale name*, then **Attach to host**.
- **Detach** is the way off. The name in the box is the shack's name.
- After attach, type the password in the box whose placeholder is **Remote password**, on the same row as **Start voice** and **End voice**.
- **Start voice** stays grey until the laptop is attached.

## Password

The phrase is the one you save on the **host**: **Settings → Remote → Password**, then **Password**, **Confirm**, and **Save password**. Lyra stores a one-way hash on that computer. The phrase itself is not kept.

That same phrase is the password for local TCI and for Lyra to Lyra.

On the laptop, type it only after **Attach to host**. The box is not saved. Lyra clears it when you press **Start voice**. The phrase is not kept on the laptop, and it is not sent on the wire.

You prove it again on every new connection, before transmit. Each **Start voice** gets a new challenge. The host keeps the grant in memory for that connection only. It does not hand the laptop a token you can copy or reuse. One desk holds the grant. **End voice**, **Detach**, **Drop desk**, or a dropped link ends it. The next connection asks for the password again before transmit.

Five wrong proofs from that desk lock voice for 15 minutes. Listening stays up.

## Address lists

**Accept only these** and **Refuse these**, on the same Remote tab, are for **TCI clients**. They are still in testing. They apply when a TCI program connects to the TCI server.

Lyra to Lyra ignores those lists. The desk is limited by Tailscale (the Tailscale address only, no public bind) plus one desk at a time.

## The path

Lyra does not run a speed test. For this test, plan on at least **50 Mbps at each end**, preferably more. A phone, a tether, or a slow link is outside the test.

The picture and the receiver audio travel from the shack to the laptop, so the shack's upload and the laptop's download are the direction that carries them.

**Under 25 Mbps** is not a supported path.

What turns the key off is the round trip, from the latest ping:

- While the host is in **CW, CWU, or CWL**, **Start voice**, the key, **MOX**, **Tune**, and **2-tone** stay off at **150 ms** or more.
- Outside CW, voice, **MOX**, **Tune**, and **2-tone** stay off at **200 ms** or more. Voice is not left on until 200 ms while the radio is in CW.
- Listening stays up past those gates.
- A silent link unkeys at about **300 ms**. If the control link stays quiet past about 350 ms, the session drops. The status line says *The link went quiet.*
- *The path is too slow to transmit.* means a ping crossed the gate above.

On the desk, the number on the status line is the worst ping, held about 3 seconds. The chips beside it use the latest ping:

- **RX** stays lit while the desk is attached and a ping has arrived.
- **CW** lights when the latest ping is under 150 ms.
- **Voice** lights when the latest ping is under 200 ms. A lit Voice lamp does not allow transmit while the host is in CW and the ping is 150 ms or more.
- Dim means out of range.

On attach, the host sends its current radio state and the laptop follows it. **Frequency, band, antenna, and drive stay the shack's** at connect. After that, band, frequency, mode, filter, RIT, Split, AGC, NR, squelch, drive, NB, BIN, ANF, NNR, LMS, APF, TX bandwidth, antenna, and SUB on the laptop follow onto the host. **BIN** affects the shack speakers only.

Receiver audio is a mono tap taken before the shack volume and before binaural, so the shack **Vol** and **MUTE** leave the laptop level alone. The laptop's own volume sets the laptop level. When the host has **SUB** on, the second receiver is its own mono tap, and the laptop mixes it with **Vol RX2**.

The spectrum is the host picture, full span. The laptop zooms on its own screen. The away desk picture stays at about **60 Hz** so the connection can carry the receiver audio, the microphone, keying, and the controls. A faster panadapter on that link is not used.

When the host has **SUB** on and that radio has its own second receiver, the host sends that picture on the same ~60 Hz tick as the main picture, and it sends the second receiver's audio. The main picture stays at 60 Hz. When SUB is off, no second picture is sent. A single-converter SUB still sends the second receiver's audio and does not send a second picture.

While attached, the desk follows the host mode. The key stays off unless the host is in CW. The host sends its CW pitch. The desk applies that pitch to the VFO, the marker, and the passband, so both show the same carrier.

A straight key, the serial key line, CW chip **Send**, and the CW macros tell the host to key. **Start voice** is required first. Without it the desk says *Start voice before the key.*

On a Protocol 2 Brick, **Send** holds transmit for the whole message and puts a carrier on the air for each element. Power is the **Drive** slider. The **Tune** button stays off.

The decoder prints from the host audio the laptop is already playing. Focus on the second receiver and it reads that receiver.

The away desk picture stays at about **60 Hz** so the connection can carry the receiver audio, the microphone, keying, and the controls. A faster panadapter on that link is not used.

## Laptop microphone

Choose the laptop microphone on **Settings → Remote → Laptop microphone**: **Windows default**, or a named input.

While this computer is attached as the desk, the TX panel **Mic** slider is the laptop microphone level. A fresh desk starts at **+18 dB**. That slider is the laptop mic, separate from the host-rack mic gain. 0 dB leaves that laptop input unchanged. The range is −90 to +40 dB.

Microphone audio goes to the host and passes through the host TX rack (EQ, leveler, speech, combinator, plate).

## PureSignal

From the desk, **PureSignal ON** and **2-tone** ask the host. **Start voice** before **2-tone**. The shack runs the math. The laptop **PureSignal** and **Amp View** panels show the correction the shack calculated.

Voice-cal noise (the **Voice** button on the PureSignal dock) and the coupler attestation stay on the shack. Attestation is **Settings → TX** (*I have the PureSignal hardware coupler*). The desk cannot turn that noise on, and it cannot check the attestation box.

## Desk profile

**Save desk profile** and **Recall on host** sit on **Settings → Remote**. They work while you are attached as the desk.

**Save desk profile** keeps the laptop's filters, transmit rack, receiver settings, and Mic slider on the laptop. **Recall on host** applies that set on the shack for this session (filters, rack, AGC, NR, NNR, NB, ANF, LMS, APF, squelch, RIT on or off, and CW pitch). The Mic slider is applied on the laptop. The shack's saved profile store is left as it was.

**End voice**, **Detach**, or **Drop desk** puts the shack's own filters, rack, and those receiver settings back.

## Digital apps on the desk

JTDX, MSHV, and Open SSTV on the laptop connect to TCI on **this** computer: `127.0.0.1` port `40001` (Lyra's TCI port; 40001 is the default). While the desk is attached, that listener stays on this computer only. It is not opened on Tailscale or on every interface.

Receiver audio flows to the app while the desk is attached. Press **Start voice** before the app transmits. The host keys the radio. The TX panel **Mic** slider is not applied to that app's audio. MSHV left running holds RF.

WSJT-X is not this path. A virtual audio cable is not required. Leave Tailscale Funnel off, and do not forward the port.

## If the beta misbehaves

Reinstall **[Lyra v0.25.22](https://github.com/N8SDR1/Lyra-SDR-cpp/releases/tag/v0.25.22)** from GitHub on the computers that are misbehaving. Settings stay. That build has no Lyra to Lyra. **v0.25.24 Sheliak** remains the previous public build.
