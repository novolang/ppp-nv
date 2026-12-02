# Changelog

All notable changes to ppp-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.4 — 2026-12-02

### Changed

- `pppmd5` rotates a word of the MD5 round with `bits.rotate_left32`; the private `rotl` is gone. The word is already masked to 32 bits, so the answer is the same. No signature changed. The embedded probe is 32,372 bytes of text after and was 32,396 before. This release requires novo 0.26.10 or later.

## 0.1.3

### Changed

- The `crc-nv` dependency is `^0.2.0`.  No code changed: `pppfcs` takes its check sequences from `crcbits`, which crc-nv 0.2.0 keeps.

## 0.1.2

### Changed

- `pppfcs.fcs16_update` and `pppfcs.fcs32_update` call `crcbits.crc16_x25_step` and `crcbits.crc32_step` of crc-nv 0.1.7, which fold a byte in eight steps with no table.  The two 256-entry tables of RFC 1662 Appendix C and the three tests that recomputed them are gone.  The package depends on crc-nv 0.1.7.  No signature or answer changed.  The image of the embedded probe is 1,464 bytes smaller on the emulated board and on the nRF52840-DK: the update functions are slower, a byte takes eight steps where it took one table read.

## 0.1.1

### Changed

- The README fragment and program call `sess_start`, `sess_tick` and `frame_encode` without a binding.  The `push` calls that fill the request keep `let _ =` and carry a comment that says the bytes fit the information field.  No signature of the package changed.

## 0.1.0

The first release.

### Added

- **`pppfcs`** and **`pppframe`**, the frame of RFC 1662 with no allocation:
  the 16-bit and 32-bit FCS tables, `frame_encode` with the escape by an
  ACCM, the compression of the address, control and protocol fields and the
  32-bit FCS, and `PppRx`, a receiver that takes the frame a byte at a time,
  drops unescaped control characters its ACCM names, and reports each frame
  as good or as the fault that spoiled it. LCP packets that negotiate are sent
  in the default form whatever the options say.
- **`pppfsm`**, the option negotiation automaton of RFC 1661 section 4: ten
  states, sixteen events and thirteen actions from the RFC's table, the
  restart counter (Max-Configure 10, Max-Terminate 2) and the restart timer,
  driven by the caller's milliseconds.
- **`pppcp`**, the control packet of RFC 1661 section 5 and the lists of
  options a layer asks for, with a reader that is bounds-checked.
- **`pppmd5`**, MD5 (RFC 1321) as a streaming hash, for CHAP.
- **`pppsess`**, one PPP link as a session the caller drives: LCP with the
  options MRU, ACCM, authentication protocol, magic number, PFC and ACFC;
  Configure-Ack, Nak and Reject in both directions with the Max-Failure limit;
  Terminate, Code-Reject, Protocol-Reject, Echo and Discard; IPCP with the
  IP-Address and the RFC 1877 DNS options; IPv6CP with the interface
  identifier; the client side of PAP and of CHAP with MD5; and the phases of
  RFC 1661 section 3.2.
- **`tests/embedded_probe.nv`**, a firmware program for a modem client, built
  for `--target=nrf52-qemu` and for `--target=nrf52840-dk --hci-uart=physical`.
  It prints `PASS: ppp-embedded` under QEMU and asks the arena for no bytes.
  The image for `nrf52-qemu` is 41,960 bytes of flash and 520 bytes of static
  RAM.
- Nine test suites, with vectors worked out by hand and a framer
  (`tests/vectors.py`) that shares nothing with the package, the full table
  of RFC 1661 section 4.1, the suite of RFC 1321 section A.5, and the
  LCP exchange of a pppd debug log; `tests/coverage.sh`, which reports 100%
  line coverage of `src/`.

### Not included

- Multilink (RFC 1990), compression (CCP, RFC 1962) and encryption (ECP, RFC
  1968). Their frames are answered with a Protocol-Reject.
- Van Jacobson header compression, MS-CHAP, MS-CHAPv2 and EAP.
- Authenticating the peer, and the server side of PAP and CHAP.
- Link quality monitoring, the callback and FCS-alternatives options, the
  NetBIOS options of RFC 1877, and the Restart option of RFC 1661.
- Passive open, bit-synchronous HDLC, PPP over Ethernet and L2TP, the dial, and
  an IP stack.

### Known

- The session holds one reply at a time. A caller that does not take the frame
  it asked for before feeding the next byte loses the earlier reply, and
  `tx_lost` counts it.
