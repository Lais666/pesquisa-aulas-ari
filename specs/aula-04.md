# Spec — Aula 04: TCP/IP, a língua da internet
- Slide: `aula-04-tcpip/index.html` (16 slides). Reusa `aula.css`/`aula.js`.
- Pesquisa: `pesquisa-aulas-ari/aula-04/pesquisa-web.md`.
- Conteúdo: 2.1 protocolo/modelo (OSI 7 × TCP/IP 4), 2.2.1 TCP/IP com analogia dos Correios, TCP × UDP, história (1974→1983), prática ping/tracert.
- Interativos: "Envie sua mensagem" (digita texto → 4 etapas acendem → pacotes numerados com IP viajam por 3 rotas → 1 se perde; TCP reenvia e monta, UDP mostra buraco ███); terminal animado com ping/tracert.
- 5 quizzes + placar.

## Atualização 2026-12-09 · camada de motion
- Capa: envelope desce sem parar pelas 4 camadas, que pulam ao passar.
- Novo **O aperto de mão**: “Posso falar?” → “Pode!” → “Beleza, lá vai!” (SYN, SYN-ACK, ACK), depois os pacotes seguem.
- Nova **Corrida TCP x UDP**: 5 pedaços, o 3 se perde; UDP chega rápido com buraco, TCP pede de novo e completa. Reinicia limpa ao voltar ao slide. Total: 20 slides.
