# docker-compose-adguardhome
AdGuard Home docker compose

## Configuration Items of note
- in conf/AdGuardHome.yaml some items of note if you want to customize port numbers:
    - http:
        pprof:
          port: <portnumber>
        address: 0.0.0.0:<portnumber>
    - dns:
        port: <portnumber>
    - tls:
        port_https: <portnumber>
        port_dns_over_quic: <portnumber>
        port_dnscrypt: <portnumber>