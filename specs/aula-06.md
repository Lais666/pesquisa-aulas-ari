# Spec — Aula 06: MQTT, o WhatsApp das coisas
- Slide: `aula-06-mqtt/index.html` (19 slides). Reusa `aula.css`/`aula.js`.
- Pesquisa: `pesquisa-aulas-ari/aula-06/pesquisa-web.md`.
- Conteúdo: 2.3.1 definição (pub/sub, grupo de WhatsApp), 4 peças, tópicos (pastas), curingas + e #, QoS 0/1/2 (carta simples/registrada/com assinatura), retained (recado na geladeira), Last Will, história (1999 oleodutos), 2.3.2 aplicações.
- Interativos (v2, após pedido de mais interação): WhatsApp × MQTT (clicar na peça destaca o par nos dois lados); montador de tópico (chips lugar/onde/o quê → tópico + árvore de pastas); simulador de QoS 0/1/2 com 'rede ruim' (pacotes PUBLISH/PUBACK/PUBREC/PUBREL/PUBCOMP, perdas, duplicadas); retida + Last Will (geladeira do broker, celular novo, derrubar sensor). Também: simulador casa inteligente (4 sensores publicam, 3 assinantes com tópico trocável, bolinhas voam via broker, matching real de + e #); jogo "Chega ou não chega?" (6 casos); laboratório offline 'Quem recebe? Adivinhe antes!' (5 tópicos × 5 assinantes fixos, contagem de 3 s, entrega com motivo). O painel AO VIVO (broker público) foi removido: a rede da escola bloqueia MQTT.
- 4 quizzes + placar.

## Atualização 2026-12-09 · camada de motion
- Capa viva: mensagens voam dos sensores ao broker, que pulsa e reparte para 📱❄️🖥️.
- Nova cena **Um por um ou no grupo?**: avisar 5 aparelhos ligando um a um (~5 s, sensor precisa conhecer todos) contra publicar uma vez no broker (~1,6 s). Total: 20 slides.
