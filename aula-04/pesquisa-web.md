# Pesquisa — Aula 04: Modelos, protocolos e TCP/IP
Busca web do Claude em 09/12/2026 (agy sem cota). Público: leigos.

## Protocolo e modelo (2.1)
- **Protocolo** = conjunto de regras combinadas para dois aparelhos se entenderem (como "alô" ao atender o telefone, ou regras do futebol).
- **Modelo de rede** = organização desses protocolos em camadas (OSI = 7 camadas, teórico; TCP/IP = 4, o usado na prática). OSI 5-7 viram "Aplicação" no TCP/IP; OSI 1-2 viram "Acesso à rede" (Oficina da Net/DlteC). Alguns livros/bancas usam 5 camadas (física + enlace separadas) — Gran Cursos.

## TCP/IP — 4 camadas (analogia Correios)
| Camada | Função | Correios | Exemplos |
|---|---|---|---|
| 4 Aplicação | o que o usuário usa | escrever a carta | HTTP, e-mail, WhatsApp, MQTT |
| 3 Transporte | quebrar em pedaços, numerar, conferir entrega | dividir em caixas numeradas + aviso de recebimento | TCP, UDP |
| 2 Internet | endereço e rota | CEP/endereço e centro de distribuição | IP, roteadores |
| 1 Acesso à rede | meio físico | caminhão, moto, avião | Ethernet, Wi-Fi, fibra |
Analogia postal das 4 camadas: Zenn (japonês), Hostinger PT.

## Pacotes
- A mensagem é cortada em pedaços (**pacotes**), cada um com endereço; podem ir por caminhos diferentes e chegar fora de ordem; o TCP remonta.

## TCP × UDP
- TCP: com conexão, confirma e reenvia o que faltou → web, e-mail, downloads (Avast, NinjaOne). Analogia: carta registrada com AR.
- UDP: sem conexão, rápido, não reenvia → jogos online, chamadas de voz/vídeo (Proton VPN, Hashtag). Analogia: panfleto/grito. Imagem "pixela" mas não trava.
- Netflix/YouTube (sob demanda) costumam usar TCP + buffer (Alura).

## História
- 1973–74: Vint Cerf e Bob Kahn; artigo de maio/1974 (IEEE); RFC 675 em dez/1974.
- 1978: dividido em TCP + IP. 1981: RFC 791/793.
- **1º/01/1983**: ARPANET adota TCP/IP ("aniversário da internet"), transição gradual.

## Prática
- `ping google.com` (o aparelho responde? quanto tempo?), `tracert google.com` (por quais roteadores passa).

## Fontes
- https://www.avg.com/pt/signal/what-is-tcp-ip · https://www.hostinger.com/pt/tutoriais/tcp-ip · https://www.oficinadanet.com.br/artigo/898/o_modelo_de_referencia_tcpip · https://www.dltec.com.br/blog/?p=7932 · https://blog.grancursosonline.com.br/modelo-tcp-ip/amp/ · https://zenn.dev/bizlink/articles/f387e4b89e60b3
- https://www.alura.com.br/artigos/quais-as-diferencas-entre-o-tcp-e-o-udp · https://www.avast.com/pt-br/c-tcp-vs-udp-difference · https://www.hashtagtreinamentos.com/tcp-e-udp · https://protonvpn.com/support/pt-br/udp-tcp · https://www.ninjaone.com/pt-br/blog/tcp-vs-udp-2/
- https://www.computerhistory.org/revolution/networking/19/375 · https://ethw.org/Milestones:Transmission_Control_Protocol_%28TCP%29_Enables_the_Internet,_1974 · https://resources.rework.com/pt/libraries/history-of-internet/history-of-tcp-ip

## Quiz (banco)
1. Protocolo é → regras combinadas  2. Quantas camadas no TCP/IP → 4  3. Camada que cuida do endereço → Internet (IP)
4. Jogo online usa → UDP  5. Download de arquivo usa → TCP  6. Ano que a internet adotou TCP/IP → 1983
