# C — Transcrição do grill

> **Status:** concluído — Exercício 2.1 (CDIA-T1-2, Aula 03 — Diagnóstico de Serviço Público).
> Sessão `/grill-me` no Claude Code (modelo Claude Opus 5.5), em 19/12/2026, executada na pasta do repositório do exercício. **8 rodadas** de pergunta-resposta (Q1–Q36). Os blocos didáticos ("Insight") do assistente foram omitidos por serem comentário, não parte da entrevista; perguntas, recomendações e respostas estão transcritas na íntegra.

## Plano ou ideia em discussão

Produzir o **mapa de atores** da jornada **"Atendimento ao Seguro-Desemprego pela URA da Caixa"** (CAIXA Cidadão, 0800 726 0207), usando como contexto o relatório final da Parte B (`B_relatorio_assistente_v3.md`) e seguindo a metodologia das aulas. O resultado é o arquivo [C_mapa_atores.md](C_mapa_atores.md).

## Transcrição

### Comando inicial (aluno)

```
/grill-me

Quero produzir um mapa de atores da jornada "Atendimento ao
Seguro-Desemprego pela URA da Caixa". Considere como contexto o artefato @<B_relatorio_assistente_v3da aula2>. Siga a metodologia do @<PDF Aula02_Slides>
```

### Preparação (assistente)

O assistente leu `B_relatorio_assistente_v3.md`, `A_meta_prompt.md`, o README, os modelos de `C_*`, o texto dos PDFs da Aula 02 e da Aula 03, e o enunciado oficial do exercício (`idp_governodigital/exercicios/tutorial_2.1.md` e `2.1.yaml`). Antes da primeira rodada, relatou:

1. **O PDF da Aula 02 não traz metodologia de mapa de atores.** Ele trata de agentes de IA, Claude Code, skills e hooks; sobre o exercício, só ensina a instalar o `/grill-me`. A metodologia de mapeamento está nos slides da **Aula 03** (pp. 29–46): Passo 0 (Propósito) → Passo 1 (Listar atores, do cidadão para fora) → Vozes críticas → Passo 2 (Mendelow, Poder × Interesse) → Passo 3 (Incentivos e Resistências) → Passo 4 (Relações: Rede, Cebola ou Influência) → Passo 5 (5 a 8 atores-chave + hipóteses), além das Armadilhas.
2. **A rubrica oficial foi localizada.** A Parte C vale 40 pts: C1 (pelo menos 6 rodadas; o tutorial pede 8), C2/C3/C5 (qualidade do mapa, coerência com o transcript e decisões citadas, 24 pts) e C4 (relações explícitas, 8 pts). Todo ator do mapa precisa aparecer pelo nome no transcript.
3. `C_grill_transcript.md` e `C_mapa_atores.md` existiam apenas com o modelo vazio.

---

### Rodada 1

**Q1 — Base metodológica.** O pedido cita o PDF da Aula 02, mas a metodologia de mapa de atores está na Aula 03 (Passos 0–5, Vozes Críticas, Mendelow, Armadilhas). A Aula 02 só entra pelo `/grill-me`. Usamos a sequência da Aula 03 como roteiro do mapa e citamos as duas aulas (Aula 02 para a ferramenta, Aula 03 para o método)?
➡️ *Recomendação:* Sim. Seguir os Passos 0→5 da Aula 03 e deixar registrada no mapa a correção da fonte do método.

**Q2 — Passo 0, propósito do mapa.** Sem propósito, "o mapa vira lista". Qual problema o mapa vai atacar?
- (a) **Failure demand na URA:** chamadas do tipo "cadê meu benefício?" que a Caixa não tem alçada para resolver (quem concede é o MTE; o erro de origem está no empregador/eSocial). Isso gera o ping-pong 0800 da Caixa ↔ 158 do MTE e recontato. É a tensão central da v3 e casa com o quadro Seddon/Downe da Aula 03.
- (b) **Adequação regulatória:** o enquadramento híbrido do Decreto 13.135/2026 (SAC) frente à Lei 13.460/2017.
- (c) **Inclusão:** baixa literacia digital, pessoas sem conta, PCD (0800 726 2492), idosos.
- (d) **Parcela devolvida ao FAT** depois de 67 dias e a reemissão.

➡️ *Recomendação:* (a) Failure demand e fragmentação de alçada Caixa × MTE, com (c) Inclusão como lente secundária.

**Q3 — Formato do entregável.** O tutorial aceita A (tabela RACI) ou B (diagrama mermaid + tabela). O critério C4 premia relações explícitas, e o Passo 4 pede um diagrama de relações. Proposta: Formato B ampliado, com (1) a tabela de atores, (2) a matriz de Mendelow, (3) incentivos e resistências dos atores-chave, (4) o diagrama mermaid com arestas rotuladas pelo tipo de relação e (5) as hipóteses do Passo 5. Aceita?
➡️ *Recomendação:* Sim, Formato B ampliado. O tipo de diagrama (rede, cebola ou influência) fica para uma rodada seguinte.

**Q4 — Rótulos de evidência.** A v3 usa 4 rótulos (VERIFICADO, FONTE SECUNDÁRIA, HISTÓRICO/VALIDAR, INTERPRETAÇÃO). Levamos uma coluna compacta de evidência para a tabela de atores, para o mapa herdar o controle epistêmico da Parte B?
➡️ *Recomendação:* Sim. Uma coluna "Evidência" com o rótulo abreviado, para manter a ligação com a v3.

**Q5 — Atores sem fonte confirmada.** A v3 tirou Plansul, Indra, Multservice, Genesys, Claro e Stefanini por falta de vínculo comprovado com a fila 0800 726 0207. No mapa, esses atores entram como papéis genéricos ("Empresa de BPO contratada — não identificada em fonte aberta", "Fornecedor da plataforma de URA — a confirmar via LAI"), sem nome de empresa?
➡️ *Recomendação:* Sim, papéis genéricos marcados como HISTÓRICO/VALIDAR. Dar nome a eles reabriria o erro N4/N5 da auditoria.

**Q6 — Registro do transcript.** Ao final, o assistente grava esta sessão completa (todas as perguntas, recomendações e respostas, rodada por rodada) em `C_grill_transcript.md` e mantém a meta de pelo menos 8 rodadas (o tutorial pede 8; a rubrica pede 6). Pode ser assim?
➡️ *Recomendação:* Sim. O assistente escreve o transcript integral no fim, e o mapa só é gerado depois que o aluno confirmar o entendimento compartilhado.

**Resposta do aluno:** `Q1 SIM; Q2 a; Q3 1; Q4 SIM; Q5 SIM; Q6 SIM`

---

### Rodada 2

*Registro do assistente:* Q1, a metodologia é a da Aula 03 e a Aula 02 entra pela ferramenta. Q2, o propósito é failure demand com fragmentação de alçada Caixa–MTE, e a lente de inclusão **não** entra. Q4, o mapa terá coluna de evidência. Q5, fornecedores sem fonte entram como papéis genéricos. Q6, o assistente escreve o transcript, com meta de 8 ou mais rodadas. A resposta "1" na Q3 é ambígua e volta como Q3′.

**Q3′ — Esclarecer "Q3 = 1".** Qual das duas leituras vale?
- (i) "1" quer dizer **sim**: Formato B ampliado completo (tabela + Mendelow + incentivos + mermaid + hipóteses).
- (ii) Você escolheu **só o item 1**, a tabela de atores. Nesse caso o mapa fica no Formato A (RACI), sem diagrama, e o C4 teria de ser atendido por colunas de relação dentro da tabela.

➡️ *Recomendação:* (i) Formato B ampliado completo. É o caminho mais seguro para C4 e cobre os Passos 2 a 5 da Aula 03.

**Q7 — Recorte da jornada.** Com o propósito definido como failure demand:
- (a) **Só a chamada:** da discagem ao 0800 726 0207 até o fim da ligação. Fica enxuto, mas esconde a causa raiz.
- (b) **Chamada + laços de falha:** o núcleo é a chamada, e os anéis externos trazem quem **gera** a demanda de falha a montante (empregador/contador no Empregador Web/eSocial, MTE na concessão, Dataprev no processamento, CNIS/INSS, FGTS/Caixa) e quem **absorve** o recontato a jusante (158 do MTE, SINE/SRT, agência, SAC, Ouvidorias, Justiça Federal/JEF).
- (c) **Jornada completa:** da dispensa ao saque da última parcela, incluindo a devolução depois de 67 dias e a reemissão.

➡️ *Recomendação:* (b). A causa e o eco da failure demand ficam no mapa sem que ele vire um inventário de todo o ecossistema FAT.

**Q8 — Modalidade de benefício.** (a) Só Trabalhador Formal: maior volume, escopo do Acórdão TCU 1.621/2026, onde o erro de origem do empregador mais pesa. (b) Formal + nota de variação, com um quadro curto dos atores extras das outras 4 (MPA/RGP e MDS/CadÚnico no Defeso; SIT/DETRAE no Resgatado; etc.). (c) As 5 modalidades por inteiro.
➡️ *Recomendação:* (b). Mantém o foco e mostra que o mapa muda conforme a modalidade, respondendo à armadilha "tratar o mapa como peça fixa".

**Q9 — Subgrupos do cidadão.** A Aula 03 diz "não pare na categoria". Proposta de 3 subgrupos:
- **Trabalhador com smartphone e gov.br:** liga quando o app ou a CTPS Digital mostra um status que ele não entende;
- **Trabalhador com baixa literacia digital ou sem conta:** usa a URA como canal principal e volta mais vezes;
- **Trabalhador com pendência de origem:** o vínculo ou a data está errado no eSocial, e a URA não consegue resolver.

Aceita?
➡️ *Recomendação:* Sim, os 3 subgrupos. O terceiro é o caso "puro" de failure demand e deve virar ator-chave.

**Q10 — Detalhamento da operação de atendimento.** Separamos a cadeia humana da Caixa e do BPO em papéis com incentivos diferentes? São eles: Operador N1 (pressão de TMA para encerrar rápido), Especialista N2/backoffice, Supervisor de ilha, Monitor de qualidade (QA), Analista de WFM (dimensionamento de escala), Preposto da contratada, Gestor/fiscal do contrato na Caixa e CECOT (central de contratação). A alternativa é agregar tudo em "Operação de teleatendimento".
➡️ *Recomendação:* Detalhar, mas agrupar QA e WFM num só papel ("Gestão operacional da contratada"). O conflito TMA × resolução no primeiro contato (FCR) mora exatamente aí.

**Q11 — Vozes críticas (slide 35).** Quais entram?
- (a) Ouvidoria CAIXA (0800 725 7474) e Ouvidoria-Geral do MTE / Fala.BR;
- (b) Senacon / Procons (Decreto 13.135/2026);
- (c) DPU;
- (d) Imprensa e jornalismo de dados (Capital Digital na v3; Fiquem Sabendo/Agência Pública como categoria);
- (e) Conselho de usuários (Lei 13.460/2017), que a v3 não confirma se existe; entraria como lacuna INTERPRETAÇÃO/VALIDAR;
- (f) Sindicatos de teleatendimento (SINTETEL), como voz crítica sobre as condições da operação.

➡️ *Recomendação:* Todas, de (a) a (f), com (d) como categoria e (e) como "ator ausente". A ausência de um conselho de usuários é, em si, um achado do diagnóstico.

**Resposta do aluno:** `Q3 SIM; Q7 B; Q8 B; Q9 SIM; Q10 SIM; Q11 SIM`

---

### Rodada 3

*Registro do assistente:* Q3′ = Formato B ampliado completo; Q7 = recorte (b); Q8 = Formal + nota de variação; Q9 = três subgrupos; Q10 = operação detalhada, com QA e WFM agrupados; Q11 = vozes críticas (a) a (f), com o conselho de usuários como ausente.

**Q12 — Intermediários.** Quais entram?
- (a) **Contador / escritório contábil / procurador** do empregador, que transmite o requerimento no Empregador Web/SDWEB (na v3, VERIFICADO);
- (b) **Advogados** trabalhistas e previdenciários, que ganham com a judicialização no JEF e na JT (Súmula 389) (ator na v3; incentivo é INTERPRETAÇÃO);
- (c) **Correspondentes** (lotéricas, CAIXA Aqui), canal de saque que também vira balcão informal de informação (canal VERIFICADO; papel informacional INTERPRETAÇÃO);
- (d) **Intermediários informacionais informais:** sites de "calendário do seguro-desemprego", influenciadores e golpistas que se passam pela Caixa. Não estão na v3.

➡️ *Recomendação:* Entram (a), (b) e (c). A (d) entra como um único ator agregado com rótulo INTERPRETAÇÃO.

**Q13 — Tipo de diagrama (Passo 4).** Proposta: um diagrama mermaid de influência (setas com rótulo e tipo) organizado em subgrafos-anel no estilo cebola: Núcleo da chamada → Montante → Jusante → Governança/Contrato → Controle e Vozes Críticas. As arestas seriam tipadas em dados, normativa, contratual, financeira, controle/fiscalização e recontato (failure demand), com os laços de recontato destacados (tracejados). Aceita esse diagrama híbrido?
➡️ *Recomendação:* Sim. Ele junta camadas (onde cada ator está) e dependências (quem influi em quem), e as arestas tipadas atendem diretamente ao C4.

**Q14 — Critérios da Matriz de Mendelow.** Proposta:
- **Poder:** capacidade de eliminar ou alterar a **causa** da failure demand, por norma, orçamento, contrato, sistema ou veto. Inclui poder latente: TCU e CGU são "Baixo Interesse na rotina, mas redesenham da noite pro dia" (slide 37), e ficariam em "Manter satisfeito" com marca de poder latente.
- **Interesse:** quanto o ator é afetado pelo recontato ou cobrado por reduzi-lo (custo, meta, reputação, sofrimento).
- **Escala:** 2×2 clássico, com justificativa de uma linha por ator.

➡️ *Recomendação:* Sim. O 2×2 com justificativa é auditável e fiel ao slide 36; uma escala de 3 níveis daria falsa precisão.

**Q15 — Sistemas como atores.** A Aula 03 define ator como "pessoas, grupos e organizações", mas o tutorial trata a URA/IVR como ator. Proposta: os sistemas principais (URA CAIXA Cidadão, Empregador Web/eSocial, sistema do Seguro-Desemprego da Dataprev, apps CAIXA Tem / Benefícios Sociais CAIXA / CTPS Digital) entram como nós próprios do tipo "Sistema", no diagrama e na tabela, mas ficam fora do Mendelow e do Passo 3. Um sistema não tem incentivos; o mapa registra o controlador (Caixa, MTE, Dataprev).
➡️ *Recomendação:* Sim. Evita o erro categórico corrigido na v3 (N8: sistema tratado como Controlador) e mostra onde os dados se rompem.

**Resposta do aluno:** `Q12 APENAS A, B E C; Q13 SIM; Q14 SIM; Q15 SIM`

---

### Rodada 4

*Registro do assistente:* Q12 = intermediários (a), (b) e (c), com sites e influenciadores fora; Q13 = diagrama de influência em anéis de cebola com arestas tipadas; Q14 = Mendelow 2×2 ancorado no poder sobre a causa, com marca de poder latente; Q15 = sistemas como nós, fora do Mendelow.

**Inventário de trabalho apresentado (rascunho; S = sistema, fora do Mendelow):**

| Anel | Atores |
|---|---|
| Núcleo da chamada | Trabalhador S1 (smartphone/gov.br) · Trabalhador S2 (baixa literacia/sem conta) · Trabalhador S3 (pendência de origem) · URA CAIXA Cidadão (S) · Operadoras de telecom · Operador N1 · Especialista N2/backoffice · Supervisor de ilha · Gestão operacional da contratada (QA+WFM) · Preposto · Empresa de BPO (não identificada) · Fornecedor da plataforma de URA (não identificado) |
| Montante (gera a falha) | Empregador · Contador/procurador · Empregador Web/eSocial (S) · MTE/Secretaria de Proteção ao Trabalhador · Dataprev · Sistema SD Dataprev (S) · INSS/CNIS · RFB/Serpro · SGD/MGI (gov.br) · Caixa–VIFUG (Agente Operador do FGTS) |
| Jusante (absorve o recontato) | Central 158 (MTE) · SINE/SRT · Agências Caixa · Correspondentes (lotéricas/CAIXA Aqui) · Alô CAIXA / SAC 0800 726 0101 · Apps CAIXA Tem/Benefícios Sociais/CTPS Digital (S) · Advogados · Justiça Federal/JEF · Justiça do Trabalho |
| Governança / Contrato | Caixa–VIGOV · Gestor/fiscal do contrato (Caixa) · CECOT · CODEFAT · AUDIT/CA/Comitê de Auditoria |
| Controle e vozes críticas | TCU · CGU · Senacon/Procons · Ouvidoria CAIXA · Ouvidoria-Geral MTE/Fala.BR · DPU · Imprensa/jornalismo de dados · Sindicatos de teleatendimento · Conselho de usuários (ausente) |

**Rascunho do Mendelow apresentado:**

| Quadrante | Atores e justificativa curta |
|---|---|
| Gerenciar de perto (↑P ↑I) | MTE/SPT: concede, é dono do 158, cobrado pelo TCU · Caixa–VIGOV: dona do canal e do custo do 0800, define o roteiro da URA · Gestor/fiscal do contrato: as métricas do SLA decidem se o recontato é medido · TCU ⚑ |
| Manter satisfeito (↑P ↓I) | CODEFAT · CECOT (o edital fixa TMA × FCR) · Dataprev ⚑ · CGU · AUDIT/CA · Justiça Federal/JEF · Senacon/Procons (poder condicional, INTERPRETAÇÃO) |
| Manter informado (↓P ↑I) | Trabalhador S1/S2/S3 · Operador N1 · N2 · Supervisor · Gestão operacional · Preposto · Empresa de BPO ⚑ · Central 158 · SINE/SRT · Ouvidoria CAIXA · Ouvidoria MTE · DPU · Advogados (resistência potencial) · Sindicatos |
| Monitorar (↓P ↓I) | Empregador ⚑ · Contador · INSS/CNIS · RFB/Serpro · SGD/MGI · VIFUG · Operadoras de telecom · Fornecedor da URA · Agências · Correspondentes · Alô CAIXA/SAC · Justiça do Trabalho · Imprensa |

**Q16 — Validação geral do rascunho.** Tirando os quatro itens ⚑, você aceita o inventário e as posições no Mendelow como estão?
➡️ *Recomendação:* Sim, aceitar como base.

**Q17 — Empregador: Monitorar ou exceção?** Ele tem baixo poder sobre o serviço e baixo interesse (já dispensou o trabalhador), mas é a principal origem da falha. (a) Mantém em "Monitorar" com marca "⚠ fonte causal", explicitando a limitação do modelo e tornando-o candidato a ator-chave; (b) sobe para "Manter satisfeito", tratando o poder causal agregado como poder.
➡️ *Recomendação:* (a). É mais honesto metodologicamente e mostra entendimento da limitação do Mendelow (slide 36).

**Q18 — TCU: "Manter satisfeito" (latente) ou "Gerenciar de perto" (ativo)?** O Acórdão 1.621/2026 está em monitoramento (integração ao eSocial em 180 dias e base de conhecimento integrada), mas é dirigido ao MTE, não à Caixa nem à URA.
➡️ *Recomendação:* "Gerenciar de perto", com nota de posição temporária enquanto durar o monitoramento, exemplificando a armadilha do "mapa como peça fixa".

**Q19 — Empresa de BPO: interesse na failure demand?** Slide 45: fornecedores "nem sempre têm incentivo para simplificar". Se o contrato remunera por volume, o recontato é receita, mas os contratos vigentes não são públicos. (a) Afirmar a hipótese de incentivo perverso, rotulada INTERPRETAÇÃO, com item de validação via LAI; (b) deixar o BPO neutro.
➡️ *Recomendação:* (a). Hipótese central do Passo 5, corretamente rotulada como não verificada.

**Q20 — Dataprev: "Manter satisfeito" ou "Gerenciar de perto"?** Ela controla o processamento e o repasse do status à Caixa; com lote semanal (HISTÓRICO/VALIDAR), a URA informa status defasado e gera recontato. O interesse é baixo porque o recontato não lhe custa nada (é paga pelo MTE).
➡️ *Recomendação:* Mantém em "Manter satisfeito". O baixo interesse com alto poder é o achado; a aresta MTE→Dataprev (contratual) é a alavanca.

**Q21 — Periferia excluída.** Ficaram fora do mapa principal: Anatel, ANPD, BCB, MPF, AGU/PGU, SEST/MGI, SIT, MPT, assistente Celeste, Facilita Brasil, MDS/CadÚnico e MPA/RGP (estes dois na nota de variação). Eles entram como lista de "atores periféricos considerados e excluídos, com motivo"?
➡️ *Recomendação:* Sim. A lista mostra que a omissão foi decidida, e não esquecida (Passo 1).

**Resposta do aluno:** `Q16 SIM; Q17 A; Q18 SIM; Q19 A; Q20 SIM; Q21 SIM`

---

### Rodada 5 — Passo 3 (Incentivos e Resistências)

*Registro do assistente:* Q16 = inventário e Mendelow aceitos; Q17 = Empregador em "Monitorar" + ⚠ fonte causal; Q18 = TCU em "Gerenciar de perto" temporário; Q19 = hipótese de incentivo do BPO [I] + LAI; Q20 = Dataprev em "Manter satisfeito"; Q21 = lista de exclusão com motivo.

**Rascunho apresentado:**

| Ator | Ganha hoje (Manutenção) | Perderia (Resistência) | Ganharia (Alavanca) | Métrica que o governa |
|---|---|---|---|---|
| MTE/SPT | O custo das dúvidas de status é absorvido pelo 0800 da Caixa (externalização) | Responder por status em tempo real e expor erros de concessão | Cumprir o Acórdão 1.621/2026 (VERIFICADO); menos judicialização | Prazo de 180 dias do TCU; deferimento automático |
| Caixa–VIGOV | Pode encerrar com "procure o MTE/158": beco sem saída que não é responsabilidade legal dela | Não pode assumir a resolução: sem alçada legal para deferir (VERIFICADO); a integração custa | Menos volume → menor custo contratual e menos reclamações na Ouvidoria/Procon | Custo por chamada; volume; reclamações |
| Gestor/fiscal do contrato | Contrato "verde" por TMA e nível de serviço mesmo com recontato alto | FCR/recontato no SLA expõe a falha e força repactuação (RLCC) | Indicador real que defende o contrato perante AUDIT/TCU | TMA; nível de serviço; abandono |
| TCU | — | Foco antifraude (29.535 pagamentos indevidos, TC 006.464/2022-0, VERIFICADO) estimula bloqueios que geram failure demand ("medo da auditoria", slide 45) | Cumprimento das determinações; serviço auditável | Pagamentos indevidos; cumprimento de acórdãos |
| Empresa de BPO ⚑ | Se remunerada por volume, recontato é receita | Perderia receita | Contrato por resultado (bônus por FCR) | TMA; ocupação; nível de serviço |
| Empregador ⚠ | O erro de origem não lhe custa nada | Validação prévia = mais trabalho | Menos risco de indenização (Súmula 389 do TST, VERIFICADO) | Nenhuma: sem retorno sobre o erro |
| Dataprev | Latência não penalizada no contrato | Investir em API em tempo real sem contrapartida | Novos serviços (precedente Facilita/UNA, VERIFICADO) | SLA com o MTE (falhas de governança contratual apontadas pelo TCU, VERIFICADO) |

**Q22 — Conjunto do Passo 3.** Propostos 7 atores: os 4 de "Gerenciar de perto" (MTE, VIGOV, Gestor/fiscal, TCU), mais BPO (⚑, Q19), Empregador (⚠, Q17) e Dataprev (alto poder com baixo interesse, Q20). Aceita?
➡️ *Recomendação:* Sim, os 7.

**Q23 — Conteúdo da tabela.** Você aceita o conteúdo das 7 linhas? A afirmação mais contestável é a do TCU como gerador indireto de failure demand via controles antifraude.
➡️ *Recomendação:* Sim, incluindo a leitura do TCU, rotulada INTERPRETAÇÃO. É a tese do slide 45 aplicada ao caso, e o tipo de voz crítica que evita o "espelho da gestão".

**Q24 — Incluir o cidadão S3 no Passo 3?** Pela armadilha "esquecer o cidadão", o S3 pode judicializar (DPU/advogado → JEF), "o ápice da failure demand" (slide 25). A linha seria: Trabalhador S3 · ganha nada · — · resolução no 1º contato · número de ligações até resolver (invisível hoje); alavanca: judicialização ou reclamação na Ouvidoria/Procon. Acrescentamos a 8ª linha?
➡️ *Recomendação:* Sim. Fecha o laço falha → recontato → judicialização e põe o cidadão como agente, não só beneficiário.

**Q25 — Regra de rotulagem do Passo 3.** Toda célula leva INTERPRETAÇÃO por padrão. Só sobem para VERIFICADO os fatos de apoio vindos da v3: alçada da Caixa, Acórdão 1.621/2026, TC 006.464/2022-0, Súmula 389 e Facilita/Dataprev. Aceita?
➡️ *Recomendação:* Sim. Mantém a disciplina epistêmica da Parte B, e o avaliador vê o que é fato e o que é tese.

**Resposta do aluno:** `Q22 SIM; Q23 SIM; Q24 SIM; Q25 SIM`

---

### Rodada 6 — Passo 5 (Atores-Chave e Hipóteses)

*Registro do assistente:* Q22–Q25 = Passo 3 com 7 atores + o S3 (8 linhas); conteúdo aceito, incluindo a leitura do TCU; rotulagem INTERPRETAÇÃO por padrão com âncoras VERIFICADAS da v3.

**Q26 — Os 8 atores-chave.** Critério: poder de bloquear (B) ou viabilizar (V) a mudança.

| # | Ator-chave | B/V | Por que é chave |
|---|---|---|---|
| K1 | MTE/SPT | B+V | Detém a alçada de concessão; dono do 158; alvo do Acórdão 1.621 |
| K2 | Caixa–VIGOV | B+V | Dona do canal e do roteiro da URA; arca com o custo do recontato |
| K3 | Gestor/fiscal do contrato (Caixa) | B+V | Define o que é medido (TMA × FCR) |
| K4 | Empresa de BPO | B | Executa a operação; incentivo de volume (hipotético) |
| K5 | Dataprev | B+V | Controla a latência e a qualidade do status |
| K6 | Empregador ⚠ | B | Fonte causal do erro de origem |
| K7 | TCU | V (e B indireto) | Poder ativo via Acórdão 1.621; foco antifraude pode endurecer bloqueios |
| K8 | Trabalhador S3 | V | Agente da judicialização e da reclamação, o sinal mais caro da falha |

A CECOT fica fora do Top 8 (desenha o edital, mas atua só no ciclo de contratação). Aceita?
➡️ *Recomendação:* Sim, os 8, com a CECOT como nota no K3 ("a métrica nasce no edital da CECOT").

**Q27 — Hipóteses do diagnóstico** (todas INTERPRETAÇÃO; métricas do slide 20):

| H | Hipótese | Atores | Métrica de teste (dimensão) |
|---|---|---|---|
| H1 — Alçada fragmentada | A URA recebe dúvidas de concessão que não tem alçada para resolver, responde "procure o MTE/158" e gera ping-pong | K1, K2, K8 | % de chamadas "status/concessão" encaminhadas ao 158; taxa de recontato em 7 dias (Volume) |
| H2 — Erro de origem sem retorno | Erro do empregador no Empregador Web/eSocial bloqueia o pedido; o empregador não paga nada e não aprende | K6, K1, K8 | % de requerimentos com divergência cadastral; lead time até a correção (Eficiência temporal) |
| H3 — Status defasado | Repasse Dataprev→Caixa (possivelmente em lote) faz a URA informar status desatualizado | K5, K1, K2 | Defasagem URA × gov.br; FCR das chamadas de status (Qualidade) |
| H4 — Métrica contratual cega | SLA por TMA/nível de serviço com BPO pago por volume: incentivo para encerrar rápido, nenhum para resolver | K3, K4 | FCR × TMA por operador; FCR no contrato via LAI (Qualidade + Custo por transação) |
| H5 — Controle que gera fricção | Pressão antifraude do TCU sobre o MTE produz cruzamentos/bloqueios mais rígidos, e mais pendências chegam à URA | K7, K1 | Taxa de bloqueio por cruzamento; taxa de judicialização no JEF (Custo/Judicialização) |
| H6 — Dependência de intermediários | O S3 só resolve recorrendo ao contador do ex-empregador, a advogado ou à DPU: "a transformação falhou" (slide 24) | K8, K6 | % de casos resolvidos via terceiro (Acesso/Inclusão) |

Aceita H1–H6?
➡️ *Recomendação:* Sim. As 6 cobrem as 5 dimensões do framework ("pelo menos 1 métrica de cada dimensão").

**Q28 — Hipótese principal.** Proposta: H1 (alçada fragmentada) como tese central do mapa, com destaque no resumo e no diagrama. A URA da Caixa é, ao mesmo tempo, o lugar onde a falha aparece e o ator que não pode resolvê-la (Lou Downe #5, agnosticismo organizacional; #8, sem becos sem saída). Aceita?
➡️ *Recomendação:* Sim, H1, com H2 e H3 como causas a montante que a alimentam.

**Resposta do aluno:** `Q26 SIM; Q27 SIM; Q28 SIM`

---

### Rodada 7 — Passo 4 (Relações) e Tabela

*Registro do assistente:* Q26 = K1–K8, com a CECOT em nota no K3; Q27 = H1–H6 cobrindo as 5 dimensões; Q28 = H1 como tese central, alimentada por H2 e H3.

**Q29 — Conjunto de arestas do diagrama.** Proposta, por tipo:
- **Recontato / failure demand** (tracejado, destaque em H1): S1/S2/S3 → URA; URA/N1 → 158 ("procure o MTE"); 158 → URA ("procure a Caixa"), formando o ping-pong H1; S3 → Ouvidorias CAIXA/MTE; S3 → DPU/Advogados → JEF.
- **Atendimento / roteamento:** Operadoras de telecom → URA → N1 → N2; Supervisor e Gestão operacional → N1; 158 → SINE/SRT (presencial); Agências/Correspondentes ← cidadão (saque).
- **Dados:** Empregador → Contador → Empregador Web/eSocial → Sistema SD Dataprev; INSS/CNIS, RFB/Serpro, VIFUG/FGTS → Sistema SD; Sistema SD → URA (status, H3); gov.br → Apps.
- **Normativa:** CODEFAT → MTE; Senacon/Procons ⇢ canais da Caixa (condicional).
- **Contratual:** MTE → Dataprev; CECOT → BPO (edital); Gestor/fiscal → BPO (SLA, H4); Caixa → Fornecedor de URA; BPO → N1/N2/Supervisor/Gestão/Preposto; Sindicatos → BPO (convenção coletiva/repactuação).
- **Financeira:** FAT/CODEFAT → Caixa (agente pagador) → Agências/Correspondentes/Apps.
- **Controle** (seta grossa): TCU → MTE (Acórdão 1.621, H5); CGU → MTE/Caixa; AUDIT/CA → VIGOV; Imprensa ⇢ MTE/Caixa (reputacional).

Aceita?
➡️ *Recomendação:* Sim. Cada aresta tem tipo e rótulo (C4), e as arestas de H1 a H5 ficam identificadas pelo código da hipótese.

**Q30 — Um ou dois diagramas?** (a) Um único diagrama com tudo; (b) Diagrama 1, visão geral, com os 5 anéis e todas as arestas, e Diagrama 2, zoom na tese H1, só com S3, URA, N1, N2, 158, MTE, Sistema SD Dataprev, Empregador/eSocial, Ouvidorias e JEF, mostrando o laço causa → recontato → judicialização.
➡️ *Recomendação:* (b). O D1 cumpre o Passo 4 e o C4; o D2 torna a tese central legível em 10 segundos.

**Q31 — Colunas da tabela de atores.** Proposta: `# | Ator | Anel | Tipologia (Passo 1) | Papel na jornada | Momento na jornada | Mendelow | Chave? | Evidência`. A Tipologia usa as 7 categorias do slide 34 mais "Sistema" (Usuário direto · Operador · Gestor/Decisor · Controle · Fornecedor · Intermediário · Normatizador/Judiciário · Sistema). O Momento na jornada é coluna única, inspirada em "Entra/Sai" do tutorial ("antes da chamada", "t=0 discagem", "durante", "pós-chamada (recontato)", "governança contínua"). Fica sem RACI: o Formato B não exige, e a matriz por handoff já está implícita nas arestas. Aceita?
➡️ *Recomendação:* Sim. A Tipologia atende diretamente ao pedido da rubrica de "tipologia clara dos atores".

**Q32 — Nota de variação por modalidade:**

| Modalidade | Atores adicionais / alterados |
|---|---|
| Empregado doméstico | Empregador doméstico (eSocial doméstico); 15 recolhimentos ao FGTS e 15 ao INSS (LC 150/2015) |
| Pescador artesanal | MPA/RGP, MDS/CadÚnico, registro biométrico; INSS/135 só para residuais (até 31/10/2025) |
| Trabalhador resgatado | Auditoria-Fiscal do Trabalho (SIT/DETRAE) como origem do requerimento |
| Bolsa Qualificação | Empregador (contrato suspenso para curso); instituição de qualificação não detalhada na v3 → VALIDAR |

Aceita?
➡️ *Recomendação:* Sim. Mostra que o mapa é dependente do recorte ("releia o mapa a cada fase").

**Resposta do aluno:** `Q29 SIM; Q30 B; Q31 SIM; Q32 SIM`

---

### Rodada 8 — Entregável, logística e confirmação

*Registro do assistente:* Q29 = arestas tipadas com códigos H1–H5; Q30 = dois diagramas (visão geral + zoom H1); Q31 = tabela com Tipologia e Momento, sem RACI; Q32 = nota de variação para as 4 modalidades. Todos os ramos de conteúdo estão resolvidos.

**Q33 — Estrutura do `C_mapa_atores.md`.** Os 4 títulos do modelo ficam, mais 2 seções novas:
1. **Serviço analisado:** serviço, canal, órgão, propósito, recorte, modalidade, subgrupos, legenda de evidência e nota de método.
2. **Atores e papéis:** tabela de atores (Q31), periféricos excluídos (Q21) e variação por modalidade (Q32).
3. **Relações e interesses:** Mendelow (Q14–Q20), Passo 3 (Q22–Q25), Passo 5 com K1–K8 e H1–H6, destacando H1 (Q26–Q28).
4. **Diagrama:** D1, D2 e legenda (Q29–Q30).
5. **(novo) Rastreabilidade das decisões do grill:** onde cada decisão foi aplicada.
6. **(novo) Lacunas e validação:** itens que exigem LAI ou teste de campo, cada um ligado à hipótese que testa.

Aceita?
➡️ *Recomendação:* Sim, esta estrutura.

**Q34 — Formato do `C_grill_transcript.md`.** Os 3 títulos do modelo ficam. Na Transcrição vão o comando inicial literal, os achados prévios e um título "Rodada N" por rodada, com as perguntas na íntegra, a recomendação e a resposta literal do aluno. Sem dados pessoais além do README; os blocos de Insight ficam de fora. Aceita?
➡️ *Recomendação:* Sim. Dá marcadores de rodada contáveis (rubrica ≥ 6, tutorial ≥ 8) e citação nominal de todos os atores do mapa.

**Q35 — Validação e publicação.** (a) O assistente só grava os arquivos; (b) grava e faz o commit local, com push e `autograde` a cargo do aluno; (c) grava, faz commit, push e roda `autograde validar 2.1` (consome 1 das 10 prévias diárias e envia o conteúdo ao backend do curso).
➡️ *Recomendação:* (b). O commit é reversível e local; push e prévia são ações externas, que o aluno dispara depois de revisar.

**Q36 — Confirmação de entendimento compartilhado.** Resumo do que será produzido:
- mapa de atores da URA CAIXA Cidadão para o Trabalhador Formal, com o propósito de diagnosticar failure demand por alçada fragmentada;
- recorte de núcleo + laços e inventário em 5 anéis (sistemas como nós, fora do Mendelow), com tipologia do slide 34;
- Mendelow 2×2 com o Empregador ⚠ fonte causal e o TCU em "Gerenciar de perto" temporário;
- Passo 3 em 8 linhas;
- 8 atores-chave e 6 hipóteses, com H1 como tese central;
- 2 diagramas mermaid com arestas tipadas;
- nota de variação, lista de excluídos, rastreabilidade e lacunas;
- o transcript integral.

Confirma o entendimento compartilhado e autoriza gerar os arquivos?
➡️ *Recomendação:* Sim, pode gerar.

**Resposta do aluno:** `Q33 SIM; Q34 SIM; Q35 B; Q36 SIM`

---

### Encerramento

Com a confirmação da Q36, a árvore de decisões ficou vazia. O assistente gerou `C_mapa_atores.md` conforme as decisões Q1–Q36, gravou esta transcrição e fez o commit local (Q35-b).

**Notas de correção pós-sessão (transparência):**
- Na Rodada 4 e na Q36, o assistente descreveu o inventário como tendo "47 itens". A contagem real do inventário apresentado é **45** (40 atores, 4 sistemas e 1 ator ausente). O mapa final usa a contagem correta.
- Na Q34, previu-se contar a confirmação final como uma 9ª rodada. Ela aconteceu dentro da Rodada 8 (Q36), então a sessão tem **8 rodadas**.
- No D1, para que todo nó tenha ao menos uma relação, foram acrescentadas arestas coerentes com as decisões e com a v3: Advogados → Justiça do Trabalho (Súmula 389), S3 → Contador (H6), URA → Alô CAIXA/SAC (ping-pong intra-Caixa), Ouvidorias → VIGOV/MTE (recomendação), JEF → MTE (sentença) e Conselho de usuários ⇢ VIGOV (previsto em lei, a validar).

## Principais conclusões

1. **Método:** o mapa segue os Passos 0–5 da Aula 03. O PDF da Aula 02 forneceu a ferramenta (`/grill-me`), não o método (Q1).
2. **Propósito:** diagnosticar a failure demand causada pela **fragmentação de alçada Caixa × MTE** na URA CAIXA Cidadão (0800 726 0207), no recorte do Trabalhador Formal (Q2, Q8).
3. **Recorte:** a chamada no núcleo, mais os laços de quem gera a falha (montante) e de quem absorve o recontato (jusante), organizados em 5 anéis (Q7, Q13).
4. **Mendelow honesto:** o Empregador, principal fonte causal, cai em "Monitorar"; a limitação do modelo é explicitada (⚠). O TCU fica em "Gerenciar de perto" de forma temporária (Q17, Q18).
5. **Incentivos:** quase nenhum ator é medido pelo recontato. TMA, nível de serviço e pagamentos indevidos são métricas locais que não enxergam as voltas do cidadão (Q22–Q25).
6. **Atores-chave:** MTE/SPT, Caixa–VIGOV, Gestor/fiscal do contrato, Empresa de BPO, Dataprev, Empregador, TCU e Trabalhador S3 (Q26).
7. **Tese central (H1):** a URA é onde a falha aparece e um ator sem alçada para resolvê-la. H2 (erro de origem) e H3 (status defasado) a alimentam; H4–H6 explicam por que ela persiste e onde termina (judicialização) (Q27, Q28).
8. **Controle epistêmico:** fornecedores privados sem fonte entram como papéis genéricos; incentivos e hipóteses são INTERPRETAÇÃO; as lacunas L1–L9 indicam como validar via LAI e testes de campo (Q4, Q5, Q19, Q25).
