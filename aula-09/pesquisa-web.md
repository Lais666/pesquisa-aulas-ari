# Pesquisa — Aula 09: Por dentro de um dispositivo IoT (2)

Fonte: pesquisa web (WebSearch), dez/2026. Linguagem para leigos.

## 4.4 Sensores (os sentidos da placa)
- **DHT11 / DHT22:** temperatura e umidade do ar; barato; conversa com a placa por um único pino digital.
- **LDR (resistor dependente de luz):** mede a luminosidade (sinal analógico). Usado em poste que acende sozinho.
- **PIR (piroelétrico):** detecta calor/infravermelho do corpo; sensor de presença (alarme, luz de corredor).
- **Ultrassônico HC-SR04:** mede distância pelo eco do som (como o morcego); nível de caixa d'água, sensor de ré.
- **Umidade do solo (capacitivo):** quanto de água tem na terra; irrigação automática.
- **MQ-2 (gás/fumaça):** detecta gás de cozinha e fumaça.
- Sensor pode ser **digital** (sim/não, ex.: PIR) ou **analógico** (vários valores, ex.: LDR).
- Caminho do dado: sensor → microcontrolador lê → Wi-Fi → MQTT/broker → painel no celular/nuvem (atividade do plano: Wokwi com sensor de temperatura publicando via MQTT).

## 4.5 Memórias
- **RAM:** memória de trabalho, rápida, **apaga quando desliga** (volátil). ESP32 ~520 KB; Arduino Uno 2 KB. Analogia: a mesa de estudo / a lousa.
- **ROM / Flash:** guarda o **programa** mesmo desligado (não volátil). Arduino Uno 32 KB de flash; ESP32 normalmente 4 MB. Analogia: o caderno onde a receita está escrita.
- **EEPROM:** pequena memória não volátil para **configurações** (senha do Wi-Fi, último estado do relé). Analogia: o post-it na geladeira.
- Siglas: RAM = memória de acesso aleatório; ROM = memória só de leitura; EEPROM = ROM apagável eletricamente.

## 4.6 Armazenamento
- **Cartão microSD:** guarda muitos dados no próprio aparelho (GB), por exemplo um arquivo CSV com leituras; funciona sem internet (data logger).
- **Nuvem / plataforma IoT** (ex.: Ubidots, ThingSpeak, broker + banco de dados): guarda “sem fim”, acessa de qualquer lugar, gera gráficos; precisa de internet.
- Estratégia comum: guarda no SD quando a internet cai e envia depois para a nuvem.

## Fontes
- UFES PET Elétrica — Projeto Arduino: https://peteletrica.ufes.br/wp-content/uploads/2020/08/projeto_arduino_seng.pdf
- UFC — TCC (DHT11, HC-SR04, solo, microSD): https://repositorio.ufc.br/bitstream/riufc/82215/1/2025_tcc_kssobreira.pdf
- PUC Goiás — Automação residencial de baixo custo: https://repositorio.pucgoias.edu.br/jspui/bitstream/123456789/1629/1/AUTOMA%c3%87%c3%83O%20RESIDENCIAL%20UMA%20PROPOSTA%20SIMPLES%20E%20DE%20BAIXO%20CUSTO.pdf
- UFMG ICA — TCC (plataforma IoT): https://www.ica.ufmg.br/tcc/2020/TCC-LeonardoNascimentoLima.pdf
- UTFPR — Robótica, aprendizagem e projetos: https://repositorio.utfpr.edu.br/jspui/bitstream/1/31330/4/roboticaaprendizagemprojetos_produto.pdf
