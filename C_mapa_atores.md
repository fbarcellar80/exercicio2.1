# C — Mapa de atores

> **Status:** concluído — Exercício 2.1 (CDIA-T1-2, Aula 03 — Diagnóstico de Serviço Público).
> Produzido a partir da sessão `/grill-me` registrada em [C_grill_transcript.md](C_grill_transcript.md) (8 rodadas, decisões Q1–Q36), tendo como contexto o relatório [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md). As referências `(Qn)` ao longo do texto indicam a decisão do grill que originou cada elemento.

## Serviço analisado

| Campo | Definição |
|---|---|
| **Serviço** | Seguro-Desemprego — modalidade **Trabalhador Formal** (Lei nº 7.998/1990) (Q8) |
| **Canal** | URA **CAIXA Cidadão — 0800 726 0207** (URA 24h/7d; humano em horário divulgado) |
| **Órgãos** | **Caixa Econômica Federal** (Agente Pagador do FAT; Agente Operador do FGTS) e **Ministério do Trabalho e Emprego — MTE** (concessão) |
| **Propósito (Passo 0)** | Diagnosticar a ***failure demand*** (Seddon, 2003) gerada pela **fragmentação de alçada Caixa × MTE**: chamadas "onde está meu benefício?" que a URA da Caixa **não tem competência para resolver**, produzindo ping-pong 0800 ↔ 158 e recontato (Q2) |
| **Recorte (b)** | **Núcleo** = a chamada (discagem → fim da ligação) + **laços de falha**: a **montante**, quem *gera* a falha (empregador/contador, eSocial, MTE, Dataprev, bases); a **jusante**, quem *absorve* o recontato (158, SINE/SRT, canais Caixa, ouvidorias, Justiça) (Q7) |
| **Subgrupos do cidadão** | **S1** com smartphone/gov.br · **S2** baixa literacia digital / sem conta · **S3** com pendência de origem (Q9) |

**Nota de método (Q1).** A metodologia de mapeamento segue os **Passos 0–5 dos slides da Aula 03** (Propósito → Listar atores concentricamente → Vozes críticas → Matriz de Mendelow → Incentivos e Resistências → Relações → Atores-chave e hipóteses) e suas **Armadilhas Comuns**. O PDF da Aula 02 não contém método de mapeamento de atores; dele vem a **ferramenta** (`/grill-me`, Design Tree de Brooks) usada para tomar as decisões.

**Legenda de evidência (herdada da v3 — Q4, Q25):**
`[V]` VERIFICADO — FONTE PRIMÁRIA · `[S]` FONTE SECUNDÁRIA / PENDENTE · `[H]` HISTÓRICO / VALIDAR EM CAMPO · `[I]` INTERPRETAÇÃO / ZONA CINZENTA

## Atores e papéis

### Inventário de atores (45 itens: 40 atores, 4 sistemas e 1 ator ausente)

Tipologia (Passo 1, slide 34): Usuário direto · Operador · Gestor/Decisor · Controle · Fornecedor · Intermediário · Normatizador/Judiciário · **Sistema** (Q31). Sistemas são nós do mapa, mas **ficam fora do Mendelow e do Passo 3**; o poder sobre eles pertence ao controlador indicado (Q15). Fornecedores privados sem fonte datada de 2026 aparecem como **papéis genéricos** (Q5).

| # | Ator | Anel | Tipologia | Papel na jornada | Momento na jornada | Mendelow | Chave? | Evidência |
|---|---|---|---|---|---|---|---|---|
| 1 | Trabalhador S1 (smartphone/gov.br) | Núcleo | Usuário direto | Liga quando o app/CTPS Digital mostra status que não entende | t=0 discagem; recontato | Manter informado | — | [V] modalidade; [I] subgrupo |
| 2 | Trabalhador S2 (baixa literacia/sem conta) | Núcleo | Usuário direto | Usa a URA como canal principal; saca em correspondente/agência | t=0; recontato | Manter informado | — | [V] modalidade; [I] subgrupo |
| 3 | Trabalhador S3 (pendência de origem) | Núcleo | Usuário direto | Tem vínculo/data errados na origem; a URA não resolve; reclama ou judicializa | t=0; pós-chamada (recontato) | Manter informado | **K8** | [V] erro de origem não corrigível pela URA (FAQ CAIXA); [I] subgrupo |
| 4 | URA CAIXA Cidadão (0800 726 0207) | Núcleo | Sistema | Triagem 24h/7d, consulta de status/calendário, transbordo ao humano | t=0 a fim da chamada | — (controlador: Caixa–VIGOV) | — | [V] canal; [H] horários |
| 5 | Operadoras de telecom (STFC/SMP) | Núcleo | Fornecedor | Transportam a chamada 0800 até a Caixa | t=0 | Monitorar | — | [V] |
| 6 | Operador N1 | Núcleo | Operador | Atende transbordo, consulta pagamento, abre protocolo; não defere benefício | durante | Manter informado | — | [V] competência; [H] escopo |
| 7 | Especialista N2/backoffice | Núcleo | Operador | Trata casos escalonados; também sem alçada de concessão | durante | Manter informado | — | [V] competência; [H] estrutura |
| 8 | Supervisor de ilha | Núcleo | Operador | Gere fila, pausas e escalonamentos da ilha | durante | Manter informado | — | [V] NR-17 Anexo II; [H] estrutura |
| 9 | Gestão operacional da contratada (QA + WFM) | Núcleo | Gestor/Decisor | Monitora qualidade (gravações) e dimensiona escalas | governança contínua | Manter informado | — | [V] NR-17; [H] estrutura (Q10) |
| 10 | Preposto da contratada | Núcleo | Gestor/Decisor | Representa a contratada perante a Caixa na execução contratual | governança contínua | Manter informado | — | [V] Lei 13.303/RLCC; [H] regras vigentes |
| 11 | Empresa de BPO (não identificada) | Núcleo | Fornecedor | Opera a fila do 0800 sob Lei 13.303/2016 e RLCC | governança contínua | Manter informado ⚑ | **K4** | [H] empresa/SLA não públicos; [I] incentivo de volume (Q19) |
| 12 | Fornecedor da plataforma de URA (não identificado) | Núcleo | Fornecedor | Provê a plataforma de URA/gravação | governança contínua | Monitorar | — | [H] não consta em fonte aberta |
| 13 | Empregador | Montante | Usuário direto (lado empregador) | Transmite requerimento e eventos (Empregador Web/SDWEB, eSocial, FGTS) | antes da chamada | Monitorar **⚠ fonte causal** | **K6** | [V] (Q17) |
| 14 | Contador/procurador | Montante | Intermediário | Executa a transmissão pelo empregador (e-CNPJ/e-CPF) | antes da chamada | Monitorar | — | [V] (Q12) |
| 15 | Empregador Web/eSocial | Montante | Sistema | Recebe o requerimento e os vínculos na origem | antes da chamada | — (controladores: MTE; RFB/Serpro na cogestão do eSocial) | — | [V] |
| 16 | MTE/SPT (Secretaria de Proteção ao Trabalhador) | Montante | Gestor/Decisor | **Concede** o benefício, opera o 158 e o recurso administrativo | antes e depois da chamada | Gerenciar de perto | **K1** | [V] |
| 17 | Dataprev | Montante | Fornecedor (público) | Processa o Seguro-Desemprego e repassa as informações de pagamento à Caixa | antes da chamada | Manter satisfeito | **K5** | [V] papel; [H] periodicidade (Q20) |
| 18 | Sistema SD Dataprev | Montante | Sistema | Cruza bases (eSocial, CNIS, CPF, FGTS) e gera o status consultado pela URA | antes da chamada | — (controlador: MTE; operador: Dataprev) | — | [V] papel; [H] lote × tempo real |
| 19 | INSS/CNIS | Montante | Gestor/Decisor | Detentor do CNIS (vínculos e remunerações) | antes da chamada | Monitorar | — | [V] |
| 20 | RFB/Serpro | Montante | Gestor/Decisor | CPF regular e cogestão do eSocial | antes da chamada | Monitorar | — | [V] |
| 21 | SGD/MGI (gov.br) | Montante | Gestor/Decisor | Identidade digital exigida no requerimento e nos apps | antes da chamada | Monitorar | — | [V] |
| 22 | Caixa–VIFUG (Agente Operador do FGTS) | Montante | Gestor/Decisor | Base de FGTS cruzada na verificação de vínculos | antes da chamada | Monitorar | — | [V] |
| 23 | Central 158 (MTE) | Jusante | Operador | Recebe as dúvidas de concessão que a URA não resolve; orienta o atendimento presencial | pós-chamada (recontato) | Manter informado | — | [V] canal; [H]/[S] tarifação por celular |
| 24 | SINE/SRT | Jusante | Operador | Atendimento presencial trabalhista (Estados/Municípios — Lei 13.667/2018; SRT do MTE) | pós-chamada | Manter informado | — | [V] |
| 25 | Agências Caixa | Jusante | Operador | Saque, troca de conta, atendimento presencial | pós-chamada | Monitorar | — | [V] |
| 26 | Correspondentes (lotéricas/CAIXA Aqui) | Jusante | Intermediário | Saque (Cartão do Cidadão) e balcão informal de informação | pós-chamada | Monitorar | — | [V] canal; [I] papel informacional (Q12) |
| 27 | Alô CAIXA / SAC 0800 726 0101 | Jusante | Operador | Suporte aos apps e reclamações; risco de ping-pong intra-Caixa | pós-chamada (recontato) | Monitorar | — | [V] canais; [I] ping-pong |
| 28 | Apps CAIXA Tem/Benefícios Sociais/CTPS Digital | Jusante | Sistema | Consulta de status, Poupança Social Digital, CTPS | antes e depois da chamada | — (controladores: Caixa; MTE na CTPS) | — | [V] |
| 29 | Advogados | Jusante | Intermediário | Patrocinam ações no JEF e na JT (Súmula 389); ganham com a complexidade | pós-chamada | Manter informado (resistência potencial) | — | [V] competências; [I] incentivo (Q12) |
| 30 | Justiça Federal/JEF | Jusante | Normatizador/Judiciário | Foro principal contra a União/Caixa sobre concessão/pagamento (CF, art. 109, I) | pós-chamada | Manter satisfeito | — | [V] |
| 31 | Justiça do Trabalho | Jusante | Normatizador/Judiciário | Indenização substitutiva contra o empregador (Súmula 389 do TST) | pós-chamada | Monitorar | — | [V] |
| 32 | Caixa–VIGOV | Governança | Gestor/Decisor | Dona do canal e do roteiro da URA; governa o mandato de Agente Pagador | governança contínua | Gerenciar de perto | **K2** | [V] |
| 33 | Gestor/fiscal do contrato (Caixa) | Governança | Gestor/Decisor | Fiscaliza SLAs e a execução do contrato de teleatendimento | governança contínua | Gerenciar de perto | **K3** | [V] Lei 13.303; [H] denominação no RLCC |
| 34 | CECOT | Governança | Gestor/Decisor | Centralizadora de contratações; o edital fixa as métricas (TMA × FCR) | ciclo de contratação | Manter satisfeito | — (nota em K3) | [V] DOU set/2026 |
| 35 | CODEFAT | Governança | Normatizador/Judiciário | Gere o FAT e edita as resoluções do programa | governança contínua | Manter satisfeito | — | [V] |
| 36 | AUDIT/CA/Comitê de Auditoria | Governança | Controle | 3ª linha da Caixa, vinculada ao CA (Lei 13.303, art. 9º, § 3º) | governança contínua | Manter satisfeito | — | [V] |
| 37 | TCU | Controle e vozes críticas | Controle | Auditou o serviço digital (Acórdão 1.621/2026) e os pagamentos indevidos (TC 006.464/2022-0) | governança contínua | **Gerenciar de perto (temporário)** | **K7** | [V] (Q18) |
| 38 | CGU | Controle e vozes críticas | Controle | Controle interno do Executivo; recebe PAINT/RAINT da Caixa | governança contínua | Manter satisfeito | — | [V]; [H] IN CGU 9/2018 |
| 39 | Senacon/Procons | Controle e vozes críticas | Normatizador/Judiciário | Fiscalizam o Decreto 13.135/2026 (SAC); incidência no CAIXA Cidadão controvertida | governança contínua | Manter satisfeito (poder condicional) | — | [V] decreto; [I] enquadramento |
| 40 | Ouvidoria CAIXA (0800 725 7474) | Controle e vozes críticas | Controle | 2ª instância de reclamação; prazo em conflito (10 dias úteis CMN × 30 dias Lei 13.460) | pós-chamada (recontato) | Manter informado | — | [V] normas; [I] conflito |
| 41 | Ouvidoria-Geral MTE/Fala.BR | Controle e vozes críticas | Controle | Reclamações sobre a concessão (Lei 13.460/2017) | pós-chamada (recontato) | Manter informado | — | [V] |
| 42 | DPU | Controle e vozes críticas | Intermediário (público) | Defende o trabalhador sem recursos no JEF | pós-chamada | Manter informado | — | [V] |
| 43 | Imprensa/jornalismo de dados | Controle e vozes críticas | Controle (social) | Expõe falhas (ex.: Capital Digital, 06/07/2026); pressão reputacional | episódico | Monitorar | — | [S] (Q11) |
| 44 | Sindicatos de teleatendimento | Controle e vozes críticas | Intermediário (representação trabalhista) | CCTs que embasam a repactuação; voz crítica sobre as condições da operação (ex.: SINTETEL) | governança contínua | Manter informado | — | [V] papel; [S] caso out/2026 |
| 45 | *Conselho de usuários (ausente)* | Controle e vozes críticas | Controle (social) | Instância prevista na Lei 13.460/2017; **não localizada** para este serviço | — | fora (ausente) | — | [I]/[H] validar existência (Q11) |

### Atores periféricos considerados e excluídos (Q21)

| Ator | Motivo da exclusão do mapa principal |
|---|---|
| Anatel | Regula a numeração 0800 e as redes; não interfere na causa da *failure demand* |
| ANPD | Relevante para a LGPD (voz, incidentes), não para o recontato |
| BCB | Pesa no conflito de prazo da Ouvidoria (já representado no ator 40), não na jornada |
| MPF · AGU/PGU | Atuação judicial residual; o laço de judicialização já está coberto por DPU/Advogados/JEF |
| SEST/MGI | Supervisão societária da Caixa, distante da operação da URA |
| SIT · MPT | Fiscalizam a NR-17 e mediam conflitos trabalhistas; efeito indireto via Sindicatos/BPO |
| Assistente Celeste · Facilita Brasil | Canais digitais do MTE paralelos à URA; entram em evolução futura do mapa |
| MDS/CadÚnico · MPA/RGP | Específicos do Seguro-Defeso → nota de variação abaixo |

### Variação por modalidade (Q32)

O mapa acima vale para o **Trabalhador Formal**. Nas demais modalidades, os seguintes atores entram ou mudam de papel:

| Modalidade | Atores adicionais / alterados |
|---|---|
| Empregado doméstico | Empregador doméstico (eSocial doméstico); exigência de 15 recolhimentos ao FGTS e 15 ao INSS (LC 150/2015, art. 26; `Condicoes_SDE.pdf`) [V] |
| Pescador artesanal (Seguro-Defeso) | MPA/RGP, MDS/CadÚnico, registro biométrico obrigatório; INSS/Central 135 apenas para residuais até 31/10/2025 (Lei 15.399/2026) [V] |
| Trabalhador resgatado | Auditoria-Fiscal do Trabalho (SIT/DETRAE) como **origem** do requerimento; 6 parcelas (Lei 15.455/2026) [V] |
| Bolsa Qualificação | Empregador (contrato suspenso para curso) [V]; a instituição de qualificação **não** está detalhada na v3 → [H] validar |

## Relações e interesses

### Passo 2 — Matriz de Mendelow (Poder × Interesse) (Q14–Q20)

- **Poder** = capacidade de **eliminar ou alterar a causa** da *failure demand* (por norma, orçamento, contrato, sistema ou veto), incluindo **poder latente**.
- **Interesse** = quanto o ator é **afetado** pelo recontato ou **cobrado** por reduzi-lo.
- Sistemas e o ator ausente ficam fora da matriz (Q15).

| | **Baixo interesse** | **Alto interesse** |
|---|---|---|
| **Alto poder** | **Manter satisfeito:** CODEFAT (norma do FAT) · CECOT (o edital fixa as métricas) · **Dataprev** (controla latência e qualidade do status, mas o recontato não lhe custa nada — Q20) · CGU · AUDIT/CA · Justiça Federal/JEF (poder caso a caso) · Senacon/Procons (poder condicional ao enquadramento híbrido [I]) | **Gerenciar de perto:** **MTE/SPT** (concede, é dono do 158, cobrado pelo TCU) · **Caixa–VIGOV** (dona do canal e do custo do 0800) · **Gestor/fiscal do contrato** (as métricas do SLA decidem se o recontato é medido) · **TCU** — *temporário*, enquanto durar o monitoramento do Acórdão 1.621/2026 (Q18) |
| **Baixo poder** | **Monitorar:** **Empregador ⚠ fonte causal** (Q17) · Contador/procurador · INSS/CNIS · RFB/Serpro · SGD/MGI · Caixa–VIFUG · Operadoras de telecom · Fornecedor da plataforma de URA · Agências Caixa · Correspondentes · Alô CAIXA/SAC · Justiça do Trabalho · Imprensa/jornalismo de dados | **Manter informado:** Trabalhador S1/S2/S3 · Operador N1 · Especialista N2 · Supervisor de ilha · Gestão operacional da contratada · Preposto · **Empresa de BPO ⚑** (Q19) · Central 158 · SINE/SRT · Ouvidoria CAIXA · Ouvidoria-Geral MTE · DPU · Advogados (resistência potencial) · Sindicatos de teleatendimento |

> **⚠ Limitação do modelo (Q17).** O Empregador, que é a **principal fonte causal** da *failure demand* (erro de origem no Empregador Web/eSocial), cai em "Monitorar", porque o Mendelow mede influência sobre o *serviço*, não *causalidade* sobre o problema. Por isso ele é mantido como ator-chave (K6) apesar do quadrante. Os slides 36 e 44 da Aula 03 alertam que o modelo é "ponto de partida, não receita".

### Passo 3 — Incentivos e resistências (Q22–Q25)

Todas as células são **[I] INTERPRETAÇÃO** por padrão. Os fatos que as sustentam e vêm da v3 estão marcados [V].

| Ator | Ganha hoje com o serviço quebrado (Manutenção) | Perderia com a mudança (Resistência) | Ganharia com a mudança (Alavanca) | Métrica que o governa |
|---|---|---|---|---|
| **MTE/SPT** | O custo das dúvidas de status é **absorvido pelo 0800 da Caixa** (externalização) | Teria de responder por status em tempo real e expor erros de concessão | Cumprir o Acórdão 1.621/2026 (eSocial + base de conhecimento integrada aos canais) [V]; menos judicialização | Prazo de 180 dias do TCU; deferimento automático |
| **Caixa–VIGOV** | Pode encerrar com "procure o MTE/158": um beco sem saída que **não é responsabilidade legal dela** | Não pode assumir a resolução: não tem alçada legal para deferir [V], e a integração custa | Menos volume no 0800 → menor custo contratual e menos reclamações na Ouvidoria/Procon | Custo por chamada; volume; índice de reclamações |
| **Gestor/fiscal do contrato** | O contrato fica "verde" por TMA e nível de serviço **mesmo com recontato alto** | Pôr FCR/recontato no SLA expõe a falha e força repactuação (RLCC) | Indicador de qualidade real, que defende o contrato perante AUDIT/TCU | TMA; nível de serviço; abandono |
| **TCU** | — (não ganha com a falha) | O **foco antifraude** (29.535 pagamentos indevidos — TC 006.464/2022-0 [V]) estimula bloqueios e controles que **geram** *failure demand* ("medo da auditoria", slide 45) | Cumprimento das determinações; serviço digital auditável | Pagamentos indevidos; cumprimento de acórdãos |
| **Empresa de BPO** ⚑ | Se a remuneração é por volume, **recontato é receita** | Perderia receita com a queda de chamadas | Contrato por resultado (bônus por FCR) | TMA; ocupação; nível de serviço |
| **Empregador** ⚠ | O erro de origem **não lhe custa nada**: o custo recai sobre o trabalhador e a URA | Validação prévia no envio = mais trabalho | Menor risco de indenização substitutiva (Súmula 389 do TST [V]) | **Nenhuma**: não recebe retorno sobre o erro |
| **Dataprev** | Latência do status não penalizada no contrato | Investir em API em tempo real sem contrapartida | Novos serviços contratados (precedente Facilita/UNA [V]) | SLA com o MTE (falhas de governança contratual MTE–Dataprev apontadas pelo TCU [V]) |
| **Trabalhador S3** | Nada | — | Resolução no 1º contato | Número de ligações até resolver (**invisível hoje**) — sua alavanca é judicializar ou reclamar na Ouvidoria/Procon (Q24) |

### Passo 5 — Atores-chave (Q26)

Critério: poder de **bloquear (B)** ou **viabilizar (V)** a mudança.

| # | Ator-chave | B/V | Por que é chave |
|---|---|---|---|
| K1 | MTE/SPT | B+V | Detém a alçada de concessão; dono do 158; alvo do Acórdão 1.621/2026 |
| K2 | Caixa–VIGOV | B+V | Dona do canal e do roteiro da URA; arca com o custo do recontato |
| K3 | Gestor/fiscal do contrato (Caixa) | B+V | Define o que é medido (TMA × FCR). *Nota: a métrica nasce no edital da CECOT.* |
| K4 | Empresa de BPO | B | Executa a operação; incentivo de volume hipotético [I] |
| K5 | Dataprev | B+V | Controla a latência e a qualidade do status |
| K6 | Empregador ⚠ | B | Fonte causal do erro de origem |
| K7 | TCU | V (e B indireto) | Poder ativo via Acórdão 1.621/2026; o foco antifraude pode endurecer bloqueios |
| K8 | Trabalhador S3 | V | Agente da judicialização e da reclamação, o sinal mais caro da falha |

### Passo 5 — Hipóteses do diagnóstico (Q27–Q28)

Todas as hipóteses são **[I] INTERPRETAÇÃO**. As métricas de teste seguem o Framework de Métricas da Aula 03 (slide 20), com **pelo menos uma por dimensão**.

> **Tese central — H1 (Q28):** a URA da Caixa é, ao mesmo tempo, o lugar onde a *failure demand* **aparece** e um ator que **não tem alçada** para resolvê-la. Isso viola os princípios #5 (agnosticismo organizacional) e #8 (sem becos sem saída) de Lou Downe. H2 e H3 são causas a montante que alimentam H1.

| H | Hipótese | Atores | Métrica de teste (dimensão) |
|---|---|---|---|
| **H1 — Alçada fragmentada** ★ | A URA recebe dúvidas de **concessão** que não pode resolver, responde "procure o MTE/158" e gera recontato em ping-pong | K1, K2, K8 | % de chamadas "status/concessão" encaminhadas ao 158; **taxa de recontato em 7 dias** (Volume/composição) |
| **H2 — Erro de origem sem retorno** | O erro do empregador no Empregador Web/eSocial bloqueia o pedido; o empregador não paga nada e não aprende | K6, K1, K8 | % de requerimentos com divergência cadastral; **lead time** até a correção (Eficiência temporal) |
| **H3 — Status defasado** | O repasse Dataprev→Caixa (possivelmente em lote) faz a URA informar status desatualizado, e o cidadão religa | K5, K1, K2 | Defasagem status URA × gov.br; **FCR** das chamadas de status (Qualidade/resolução) |
| **H4 — Métrica contratual cega** | SLA por TMA/nível de serviço e BPO pago por volume: incentivo para encerrar rápido, nenhum para resolver | K3, K4 | FCR × TMA por operador; existência de FCR no contrato via LAI (Qualidade + **custo por transação**) |
| **H5 — Controle que gera fricção** | A pressão antifraude do TCU sobre o MTE produz cruzamentos/bloqueios mais rígidos, e mais pendências chegam à URA | K7, K1 | Taxa de bloqueio por cruzamento de bases; **taxa de judicialização** no JEF (Custo/judicialização) |
| **H6 — Dependência de intermediários** | O S3 só resolve recorrendo ao contador do ex-empregador, a advogado ou à DPU: "a transformação falhou" (slide 24) | K8, K6 | **% de casos resolvidos via terceiro** (Acesso/inclusão) |

## Diagrama

### Legenda dos tipos de relação (Q29)

| Seta | Tipo de relação |
|---|---|
| `-.->` tracejada | **Recontato / failure demand** (laços H1, H6 e judicialização) |
| `-->` simples | Atendimento/roteamento, **dados**, **norma**, **contrato** ou **$ financeira**, conforme o prefixo do rótulo |
| `==>` grossa | **Controle / fiscalização** |
| `--o` círculo | Relação **condicional ou reputacional** (Senacon, Imprensa, Conselho ausente) |
| contorno grosso | Ator-chave (K1–K8) |

### D1 — Visão geral: mapa de influência em anéis de cebola (Q13, Q30)

```mermaid
flowchart LR
  subgraph NUC["Núcleo da chamada"]
    S1["Trabalhador S1<br/>smartphone/gov.br"]
    S2["Trabalhador S2<br/>baixa literacia/sem conta"]
    S3["Trabalhador S3<br/>pendência de origem — K8"]
    TEL["Operadoras de telecom"]
    URA[["URA CAIXA Cidadão<br/>0800 726 0207"]]
    N1["Operador N1"]
    N2["Especialista N2/backoffice"]
    SUP["Supervisor de ilha"]
    GOP["Gestão operacional<br/>QA + WFM"]
    PREP["Preposto da contratada"]
    BPO["Empresa de BPO<br/>não identificada — K4"]
    FURA["Fornecedor da plataforma<br/>de URA — não identificado"]
  end

  subgraph MON["Montante — gera a falha"]
    EMP["Empregador ⚠ — K6"]
    CONT["Contador/procurador"]
    EWS[["Empregador Web/eSocial"]]
    MTE["MTE/SPT — K1"]
    DPREV["Dataprev — K5"]
    SD[["Sistema SD Dataprev"]]
    INSS["INSS/CNIS"]
    RFB["RFB/Serpro"]
    SGD["SGD/MGI gov.br"]
    VIFUG["Caixa–VIFUG<br/>Agente Operador FGTS"]
  end

  subgraph JUS["Jusante — absorve o recontato"]
    C158["Central 158 MTE"]
    SINE["SINE/SRT"]
    AG["Agências Caixa"]
    CORR["Correspondentes<br/>lotéricas/CAIXA Aqui"]
    ALO["Alô CAIXA / SAC"]
    APPS[["Apps CAIXA Tem/Benefícios<br/>Sociais/CTPS Digital"]]
    ADV["Advogados"]
    JEF["Justiça Federal/JEF"]
    JT["Justiça do Trabalho"]
  end

  subgraph GOV["Governança / Contrato"]
    VIGOV["Caixa–VIGOV — K2"]
    GFC["Gestor/fiscal do contrato — K3"]
    CECOT["CECOT"]
    CODEFAT["CODEFAT"]
    AUDIT["AUDIT/CA/Comitê de Auditoria"]
  end

  subgraph CTRL["Controle e vozes críticas"]
    TCU["TCU — K7"]
    CGU["CGU"]
    SENA["Senacon/Procons"]
    OUVC["Ouvidoria CAIXA"]
    OUVM["Ouvidoria-Geral MTE/Fala.BR"]
    DPU["DPU"]
    IMP["Imprensa/jornalismo de dados"]
    SIND["Sindicatos de teleatendimento"]
    CONS["Conselho de usuários<br/>AUSENTE"]
  end

  %% Recontato / failure demand
  S1 -.->|"liga / religa"| URA
  S2 -.->|"liga / religa"| URA
  S3 -.->|"liga / religa"| URA
  URA -.->|"H1: procure o MTE"| C158
  N1 -.->|"H1: procure o MTE"| C158
  C158 -.->|"H1: procure a Caixa"| URA
  URA -.->|"ping-pong intra-Caixa"| ALO
  S3 -.->|"reclamação"| OUVC
  S3 -.->|"reclamação"| OUVM
  S3 -.->|"H6: pede correção"| CONT
  S3 -.->|"H6: busca defesa"| DPU
  S3 -.->|"H6: contrata"| ADV
  DPU -.->|"ação"| JEF
  ADV -.->|"ação"| JEF
  ADV -.->|"Súmula 389 vs. empregador"| JT

  %% Atendimento / roteamento
  TEL -->|"transporte da chamada"| URA
  URA -->|"transbordo"| N1
  N1 -->|"escalonamento"| N2
  SUP -->|"supervisão"| N1
  GOP -->|"QA / escala"| N1
  C158 -->|"encaminha presencial"| SINE
  S1 -->|"consulta"| APPS
  S2 -->|"saque"| CORR
  S2 -->|"saque"| AG

  %% Dados
  EMP -->|"contrata"| CONT
  CONT -->|"dados: requerimento"| EWS
  EMP -->|"dados: eventos eSocial"| EWS
  EWS -->|"dados — H2 erro de origem"| SD
  INSS -->|"dados: CNIS"| SD
  RFB -->|"dados: CPF"| SD
  VIFUG -->|"dados: FGTS"| SD
  SD -->|"dados: status — H3"| URA
  SGD -->|"dados: autenticação"| APPS

  %% Normativa
  CODEFAT -->|"norma: resoluções"| MTE
  SENA --o|"norma condicional: Decreto 13.135"| VIGOV

  %% Contratual
  MTE -->|"contrato"| DPREV
  DPREV -->|"opera"| SD
  MTE -->|"opera"| C158
  MTE -->|"convênio Lei 13.667"| SINE
  CECOT -->|"contrato: edital"| BPO
  GFC -->|"contrato: SLA — H4"| BPO
  PREP -->|"responde pela execução"| GFC
  VIGOV -->|"contrato"| FURA
  FURA -->|"plataforma"| URA
  VIGOV -->|"dona do canal/roteiro"| URA
  BPO -->|"emprega"| N1
  BPO -->|"emprega"| N2
  BPO -->|"emprega"| SUP
  BPO -->|"emprega"| GOP
  BPO -->|"designa"| PREP
  SIND -->|"CCT / repactuação"| BPO

  %% Financeira
  CODEFAT -->|"$ recursos do FAT"| VIGOV
  VIGOV -->|"$ pagamento"| AG
  VIGOV -->|"$ pagamento"| CORR
  VIGOV -->|"$ Poupança Social Digital"| APPS

  %% Controle / fiscalização
  TCU ==>|"Acórdão 1.621/2026 — H5"| MTE
  CGU ==>|"controle interno"| MTE
  CGU ==>|"PAINT/RAINT"| VIGOV
  AUDIT ==>|"3ª linha"| VIGOV
  JEF ==>|"sentença"| MTE
  OUVC -->|"recomendação"| VIGOV
  OUVM -->|"recomendação"| MTE
  IMP --o|"pressão reputacional"| MTE
  IMP --o|"pressão reputacional"| VIGOV
  CONS --o|"previsto Lei 13.460 — validar"| VIGOV

  classDef chave stroke-width:4px
  classDef ausente stroke-dasharray:5 5
  class S3,BPO,EMP,MTE,DPREV,VIGOV,GFC,TCU chave
  class CONS ausente
```

### D2 — Zoom na tese H1: o laço causa → recontato → judicialização (Q28, Q30)

```mermaid
flowchart LR
  EMP["Empregador ⚠ — K6"] -->|"1. erro no eSocial — H2"| EWS[["Empregador Web/eSocial"]]
  EWS -->|"2. pendência / bloqueio"| SD[["Sistema SD Dataprev"]]
  SD -->|"3. status defasado — H3"| URA[["URA CAIXA Cidadão"]]
  S3["Trabalhador S3 — K8"] -.->|"4. liga"| URA
  URA -->|"5. transbordo"| N1["Operador N1"]
  N1 -->|"6. escalona"| N2["Especialista N2/backoffice"]
  N2 -.->|"7. sem alçada: procure o MTE"| C158["Central 158 MTE"]
  C158 -.->|"8. procure a Caixa"| URA
  C158 -->|"9. registra / encaminha"| MTE["MTE/SPT — K1"]
  S3 -.->|"10. reclama"| OUV["Ouvidorias CAIXA / MTE"]
  S3 -.->|"11. judicializa"| JEF["Justiça Federal/JEF"]
  JEF ==>|"12. sentença"| MTE

  classDef chave stroke-width:4px
  class EMP,S3,MTE chave
```

**Leitura do D2.** A falha nasce **fora** da chamada (passos 1–3: H2 e H3). Ela aparece na URA, que **não pode** resolvê-la (passos 4–8, o ping-pong de H1), e termina no canal mais caro, a judicialização (passos 10–12, H5/H6). Nenhum ator do laço é medido pelo número de voltas que o S3 dá (Passo 3).

## Rastreabilidade das decisões do grill

| Decisão | Resposta | Onde foi aplicada |
|---|---|---|
| Q1 Base metodológica | Sim — Aula 03 Passos 0–5; Aula 02 como ferramenta | Nota de método |
| Q2 Propósito | (a) *Failure demand* / alçada fragmentada; sem lente de inclusão | Serviço analisado; tese H1 |
| Q3 / Q3′ Formato | Formato B ampliado completo | Estrutura deste documento |
| Q4 Rótulos de evidência | Sim | Coluna Evidência; legenda |
| Q5 Fornecedores sem fonte | Papéis genéricos | Atores 11 e 12 |
| Q6 Transcript | Escrito pelo Claude, meta ≥ 8 rodadas | C_grill_transcript.md |
| Q7 Recorte | (b) Núcleo + laços de falha | Anéis Montante/Jusante |
| Q8 Modalidade | (b) Formal + nota de variação | Variação por modalidade |
| Q9 Subgrupos | S1, S2, S3 | Atores 1–3 |
| Q10 Operação | Detalhada, com QA + WFM agrupados | Atores 6–10 |
| Q11 Vozes críticas | (a)–(f); conselho como ausente | Atores 40–45 |
| Q12 Intermediários | Apenas contador, advogados e correspondentes | Atores 14, 26 e 29 |
| Q13 Diagrama | Influência + anéis de cebola | D1 |
| Q14 Critérios Mendelow | Poder sobre a causa; 2×2 com justificativa | Passo 2 |
| Q15 Sistemas | Nós próprios, fora do Mendelow | Atores 4, 15, 18 e 28 |
| Q16 Rascunho Mendelow | Aceito | Passo 2 |
| Q17 Empregador | (a) Monitorar + ⚠ fonte causal | Passo 2 (nota); K6 |
| Q18 TCU | Gerenciar de perto, temporário | Passo 2; K7 |
| Q19 BPO | (a) Hipótese de incentivo de volume [I] + LAI | Passo 3; H4; Lacunas |
| Q20 Dataprev | Manter satisfeito | Passo 2; K5 |
| Q21 Periféricos | Lista de exclusão com motivo | Atores periféricos |
| Q22 Conjunto do Passo 3 | 7 atores | Passo 3 |
| Q23 Conteúdo do Passo 3 | Aceito, incluindo a leitura do TCU | Passo 3 |
| Q24 S3 no Passo 3 | Sim, 8ª linha | Passo 3 |
| Q25 Rotulagem do Passo 3 | [I] por padrão; [V] nos fatos de apoio | Passo 3 |
| Q26 Atores-chave | K1–K8; CECOT em nota | Passo 5 |
| Q27 Hipóteses | H1–H6, cobrindo as 5 dimensões | Passo 5 |
| Q28 Tese central | H1 | Passo 5; D2 |
| Q29 Arestas | Conjunto tipado | D1 e legenda |
| Q30 Diagramas | (b) Visão geral + zoom | D1, D2 |
| Q31 Colunas | Tipologia + Momento; sem RACI | Inventário |
| Q32 Variação | Quadro de 4 modalidades | Variação por modalidade |
| Q33 Estrutura | 4 seções do modelo + 2 novas | Este documento |
| Q34 Transcript | Títulos por rodada, respostas literais | C_grill_transcript.md |
| Q35 Publicação | (b) Commit local; push/autograde pelo aluno | — |
| Q36 Entendimento compartilhado | Confirmado | Geração dos artefatos |

## Lacunas e validação

| # | Lacuna | Como fechar | Hipótese testada |
|---|---|---|---|
| L1 | Empresa(s) de BPO e fornecedor de URA vigentes na fila do 0800 726 0207; forma de remuneração (volume × resultado) | LAI à Caixa / Portal de Licitações | H4 |
| L2 | O SLA vigente inclui FCR ou recontato? | LAI (contrato e anexos de SLA) | H4 |
| L3 | Periodicidade do repasse Dataprev → Caixa (lote × API em tempo real) | LAI à Dataprev/MTE; teste comparando status URA × gov.br | H3 |
| L4 | Distribuição de motivos de chamada e taxa de recontato no 0800 | Amostragem de motivos na operação; LAI | H1 |
| L5 | Volume de requerimentos com divergência cadastral de origem | LAI ao MTE | H2 |
| L6 | Existência de conselho de usuários para o serviço (Lei 13.460/2017) | Consulta à Caixa e ao MTE | Ator 45 |
| L7 | Enquadramento do CAIXA Cidadão no Decreto 13.135/2026 e prazo praticado pela Ouvidoria CAIXA | Posicionamento de Senacon/BCB; consulta à Ouvidoria | Atores 39–40 |
| L8 | Taxa de judicialização do Seguro-Desemprego no JEF | Dados do CNJ/Justiça em Números; DPU | H5, H6 |
| L9 | Inteiro teor do Acórdão TCU 1.621/2026 | Portal do TCU | H5; K7 |

> **Releitura do mapa.** Pela armadilha "tratar o mapa como peça fixa" (Aula 03, slide 44), a posição do TCU (temporária) e a hipótese H4 (dependente de L1/L2) devem ser revistas ao fim do monitoramento do Acórdão 1.621/2026 ou na obtenção das respostas via LAI.
