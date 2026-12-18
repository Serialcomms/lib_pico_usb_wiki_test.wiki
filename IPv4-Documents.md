The IPv4 stack's own documents. Its overview and the two examples it
documents are in [../README.md](IPv4).

| Document | Contents |
|---|---|
| [DESIGN.md](IPv4-Design) | How the stack is built: contexts, buffers, each protocol, the NCM binding |
| [RFCS.md](IPv4-RFCs) | The RFCs implemented, section by section, and what is left out |
| [DHCP_CONFORMANCE.md](IPv4-DHCP-Conformance) | The DHCP client against RFC 2131 and RFC 2132 |
| [SNTP_CONFORMANCE.md](IPv4-SNTP-Conformance) | The SNTP client against RFC 4330 and RFC 5905 |
| [LWIP_COMPARISON.md](IPv4-lwIP-Comparison) | Static footprint against lwIP 2.2.1, carrying the same services |
| [GLOSSARY.md](IPv4-Glossary) | Abbreviations |

Paths to the stack's own files (`core/`, `include/`, `tcp/`, `tools/`) are
relative to `lib_pico_ipv4/`; `examples/` and `test/` are the repository's.
The stack was developed against a host test suite of its own (`test_dhcp_*`,
`test_sntp_*`, the DNS and TCP tests), which these documents cite as the
evidence for their conformance tables; that suite is not part of this
repository. Here, `test/sshd` and `test/iperf` run the stack's core and TCP
on a TAP interface against real clients ([TESTING.md](Testing)).
