# Placa de energia do d-BMO (uma face)

| Campo | Valor |
|---|---|
| Versão | 0.2 (2026-11-27) |
| Para quem | Tiago Batista, que fabrica a placa em casa (corrosão de uma face) |
| Ferramenta | EasyEDA Pro, projeto `dbmo`, placa `energia` (Schematic2 + PCB2) |
| Tamanho | 60,1 × 39,8 mm, contorno do Gerber (limite do Tiago: 70 × 70 mm) |
| Fonte das ligações | [`ligacoes.json`](ligacoes.json) |
| Estado | **Desenhada e roteada, 4 fios, sem curto** (`fios.py` sobre o Gerber exportado do EasyEDA). Nenhuma peça comprada, nada montado. Não corroer antes de fechar a seção 6 |

## 1. O que a placa faz

Liga a bateria ao d-BMO por um cabo de 7 vias a partir do J2 (seção 4) e recebe a carga por um
cabo de 2 vias no J3 (seção 4.1):

1. **Carrega a bateria por uma USB-C só de carga** (desde 2026-11-29). Uma plaquinha USB-C pronta,
   só de energia, presa na carcaça, liga pelo J3 à entrada do carregador (TP4056, net `VCHG`). A
   carga não passa pela DevKitC, e os dois USB-C da DevKitC ficam para dados e gravação.
2. **Alimenta o aparelho pela bateria**: bateria → trava (Q1) → diodo D2 → J2-1 → pino 5V da
   DevKitC → regulador de 3,3 V da própria DevKitC. Com o USB da DevKitC ligado, ela roda pelo
   USB e o D2 fica reverso.
3. **Trava liga/desliga** com o botão de energia da placa de botões da esquerda e o `POWER_HOLD` do firmware.
4. **Leitura da bateria** pelo divisor 100k/100k (`VBAT_SENSE`, ×2 no firmware), depois da trava:
   com o aparelho desligado o divisor não gasta nada.
5. **Estado do carregador** pelo `CHRG` do TP4056 (dreno aberto, em nível baixo durante a carga),
   ligado ao `CHG_STAT` com o pull-up interno do GPIO.

Sem a placa de energia, o d-BMO funciona só pelo USB da DevKitC.

## 2. Por que essa arquitetura

| Escolha | Motivo | Custo |
|---|---|---|
| Bateria direto no pino 5V da DevKitC, sem regulador próprio | O regulador de 3,3 V da DevKitC já existe; um buck-boost (o que `docs/hardware/POWER_ARCHITECTURE.md` recomenda) só existe em QFN, que não dá para soldar numa placa corroída em casa | Abaixo de ~3,5 V na bateria, o 3,3 V cai junto (regulador em dropout + 0,3 V do D2). Perde-se a cauda de descarga, ~10 % da carga (hipótese) |
| TP4056 (ESOP-8) | Passo de 1,27 mm cabe na isolação de 0,5 mm; tem `CHRG` em dreno aberto e entrada de NTC | Sem power-path: com o aparelho ligado durante a carga, o consumo sai da bateria e o TP4056 pode não encerrar a carga (fica em 4,2 V, sem sobrecarregar). Carregar com o aparelho desligado |
| USB-C de carga própria, por plaquinha pronta no J3 | A corrente de carga não passa pelo conector nem pelo caminho de 5V da DevKitC (a Espressif chama as formas de alimentar a DevKitC de "mutuamente exclusivas"); a carga não depende do pino 5V ter a tensão do USB; a porta de carga fica separada da de dados. O USB-C tem pads de 0,5 mm, que não saem na corrosão: vem pronto | Mais uma peça e um cabo de 2 vias; sem LED de carga (o estado só aparece na tela, com o aparelho ligado) |
| D2 (Schottky) entre a trava e o 5V | Impede o USB da DevKitC de empurrar corrente para a bateria pelo corpo do Q1, por fora do carregador | 0,3 V a menos na tensão de entrada do regulador |
| Trava com P-MOSFET (Q1) + N-MOSFET (Q2) | Dois transistores SOT-23 e três resistores; o firmware já espera `POWER_HOLD` ativo em alto e botão ativo em baixo | O botão precisa ficar apertado até o firmware segurar a trava (hipótese: menos de 0,5 s) |
| D1 da **placa de botões da esquerda** (1N4148 entre `POWER_BTN` e `PWR_KEY`) | Sem ele, com o aparelho desligado o GPIO sem alimentação grampeia o nó do botão em ~0,6 V, o que parece um aperto e liga o Q1 sozinho | O GPIO vê ~0,5 V com o botão apertado (limite de nível baixo: 0,83 V) |

## 3. Peças

| Ref | Peça | Valor | Pacote | Lado | Para quê |
|---|---|---|---|---|---|
| U1 | TP4056 | — | ESOP-8 | cobre (SMD) | Carregador de 1 célula, 4,2 V |
| R1 | Resistor | 2,43 kΩ (MFR-25, E96) | PTH | peças | `PROG`: corrente de carga = 1200 / R1 ≈ 490 mA. Trocar para 1,2 kΩ (1 A) com carregador de parede |
| R2 | Resistor | 5,6 kΩ | PTH | peças | Com o NTC de 10 kΩ da bateria: carga só entre ~6 °C e ~45 °C |
| C1, C2 | Capacitor eletrolítico | 10 µF / 25 V | PTH (5 mm, passo 2,0) | peças | Entrada (`VCHG`) e saída (bateria) do TP4056. Hipótese: pino 1 = positivo, conferir a serigrafia |
| J1 | Bateria | Barra 1×3, 2,54 mm | PTH | peças | `BAT+`, `GND`, NTC. O JST-PH (passo 2,0 mm) deixa 0,4 mm entre os pads, abaixo da isolação de 0,5 mm: a bateria entra por adaptador JST-PH → 2,54 mm ou fios crimpados |
| JP1 | Jumper | 2 pinos | PTH | peças | Fechar só se a bateria não tiver NTC (desliga a proteção de temperatura) |
| Q1 | P-MOSFET AO3401A | −30 V, −4 A | SOT-23 | cobre (SMD) | Trava: liga a bateria ao sistema |
| Q2 | N-MOSFET BSS138 | 50 V | SOT-23 | cobre (SMD) | `POWER_HOLD` segura o Q1 ligado |
| R3, R4 | Resistor | 100 kΩ | PTH | peças | Q1 desligado por padrão; `POWER_HOLD` em baixo no reset |
| D1 | 1N4148 | — | DO-35 | peças | Botão de energia puxa o gate do Q1 |
| D2 | Schottky SS34 | 3 A | SMA | cobre (SMD) | Sistema → pino 5V da DevKitC, sem volta |
| R5, R6 | Resistor | 100 kΩ | PTH | peças | Divisor da bateria |
| C3 | Capacitor | 100 nF | PTH | peças | No pino do ADC (S3-ADC-10) |
| J2 | Barra 1×8 | 2,54 mm | PTH | peças | Cabo para a placa-base e a placa de botões |
| J3 | Barra 1×2 | 2,54 mm | PTH | peças | Cabo da USB-C de carga: 1 = `VCHG`, 2 = `GND` |
| — | Plaquinha USB-C só de energia (fora da placa) | Com 5,1 kΩ em cada pino CC | — | carcaça | Porta de carga. Sem os dois resistores, carregador com cabo C-C não entrega tensão; conferir no anúncio. Só VBUS e GND vão ao J3 |

## 4. Conector J2 (cabo até a placa-base e a placa de botões)

Desde 2026-11-27 a CPU é uma placa-base com barras de pinos (`../placa-principal/README.md`, seção 4):
cada via do J2 vai num fio Dupont até a coluna certa da placa-base, menos o `PWR_KEY`, que vai ao
JE-5 da placa de botões da esquerda (o D1 e os fios do botão de energia, que fica na lateral da
carcaça, ficam lá).

| Pino | Net | Na placa de energia | Vai para |
|---:|---|---|---|
| 1 | `+5V` | Saída do D2 (bateria, depois da trava), que vai para o regulador da DevKitC | Placa-base JT·2 (pino 5V da DevKitC) |
| 2, 8 | `GND` | | Placa-base, qualquer GND (os dois fios juntam lá) |
| 3 | — | Sem ligação | — |
| 4 | `PWR_KEY` | Botão de energia (puxa a GND); liga o Q1 pelo D1 | Placa de botões da esquerda, JE-5 |
| 5 | `POWER_HOLD` | Gate do Q2 | Placa-base JB·18 (GPIO 2) |
| 6 | `VBAT_SENSE` | Divisor R5/R6 | Placa-base JT·8 (GPIO 9) |
| 7 | `CHG_STAT` | `CHRG` do TP4056 | Placa-base JT·11 (GPIO 8) |

## 4.1 Conector J3 (USB-C de carga)

| Pino | Net | Vai para |
|---:|---|---|
| 1 | `VCHG` | VBUS da plaquinha USB-C de carga |
| 2 | `GND` | GND da plaquinha USB-C de carga |

Fica na borda de baixo da placa (vista de cima), entre x = 31,7 e 34,3 mm: a posição foi escolhida
em 2026-11-29 rodando o Freerouting com o J3 em 8 lugares e ficando com o que deixou menos fios.

## 4.2 Rota e fios

Rota pelo Freerouting 2.5.0 só na camada de baixo (trilha 0,6 mm, isolação 0,5 mm, 2 mm de cobre
até a borda), importada no PCB2 pela API em 2026-11-29. Medido no Gerber exportado (`fios.md`):
isolação mínima de 0,52 mm; toda trilha com 0,6 mm, menos 26,7 mm com 0,45 mm (`BAT+`, `GND`,
`LATCH_G`, `PWR_KEY` e `VCHG`, junto dos pinos); cobre a 2,04 mm da borda no ponto mais perto.
`fios.md` lista 4 fios, todos necessários: W1 `BAT+` C2.1–U1.5, W2 `BAT+` C2.1–Q1.2, W3
`CHG_STAT` J2.7–U1.7 e W4 `GND` JP1.2–R4.2 (56 mm no total).

| Arquivo | O que é |
|---|---|
| `ligacoes.json` | Pino de cada peça → net |
| `esquematico.enet` | Netlist do Schematic2 (conferida: `../placa-principal/conferir_netlist.py esquematico.enet ligacoes.json`) |
| `gerber.zip` | Gerber do PCB2 (SMD na camada de baixo, junto com o cobre) |
| `cobre-espelhada.png` | Para o Tiago gravar (lado do cobre visto de frente, 1:1, 600 dpi) |
| `cobre-vista-de-cima.png` | Como o EasyEDA mostra |
| `lista-de-pecas.tsv` | Lista de peças exportada do PCB |
| `fios.md` | Fios, isolação, borda e trilhas finas (`../placa-principal/fios.py`) |

## 5. Como funciona

- **Ligar:** o botão puxa `PWR_KEY` a GND; pelo D1 o gate do Q1 desce e a bateria chega ao
  regulador da DevKitC. O firmware sobe, põe `POWER_HOLD` em alto (`PowerSubsystem::init()`,
  primeira coisa) e o Q2 passa a segurar o gate do Q1. O botão pode ser solto.
- **Desligar:** toque longo; o firmware espera o botão ser solto e põe `POWER_HOLD` em baixo. O
  R3 fecha o Q1. Corrente desligado: fuga do Q1 e do TP4056 (hipótese: poucos µA).
- **USB-C de carga ligada:** o TP4056 carrega a bateria (~490 mA). Com o aparelho desligado a
  carga termina sozinha; com ele ligado, o consumo sai da bateria ao mesmo tempo.
- **USB da DevKitC ligado:** a DevKitC roda pelo USB mesmo com a trava aberta; o D2 fica reverso.
  Esse USB não carrega a bateria.
- **Sem USB:** o TP4056 fica sem alimentação e dorme (não descarrega a bateria), e o divisor do NTC
  (R2) também fica sem tensão.

## 6. Pendente antes de fabricar

| # | Item | Situação | Como fechar |
|---|---|---|---|
| 1 | Pino 5V da DevKitC com USB ligado | **Fechado em 2026-11-29:** a carga saiu da DevKitC (USB-C própria no J3), então não depende mais desse pino ter a tensão do USB. Com o USB da DevKitC ligado, o D2 só precisa ficar reverso | — |
| 2 | Regulador da DevKitC em dropout | **Hipótese:** com 3,3–3,5 V na entrada ele entrega perto de 3,0–3,2 V (modelo não verificado, `DKC-12`) | Fonte de bancada no pino 5V de 3,0 a 4,2 V, medindo o 3V3 com o rádio ligado. Ajustar os limiares de bateria do firmware (hoje 3500/3300 mV) |
| 3 | Tempo do botão para ligar | **Hipótese:** o firmware segura a trava em menos de 0,5 s | Medir na placa montada |
| 4 | Pinos da bateria e NTC | **Pendente:** ordem dos fios do JST e o B do NTC (3435 ou 3950) | Ver a bateria comprada; trocar R2 se a janela de temperatura sair de 0–45 °C |
| 5 | Dissipação do TP4056 | **Hipótese:** a 500 mA a ilha térmica sem solda basta (o CI reduz a corrente sozinho acima de ~120 °C) | Se esquentar demais, furo na ilha para soldar por baixo |
| 6 | Regras do Tiago | **Decisão do desenho:** trilha de 0,6 mm (mínimo 0,4 mm) e isolação de 0,5 mm nesta placa. **Fato (`fios.md`):** 0,6 mm em quase tudo, 0,45 mm em 26,7 mm, isolação mínima de 0,52 mm. Com 0,8 mm o autoroteador não sai dos pinos do TP4056 (ESOP-8, passo 1,27 mm, pads de 0,6 mm) nem dos SOT-23 | Perguntar ao Tiago se 0,6 mm (e 0,45 mm junto do TP4056) sai na corrosão dele |
| 7 | Pino 6 do TP4056 | **Decisão do desenho:** o pad do STDBY (sem ligação) sai da pegada, para abrir passagem entre os pinos 5 e 7 | Editar a pegada no EasyEDA (Gabriel) |
| 8 | Corrente com USB de computador | **Hipótese:** pela USB-C de carga passa só a carga (~490 mA), dentro dos 500 mA de uma porta USB 2.0, mas no limite | Carregar com carregador de parede ou trocar R1 por 3 kΩ (400 mA) |
| 9 | EN da DevKitC | **Pendente:** supervisor de tensão no EN (`S3-PWR-10`) não foi incluído | Avaliar depois das medições do item 2 |
| 10 | Borda | **Fechado em 2026-11-27:** o contorno antigo (57,5 × 36,4 mm) deixava o cobre a 1,05 mm da borda. O Gabriel redesenhou o contorno do PCB2 (60,1 × 39,8 mm). Com a rota de 2026-11-29 (2 mm de borda), o cobre fica a 2,04 mm da borda no ponto mais perto | — |
| 11 | Fios | **Fato:** 4 fios (`fios.md`), todos necessários | Soldar W1 a W4 na montagem |
| 12 | Plaquinha USB-C de carga | **Decisão de 2026-11-29:** fica na base da carcaça, separada dos USB-C de dados (na lateral). **Pendente:** escolher o modelo (com 5,1 kΩ nos dois CC, só energia), o comprimento do cabo até o J3 e a moldura colorida com ícone em relevo que o README pede | Comprar e definir com a carcaça |
| 13 | Carga com o aparelho ligado | **Hipótese:** sem power-path, o TP4056 pode não encerrar a carga enquanto o aparelho consome; fica em 4,2 V, sem sobrecarga, mas desgasta a bateria com o tempo | Carregar desligado; medir a corrente no fim da carga com o aparelho ligado |
