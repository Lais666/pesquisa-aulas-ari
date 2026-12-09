# Pesquisa — Aula 08: Por dentro de um dispositivo IoT (1)

Fonte: pesquisa web (WebSearch), dez/2026. Linguagem para leigos.

## 4.1 Unidades de medida
- **Bit** = menor informação: 0 ou 1 (desligado/ligado, como um interruptor).
- **Byte** = 8 bits. Com 8 bits há 256 combinações (0 a 255): dá para guardar uma letra (tabela ASCII, ex.: "A" = 65 = 01000001).
- Escada: 1 KB ≈ 1.000 bytes (uma página de texto curto) · 1 MB ≈ 1.000 KB (uma foto de celular ≈ 3 MB; uma música MP3 ≈ 4 MB) · 1 GB ≈ 1.000 MB (um filme ≈ 1–2 GB) · 1 TB ≈ 1.000 GB (HD externo).
- Em informática também se usa 1.024 (KiB, MiB…), mas para leigos ensinamos "mais ou menos mil".
- **Atenção:** velocidade de internet é em **bits** por segundo (Mbps, "b" minúsculo); arquivo é em **bytes** (MB, "B" maiúsculo). 100 Mbps ≈ 12,5 MB por segundo (divide por 8).
- Em IoT: uma leitura de temperatura ocupa poucos bytes; por isso o MQTT e os microcontroladores trabalham com KB.

## 4.2 Entradas e saídas (I/O)
- **Entrada (input):** traz informação do mundo para o dispositivo — botão, sensor de temperatura, sensor de luz (LDR), microfone, câmera, sensor de presença (PIR).
- **Saída (output):** o dispositivo age no mundo — LED, motor, relé (liga lâmpada/tomada), buzzer, tela/display.
- **Digital:** só 0 ou 1 (botão apertado/solto, LED aceso/apagado).
- **Analógico:** vários valores (luz, temperatura, potenciômetro). O ESP32 lê analógico de 0 a 4095 (12 bits); o Arduino Uno de 0 a 1023 (10 bits).
- **GPIO** = pinos de entrada/saída de uso geral da placa.

## 4.3 Processadores
- **Microcontrolador** (Arduino Uno, ESP32): um chip só com processador + memória + pinos de I/O; faz uma tarefa simples para sempre, gasta pouca energia, liga na hora.
- **Microprocessador / computador de placa única** (Raspberry Pi): processador potente em GHz, memória em GB, roda sistema operacional (Linux), câmera/IA.
- Comparação:
  - Arduino Uno: ATmega328P, 8 bits, 16 MHz, 2 KB de RAM, sem Wi-Fi, 5 V.
  - ESP32: dual-core 32 bits, até 240 MHz, ~520 KB de RAM, **Wi-Fi e Bluetooth integrados**, 3,3 V — o favorito do IoT.
  - Raspberry Pi 5: vários núcleos em GHz, 4 GB+ de RAM, roda Linux.
- Ciclo do programa: `setup()` (roda 1 vez) e `loop()` (repete para sempre): **lê entrada → decide → aciona saída**.

## Prática: Wokwi
- wokwi.com: simulador gratuito no navegador, sem placa e sem instalar nada.
- Exemplo Blink no ESP32: LED no pino 2, `pinMode(2, OUTPUT)`, no loop `digitalWrite(2, HIGH)`, `delay(500)`, `digitalWrite(2, LOW)`, `delay(500)`. Mudar o delay muda a velocidade da piscada.

## Fontes
- raspberry.tips — Raspberry Pi vs Arduino vs ESP32: https://raspberry.tips/en/raspberrypi-einsteiger/raspberry-pi-vs-arduino-vs-esp32-comparison
- All3DP — ESP32 vs Arduino: https://all3dp.com/2/esp32-vs-arduino-differences/
- Soldered — Arduino vs Raspberry Pi vs ESP32: https://soldered.com/blogs/learn/arduino-vs-raspberry-pi-vs-esp32-comparison
- JLCPCB — ESP32 vs Raspberry Pi: https://jlcpcb.com/blog/esp32-vs-raspberry-pi
- Espressif — tutorial Blink (Arduino-ESP32): https://docs.espressif.com/projects/arduino-esp32/en/latest/tutorials/blink.html
- Wokwi — guia ESP32: https://docs.wokwi.com/guides/esp32
