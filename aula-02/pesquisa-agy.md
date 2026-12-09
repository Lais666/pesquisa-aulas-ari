# Guia Didático: Topologias de Rede para Iniciantes

> **Público-alvo:** Estudantes iniciantes de curso técnico em Informática, Redes de Computadores e Automação (linguagem simples, direta e sem jargões complicados).  
> **Fontes consultadas:** Cisco, IBM, Cloudflare, Wikipédia em Português, Alura, TecMundo, universidades e redes acadêmicas (USP, UFRJ, UFRN, Rede-Rio/RNP), além de consórcios técnicos internacionais (Thread Group, Connectivity Standards Alliance – Zigbee/Matter e TeleGeography).

---

## O que é Topologia de Rede? (Antes de começar)

Imagine que você precisa ligar vários aparelhos — computadores, celulares, impressoras, câmeras ou lâmpadas inteligentes — para que eles conversem entre si. **Topologia de rede** é simplesmente o **"mapa" ou o "desenho" de como esses aparelhos estão conectados** e de como os dados viajam de um ponto ao outro.

Segundo a **IBM** e a **Wikipédia**, dividimos esse mapa em duas visões simples:

1. **Topologia Física:** é o que você consegue **ver e tocar**. Mostra onde os cabos passam, onde ficam as tomadas de rede e como os roteadores ou *switches* estão ligados na sala ou no prédio.
2. **Topologia Lógica:** é o **caminho invisível que os dados realmente percorrem** por dentro dos cabos ou pelo ar (Wi-Fi). Às vezes, os cabos parecem formar uma estrela na parede, mas os dados circulam em fila como se fosse um anel.

Neste guia, você vai aprender as **5 principais topologias de rede**:
1. **Estrela (*Star*)**
2. **Barramento (*Bus*)**
3. **Árvore / Hierárquica (*Tree*)**
4. **Anel (*Ring*)**
5. **Malha (*Mesh*)** — incluindo **Wi-Fi Mesh doméstico** e **redes IoT como Zigbee e Thread**

---

## 1. Topologia em Estrela (*Star*)

### Definição simples
Na topologia em estrela, **todos os aparelhos se ligam individualmente a um único aparelho central** (chamado de *switch*, *hub* ou roteador). Nenhum computador fala diretamente com o vizinho: toda mensagem sai do computador, vai até o centro e o aparelho central entrega para o destinatário certo.

```text
      [PC 1]         [PC 2]
         \             /
          \           /
        [ Switch Central ]
          /           \
         /             \
   [Impressora]      [PC 3]
```

*(Glossário rápido: **Switch** é uma "caixa distribuidora inteligente" cheia de portas para cabos de rede. Ele lê o endereço da mensagem e envia só para o computador certo. O **Hub** era o modelo antigo e "burro", que gritava a mensagem para todo mundo.)*

### Analogia do dia a dia
Pense em uma **roda de bicicleta** ou em uma **central de táxis por telefone**:
- Cada raio da roda sai do aro (os computadores) e se encontra no cubo central (o *switch*).
- Ou pense em um professor na sala de aula respondendo dúvidas: se o Aluno A quer passar um recado para o Aluno B pela regra da sala, ele entrega o bilhete para o professor no centro, e o professor entrega ao Aluno B.

### Exemplos reais
- **Em casa:** O seu **roteador Wi-Fi** na sala é o centro da estrela. A TV da sala, o notebook, o celular e o videogame se conectam diretamente a ele (por cabo ou Wi-Fi).
- **Na escola:** Um **laboratório de informática** com 20 computadores, onde cada máquina tem um cabo azul saindo atrás do gabinete e indo direto até um *switch* de 24 portas dentro de um pequeno armário (*rack*).
- **Na empresa:** Cada **andar ou setor de um escritório** (RH, Financeiro, Vendas) tem um *switch* central ligando os computadores, telefones IP e impressoras daquela equipe.
- **Em IoT (Internet das Coisas):** Dispositivos Wi-Fi comuns (como uma câmera Wi-Fi ou uma tomada Wi-Fi tradicional) ou sistemas com **Hub central único** onde sensores falam diretamente com a central sem repassar sinal entre si.

### Vantagens e Desvantagens

| Vantagens | Desvantagens |
| :--- | :--- |
| **Fácil de encontrar defeitos:** se um PC parar, você já sabe exatamente qual cabo testar. | **Dependência total do centro:** se o *switch* ou roteador queimar, todo mundo fica sem rede. |
| **Fácil de expandir:** para ligar mais um computador, basta plugar um novo cabo em uma porta livre do *switch*. | **Gasta mais cabo:** cada máquina precisa de um cabo exclusivo indo até o centro (diferente do barramento). |
| **Sem brigas no cabo (com *switch*):** vários aparelhos conversam ao mesmo tempo sem que os dados batam de frente. | **Custo do equipamento central:** exige comprar um *switch* ou roteador com portas suficientes. |

### O que acontece se um cabo ou aparelho quebra?
- **Se quebrar o cabo de UM computador (ou o próprio computador):** **Apenas aquele computador sai da rede.** Todos os outros continuam navegando normalmente, como se nada tivesse acontecido.
- **Se quebrar o aparelho central (*switch* ou roteador):** **A rede inteira para na hora.** Ninguém consegue conversar com ninguém até o aparelho central ser trocado ou religado.

### Curiosidades com números e fonte
- **O limite mágico dos 100 metros:** Pelas normas internacionais de cabeamento estruturado (TIA/EIA-568 / IEEE 802.3), um cabo de rede metálico comum (**Cat5e** ou **Cat6**) usado em redes estrela pode ter no máximo **100 metros** de comprimento total (sendo até **90 m** dentro da parede/canaleta e **10 m** de cabos flexíveis nas pontas). Passando disso, o sinal enfraquece (*atenuação*) e a internet falha. *(Fonte: Padrões TIA/EIA-568 e guias de infraestrutura Ethernet).*
- **Velocidade nos cabos:** Um cabo **Cat5e** trabalha a até **100 MHz** e entrega **1 Gbps** (1.000 Mbps) em até 100 metros. Já o **Cat6** opera a até **250 MHz**, entregando **1 Gbps** em 100 m e até **10 Gbps** em distâncias curtas de **37 a 55 metros**. *(Fonte: Especificações Ethernet / TIA-568).*
- **Campeã absoluta nas redes locais:** Segundo a **Alura**, a **Wikipédia** e a **Cisco**, a estrela é hoje a topologia física mais usada no mundo dentro de casas, escolas e empresas.

### Quiz — Topologia em Estrela (3 perguntas)

1. **No laboratório da escola, o cabo de rede do Computador 7 foi pisado e arrebentou. O que acontece com os outros 19 computadores?**
   - *Resposta:* Continuam funcionando normalmente. Na topologia em estrela, o cabo quebrado isola apenas o Computador 7.
2. **Qual é o "ponto único de falha" (ponto fraco crítico) de uma rede em estrela?**
   - *Resposta:* O dispositivo central (*switch*, *hub* ou roteador). Se ele desligar ou queimar, toda a rede cai.
3. **Se você quiser ligar 12 computadores em estrela, de quantos cabos de rede você vai precisar até o *switch*?**
   - *Resposta:* 12 cabos (um cabo dedicado para cada dispositivo).

---

## 2. Topologia em Barramento (*Bus*)

### Definição simples
Na topologia em barramento, **todos os computadores são ligados em fila ao longo de um único cabo principal** (chamado de *barramento* ou *backbone*). Quando um computador envia uma mensagem, ela viaja por esse cabo único passando por todos os outros computadores, mas apenas o destinatário certo "abre" e lê o recado. Nas duas pontas do cabo principal existem peças especiais chamadas **terminadores**, que absorvem o sinal elétrico para ele não bater na ponta e voltar causando eco.

```text
[Terminador] ===+===========+===========+===========+=== [Terminador]
                |           |           |           |
              [PC 1]      [PC 2]      [PC 3]      [PC 4]
```

*(Glossário rápido: **Backbone** significa "espinha dorsal", o cabo principal que carrega os dados. **Terminador** é um tampão com resistência elétrica colocado nas pontas do cabo para "matar" o sinal no fim da linha e evitar interferência.)*

### Analogia do dia a dia
Pense em uma **estrada de mão única bem estreita com várias casas na beira** (ou em um **varal de roupas esticado**):
- Só passa um carro por vez na estrada principal. Se dois carros tentarem entrar ao mesmo tempo de casas diferentes, acontece uma **colisão** (batida) e os dois têm que dar ré e tentar de novo.
- Se uma árvore cair e interditar a estrada principal, **todas as casas ficam ilhadas**.

### Exemplos reais
- **Em casa:** **Não se usa mais** para rede de computadores doméstica (era comum nos anos 1980 e início dos anos 1990 com cabos coaxiais parecidos com o cabo de antena de TV). *Equivalente didático parecido no cotidiano:* antigas instalações de TV a cabo dividindo o mesmo fio coaxial por conectores "T", ou o barramento elétrico da própria casa.
- **Na escola:** Praticamente **obsoleta** nos laboratórios atuais; hoje aparece em museus de informática ou em laboratórios de demonstração didática de redes antigas (padrão *10BASE2*).
- **Na empresa:** Também **obsoleta** para computadores de escritório (substituída pela estrela). *Onde o conceito ainda vive:* dentro dos próprios computadores (os barramentos da placa-mãe, como USB e PCIe, funcionam com lógica de barramento) e em **automação industrial / automotiva**, como o barramento **CAN Bus** dentro de carros modernos, onde sensores e módulos eletrônicos compartilham um par de fios principal.
- **Em IoT / Automação:** Redes industriais cabeadas simples (como **RS-485 / Modbus** em fábricas ou prédios para medidores de energia e ar-condicionado), onde vários sensores ficam pendurados em um único par de fios em linha até o controlador.

### Vantagens e Desvantagens

| Vantagens | Desvantagens |
| :--- | :--- |
| **Muito barata no começo:** gasta bem menos cabo do que a topologia em estrela. | **Frágil demais:** se o cabo principal cortar em qualquer ponto, a rede inteira morre. |
| **Simples para poucas máquinas:** fácil de entender e montar em redes minúsculas do passado. | **Colisões e lentidão:** quanto mais PCs você coloca, mais gente disputa o mesmo fio e mais lento fica. |
| **Não exige *switch* central:** os cabos se conectavam com peças simples em formato de "T" (conector BNC). | **Difícil de achar o defeito:** se a rede cair, você precisa inspecionar o cabo inteiro de ponta a ponta. |

### O que acontece se um cabo ou aparelho quebra?
- **Se um computador desligar (sem cortar o cabo principal):** Os outros computadores continuam funcionando, desde que o conector "T" continue conectado no cabo principal.
- **Se o cabo principal (*backbone*) partir OU se alguém tirar um terminador da ponta:** **A rede inteira para na hora!** Sem o terminador, o sinal elétrico bate na ponta aberta e volta gerando "eco", travando todas as máquinas.

### Curiosidades com números e fonte
- **10BASE5 ("Cabo Grosso" / *Thicknet*, IEEE 802.3):** Usava um cabo coaxial tão rígido que era perfurado com um conector chamado **"vampiro"**. Alcançava **10 Mbps**, tinha comprimento máximo de **500 metros** por segmento e aceitava até **100 computadores** no mesmo cabo. *(Fonte: UFRN / Wikipédia / Padrão IEEE 802.3).*
- **10BASE2 ("Cabo Fino" / *Thinnet*, IEEE 802.3):** Mais barato e flexível, operava a **10 Mbps**, tinha limite de **185 metros** por segmento, aceitava no máximo **30 nós (computadores)** e exigia distância mínima de **0,5 metro** entre cada computador e **2 terminadores de 50 ohms ($\Omega$)** nas pontas (um deles aterrado). *(Fonte: USP / UFRN / Padrão IEEE 802.3).*
- **Por que morreu nos escritórios?** Porque bastava alguém chutar o cabo coaxial embaixo da mesa ou desencaixar o "T" de uma máquina para derrubar o andar inteiro da empresa! *(Fonte: Alura / IBM).*

### Quiz — Topologia em Barramento (3 perguntas)

1. **Para que servem os "terminadores" nas duas pontas de uma rede em barramento?**
   - *Resposta:* Para absorver o sinal elétrico no final do cabo e evitar que ele reflita de volta causando interferência ("eco") e derrubando a rede.
2. **Por que a rede em barramento fica muito lenta quando ligamos muitos computadores?**
   - *Resposta:* Porque todos compartilham um único cabo ao mesmo tempo. Isso aumenta a chance de **colisões de dados**, obrigando os computadores a esperar e reenviar as mensagens.
3. **Na antiga rede 10BASE2 (cabo coaxial fino), qual era o máximo de computadores permitidos no mesmo segmento e o limite de distância?**
   - *Resposta:* No máximo **30 dispositivos** e comprimento máximo de **185 metros**.

---

## 3. Topologia em Árvore / Hierárquica (*Tree*)

### Definição simples
A topologia em árvore **junta várias redes em estrela e as organiza em níveis de comando (hierarquia)**, como os galhos de uma árvore de cabeça para baixo. No topo fica um equipamento principal (a **raiz**, ou núcleo), que se liga a equipamentos intermediários (os **galhos**, ou distribuição), que por sua vez ligam as salas e computadores (as **folhas**, ou acesso).

```text
               [ Switch Principal (Raiz / Core) ]
                     /                    \
                    /                      \
       [Switch Bloco A]                  [Switch Bloco B]
         /         \                       /         \
      [PC 1]     [PC 2]                 [PC 3]     [PC 4]
```

*(Glossário rápido: **Hierarquia** significa organização por níveis de importância ou chefia — igual a diretoria → coordenação → salas de aula.)*

### Analogia do dia a dia
Pense no **organograma de uma escola** ou na **árvore genealógica da sua família**:
- No topo está o **Diretor** (Núcleo).
- Abaixo dele estão os **Coordenadores** de cada curso (Distribuição).
- Abaixo dos coordenadores estão as **Salas de Aula com os alunos** (Acesso).
- Se uma sala precisa mandar um documento para outra sala do mesmo bloco, o Coordenador resolve rápido; se for para outro prédio, sobe até o Diretor.

### Exemplos reais
- **Em casa:** Uma casa grande ou sobrado com **1 roteador principal** na sala (raiz), conectado por cabo a um **switch no 2º andar** (galho), que liga o PC do escritório, o videogame e a TV do quarto (folhas).
- **Na escola:** O modelo padrão de quase toda escola técnica ou faculdade! Um **servidor/switch central na sala de TI** (raiz) ligado por fibra óptica a um **switch em cada prédio ou laboratório** (galhos), e cada laboratório em estrela para os computadores dos alunos (folhas).
- **Na empresa:** Grandes escritórios com vários andares e filiais seguem o **Modelo Hierárquico de 3 Camadas da Cisco**: camada de **Núcleo (*Core*)**, **Distribuição** e **Acesso**.
- **Em IoT:** Grandes edifícios inteligentes (hospitais, shoppings, fazendas conectadas), onde sensores locais se ligam a *gateways* de andar/setor, que por sua vez enviam tudo para um servidor central de automação do prédio.

### Vantagens e Desvantagens

| Vantagens | Desvantagens |
| :--- | :--- |
| **Organizada e escalável:** fácil crescer a rede por setores, andares ou prédios sem virar bagunça. | **Risco na raiz:** se o equipamento do topo (raiz) quebrar, todos os galhos abaixo dele ficam isolados entre si. |
| **Problemas ficam isolados por bloco:** se der pane no Laboratório 2, o Laboratório 1 continua funcionando. | **Custo maior de equipamentos e cabos:** precisa de vários *switches* organizados em camadas e cabos de ligação rápida entre eles. |
| **Fácil de gerenciar e aplicar regras:** permite controlar segurança e internet por andar ou departamento. | **Configuração mais técnica:** em redes grandes, exige profissionais que saibam configurar VLANs e rotas entre camadas. |

### O que acontece se um cabo ou aparelho quebra?
- **Se quebrar o cabo de UM computador ("folha"):** Só aquele computador cai.
- **Se quebrar o *switch* de UM andar ou laboratório ("galho"):** Apenas aquele laboratório/andar perde rede; os outros blocos continuam funcionando normalmente!
- **Se quebrar o aparelho do topo ("raiz" / *Core*):** Os computadores de um mesmo bloco ainda podem se falar localmente, mas **os blocos deixam de se comunicar entre si e todo mundo perde o acesso à internet/servidor central**. (Por isso empresas usam dois equipamentos principais no topo para reserva!)

### Curiosidades com números e fonte
- **O padrão de ouro da Cisco em 3 camadas:** A Cisco popularizou o desenho hierárquico em árvore chamado **Three-Tier Campus Design** dividido exatamente em **3 camadas**: **Core** (Núcleo de altíssima velocidade), **Distribution** (Distribuição, onde ficam regras de segurança e filtros) e **Access** (Acesso, onde plugamos PCs, câmeras e pontos Wi-Fi). Em empresas médias, existe a versão enxuta chamada **Collapsed Core** (**2 camadas**, juntando Núcleo e Distribuição). *(Fonte: Cisco Validated Design / Cisco Press).*
- **Redes universitárias reais:** Universidades brasileiras como **USP, UFRJ, UFSC e UFF** estruturam seus campi internamente em estrelas por laboratório ligadas em arquitetura hierárquica por prédios até o núcleo central da universidade. *(Fonte: Documentação de redes acadêmicas e RNP/USP/UFRJ).*

### Quiz — Topologia em Árvore (3 perguntas)

1. **Quais são as duas topologias clássicas que dão origem à topologia em árvore?**
   - *Resposta:* A combinação de várias redes em **estrela** interconectadas em níveis hierárquicos (ou a um barramento/tronco principal).
2. **Na escola, o switch do Bloco B queimou. Os alunos do Bloco A ainda conseguem acessar o servidor que fica no Bloco A?**
   - *Resposta:* Sim! Na topologia em árvore, a falha em um "galho" (Bloco B) não derruba o funcionamento do outro galho (Bloco A).
3. **No Modelo Hierárquico de 3 camadas da Cisco, qual camada liga diretamente os computadores, impressoras e telefones dos usuários?**
   - *Resposta:* A camada de **Acesso (*Access Layer*)**.

---

## 4. Topologia em Anel (*Ring*)

### Definição simples
Na topologia em anel, **cada aparelho é ligado exatamente a dois vizinhos — um da esquerda e um da direita — formando um círculo fechado**. Os dados viajam em uma única direção (como um relógio), passando de máquina em máquina. Cada aparelho funciona como um "repetidor": ele lê o recado; se não for para ele, **reforça o sinal e passa para o próximo vizinho** até chegar ao destino.

```text
         [PC 1] --------> [PC 2]
           ^                |
           |                v
         [PC 4] <-------- [PC 3]
```

*(Glossário rápido: **Token** — ou "testemunha/bastão" — é um pacote especial que fica girando no anel. Só quem está segurando o token pode falar naquele instante, evitando confusão.)*

### Analogia do dia a dia
Pense em uma **brincadeira de roda passando um bastão** (ou em um **trem circulando em uma linha de metrô circular**):
- Só pode falar na roda quem estiver segurando o **microfone/bastão (*token*)**. Quando termina, passa para a pessoa da direita. Assim, ninguém fala ao mesmo tempo e não há gritaria.
- Porém, se a linha do metrô circular tiver um trilho quebrado em um único ponto (sem linha reserva), o trem inteiro trava e ninguém dá a volta.

### Exemplos reais
- **Em casa:** Hoje **não existe** em redes domésticas comuns. (No passado, só aparecia em configurações corporativas antigas ou entusiastas.)
- **Na escola:** **Não é mais usada** para ligar PCs de laboratório, mas é muito estudada na teoria e usada como exemplo de redundância.
- **Na empresa e em grandes cidades (onde ela brilha hoje!):** Embora o antigo *Token Ring* de escritório tenha morrido, a topologia em anel é **muito usada hoje em cabos de fibra óptica de operadoras de internet, grandes empresas e redes metropolitanas (MAN)**! Nesse caso, usa-se **Anel Duplo** (um cabo manda dados no sentido horário e o outro no sentido anti-horário como reserva). Um exemplo real no Brasil é a **Rede-Rio** (ligando a UFRJ, centros de pesquisa e campi no Rio de Janeiro por anéis de fibra óptica).
- **Em IoT / Indústria:** Muito usada em **automação industrial de alta precisão** (como protocolos Ethernet industriais em linha/anel como PROFINET MRP ou EtherCAT em fábricas com robôs), porque o tempo de resposta é previsível e um anel com redundância evita que uma máquina pare se um cabo romper.

### Vantagens e Desvantagens

| Vantagens | Desvantagens |
| :--- | :--- |
| **Zero colisões de dados:** como a vez de falar é organizada (por *token*), os pacotes não batem de frente. | **Anel simples é frágil:** se 1 cabo romper ou 1 PC apagar, o círculo abre e toda a rede para. |
| **Sinal renovado em cada parada:** cada aparelho regenera o sinal antes de passar adiante, cobrindo boas distâncias. | **Difícil mexer com a rede ligada:** no anel clássico, desligar ou adicionar uma máquina exigia parar a rede. |
| **Com anel duplo, vira super resistente:** se um cabo corta, os dados dão meia-volta pelo anel reserva em milissegundos. | **Mais lenta conforme cresce (no anel simples):** quanto mais nós no círculo, mais o dado precisa dar voltas para chegar. |

### O que acontece se um cabo ou aparelho quebra?
- **Em um Anel Simples (1 caminho só):** Se **um único cabo quebrar ou um aparelho desligar**, o circuito se abre e **a rede inteira para de funcionar** na mesma hora.
- **Em um Anel Duplo (com caminho reserva, como fibra óptica de operadora/FDDI):** Quando um cabo rompe em um ponto, os equipamentos detectam o corte e **fecham um "U" de retorno pelo anel secundário**, mantendo toda a rede funcionando quase sem ninguém perceber!

### Curiosidades com números e fonte
- **IBM Token Ring (IEEE 802.5):** A **IBM** lançou o padrão **Token Ring** em **outubro de 1985** rodando a **4 Mbps**, e depois lançou a versão de **16 Mbps** (padronizada entre **1988 e 1989**). Curiosidade técnica: fisicamente os cabos iam até uma caixa chamada *MSAU* (parecia estrela), mas logicamente os dados giravam em anel! *(Fonte: IBM / Wikipédia / Archives of IT / Museu Capixaba).*
- **FDDI a 100 Mbps:** Nos anos 1990, o padrão **FDDI** (*Fiber Distributed Data Interface*) usava **anel duplo de fibra óptica** a **100 Mbps** justamente para sobreviver se um cabo fosse cortado. *(Fonte: ULisboa / Padrão ANSI).*
- **Recuperação em 50 milissegundos (mais rápido que um piscar de olhos):** Os anéis de fibra óptica de telecomunicações (**SONET/SDH**) são projetados para desviar o tráfego para a rota reserva em **50 milissegundos (0,05 segundo)** ou menos se uma retroescavadeira cortar a fibra na rua — um piscar de olhos humano leva de 100 a 400 ms! *(Fonte: Wikipédia EN – Synchronous optical networking).*
- **Exemplo brasileiro em universidades:** A **Rede-Rio**, que interliga instituições como a **UFRJ**, opera com múltiplos anéis de fibra óptica na cidade do Rio de Janeiro (como o *Anel Fundão* e o *Anel Botafogo*) com capacidade de centenas de gigabits por segundo. *(Fonte: Rede-Rio – `rederio.br`).*

### Quiz — Topologia em Anel (3 perguntas)

1. **Em uma rede Token Ring clássica, o que evita que dois computadores transmitam dados ao mesmo tempo e causem colisão?**
   - *Resposta:* O uso do ***token*** (uma permissão digital que circula pelo anel; só transmite quem está com o *token* no momento).
2. **O que acontece em uma rede de anel simples se o terceiro computador da roda queimar?**
   - *Resposta:* A rede inteira para, porque o circuito fechado foi interrompido e os dados não conseguem continuar circulando.
3. **Por que as grandes operadoras de internet e redes universitárias (como a Rede-Rio) ainda usam anéis de fibra óptica com anel duplo?**
   - *Resposta:* Pela **redundância e velocidade de recuperação**: se um cabo romper, o sinal volta pelo anel secundário em milissegundos (até 50 ms no padrão SONET/SDH) sem derrubar a internet.

---

## 5. Topologia em Malha (*Mesh*)

### Definição simples
Na topologia em malha (*Mesh*), **os aparelhos têm vários caminhos ligados entre si**, formando uma teia. Em vez de depender de um único fio ou de um único centro, se uma ponte cair, os dados escolhem automaticamente outro caminho para chegar ao destino.

Ela existe em dois jeitos principais:
- **Malha Total (*Full Mesh*):** **Todo mundo** se liga diretamente a **todo mundo**. Máxima segurança, mas exige cabos demais.
- **Malha Parcial (*Partial Mesh*):** Só os aparelhos mais importantes têm vários caminhos extras; os outros têm menos ligações. É a mais usada na vida real!

```text
      [Nó A] ---------- [Nó B]
        |  \          /  |
        |   \        /   |
        |    \      /    |
        |     \    /     |
        |      \  /      |
        |       \/       |
        |       /\       |
      [Nó C] ---------- [Nó D]
   (Exemplo de Malha Total com 4 nós = 6 ligações)
```

### Analogia do dia a dia
Pense nas **ruas de um centro de cidade bem planejado (ou na teia de uma aranha)**:
- Se uma rua estiver interditada por uma obra ou acidente, o seu GPS (como o Waze ou Google Maps) **recalcula a rota na hora** e manda você virar na esquina anterior para contornar o bloqueio. Você chega ao mesmo destino por outro caminho, sem ficar preso para sempre!

### Exemplos reais (Casa, Escola, Empresa e IoT)

#### 1. Em Casa: Wi-Fi Mesh Doméstico
Em casas grandes, apartamentos com muitas paredes ou sobrados, um único roteador na sala (estrela) não chega com força até o quarto dos fundos.
- **Como funciona o Wi-Fi Mesh:** Você espalha **2 a 5 módulos** (nós) pela casa (por exemplo, kits como *TP-Link Deco*, *Intelbras Twibi*, *Huawei Mesh*, *Google Nest*). Eles conversam entre si formando uma malha sem fio (ou ligada por cabo) com **um único nome de Wi-Fi e uma única senha**.
- **Diferença para o repetidor baratinho:** O repetidor comum costuma criar outra rede (`MinhaCasa_EXT`) e corta a velocidade pela metade; o Wi-Fi Mesh entrega uma rede única e inteligente que joga o seu celular automaticamente para o módulo mais forte enquanto você anda pela casa (*roaming* contínuo).

#### 2. Na Escola e Universidades
- Em **campi grandes** (como UFRJ ou USP), vários pontos de acesso Wi-Fi e ligações entre prédios podem trabalhar com caminhos redundantes ou sistemas mesh sem fio para cobrir pátios, bibliotecas e áreas abertas sem pontos cegos.

#### 3. Na Empresa, Data Centers e na Própria Internet
- **Data centers e matrizes/filiais:** Roteadores centrais ligados em malha parcial ou total para que um banco ou hospital nunca saia do ar se uma operadora de fibra cair.
- **Cloudflare Mesh:** Soluções modernas de nuvem (como o *Cloudflare Mesh*) criam uma malha virtual criptografada pela internet conectando servidores, notebooks e celulares de empresas em vários países sem precisar puxar cabos físicos dedicados.
- **A própria Internet:** Os grandes provedores mundiais e cabos submarinos formam uma gigantesca malha parcial planetária.

#### 4. Em IoT (Casa Inteligente): Zigbee e Thread
Na automação residencial, lâmpadas, interruptores e sensores não usam Wi-Fi para tudo porque o Wi-Fi gasta muita bateria e congestiona o roteador. É aí que entram duas redes **Mesh nativas de baixo consumo**:

- **Zigbee:**
  - Cria uma teia automática dentro da casa onde **aparelhos ligados na tomada** (lâmpadas inteligentes, tomadas, interruptores) funcionam como **roteadores que repassam o sinal** uns para os outros.
  - **Sensores a bateria** (sensor de porta, temperatura, movimento) ficam na ponta da teia dormindo para economizar pilha e só acordam para enviar um alerta.
  - Precisa de um **Hub/Coordenador Zigbee** (como um Echo com hub integrado ou um hub dedicado) para traduzir os comandos para o seu celular.

- **Thread (a base do padrão Matter):**
  - É a evolução moderna criada para unificar a casa inteligente (padrão **Matter**, apoiado por Google, Apple, Amazon e Samsung).
  - Usa o **mesmo rádio do Zigbee** (padrão IEEE 802.15.4), mas já fala **IPv6 nativamente** — ou seja, cada lâmpada ou sensor ganha um "endereço de internet próprio", dispensando tradutores proprietários complicados!
  - Qualquer **Roteador de Borda (*Border Router*)** compatível (como um Google Nest Hub, Apple TV/HomePod ou roteador compatível) conecta a malha Thread à sua rede Wi-Fi. Se um roteador cair, outro assume automaticamente (*auto-reparação*).

### Vantagens e Desvantagens

| Vantagens | Desvantagens |
| :--- | :--- |
| **Resistência extrema (*self-healing*):** se um cabo ou aparelho quebrar, os dados dão a volta por outra rota automaticamente. | **Caríssima com cabos físicos:** em malha total cabeada, exige cabos e portas de rede em quantidade absurda. |
| **Sem ponto único de falha:** não depende de um único aparelho central mandando em tudo. | **Configuração mais complexa:** exige protocolos inteligentes de roteamento para decidir qual é o melhor caminho e evitar dados rodando em círculos. |
| **Cobertura gigante sem fio:** no Wi-Fi Mesh, Zigbee e Thread, quanto mais dispositivos você espalha, mais longe e mais forte o sinal chega. | **Latência por saltos:** se um sinal IoT precisar dar muitos "pulos" de lâmpada em lâmpada, pode haver um pequeno atraso de milissegundos. |

### O que acontece se um cabo ou aparelho quebra?
- **Se um cabo ou um nó intermediário quebrar:** **A rede NÃO cai!** Os dados simplesmente desviam pelo caminho vizinho alternativo (capacidade chamada de **auto-reparação** ou *self-healing*).
- **E no Zigbee / Thread?** Se você apagar na parede o interruptor de uma lâmpada que servia de ponte, os sensores procuram imediatamente outra lâmpada ou tomada inteligente por perto para continuar enviando mensagens ao Hub/Roteador de Borda.

### Curiosidades com números e fonte
- **A matemática explosiva dos cabos:** Na malha total (*Full Mesh*), o número de conexões segue a fórmula $\frac{n \times (n - 1)}{2}$ (onde $n$ é o número de aparelhos). Para ligar **5 computadores**, você precisa de **10 cabos**; para **10 computadores**, já saltam para **45 cabos**! Imagine um laboratório de 30 PCs: seriam **435 cabos**! Por isso não usamos malha total cabeada em salas de aula. *(Fonte: Boson Treinamentos / Hardware Magazine).*
- **Wi-Fi Mesh doméstico na prática:** Kits residenciais costumam usar de **2 a 5 módulos**, onde cada nó cobre cerca de **100 a 150 m²** (kits populares de 2 ou 3 unidades como TP-Link Deco cobrem facilmente **250 m² ou mais** dependendo do modelo e paredes). *(Fonte: TP-Link / TecMundo / Ekaza).*
- **Zigbee — números impressionantes:** Opera em **2,4 GHz** (padrão **IEEE 802.15.4**) a **250 kbps** (velocidade baixa de propósito para economizar bateria!), com alcance de **10 a 100 metros por salto** e capacidade teórica de até **65.535 nós** em uma única rede! *(Fonte: Connectivity Standards Alliance – `csa-iot.org` / Wikipédia).*
- **Thread — números do padrão:** Usa o mesmo rádio **IEEE 802.15.4** de **250 kbps** (alcance de **10 a 30 metros por salto**), suporta **mais de 250 dispositivos** em uma rede doméstica e até **32 roteadores ativos** na malha ao mesmo tempo, usando endereçamento **IPv6** via **6LoWPAN**. *(Fonte: Thread Group / Silicon Labs / OpenThread).*
- **A maior malha do mundo (Cabos Submarinos):** Segundo a **TeleGeography**, a malha global da internet conta com **mais de 600 sistemas de cabos submarinos** (cerca de **605 a 608 ativos** e mais de **100 planejados**), somando **mais de 1,5 milhão de km** no fundo dos oceanos (chegando perto de **1,8 milhão de km** com ramificações). O supercabo **2Africa**, por exemplo, tem cerca de **45.000 km**, e essa malha carrega cerca de **99% de todo o tráfego de internet entre continentes**! *(Fonte: TeleGeography Submarine Cable Map / Packet Dominance).*

### Quiz — Topologia em Malha (3 perguntas)

1. **Usando a fórmula $\frac{n(n-1)}{2}$, quantos cabos são necessários para ligar 6 servidores em uma malha total (*Full Mesh*)?**
   - *Resposta:* **15 cabos**, pois $\frac{6 \times (6 - 1)}{2} = \frac{6 \times 5}{2} = \frac{30}{2} = 15$.
2. **Em uma casa inteligente com rede Zigbee ou Thread, por que comprar lâmpadas ou tomadas inteligentes ligadas na energia melhora o sinal de sensores a bateria distantes?**
   - *Resposta:* Porque dispositivos ligados na tomada elétrica atuam como **roteadores/repetidores da malha**, recebendo e repassando o sinal adiante para alcançar sensores longe do Hub (enquanto sensores a bateria não repetem sinal para economizar energia).
3. **Qual a principal vantagem do Wi-Fi Mesh doméstico em comparação com um repetidor Wi-Fi comum?**
   - *Resposta:* O Wi-Fi Mesh mantém uma **única rede e senha** com transição automática (*roaming*) entre módulos e rotas inteligentes de comunicação entre eles, evitando as quedas bruscas de velocidade e redes duplicadas comuns em repetidores simples.

---

## Tabela Comparativa Rápida (Resumo para Prova!)

| Topologia | Como liga? | Se 1 cabo periférico quebra | Se o ponto/cabo principal quebra | Onde é mais usada hoje |
| :--- | :--- | :--- | :--- | :--- |
| **Estrela** | Todos em um *switch*/roteador central | Só aquele PC cai | A rede inteira cai | Casas, escolas, escritórios (LANs) |
| **Barramento** | Todos em 1 cabo único com terminadores | Só o PC (se o cabo principal ficar inteiro) | **A rede inteira cai** | Obsoleta em PCs; fios industriais/automotivos |
| **Árvore** | Estrelas ligadas em camadas hierárquicas | Só aquele PC cai | Isola o bloco ou desconecta os blocos entre si | Escolas, faculdades, grandes empresas |
| **Anel** | Em círculo, passando dados em sequência | No anel simples, **a rede inteira cai** | No anel duplo, desvia pela rota reserva | Fibra óptica de operadoras, redes metropolitanas e indústria |
| **Malha (Mesh)** | Vários caminhos ligados entre os nós | **Não cai** (desvia por outro caminho) | Não há um ponto único centralizador | Internet global, Data Centers, Wi-Fi Mesh, Zigbee e Thread (IoT) |

---

## Lista de Fontes e URLs Consultadas

Abaixo estão as referências diretas verificadas durante a pesquisa para aprofundamento em aula:

1. **IBM — What is network topology?**  
   https://www.ibm.com/think/topics/network-topology
2. **Cloudflare — What is the network layer? / Redes e Mesh**  
   https://www.cloudflare.com/learning/network-layer/what-is-the-network-layer/  
   https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/private-net/cloud-flarmesh/
3. **Cisco — Campus Network for High Availability Design Guide (Modelo Hierárquico / Árvore)**  
   https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Campus/HA_campus_DG/hacampusdg.html
4. **Cisco Press — Hierarchical Network Design Overview**  
   https://www.ciscopress.com/articles/article.asp?p=2202410&seqNum=4
5. **Alura — Conhecendo algumas topologias de rede**  
   https://www.alura.com.br/artigos/conhecendo-algumas-topologias-de-rede
6. **TecMundo — Portal de guias sobre redes Wi-Fi Mesh, roteadores e tecnologia**  
   https://www.tecmundo.com.br
7. **Wikipédia em Português — Artigos sobre Topologias de Rede**  
   - Geral: https://pt.wikipedia.org/wiki/Topologia_de_rede  
   - Estrela: https://pt.wikipedia.org/wiki/Rede_em_estrela  
   - Barramento: https://pt.wikipedia.org/wiki/Rede_em_barramento  
   - Anel: https://pt.wikipedia.org/wiki/Rede_em_anel  
   - Árvore: https://pt.wikipedia.org/wiki/Rede_em_%C3%A1rvore
8. **Wikipédia em Inglês — Synchronous Optical Networking (SONET – recuperação em 50 ms)**  
   https://en.wikipedia.org/wiki/Synchronous_optical_networking
9. **Universidades e Rede Acadêmica Brasileira — Rede-Rio (UFRJ / Centros de Pesquisa)**  
   https://rederio.br/
10. **Thread Group — Padrão Thread (Mesh IPv6 para IoT e Matter)**  
    https://www.threadgroup.org/
11. **Connectivity Standards Alliance (CSA) — Padrão Zigbee**  
    https://csa-iot.org/all-solutions/zigbee/  
    https://csa-iot.org/
12. **TeleGeography — Submarine Cable Map (Malha global de cabos submarinos)**  
    https://www.submarinecablemap.com/
