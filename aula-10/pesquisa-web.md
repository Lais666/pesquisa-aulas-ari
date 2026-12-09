# Pesquisa — Aula 10: Serviços de rede + projeto final

Fonte: pesquisa web (WebSearch), dez/2026. Linguagem para leigos.

## 5.1 O que é um serviço de rede
- Um **serviço** é um programa num servidor que fica "escutando" numa **porta** e atende pedidos de clientes (modelo cliente-servidor da aula 1).
- Analogia: o servidor é uma cozinha com vários balcões; cada balcão (porta) atende um tipo de pedido.
- Portas conhecidas: HTTP 80, HTTPS 443, FTP 21 (SFTP 22), RDP 3389, MQTT 1883 (aula 6).
- A porta diz **onde** o serviço atende, não se a conexão é segura.

## 5.2 Serviços
### HTTP / HTTPS
- **HTTP** (porta 80): entrega páginas da web. Os dados vão em **texto puro**: quem estiver no caminho consegue ler (cartão-postal).
- **HTTPS** (porta 443): HTTP + criptografia **TLS**. Senhas e cartões vão embaralhados (carta lacrada). O navegador mostra o **cadeado**.
- O cadeado indica conexão cifrada e certificado verificado, **não** que o site é honesto: um site falso também pode ter cadeado. Conferir o endereço.

### FTP
- Protocolo de **transferência de arquivos** (enviar = upload, baixar = download), desde o início da internet, porta 21.
- O FTP comum **não é criptografado**. Alternativas seguras: **SFTP** (via SSH, porta 22) ou FTPS/FTPES (FTP + TLS).
- Em IoT: enviar atualizações de firmware ou baixar arquivos de log do cartão SD.

### RDP
- **Protocolo de Área de Trabalho Remota** (Windows), porta **3389**: você vê e controla a tela de outro computador pela rede.
- Muito atacado quando exposto na internet → usar senha forte, VPN ou gateway, não deixar a 3389 aberta para todos.

## Revisão e projeto final
- O projeto final junta tudo: sensor (aula 9) + placa ESP32 (aula 8) + rede Wi-Fi e equipamentos (aulas 3 e 7) + endereço IP (aula 5) + MQTT (aula 6) + armazenamento/nuvem (aula 9) + um serviço web (HTTPS) para ver os dados.

## Fontes
- Check Point — O que é FTP: https://www.checkpoint.com/pt/cyber-hub/network-security/what-is-the-file-transfer-protocol-ftp/
- Netwrix — portas comuns: https://blog.netwrix.com/common-ports
- Wikipédia — Lista de portas TCP e UDP: https://pt.wikipedia.org/wiki/Lista_de_portas_dos_protocolos_TCP_e_UDP
- Petri — Guia de portas: https://petri.com/common-ports/
- TSplus — Entendendo as portas RDP: https://tsplus.net/pt/remote-access/blog/understanding-rdp-ports/
- Infomaniak — Protocolos de transferência web: https://www.infomaniak.com/pt/suporte/faq/446/understanding-web-transfer-protocols
- Red Hat — FTP: https://docs.redhat.com/pt-br/documentation/red_hat_enterprise_linux/6/html/deployment_guide/s1-ftp
