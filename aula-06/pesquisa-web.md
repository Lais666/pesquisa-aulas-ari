# Pesquisa — Aula 06: MQTT (Message Queuing Telemetry Transport)
Busca web do Claude em 09/12/2026. Público: leigos.

## Definição (2.3.1)
- Protocolo **leve** de mensagens **publicar/assinar** (publish/subscribe), feito para aparelhos pequenos e redes ruins; padrão OASIS (3.1.1 em 2014) e ISO (2016) (F5, IEEE, Tecnoblog).
- Peças: **Publicador** (manda), **Assinante** (recebe), **Broker** (o "carteiro"/servidor central que filtra por tópico e distribui), **Tópico** (endereço tipo pasta: `casa/sala/temperatura`).
- Analogia: **grupo de WhatsApp / revista por assinatura** — quem assina o assunto recebe, sem saber quem mandou (rs-online).
- Roda sobre TCP/IP, porta **1883** (8883 com TLS).
## Detalhes
- **QoS** 0 = no máximo uma vez (carta simples); 1 = pelo menos uma vez, pode duplicar (registrada); 2 = exatamente uma vez, handshake de 4 etapas (Mosquitto man, Artemis).
- **Retained**: broker guarda a última mensagem do tópico → quem chega depois já recebe o último valor ("recado na geladeira").
- **Last Will (LWT)**: mensagem que o broker publica se o aparelho cair sem avisar ("se eu sumir, avisem").
- **Curingas** (só ao assinar): `+` = um nível (`casa/+/temperatura`), `#` = tudo abaixo (`casa/#`).
## História (2.3)
- Criado em **1999** por Andy Stanford-Clark (IBM) e Arlen Nipper para monitorar **oleodutos** no deserto via satélite (SCADA) — origem em petróleo e gás confirmada por artigo de Stanford-Clark no IBM Developer e TechTarget; ano 1999 citado por pplware (conferir).
- Mosquitto (broker open source) 2008; em 2017 MQTT passou o HTTP como protocolo principal para conectar IoT (IBM Developer).
## Aplicações (2.3.2)
- Casa inteligente, sensores industriais, agricultura, carros, AWS IoT Core (MQTT + certificados), Facebook Messenger usou MQTT (InfluxData — não oficial Meta).
## Prática
- Brokers públicos: `test.mosquitto.org` (1883, 8883, WS 8080/8081) e `broker.hivemq.com` (1883, WS 8000, **WSS 8884** em `wss://broker.hivemq.com:8884/mqtt`). Públicos: **não enviar dados pessoais**.
- App no celular: qualquer cliente MQTT (ex.: "MQTT Dash", "IoT MQTT Panel") apontando para broker.hivemq.com:1883.
- O slide tem um painel "AO VIVO" com mqtt.js (unpkg) em wss://broker.hivemq.com:8884/mqtt, tópico `ari-aula6/turma/#`.
## Fontes
- https://www.f5.com/pt_br/glossary/mqtt · https://technav.ieee.org/topic/mqtt/ · https://tecnoblog.net/responde/o-que-e-o-protocolo-mqtt-saiba-como-funciona-o-padrao-de-comunicacao-usado-em-iot/ · https://pplware.sapo.pt/tutoriais/networking/mqtt-protocolo-de-comunicacao/ · https://developer.ibm.com/blogs/open-source-ibm-mqtt-the-messaging-protocol-for-iot/ · https://internetofthingsagenda.techtarget.com/definition/MQTT-MQ-Telemetry-Transport · https://www.rs-online.com/designspark/mqtt
- https://mosquitto.org/man/mqtt-7.html · https://activemq.apache.org/components/artemis/documentation/2.26.0/mqtt.html · https://hivemq.com/downloads/hivemq-ebook-mqtt-essentials.pdf
- https://influxdata.com/mqtt · https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html · https://test.mosquitto.org/ · https://hivemq.com/public-mqtt-broker · https://www.github.com/mqtt/mqtt.org/wiki/public_brokers
## Quiz (banco)
1. Quem distribui as mensagens? → broker  2. Modelo do MQTT → publicar/assinar  3. Porta → 1883
4. `casa/#` recebe `casa/quarto/luz`? → sim  5. MQTT nasceu para → oleodutos  6. Última msg guardada → retained
