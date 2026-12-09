# Pesquisa — Aula 03: Meios de transmissão (cabeado e sem fio)
Feita pelo Claude via busca web em 09/12/2026 (agy sem cota). Público: leigos.

## Cabeado
### Par trançado (cabo de rede / Ethernet, conector RJ-45)
- 4 pares de fios de cobre trançados (a trança reduz interferência). Analogia: **mangueira de água** — leva o sinal elétrico.
- Categorias: **Cat5e** até 1 Gbps / 100 m (Tecnoblog); **Cat6** 1 Gbps a 100 m e 10 Gbps até ~50 m (Canaltech); **Cat6a** 10 Gbps a 100 m (Tecnoblog).
- Regra de ouro: **máx. 100 metros** por lance.
### Coaxial
- Cabo da TV a cabo/antena: um fio central blindado. Ainda usado em internet a cabo.
### Fibra óptica
- Fio de vidro/plástico fino como cabelo que leva **luz**. Analogia: **lanterna dentro de um canudo espelhado**.
- Luz na fibra ≈ 200.000 km/s (~2/3 da velocidade da luz no vácuo) — valor físico conhecido; fonte citada é blog (voxbooster), conferir.
- Não sofre interferência elétrica, vai muito longe (km).
- **Cabos submarinos**: ~99% do tráfego internacional de internet (UIT/ONU News 2026); satélites < 1% (TeleGeography/ICPC).
- Brasil: Fortaleza concentra ~90% do tráfego internacional do país (NIC.br, via Olhar Digital 2025).

## Sem fio
| Tecnologia | Alcance típico | Consumo | Uso / analogia |
|---|---|---|---|
| Wi-Fi 2,4 GHz | maior, atravessa paredes (~45 m interno ideal) | alto | casa; "voz grave atravessa a parede" |
| Wi-Fi 5 GHz | menor (~15 m interno ideal) | alto | mais rápido, perto do roteador |
| Bluetooth / BLE | < 100 m (normalmente ~10 m) | baixo | fone, relógio |
| Zigbee | ~25 m interno / 60 m externo, malha | baixo | lâmpadas, sensores casa |
| LoRa/LoRaWAN | km (≈4 km com obstáculos; até dezenas em campo aberto) | muito baixo, bateria por anos (~2,7 anos estudo KTH) | fazenda, cidade |
| 4G/5G / NB-IoT | cobertura da operadora (NB-IoT ~35 km) | médio/alto | celular, carro conectado |
Conclusão dos estudos: IoT usa **combinação** de tecnologias; escolha = alcance × velocidade × bateria.

## Fontes
- Tecnoblog — Ethernet/categorias: https://tecnoblog.net/responde/o-que-e-ethernet/
- Canaltech — Cat5/5e/6: https://canaltech.com.br/produtos/qual-a-diferenca-cabo-rede-cat5-cat5e-cat6-195080/
- Tecnoblog — 2,4 vs 5 GHz: https://tecnoblog.net/responde/qual-a-diferenca-entre-a-rede-wi-fi-de-24-ghz-e-5-ghz/
- Canaltech — 2,4 vs 5 GHz: https://canaltech.com.br/produtos/wifi-24-e-5-ghz-saiba-a-diferenca-e-qual-e-melhor-usar-em-cada-aparelho/
- Xataka (distâncias): https://www.xatakahome.com/la-red-local/a-partir-que-distancia-al-router-wifi-2-4ghz-5ghz-comienza-a-dar-problemas/amp
- Comparativo IoT (arXiv): https://arxiv.org/pdf/1611.00861 · https://arxiv.org/pdf/2404.19492
- Bluetooth SIG: https://bluetooth.com/blog/wireless-connectivity-options-for-iot-applications-technology-comparison
- LoRa UFU: https://repositorio.ufu.br/bitstream/123456789/48387/1/LoRaIEEEAn%c3%a1lise.pdf
- Tecnoblog — LoRaWAN: https://tecnoblog.net/responde/o-que-e-lorawan-veja-como-funciona-o-protocolo-de-comunicacao-iot/
- LPWAN agricultura (arXiv 2025): https://arxiv.org/pdf/2503.11162 · TCC IFG: https://repositorio.ifg.edu.br/bitstream/prefix/1616/1/tcc_Stefane%20Bressani%20Germano.pdf
- ONU News (cabos submarinos 99%): https://news.un.org/pt/story/2026/01/1852236
- Tecnoblog — cabos submarinos: https://tecnoblog.net/responde/o-que-sao-cabos-submarinos-veja-como-funcionam-esses-meios-de-transmissao/
- Olhar Digital — Fortaleza hub: https://olhardigital.com.br/2025/06/23/internet-e-redes-sociais/como-praia-de-fortaleza-se-tornou-o-principal-hub-de-internet-do-brasil/

## Quiz (banco)
1. Distância máxima de um cabo de rede comum? → 100 m
2. O que viaja dentro da fibra? → luz
3. Por onde passa quase toda a internet entre continentes? → cabos submarinos de fibra
4. Sensor na fazenda a 3 km, bateria por anos → LoRa
5. Fone sem fio usa → Bluetooth
6. Wi-Fi que atravessa melhor paredes → 2,4 GHz
