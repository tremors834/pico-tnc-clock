# pico-tnc-clock

Sets the clock (`DAYTIME`) on a [Pico TNC](https://github.com/pfiliberti/pico_tnc)
(Pocket Pico) by itself after each restart, using a Linux computer's clock.

## What it does

`pico-clock` is a small Python script that runs as a service on a Linux computer
(a mini PC, Raspberry Pi and so on) that is connected to the TNC's serial console.
It watches the console and types `daytime yymmddhhmm`:

- **after every restart:** the TNC's sign-on ends with a `Checksum $xx` line.
  This happens at power-up, after `RESTART` and after flashing new firmware. The
  script counts those lines in the whole tmux scrollback, so it notices a new
  one even if you started typing right after the restart. At the next bare `cmd:`
  prompt it waits for the start of the next minute, because DAYTIME has no
  seconds, then types the time and then `daytime` so you can see it;
- **when the restart had to be skipped:** if the console is busy, or someone
  types during the minute it waits, it doesn't type over them. It tries again
  once the console has sat at a bare `cmd:` for 10 seconds, every 2 minutes
  until it works;
- **when you see `?clock not set`:** if the newest `day`/`daytime` answer on
  screen is `?clock not set` and the console has sat at a bare `cmd:` for 5
  seconds, it sets the clock the same way. (This covers a sign-on that scrolled
  off before the script started, for example.)
- **once a night:** between 3 and 5 AM, if the console has been idle at `cmd:`
  for 2 minutes, it types `daytime` to check. It sets the clock again if it shows
  `?clock not set` or is more than 2 minutes off. This catches a restart that
  happened while the Linux computer was off.

Example console after a `RESTART`:

```
Checksum $29
cmd:daytime 2611201858
cmd:daytime
11/20/26  18:58:02
cmd:
```

## Why

The Pico TNC emulates a classic Z80 TNC-2. The original TNC-2 kept its clock
running on a backup battery. The Raspberry Pi Pico has no battery-backed clock,
so the firmware starts with a dummy time. After every power-up or `RESTART`,
`daytime` answers `?clock not set` until someone types the date and time again.

Without the clock:

- MHEARD, CONSTAMP and MSTAMP show no times;
- mailbox (PBBS) messages are dated `00/00`.

A station that runs all the time as a digipeater or mailbox gets restarted now
and then. This puts the time back without anyone having to remember.

## Safety

The script **only types when the last console line is exactly `cmd:`**.

In converse or transparent mode, or while you are connected, anything typed on the
console goes out over the air. In those modes there is no bare `cmd:` prompt, so it
waits. It checks again just before typing, never sends Ctrl-C, and never changes
any other setting.

## How to set it up

You need:

- a Linux computer with `python3`, `tmux` and `picocom`;
- a serial connection to the TNC console, such as a USB-to-TTL cable on the
  Pocket Pico's TTL jack, or the Pico's USB port;
- the computer's clock kept right by NTP, which is the default on most systems.

The script reads the console through a tmux session that holds the serial port.
If you already reach your TNC that way, skip step 2 and set `PICO_SESSION` to
your session's name.

1. Install the tools and give your user access to serial ports. Log out and back in
   after the `usermod` command.

   ```
   sudo apt install python3 tmux picocom
   sudo usermod -aG dialout $USER
   ```

2. Console service: in `pico-console.service`, put your cable's path from
   `ls /dev/serial/by-id/` and your TNC's serial speed. Then:

   ```
   mkdir -p ~/.config/systemd/user
   cp pico-console.service ~/.config/systemd/user/
   systemctl --user enable --now pico-console
   ```

   Look at the console with `tmux attach -t pico`, and leave it with Ctrl-B then D.
   Don't type `exit`: it would go to the TNC.

3. Clock service:

   ```
   mkdir -p ~/.local/bin
   cp pico-clock ~/.local/bin/ && chmod +x ~/.local/bin/pico-clock
   cp pico-clock.service ~/.config/systemd/user/
   systemctl --user daemon-reload
   systemctl --user enable --now pico-clock
   ```

4. Make both services start at boot without a login:

   ```
   sudo loginctl enable-linger $USER
   ```

5. Test it. At the console's `cmd:` prompt, type `RESTART`. Within a minute you
   should see the `daytime` lines above. `RESTART` takes the TNC off the air for a
   few seconds.

## Settings

Uncomment the `Environment=` lines in `pico-clock.service` to change them. Then
run `systemctl --user daemon-reload` and `systemctl --user restart pico-clock`.

| Setting | Default | What it does |
|---|---|---|
| `PICO_SESSION` | `pico` | name of the tmux session holding the TNC console |
| `PICO_TZ` | computer's local time | time zone to set on the TNC, e.g. `UTC`. The 3-5 AM nightly check uses this zone too. |
| `PICO_NIGHTLY` | `1` | `0` turns the nightly check off |

## Good to know

- **Log:** `journalctl --user -u pico-clock` shows every check and every time it set the clock.
- **Turn it off:** `systemctl --user disable --now pico-clock`.
- **Date format:** the nightly check reads both settings of `DAYUSA`: `mm/dd/yy` when ON, `dd-mm-yy` when OFF.
- **Only one program can hold a serial port.** Other programs should attach to the
  tmux session instead of opening the port themselves.
- **Keep the console off the internet.** Never bridge it to a network port (ser2net,
  telnet): anyone who connected could key your transmitter. Use SSH, or a VPN such
  as Tailscale, to reach the console from away.
- **The nightly check makes one attempt per night.** If the console is busy until
  5 AM, it waits for the next night or the next restart.

Tested on a Pocket Pico running Pico TNC 0.84, on Debian 13.

73, Gene N7WDZ
