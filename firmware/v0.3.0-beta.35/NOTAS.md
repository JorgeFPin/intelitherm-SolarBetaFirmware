## 0.3.0-beta.35 — 2026-12-29

Correções depois da primeira noite com a beta.34 na placa, conferidas com o registo de dezembro
inteiro (`tests/soc_december.h`).

- **Estado de carga: o desvio da corrente.** De 5 a 15 de dezembro a bateria ficou cheia todos os dias
  e, mesmo assim, na conta saíam mais 2,8 Ah por dia do que entravam: a corrente do Victron traz
  ~0,12 A de descarga a mais. Em dias sem sol a contagem descia 10 % por dia em falta e chegou a 0 %
  com a bateria ainda a meio. Agora a placa mede esse desvio de uma carga completa à seguinte e soma-o
  só na contagem e na autonomia; os valores mostrados e os totais ficam como foram medidos. Com um
  Victron começa em 0,10 A (`VICTRON_BIAS_A`), nas outras fontes em zero. Fica guardado na placa,
  aparece nos eventos quando muda e no portal (Definições > Bateria).
- **Estado de carga ao amanhecer:** saltou de 67 % para 74 % às 8h45 sem ter entrado carga. Com o
  painel a dar qualquer coisa a tensão sobe, e isso já não conta como repouso. O mesmo ao fim da tarde,
  onde podia ir a 99 %. Para subir a percentagem pela tensão passam a ser precisas 4 horas sem sol.
- **LiFePO4 em descarga lenta:** os limites que a tensão impõe à contagem passam a ser os medidos na
  bateria real; os de catálogo puxavam a percentagem para baixo entre 13,05 e 13,10 V.
- **Bateria interna (LiPo):** ficou 2 horas a dizer "USB" sem cabo, porque entre 4,05 e 4,02 V desce
  muito devagar. Abaixo de 4,10 V sem subir, passa a "bateria".
- **Eventos:** os textos compridos já não ficam cortados (até 71 letras em vez de 55).
- **Exportação do registo (correção):** a coluna "fonte" saía vazia com o Victron BT (o nome
  `victron_bt` tem um traço em baixo, que a conversão para JSON recusava). O registo na placa estava
  certo, por isso os dias já guardados também passam a sair com a fonte.
