# Pesquisa — Aula 07: Equipamentos de rede

Fonte: pesquisa web (WebSearch), dez/2026. Linguagem pensada para leigos.

## Hub (para comparar)
- Camada 1 (física). Não sabe quem está em cada porta: **repete o que recebe para todas as portas**.
- Analogia: alguém que grita o recado na sala inteira.

## Switch
- Liga aparelhos **dentro da mesma rede local** (LAN). Camada 2 (enlace).
- Mantém uma **tabela de endereços MAC**: lê o MAC de origem de cada quadro e anota em qual porta aquele aparelho está.
- Destino conhecido → manda só pela porta certa. Destino desconhecido ou broadcast → **inunda** (manda para todas, menos a de entrada).
- Analogia: o carteiro do prédio que aprende em qual apartamento cada pessoa mora.

## Roteador
- Liga **redes diferentes** (a rede da casa ↔ a internet). Camada 3 (rede), decide caminhos pelo **endereço IP**.
- Função **NAT**: vários aparelhos com IP privado saem para a internet usando **um IP público** do roteador.
- Analogia: o correio da cidade, que decide para qual cidade mandar a carta.

## Access Point (AP)
- Transforma o cabo em **Wi-Fi** (2,4 GHz alcança mais; 5 GHz é mais rápido e alcança menos).
- Não cria a conexão com a internet: **amplia a cobertura** da rede. Vários APs cobrem uma escola inteira.
- Analogia: uma caixa de som que espalha a rede pelo ar.

## Gateway
- Termo amplo: a **porta de saída** da rede (em casa, o próprio roteador é o "gateway padrão") ou um aparelho que **traduz protocolos** diferentes.
- Em IoT: o gateway recebe dados de sensores que falam Zigbee, Bluetooth, LoRa e traduz para IP/Wi-Fi (e muitas vezes publica via MQTT no broker).
- Analogia: o intérprete que traduz idiomas.

## Firewall
- **Filtra o tráfego** segundo regras: permite ou bloqueia cada pacote (por IP, porta, direção).
- Pode ser aparelho dedicado ou software; a maioria dos roteadores domésticos já tem um firewall embutido.
- Em IoT: separar os aparelhos IoT numa rede própria e bloquear acesso de fora aos sensores e câmeras.
- Analogia: o porteiro com a lista de quem pode entrar.

## Roteador de casa = vários em um
- O "roteador" doméstico costuma juntar: modem (às vezes), roteador com NAT, switch de 4 portas, access point Wi-Fi e firewall.

## Fontes
- Canaltech — diferença entre roteador, hub e switch: https://canaltech.com.br/produtos/afinal-qual-a-diferenca-entre-roteador-hub-e-switch-66249/
- Cisco — switch vs roteador: https://www.cisco.com/c/pt_br/solutions/small-business/resource-center/networking/network-switch-vs-router.html
- Check Point — roteador vs firewall: https://www.checkpoint.com/pt/cyber-hub/network-security/what-is-firewall/router-vs-firewall/
- Magazine Luiza — access point e roteador: https://www.magazineluiza.com.br/blog-da-lu/c/in/eqrw/acess-point-e-roteador-tem-diferenca/2639/
- Baeldung — routers vs switches vs access points: https://www.baeldung.com/cs/routers-vs-switches-vs-access-points
- TechTarget — router, switch e hub: https://www.techtarget.com/searchnetworking/answer/Difference-between-a-router-switch-and-a-hub
- Cloudflare — what is a network switch: https://www.cloudflare.com/learning/network-layer/what-is-a-network-switch
