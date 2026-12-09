# Pesquisa — Aula 05: IPv4, IPv6 e Portas
Busca web do Claude em 09/12/2026. Público: leigos.

## Endereço IP
- Identifica cada aparelho na rede. Analogia: **endereço/CEP da casa**; sem ele a pizza não chega.
## IPv4
- 4 números de 0 a 255 separados por ponto (ex.: 192.168.0.25). Cada número = 8 bits → 32 bits → **~4,29 bilhões** de endereços (2^32).
- Esgotou: LACNIC (América Latina) chegou à fase final em 2014/2017 e **esgotou o estoque em 19/08/2020** (Teletime). Hoje há fila de espera.
- Solução paliativa: **NAT** — vários aparelhos de casa usam IP privado e saem com 1 IP público (Hong Kong OGCIO). Operadoras usam **CGNAT**.
- **IP privado** (RFC 1918): 10.x.x.x, 172.16–31.x.x, **192.168.x.x** — só dentro de casa/escola. **Público**: o da internet, dado pelo provedor. Analogia: número do apartamento × endereço do prédio; NAT = **porteiro**.
## IPv6
- 128 bits, 8 grupos hexadecimais separados por ":" (ex.: 2001:db8:85a3::8a2e:370:7334). ≈ 3,4 × 10^38 endereços (340 undecilhões) — dá endereço para cada grão de areia da Terra, com folga.
- Brasil: ~**60%** dos usuários com IPv6 (NIC.br, métrica IPv6 Capable, out/2026 — Teletime/DPL News); antes 50% (Internet Society Pulse). Acima da média mundial.
## Portas
- O IP leva ao **prédio** (aparelho); a **porta** leva ao **apartamento** (programa). 65.536 portas (0–65535); 0–1023 "bem conhecidas" (IANA). Firewall decide quais portas ficam abertas (HackerDNA, Akamai).
| Porta | Serviço |
|---|---|
| 80 | HTTP (site) |
| 443 | HTTPS (site com cadeado) |
| 22 | SSH (terminal remoto) |
| 3389 | RDP (área de trabalho remota) |
| 1883 | MQTT (IoT) / 8883 com TLS |
| 21 | FTP |
| 25565 | Minecraft (curiosidade) |
(Portas: conhecimento padrão IANA; conferir em https://www.iana.org/assignments/service-names-port-numbers)
## Prática
- `ipconfig` no Windows: ver IPv4 (192.168…), IPv6, gateway. Ver IP público em sites como "meu ip".
## Fontes
- https://teletime.com.br/19/08/2020/reservas-de-ipv4-na-america-latina-e-caribe-chegam-ao-fim/ · https://teletime.com.br/16/02/2017/estoque-de-ipv4-chega-fase-final-de-esgotamento-no-brasil/ · https://www.internetsociety.org/blog/2014/06/lacnic-enters-phase-2-of-final-ipv4-address-countdown-only-a-single-10-remaining/ · https://www.band.com.br/ciencia-e-tecnologia/por-que-o-ipv4-acabou · https://ogcio.gov.hk/en/our_work/business/tech_promotion/ipv6/ipv4_address_exhaustion.html
- https://teletime.com.br/28/10/2026/brasil-ipv6-60/ · https://dplnews.com/brasil-atinge-marca-de-60-de-usuarios-de-internet-ja-com-ipv6-habilitado/ · https://pulse.internetsociety.org/en/news/the-silent-revolution-of-ipv6-in-brazil-50-adoption-milestone-achieved/
- https://hackerdna.com/pt-br/blog/porta-rede · https://akamai.com/pt/glossary/what-are-ports · https://www.hardware.com.br/dicas/portas-tcp-udp.html · https://developer.mozilla.org/pt-BR/docs/Learn_web_development/Howto/Web_mechanics/How_does_the_Internet_work
## Quiz (banco)
1. 192.168.0.300 é válido? → não (>255)  2. IPv4 tem quantos números? → 4  3. Por que IPv6? → IPv4 acabou
4. 192.168.0.10 é → privado  5. Site com cadeado usa porta → 443  6. Porta do MQTT → 1883
