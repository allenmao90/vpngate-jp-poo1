# Japan VPNGate pool

This repository automatically publishes a Japan-only, TCP-only proxy-provider
file generated from the public [VPN Gate](https://www.vpngate.net/) volunteer
node list with the pinned generator from
[erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub).

- `vpngate-jp.yaml` is refreshed by GitHub Actions every 6 hours.
- It contains only public VPN Gate node data. It contains no airport
  subscription URL or other personal credential.
- `clash-japan-home.yaml` is a local Clash/Mihomo profile template. Replace
  `<AIRPORT_SUB_URL>` with your own airport subscription URL on your device,
  keep that edited file private, and import it as a local profile.
- The Japan provider is fetched through the airport front hop and every Japan
  node uses that front hop as its `dialer-proxy`, so the final exit is the
  Japanese residential node rather than the airport datacenter IP.
- The default Japan group is fail-closed. If all Japan nodes are down, it
  rejects traffic instead of silently falling back to the airport exit.

Volunteer nodes can disappear at any time and their operators can see
destination IPs, as with any VPN provider. Do not use this line for important
accounts, passwords, or payments.
