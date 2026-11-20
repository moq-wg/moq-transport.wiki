Capturing anecdotal reports of interop achieved during hackathons, etc.

## 2026-11 IETF 127 (San Francisco)

### moxygen

~~~
  aiomoqt (relay) (MarzResearch):
    22/quic         : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76
    22/webtransport : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76

  imquic (Meetecho):
    22/quic         : ❌ ❌ ❌ ❌ ❌ ❌ ✅ ❌ ❌ ❌   31/76
    22/webtransport : couldn't connect, TBD

  moq (moq-dev) (Luke Curley):
    22/quic         : ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌    2/76
    22/webtransport : ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌    4/76

  moq-ng (Cloudflare, experimental) (Cloudflare):
    22/quic         : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76
    22/webtransport : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76

  moqt-nokiaresearch (Nokia):
    22/quic         : ✅ ✅ ✅ ✅ ❌ ✅ ✅ ✅ ❌ ❌   70/76
    22/webtransport : ✅ ✅ ✅ ✅ ❌ ✅ ✅ ✅ ❌ ❌   70/76

  moqtail (OzU):
    22/quic         : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76
    22/webtransport : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76

  moqx (OpenMOQ):
    22/quic         : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76
    22/webtransport : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76

  moxygen (Meta):
    22/quic         : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76
    22/webtransport : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅   76/76

  Oracle Relay (Oracle):  -- couldn't connect TBD

  quiche-moq (Google):
    22/webtransport : ❌ ❌ ❌ ✅ ❌ ❌ ✅ ❌ ❌ ❌   42/76

  red5-moq-relay (Red5):
    22/quic         : ✅ ✅ ✅ ✅ ✅ ✅ ❌ ✅ ✅ ✅   75/76
    22/webtransport : ✅ ✅ ✅ ✅ ✅ ✅ ❌ ✅ ✅ ✅   75/76

  stitcher-moq (moq-dev deployment) (Paramount):
    22/quic         : ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌    4/76
    22/webtransport : ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌    4/76
~~~


## 2026-10 Seattle Interim

Main interop target: Draft 22 (Also Draft 18)

### aiomoqt (Giovanni Marzot)

**Open test relay** (interop fixture: no auth, no cache), drafts 22/21/20/18/16/14:

`moqt://moqarena.marzresearch.net:4443`
`https://moqarena.marzresearch.net:4443`

d22 moq-test score: see moqarena above (43/76, QUIC). Not yet at d20+: FETCH, joining FETCH, PUBLISH through the relay.

**moq-test, d18** (self-run in our CI; openmoq/moxygen moq-test v0.3.5, aiomoqt relay as SUT): 76/76 QUIC, 76/76 WebTransport.

**Nokia interop page**: clean d18 runs — https://moqt.nokiaresearch.com:8080/static/interops/interop.html

**aiomoqt client → relays** (moq-interop-runner client, 8 cases: setup-only, announce-only,
publish-namespace-done, subscribe-error, rendezvous-timeout, announce-subscribe,
subscribe-before-announce, data-subgroup-basic):

| Draft | Relay | QUIC | WT | Cases not passed |
|---|---|---|---|---|
| 22 | moxygen (fb.mvfst.net:9448) | 8/8 | 8/8 | |
| 22 | Nokia (moqt.nokiaresearch.com:8443) | 8/8 | 8/8 | |
| 22 | moqtail (relay.moqtail.dev:8244) | 8/8 | 8/8 | |
| 22 | imquic (lminiero.it:9000) | 8/8 | 8/8 | |
| 22 | moq-dev (cdn.moq.dev/anon) | 7/8 | 7/8 | rendezvous-timeout |
| 22 | stitcher-moq | 6/8 | 6/8 | rendezvous-timeout, data-subgroup-basic |
| 18 | moq-rs (draft-18-interop.cloudflare) | 8/8 | 8/8 | |
| 18 | Nokia (moqt.nokiaresearch.com:4443) | 8/8 | – | |
| 18 | moxygen, moqlivemock (runner docker) | 8/8 | | |
| 18 | moqtail (relay.moqtail.dev) | 7/8 | 7/8 | rendezvous-timeout |
| 18 | moqx (moqx-main) | 7/8 | 7/8 | data-subgroup-basic |
| 18 | xquic-draft-18 (runner docker) | 6/8 | | rendezvous-timeout, data-subgroup-basic |
| 18 | libquicr (us-west-2) | 5/8 | 5/8 | subscribe-error, rendezvous-timeout, data-subgroup-basic |

<img width="1287" height="1741" alt="image" src="https://github.com/user-attachments/assets/44984d28-0e61-42e6-88c1-f252992c310d" />


### moxygen

Enhanced moxygen conformance runs against multiple implementations.

~~~
Sections:
  1. Basic Forwarding Preferences
  2. Object and Group Counts
  3. Object Sizes
  4. Group and Object Increments
  5. End of Group Markers
  6. Extensions
  7. Complex Scenarios
  8. PUBLISH
  9. FETCH Ranges
  10. Joining/fill FETCH

Legend: ✅ all tests passed   ❌ one or more failed   ⬜ not reached

moqt-nokiaresearch (draft-22) (Nokia):
  22/quic        : ❌ ❌ ✅ ✅ ❌ ❌ ❌ ✅ ❌ ❌    62/76

moqtail (OzU):
  22/quic        : ❌ ❌ ❌ ✅ ❌ ❌ ❌ ✅ ❌ ❌    56/76
  22/webtransport: ❌ ❌ ❌ ✅ ❌ ❌ ✅ ✅ ❌ ✅    58/76

moxygen (Meta):
  22/quic        : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌ ❌    67/76
  22/webtransport: ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌ ❌    67/76

stitcher-moq (moq-dev deployment) (Paramount):
  22/quic        : ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌     1/76
  22/webtransport: ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌     2/76

moqarena (MarzResearch):
  22/quic: ❌ ❌ ❌ ✅ ❌ ❌ ✅ ❌ ❌ ❌    43/76

~~~

Draft-18 runs

~~~
imquic (Meetecho):
  18/quic        : ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌    29/76
  18/webtransport: ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌        -  [no subscribe; 2 probes in 14s]

moq (moq-dev) (Luke Curley):
  18/quic        : ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌     4/76
  18/webtransport: ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌     4/76

moq-rs (draft-18) (Cloudflare):
  18/quic        : ❌ ❌ ❌ ❌ ❌ ✅ ❌ ❌ ❌ ❌    52/76
  18/webtransport: ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌    75/76

moqt-nokiaresearch (Nokia):
  18/quic        : ❌ ❌ ❌ ❌ ❌ ❌ ❌ ✅ ❌ ❌    22/76
  18/webtransport: ❌ ❌ ❌ ❌ ❌ ❌ ❌ ✅ ❌ ❌    21/76

moqtail-draft-18 (OzU):
  18/quic        : ❌ ❌ ❌ ✅ ❌ ❌ ✅ ✅ ❌ ❌    50/76
  18/webtransport: ❌ ❌ ❌ ✅ ❌ ❌ ✅ ✅ ❌ ❌    51/76

moqx (OpenMOQ):
  18/quic        : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌    75/76
  18/webtransport: ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌    75/76

moxygen (Meta):
  18/quic        : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌ ❌    66/76
  18/webtransport: ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌ ❌    68/76

quiche-moq (Google): SKIP_FETCH=1
  18/webtransport: ✅ ✅ ❌ ✅ ✅ ✅ ✅ ❌ ⬜ ⬜    41/50

stitcher-moq (moq-dev deployment) (Paramount):
  18/quic        : ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌     3/76
  18/webtransport: ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌ ❌     3/76
~~~

laps/libquicr draft-18 didn't preserve publisher priority, which is a prerequisite for the test run, so we don't have complete results there yet.

oracle draft-16 also couldn't initiate the run due to a PUBLISH_NAMESPACE error.

Also ran the Nokia interop tests (draft 18 only?) vs moxygen relay and passed 19 of 21.

### Cisco MoQ Interop Results

moq-web client successfully did media (audio, video, roster, catalog/msf) with 
the following relays
- Cisco Laps (draft-18)
- mvfst (draft-18/draft-22)
- Nokia (draft-22)
- moqTail (draft-18/draft-22)

mac client had successfully interop with
- mvfst (draft-18)
- Cisco Laps (draft-18)
- moqTail (draft-18)

android client had successfully interop with
- mvfst (draft-18)
- Cisco Laps (draft-18)
- moqTail (draft-18)


## 2026-09 Virtual Interop Hackathon

Main interop target: Draft 18

### moxygen

An enhanced version of the moxygen conformance_script is available.  It includes new tests for:

* FETCH
* Joining FETCH
* PUBLISH + SUBSCRIBE_TRACKS

Additionally (almost?) all subgroup/datagram header bits are checked to ensure they pass through the relay.

There are a total of 76 tests.

```
========================================================================
MoQT conformance matrix
========================================================================

Sections:
  1. Basic Forwarding Preferences
  2. Object and Group Counts
  3. Object Sizes
  4. Group and Object Increments
  5. End of Group Markers
  6. Extensions
  7. Complex Scenarios
  8. PUBLISH
  9. FETCH Ranges
  10. Joining FETCH
```

So far only moxygen can pass all tests, though there's some flakiness.  Recent example:

```
moxygen (Meta):
  18/quic        : ✅ ✅ ❌ ✅ ✅ ✅ ✅ ✅ ✅ ❌    74/76
  18/webtransport: ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌    75/76
```

moqtail opted out of some FETCH tests but did the best for interop:

```
moqtail (OzU):
  18/webtransport: ✅ ✅ ✅ ✅ ✅ ✅ ❌ ✅ ⬜ ❌    53/59
```

moq-rs (CloudFlare) was able to pass sections 1-7, and is working on a SUBSCRIBE_TRACKS implementation required for 8.  They asked to be excluded from FETCH tests.

```
moq-rs (draft-18) (Cloudflare):
  18/quic        : ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌ ⬜ ❌    43/59
  18/webtransport: ✅ ✅ ✅ ✅ ✅ ✅ ✅ ❌ ⬜ ❌    43/59
```

moq-dev, stitcher-moq and lmquic do not support prefix based routing yet, so the conformance test can't run with them.

moqt-nr (Nokia) doesn't preserve subgroup semantics like "First object in Subgroup" or publisher priority, which is now a requirement for all conformance tests.


## 2026-07 IETF 126 (Vienna)

### aiomoqt (Giovanni Marzot) [remote]

Link: [aiomoqt](https://github.com/gmarzot/aiomoqt) (Python asyncio MoQT over [aiopquic](https://github.com/gmarzot/aiopquic))

Tested as publisher + subscriber client pair through each public relay, raw QUIC
(moqt-18) and WebTransport: control-plane conformance (6-case suite: setup,
announce, publish-namespace-done, subscribe-error, announce-subscribe,
subscribe-before-announce) plus end-to-end object delivery (pub -> relay -> subs,
objects counted at the subscriber).

#### Working (MOQv18) — control plane + object delivery, raw QUIC + WT

*   moxygen (fb.mvfst.net:9448):
    *   Verified publish - subscribe, objects delivered end-to-end
*   Nokia (moqt.nokiaresearch.com:4443):
    *   Verified publish - subscribe, objects delivered end-to-end
    *   Relay holds SUBSCRIBE_OK until upstream serves (forward-and-wait model); objects flow — noted, not a failure
*   Lorenzo's - Meetecho imquic (lminiero.it:9000):
    *   Verified publish - subscribe, objects delivered end-to-end (verified 2026-07-24)
*   openmoq moqx (moqx-main.ci.openmoq.org:4433):
    *   Verified publish - subscribe, objects delivered end-to-end, MOQv14/v16/v18
*   moqtail (relay18.moqtail.dev):
    *   Verified publish - subscribe, objects delivered end-to-end (verified 2026-07-24)

#### Failing (MOQv18)

*   Cloudflare (draft-18-interop.cloudflare.mediaoverquic.com): control plane passes
    (publisher sends PUB_NS + PUBLISH), object delivery fails: (can debug together as needed)
    *   Reproducible on raw QUIC and WT, 3 attempts each
*   Cloudflare (draft-18-interop.cloudflare.mediaoverquic.com): much improved after the
    2026-07 moq-rs updates — single-subscriber object delivery now passes. Still failing
    under concurrent subscribers: with 3 subscribers, one never completes SUBSCRIBE
    (request timeout, code=2) and the receiving subscribers get a partial set
    (763/912 complete objects). Identical on raw QUIC and WT (verified 2026-07-24).
*   Luke's cdn.moq.pro/anon: subscribe-error and subscribe-before-announce cases fail;
    eager SUBSCRIBE_OK observed with zero objects forwarded. (can debug together as needed) 

#### aiomoqt as relay (peer clients -> aiomoqt server, raw QUIC + WT)

*   Working: moq-rs (v14), moq-rs draft-16 fork, moqx, moxygen clients — pass at MOQv14/v16
*   MOQv18 relay-side had control-plane bugs fixed on the 0.11.0 branch (unreleased)

*   Working at MOQv18 (official nightly 2026-07-24, docker, control plane): moxygen and
    moqx clients (raw QUIC + WT); imquic and moq5 clients (raw QUIC only — their WT
    connects fail on a known server-side H3 SETTINGS gap, fix in progress)
*   Failing at MOQv18: moq-dev-js, moq-dev-rs, moq-go, moq-rs-draft-18, moqtopus,
    xquic clients — d18 session-establishment defects on our side, fixed with
    reproducing tests on the unreleased 0.11.0 branch; re-validation lands with the
    0.11.0 release

#### Notes

*   Compat tolerances are opt-in and annotated in TAP output, never silently passed.
    At v18: Cloudflare endpoints require PUB_NS + PUBLISH (publish-both). At v16 only:
    tolerate CF d16 fork's truncated trailing-extensions block (lenient-extensions)
    and libquicr's non-spec error codes.
*   Full matrix (v14/v16/v18 x raw QUIC/WT, incl. join + fetch tiers):
    [CI run](https://github.com/gmarzot/aiomoqt/actions/runs/29843060433)

### moq-encoder-player (Jordi Cenzano)
Link: [moq-encoder-player](https://github.com/facebookexperimental/moq-encoder-player)

#### Working full audio + video Encoder -> relay -> Player
* MOQTail (MOQv18 - MOQMIv3):
  * Verified video-audio publish - subscribe (PLAYBACK OK)
* moxygen (MOQv18 - MOQMIv3): 
  * Verified video-audio publish - subscribe (PLAYBACK OK)
* Nokia (MOQv18 - MOQMIv3): 
  * Verified video-audio publish - subscribe (PLAYBACK OK)
* Lorenzo's -Meetecho (MOQv18 - MOQMIv3): 
  * Verified video-audio publish - subscribe (PLAYBACK OK)

#### Failing Encoder -> relay -> Player
* Cloudflare: Failing on SUBSCRIBE (closing QUIC stream)
* Luke's cdn.moq.pro/anon : Failing on SUBSCRIBE (closing QUIC stream)


moxygen (Alan Frindell)

* Nokia: 
  * Verified PUBLISH + SUB_TRACKs and PUB_NS + SUBSCRIBE flows
  * Passing all 41 data plane tests with draft-18 QUIC and WT

* moq.pro/anon
  * QUIC connection fails with 401
  * WT connection requires buffering WT streams before 200 because of quic/wt/moq interactions.  Implementing

[Moqtopus](https://github.com/kota-yata/Moqtopus) (Kota Yatagai) draft-18

* Nokia
  * PUBLISH_NS and SUBSCRIBE flow works for both subgroup and datagram
  * REQUEST_UPDATE and corresponding OK or ERROR also works
* Meetecho
  * PUBLISH_NS and SUBSCRIBE flow works for both subgroup and datagram
  * REQUEST_UPDATE and corresponding OK or ERROR also works
* Moxygen
  * PUBLISH_NS and SUBSCRIBE flow works for both subgroup and datagram
  * REQUEST_UPDATE and corresponding OK or ERROR also works
* Cloudflare
  * PUBLISH_NS and SUBSCRIBE flow works for both subgroup and datagram
  * REQUEST_UPDATE and corresponding OK or ERROR also works
* moq.pro
  * Both publisher and subscriber fails after SETUP with peer shutdown

## 2026-06 London interim

### [moq-encoder-player](https://github.com/facebookexperimental/moq-encoder-player)

(From Jordi Cenzano)

Encoder(moq-encoder-player) -> Relay(X) -> Player (moq-encoder-player)

* draft-16 interop with mvfst relay https://fb.mvfst.net:9448/moq-relay
* draft-16 interop with Lorenzo's relay https://lminiero.it:9000/


### moq-web

(from Suhas Nandakumar)

* draft-18 interop between https://quicr.github.io/moq-web/branches/draft-18/ and Lorenzo's relay https://lminiero.it:9000/

* draft-18 interop between https://quicr.github.io/moq-web/branches/draft-18/ and Nokia Research relay: https://moqt.nokiaresearch.com:4443/moq

* draft-18 interop between https://quicr.github.io/moq-web/branches/draft-18/ and mvfst relay https://fb.mvfst.net:9448/moq-relay

### Moqtopus

(from Kota Yatagai)

* Moqtopus subscriber successfully negotiated SETUP and SUBSCRIBE/SUBSCRIBE_OK with imquic (lminiero.it:9000)

### moxygen

(from Alan Frindell and Aman Sharma)

* Full draft-16 interop with google quiche

* draft-18 interop between moq-web (Suhas) and the moxygen relay

* Very minimal draft-18 interop with Lorenzo

* draft-18 interop between Nokia and moxygen relay. Minimal interop between moxygen and Nokia relay