# Arquitetura de Redes com IoT — Plano de 10 aulas (75 h)

Público: alunos **leigos** (técnico em Desenvolvimento de Sistemas). Regra de ouro: **analogia do dia a dia primeiro, termo técnico depois**. Cada aula ≈ 7h30 (teoria curta + prática + quiz).

Padrão de toda aula: gancho (pergunta impacto) → conteúdo em blocos curtos → **quiz após cada bloco** → atividade prática → quiz final / revisão.

| # | Aula | Conteúdos do plano | Capacidades | Prática sugerida |
|---|------|--------------------|-------------|------------------|
| 1 | O que é uma rede? | 1.1 Definição; 1.2.1 Cliente-Servidor; 1.2.2 P2P; 1.2.3 Camadas; intro IoT | C1 | "Rede humana": alunos trocam bilhetes como servidor/P2P |
| 2 | Formas de ligar: topologias | 1.2.4 Árvore; 1.2.5 Anel; 1.2.6 Malha (+ estrela/barramento) | C1 | Montar topologias com barbante; Cisco Packet Tracer básico |
| 3 | Por onde a informação viaja | 1.3 Cabeado (par trançado, fibra) e sem fio (Wi-Fi, Bluetooth, LoRa, 4G/5G) | C1, C3 | Crimpar/identificar cabo RJ45; medir Wi-Fi no celular |
| 4 | A língua da internet: TCP/IP | 2.1 Definição de modelos; 2.2.1 TCP/IP; camadas (correio/carta) | C2 | `ping`, `tracert` no Windows |
| 5 | Endereços: IPv4, IPv6 e Portas | 2.2.2 IPv4; 2.2.3 IPv6; 2.2.4 Portas (prédio/apartamento) | C2 | `ipconfig`, descobrir IP do celular e PC |
| 6 | MQTT: o "WhatsApp" das coisas | 2.3 MQTT definição e aplicação (publicar/assinar, broker) | C2, C4 | Broker público + app MQTT no celular |
| 7 | Equipamentos de rede | 3.1 Roteador; 3.2 Switch; 3.3 Access Point; 3.4 Gateway; 3.5 Firewall | C3 | Identificar equipamentos do laboratório; Packet Tracer |
| 8 | Por dentro de um dispositivo IoT (1) | 4.1 Unidades de medida (bit, byte, KB…); 4.2 I/O; 4.3 Processadores | C4 | Simulador Wokwi: ESP32 acendendo LED |
| 9 | Por dentro de um dispositivo IoT (2) | 4.4 Sensores; 4.5 Memórias; 4.6 Armazenamento | C4 | Wokwi: sensor de temperatura enviando via MQTT |
| 10 | Serviços de rede + projeto final | 5.1 Definição; 5.2 FTP, HTTP/HTTPS, RDP; revisão geral | C5 | Acessar FTP, ver cadeado HTTPS, RDP no lab; apresentação dos projetos |

## Socioemocionais (distribuídas)
- Autogestão: checklists de atividade em todas as aulas.
- Pensamento analítico: quizzes e diagnóstico de "por que não conecta?" (aulas 4–7).
- Inteligência emocional: trabalho em dupla/grupo, rodada de feedback (aulas 2, 6, 10).
- Autonomia: mini-pesquisa guiada e projeto final (aulas 8–10).

## Estrutura de pastas
- `specs/` — este plano e specs por aula (`aula-XX.md`).
- `pesquisa-aulas-ari/aula-XX/` — pesquisas brutas e consolidadas (vai para o repo público `pesquisa-aulas-ari`).
- `aula-XX-<slug>/` — o slide (index.html + img/ + deck/) publicado no GitHub Pages.
