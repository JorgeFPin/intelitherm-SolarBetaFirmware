## 0.3.0-beta.34 — 2026-12-28

Pedido do Jorge: rever o programa todo, procurar erros no tratamento dos dados, melhorar funções e
gráficos, sem tirar nada.

**Correções nos dados**

- **Estado de carga da bateria.** Um arranque com a bateria a carregar lia a tensão do carregador
  como se fosse a da bateria em repouso e saltava para perto de 100 %; a partir daí a contagem
  andava à volta desse valor errado. Agora:
  - ao arrancar continua do valor guardado, se a tensão não o desmentir;
  - a tensão só acerta o estado de carga em repouso (sem carga nem descarga) ou, a descarregar
    devagar, quando sai da faixa possível para essa tensão. O acerto fica nos Eventos;
  - o valor guarda-se também antes de cada reinício pedido;
  - pode **acertar-se à mão**, de 0 a 100 % (portal, Definições; consola `bateria soc N`);
  - a conta faz-se em precisão dupla (com correntes pequenas perdia-se um pouco em cada segundo).
- **Totais** (Wh, Ah e tempo): sobrevivem a um reinício e a uma falha de energia (guardados de 15 em
  15 minutos). Antes recomeçavam do zero em cada arranque.
- **Alarmes da tensão** com bateria de 24 V: usavam os limites da de 12 V. No chumbo, o limite de
  cima passa a contar com a equalização.
- **Painel só com potência** (Victron BT): os gráficos e o registo punham 0 V e 0 A. Agora ficam
  vazios, e o ecrã e o portal dizem porquê. As linhas antigas do registo leem-se da mesma forma.
- **Bateria interna (LiPo):** reconhece o carregador já ligado no arranque (a beta.33 dizia "bateria"
  o tempo todo) e chega mais depressa a "bateria" quando se tira o cabo.
- **Autonomia**: usa a corrente dos últimos ~10 minutos, por isso já não salta com cada nuvem.
- **Mudança da hora**: os gráficos contam com os dias de 23 e de 25 horas.
- **Tempo ligado** certo depois de 49 dias.
- **Escala dos gráficos** do portal: a tensão mostrava "13, 13, 13"; agora 13,0 13,2 13,4.

**Mais leve**

- **Exportar o registo já não para a placa**: sai aos bocados, enquanto o ecrã e o toque continuam a
  funcionar, e até **366 dias** de cada vez (eram 31).
- ~23 kB de RAM interna livres, com uma só memória de trabalho (na PSRAM) para as respostas do portal.
- O Agora só redesenha a faixa onde os pontos andam; a lista de ficheiros do registo fica em memória
  e os ficheiros leem-se em blocos.

**Novo no ecrã**

- **Energia**: barras com o produzido e o consumido em cada dia (14 ou 30 dias) ou mês (12 meses), os
  totais de hoje, 7 e 30 dias, e os valores e o saldo da barra em que se tocar.
- **Agora**: a energia de hoje, e o círculo da bateria enche-se com o estado de carga.
- **Monitor**: uma linha com a energia de hoje.
- **Menu** de 16 mosaicos: mais a Energia, a saída (relé ou lâmpada), **Luz** (minutos sem toques até
  o ecrã escurecer; de origem nunca) e **Apagar** (o toque seguinte acende-o).
- **Avisos**: o botão do menu mostra quantos há por ver no Estado.
- **Eventos** com a data e a hora, e os textos compridos em duas linhas.
- No Estado, a percentagem da bateria; "sem sonda DS18B20" e "placa base não detetada" passam a
  informação em vez de aviso.

**Novo no portal**

- **Gráficos > Dias e Meses**: energia por dia (14, 30 ou 90 dias), por semana (1 ano) ou por mês, com
  a produção, o consumo e o que entrou e saiu da bateria, totais, média por dia, melhor dia e
  exportação em CSV e JSON.
- O **resumo de cada dia** (energia, pico, mínimos e máximos) fica guardado mesmo depois de o registo
  desse dia sair para dar espaço (`/log/dias.csv`; os dias antigos resumem-se sozinhos).
- **Acertar o estado de carga**, escurecer ou apagar o ecrã, aviso no topo, anel com o estado de carga
  no fluxo de energia.
- API: `GET /api/log/days`, `bat_soc` em `/api/setup`, `dim_min` e `off` em `/api/ui`, `alerts` e
  `bat.wh_net` em `/api/live`.

Testes no PC: novo `energy_bars` e mais casos nos do estado de carga, LiPo, registo, histórico, curva do
dia, médias e Victron BT. `tools/ui_preview` desenha os ecrãs do LCD no PC com o `ui.cpp` da placa.
