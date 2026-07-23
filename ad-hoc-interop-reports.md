Capturing anecdotal reports of interop achieved during hackathons, etc.

## 2026-07 IETF 126 (Vienna)

### moq-encoder-player (Jordi Cenzano)
[moq-encoder-player](https://github.com/facebookexperimental/moq-encoder-player) (Jordi Cenzano)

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