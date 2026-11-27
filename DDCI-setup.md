# DDCI setup guide (Enigma2 CAM loopback via SAT>IP)


## 0. Architecture

Single minisatip instance on the CAM box (10.0.0.5):

```text
┌─────────────────────────────────────────────────────────┐
│ CAM box, 10.0.0.5                                       │
│                                                         │
│  (1) adapters 0,1 (local DVB tuners, encrypted feed)    │
│                │                                        │
│                ▼                                        │
│  (2) minisatip -e 0,1,13 --enigma-ddci                  │
│    adapter 13 (enigma loopback) ◄──► /dev/ciN ◄──► CAM  │
│                │                                        │
│                ▼  SAT>IP over TCP (descrambled)         │
│  (3) /etc/vtuner.conf entries 0,1 (satip_client)        │
│                │                                        │
│                ▼                                        │
│  (4) enigma2 tunes the vtuner adapters                  │
└─────────────────────────────────────────────────────────┘
```

- **(1)** Adapters 0 and 1 are the box's local DVB tuners (§1–§2).
- **(2)** Adapter 13 is the enigma DVR loopback: encrypted feed in
  from the tuners, descrambled stream out through the CAM (§1).
- **(3)** vtuner entries 0 and 1 expose the local minisatip as
  `/dev/dvb` adapters (§3), which **(4)** enigma2 tunes like
  ordinary tuners (§4).

## 1. Local minisatip with DDCI

Example from the 10.0.0.5 test box:

```sh
minisatip -f -e 0,1,13 --enigma-ddci
```

Flag by flag:

| Flag | Meaning |
| ---- | ------- |
| `-f` | Foreground; required to read the adapter log (§2). |
| `-e 0,1,13` | **Enable only** adapters 0, 1 (local tuners) and 13 (loopback slot). |
| `--enigma-ddci` | Enable the enigma DVR loopback on any model. |

Build notes (ARM Vu+): `DVBCSA=OFF NETCVCLIENT=OFF`.

### How the adapters are used

- Slots **0 and 1** drive the local DVB tuners.
- The loopback claims the first **free enabled** slot
  (`ddci_pick_free_slot`) — here **13** — plus a free demux/dvr pair
  on `/dev/dvb/adapter0` that has **no** frontend. The log confirms it:
  `enigma loopback adapter %d on demux %d`.
- If no enabled slot is free the log says
  `no free enabled adapter slot for the enigma loopback, extend -e`.

## 2. Finding the `-e` numbers

Adapter numbering (`-e` help): **local adapters first, from 0, then
any `-s` SAT>IP adapters after them.** Local id N = `/dev/dvb/adapterN`
(physical tuners and vtuner adapters alike).

1. `ls /dev/dvb/` → local adapters; the physical tuners are usually
   the first ones (here `adapter0` and `adapter1`).
2. Enable those plus one spare slot for the loopback: `-e 0,1,13`.
   (Any free id works as the spare; the loopback takes the first
   free enabled slot.)
3. Start with `-f` and read the log: each adapter prints as it opens,
   and the `enigma loopback adapter …` line tells you which slot the
   loopback took. If the numbers shift (tuners appear/disappear),
   re-check the log — that is the ground truth, not this example.

## 3. Client: `/etc/vtuner.conf`

Tuners 0 and 1, both pointed at the instance from §1 (10.0.0.5):

```text
0=desc:minisatip,ipaddr:10.0.0.5,tcpdata:1,fe:1,tuner_type:DVB-S,uuid:61ee97d1-1265-6e83-84e5-192df4065f4e,vtuner_type:satip_client
1=desc:minisatip,ipaddr:10.0.0.5,tcpdata:1,fe:0,tuner_type:DVB-S,uuid:61ee97d1-1265-6e83-84e5-192df4065f4e,vtuner_type:satip_client
```

- `ipaddr:10.0.0.5` is the box itself; `fe:1` / `fe:0` select the
  server adapters, `tuner_type:DVB-S`.
- `tcpdata:1` = SAT>IP data over TCP.
- `fe:1` selects the second tuner on that instance (`fe:0` the
  first).

## 4. enigma2 setup

Each vtuner entry appears as a tuner in enigma2:

1. **Disable the first 2 adapters** (the physical tuners —
   minisatip owns them now, enigma2 must not grab them).
2. **Disable the CI/CAM** so enigma2 does not claim it; the
   loopback feeds it through minisatip instead.
3. **Configure the SAT>IP (vtuner) tuners** with the correct
   satellite or cable network (diseqc/sat position, like any
   tuner), then run a service scan on them.

## 5. Troubleshooting

- `no free enabled adapter slot … extend -e` → add another id to `-e`.
- `could not open /dev/dvb/adapter0/dvrN` → no free demux/dvr pair;
  stop whatever holds the loopback pair (enigma2 live tuner, a
  second minisatip) and retry.
- Tune fails / ghost streams → make sure enigma2 on the CAM box is
  idle or stopped; SAT>IP and enigma2 arbitrate the same tuners.
