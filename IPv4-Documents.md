Copied from lib_pico_ipv4 at commit `27fd6fe`, unchanged apart from links
and header paths. Its README is [../README.md](IPv4), with its
status section and the parts about examples, tests and documents not
carried here taken out.

| Document | Contents |
|---|---|
| [DESIGN.md](IPv4-Design) | How the stack is built: contexts, buffers, each protocol, the NCM binding |
| [RFCS.md](IPv4-RFCs) | The RFCs implemented, section by section, and what is left out |
| [DHCP_CONFORMANCE.md](IPv4-DHCP-Conformance) | The DHCP client against RFC 2131 and RFC 2132 |
| [SNTP_CONFORMANCE.md](IPv4-SNTP-Conformance) | The SNTP client against RFC 4330 and RFC 5905 |
| [LWIP_COMPARISON.md](IPv4-lwIP-Comparison) | Static footprint against lwIP 2.2.1, carrying the same services |
| [GLOSSARY.md](IPv4-Glossary) | Abbreviations |

Paths in these documents, and in [../README.md](IPv4), are relative
to the lib_pico_ipv4 repository.
Its library folder is `../` here. `test/`, `tools/` and its examples are
not in this repository, except `ncm_webpage` and `ncm_sockets`, which are
in `../../examples/`. Its `examples/ncm_http` is not this repository's
`examples/ncm_http`. The `lib_pico_usb/` it describes as a copy of
upstream is this repository's `../../lib_pico_usb/`.
