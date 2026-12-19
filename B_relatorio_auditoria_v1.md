# Auditoria — "Orquestrador de Mapeamento de Atores e Sistemas — URA Seguro-Desemprego (CAIXA)"

**Data da auditoria:** 19/12/2026
**Objeto:** prompt de sistema produzido por outro assistente de IA (seções 1 a 6), auditado quanto às afirmações que apresenta como fato.
**Critérios:** erros factuais, lacunas de evidência, inferências mal-suportadas, fontes fracas ou ausentes, atribuições incorretas e atores omitidos. Questões cosméticas (formatação, estilo, ordem) não foram consideradas.

## Método e limitações

- O texto não é uma pesquisa, e sim um prompt de sistema. Mesmo assim, ele afirma muitos fatos na seção 3 ("premissas verificadas") e nos papéis dos especialistas. A auditoria recaiu sobre essas afirmações.
- Como a data base do prompt (dez/2026) é posterior ao corte de conhecimento do auditor, cada norma de 2025–2026 foi conferida na web: Planalto, TCU, gov.br, Caixa e imprensa especializada.
- **Limitações:**
  - não foi lido o inteiro teor do Acórdão TCU 1.621/2026, apenas a notícia oficial e o sumário executivo;
  - não foram conferidos os horários atuais dos canais da Caixa nem a nomenclatura dos sistemas internos da Caixa.

---

## 1. O que foi confirmado (não conta como falha)

- **Decreto nº 13.135/2026** existe. Foi publicado no DOU em 13/10/2026, vigora desde 02/11/2026 e revoga o Decreto nº 11.034/2022. Conferem com o texto:
  - atendimento humano das 8h às 20h, 7 dias (arts. 12 e 14);
  - no máximo 5 níveis, com opção de humano e de cancelamento em todos, inclusive o 1º (arts. 13 e 16);
  - proibição de condicionar o atendimento ao fornecimento prévio de dados (art. 8º, par. único);
  - espera de até 20 s em 80% das chamadas e até 300 s nas demais (art. 15);
  - retorno em até 300 s após queda (art. 14, §3º);
  - gravações guardadas por 90 dias (art. 19);
  - histórico por 6 meses, enviado em até 5 dias úteis (art. 18, §4º);
  - fiscalização pela Senacon e canal para o SNDC/Procons (arts. 22 e 23).
- **Acórdão TCU nº 1.621/2026-Plenário** existe (TC 015.553/2025-6, relator Bruno Dantas, 24/06/2026). Ele determina a integração ao eSocial em 180 dias.
- **MP nº 1.323/2025** de fato transferiu o seguro-defeso do INSS para o MTE.
- **Resolução CODEFAT nº 1.043/2026** fixa até 6 parcelas para o trabalhador resgatado e altera a Resolução nº 957/2022.
- Também conferem:
  - prazo de **67 dias** de disponibilidade da parcela (Lei 7.998/1990, art. 21);
  - **recurso em 120 dias** contados da notificação (gov.br);
  - Lei nº 14.075/2020 (Poupança Social Digital);
  - Res. CMN nº 4.860/2020 (ouvidoria responde em 10 dias úteis).

---

## 2. Falhas graves

### F1. Erro factual: regime de contratação da Caixa
> "Gestor de Operações de Contact Center e Contratos Públicos (Lei nº 14.133/2021)" … "gestor e fiscais (técnico e administrativo) da Caixa"

A Caixa é empresa pública. O art. 1º, §1º, da Lei 14.133/2021 exclui as estatais, que seguem a **Lei 13.303/2016** e o Regulamento de Licitações e Contratos próprio da Caixa. A divisão em "fiscal técnico e administrativo" vem da 14.133 e das INs federais, não do regime das estatais. Esse erro contamina todo o mapa contratual do Especialista 3.

### F2. Atribuição incorreta: origem das 6 parcelas do resgatado
> "A Resolução CODEFAT/MTE nº 1.043/2026 (alterando a Resolução nº 957/2022) ampliou o benefício para até 6 parcelas"

A ampliação veio da **Lei nº 15.455/2026**, que alterou a regra legal de 3 parcelas (art. 2º-C da Lei 7.998). A resolução só regulamentou a lei. Resolução não pode mudar número de parcelas fixado em lei, então atribuir a ela a mudança é um erro de hierarquia normativa.

Também falta o corte temporal: vale para dispensas a partir de jun/jul de 2026, e as fontes divergem na data exata. A sigla "CODEFAT/MTE" também está errada, porque o ato é do CODEFAT.

### F3. Conteúdo não verificável atribuído ao Acórdão TCU 1.621/2026
> "eliminação de mensagens genéricas, fim das travas de 500 caracteres/1 MB em recursos, base única de conhecimento com a Enap e definição de prazos/indicadores na Central 158 e rede SINE"

A notícia oficial e o sumário executivo do TCU trazem **uma única determinação**: integrar ao eSocial em 180 dias.

- "Base de conhecimento única" aparece como **constatação**, não como determinação, e **sem a Enap**.
- Mensagens genéricas, 500 caracteres/1 MB e indicadores da Central 158 **não aparecem** nas fontes públicas consultadas.

Ressalva: o inteiro teor do acórdão não foi lido. Mesmo assim, esses pontos não podem ser tratados como premissa "verificada".

### F4. Inferência mal-suportada: o Decreto do SAC aplicado ao CAIXA Cidadão
> "conflitos normativos concretos na jornada (ex.: pedido de CPF na URA vs. art. 8º do Decreto nº 13.135/2026; horário do 0800 726 0207 vs. piso 7d do SAC…)"

O art. 1º do decreto regulamenta o **CDC nas relações de consumo**. Ele não menciona serviços públicos, empresas públicas nem benefícios sociais. O pagamento do seguro-desemprego é uma relação **administrativa** com o FAT, regida pela Lei 13.460/2017, e não uma relação de consumo. Chamar esses conflitos de "concretos" pressupõe que o decreto se aplica, o que é justamente a questão em aberto.

Há ainda uma imprecisão no trecho "aplica-se … a instituições supervisionadas pelo Banco Central". O art. 1º, parágrafo único, II, alcança fornecedores que ofertam **serviços financeiros por plataformas ou meios digitais** sob supervisão do BCB. Isso tende a cobrir o CAIXA Tem/Poupança Social Digital e o Alô CAIXA, mas não necessariamente o atendimento sobre o benefício. O enquadramento correto é híbrido, e o prompt não faz essa distinção.

### F5. Erro factual: foro judicial
> "controle social/defesa (Ouvidorias, Fala.BR, DPU, Justiça do Trabalho)"

Quando o benefício é negado, a ação é contra a União, e a competência é da **Justiça Federal e dos Juizados Especiais Federais** (CF, art. 109, I). A Justiça do Trabalho só julga a indenização substitutiva cobrada do **empregador** que não entregou as guias (Súmula 389 do TST). O prompt omite justamente o foro principal.

### F6. Lacuna de evidência sistêmica: premissas "verificadas" sem fonte e blindadas contra contestação
> "respeitar rigorosamente as premissas verificadas abaixo. É proibido contradizê-las"

Nenhuma das cerca de 25 afirmações normativas e operacionais da seção 3 traz fonte, link ou artigo. Além disso, a proibição de contradizê-las impede que o "Agente Crítico" corrija os erros F1, F2, F3 e F7. Ele só confere as competências entre Caixa e MTE e a invenção de menus, nunca as próprias âncoras. Na prática, erros nas premissas passam adiante sem freio. A rubrica de autoavaliação (exigir nota "≥ 90/100" do próprio modelo) não substitui verificação.

---

## 3. Falhas relevantes

### F7. Norma desatualizada para a data base de dez/2026
> "Desde a MP nº 1.323/2025 (novembro de 2025), a habilitação retornou do INSS ao MTE; o canal INSS 135 ficou restrito a processos residuais"

- A MP foi **convertida na Lei nº 15.399/2026**, e a lei é que deve ser citada.
- Faltam os efeitos que mudam a jornada: biometria obrigatória, publicação mensal de beneficiários e inscrição obrigatória no CadÚnico (Lei 15.265/2025).
- A afirmação sobre o "INSS 135 residual" não tem fonte.

### F8. Generalização indevida do acórdão
> "determinou integração do Seguro-Desemprego ao eSocial"

A determinação se limita à modalidade **trabalhador formal** e é dirigida ao **MTE**. O acórdão não menciona a Caixa, a URA nem o CAIXA Cidadão. Usá-lo como âncora para as 5 modalidades e para a URA da Caixa é extrapolação.

### F9. Conflito mal enquadrado: encaminhamento ao 158
> "redirecionamento ao 158 vs. vedação de troca de canal no SAC"

Os arts. 13 e 16 do decreto proíbem que o **fornecedor** mande a demanda para **outro canal dele mesmo** (salvo atendimento presencial indispensável). O 158 é canal de **outro órgão**, que tem competência própria, e a própria guardrail 1 proíbe a Caixa de decidir matéria do MTE. A tensão real é de **competência**, não de troca de canal. Além disso, ela só existe se a F4 for resolvida a favor da aplicação do decreto.

### F10. LGPD: papéis e regime simplificados demais
> "Controlador (Caixa/MTE) e Operador (empresas terceirizadas…)" / "vedação de uso secundário de voz para treinamento de modelos próprios sem base legal"

- **Faltou a Dataprev** como operadora do MTE. O papel da Caixa também varia: pode ser controladora conjunta ou operadora do MTE, conforme o fluxo.
- Faltou o **regime de direito público**: quando a Caixa operacionaliza política pública, é tratada como Poder Público (LGPD, art. 24, par. único, e arts. 23 a 32), e as sanções são diferentes (art. 52, §3º).
- A "vedação" de uso secundário da voz **não está escrita** na LGPD. Ela é deduzida do princípio da finalidade (art. 6º, I) e, se houver biometria de voz, do regime de dado sensível (arts. 5º, II, e 11). Deveria ser apresentada como interpretação.
- Faltou o prazo de notificação de incidente (3 dias úteis, Res. CD/ANPD nº 15/2024).

### F11. Conflito de regimes de ouvidoria não identificado
> "prazo regulamentar de 10 dias úteis sob Resolução CMN nº 4.860/2020"

Para demandas de **serviço público**, a Lei 13.460/2017 (que o próprio prompt cita) fixa 30 dias, prorrogáveis por mais 30. O prompt não pergunta qual regime vale para uma reclamação sobre o seguro-desemprego feita à Ouvidoria da Caixa. Esse é um conflito real, mais sólido que vários dos listados.

### F12. Competência mal atribuída: o gestor do FAT ficou de fora
> "O MTE é o gestor e concedente: define elegibilidade, calcula valor…"

Os critérios vêm da **Lei 7.998 e das resoluções do CODEFAT**, o conselho deliberativo que gere o FAT. O prompt cita resoluções do CODEFAT, mas não inclui o CODEFAT entre os atores nem entre os órgãos de controle.

### F13. Lacuna operacional: prazo de 67 dias
> "controla o prazo de 67 dias de disponibilidade da parcela antes da devolução ao FAT"

O prazo é **legal** (Lei 7.998, art. 21), e a Caixa apenas o executa. Ficou de fora a **reemissão em até 2 anos** (art. 21, §2º), que é exatamente o desfecho do cenário "parcela devolvida".

### F14. Dupla função da Caixa omitida
> "A Dataprev processa e cruza bases governamentais (CNIS, FGTS, eSocial…)"

A Caixa é **agente operador do FGTS** (Lei 8.036/1990). Ela também está **a montante** da cadeia de dados, e não só no fim. Isso pesa no mapa de handoffs e na análise de LGPD.

---

## 4. Lacunas de evidência e fontes fracas

### F15. Telefones e horários sem fonte
> "horário humano … segunda a sexta (8h–21h) e sábados (10h–16h)"; "0800 726 2492 … (24h/7d)"; "Ouvidoria … 9h–18h"

Os números de telefone batem com o que o auditor conhece, mas horários mudam com frequência. Nada disso tem data de consulta ou link para a página da Caixa. Os horários não foram conferidos nesta auditoria.

### F16. Sistemas citados sem fonte e canais oficiais esquecidos
> "SISDE, SIBEN, SIISO/NIS … Benefícios Sociais CAIXA"; "Facilita"

São nomes de sistemas internos dados como fato, sem fonte. O próprio prompt manda marcar "o que exige confirmação técnica", mas não faz isso aqui. Não foi possível identificar o que seria o canal "Facilita" do MTE. Em contrapartida, ficaram de fora os apps públicos **CAIXA Trabalhador** e **FGTS** e o **Empregador Web**. Este último é justamente o sistema paralelo ao eSocial que o TCU criticou.

### F17. Nome do cartão provavelmente errado
> "Cartão Social"

O cartão usado para seguro-desemprego, FGTS e PIS é o **Cartão do Cidadão**. Vale confirmar no site da Caixa.

### F18. Ator com papel errado na cadeia contratual
> "atores trabalhistas (sindicato de teleatendimento e MPT em repactuações)"

O MPT não participa de repactuação contratual. Repactuação é um instrumento de preço, puxado pelas convenções coletivas. O papel do MPT é fiscalizatório e de ação civil pública. Faltaram a **Auditoria-Fiscal do Trabalho** e a **NR-17, Anexo II** (teleatendimento), que é a norma central desse elo.

### F19. Base legal não citada
> "Pessoa idosa (prioridade legal)"

O prompt não aponta a norma que garantiria prioridade na **fila telefônica**. A Lei 10.048/2000 e o Estatuto da Pessoa Idosa tratam de atendimento prioritário, mas aplicá-los à fila da URA é uma interpretação que precisa ser justificada.

---

## 5. Atores relevantes omitidos

| Ator omitido | Por que é relevante |
|---|---|
| **CODEFAT** e sua Secretaria-Executiva | Gere o FAT e edita as resoluções que o próprio prompt cita |
| **Ministério da Pesca (RGP)** | O registro de pescador é pré-requisito do seguro-defeso |
| **MDS / CadÚnico** | Inscrição agora obrigatória para o pescador (MP 1.323 e Lei 15.265/2025) |
| **Auditoria-Fiscal do Trabalho (SIT/Detrae)** | Faz o resgate e origina o requerimento do trabalhador resgatado |
| **INSS** (dono do CNIS) | O CNIS é do INSS, e a Dataprev apenas o opera |
| **Receita Federal / Serpro** | Base do CPF e cogestão do eSocial |
| **MGI/SGD (gov.br)** | Login gov.br, que é a porta de entrada do requerimento |
| **Anatel e operadoras de telecom** | Numeração 0800 e quedas de ligação na rede, antes da URA |
| **Justiça Federal/JEF, AGU/PGU, MPF** | Contencioso e defesa da União (ver F5) |
| **Governança da Caixa**: Conselho de Administração, Comitê de Auditoria, Conselho Fiscal, e SEST/MGI | Faltam nas "3 linhas", que param na AUDIT |
| **Estados e municípios que operam o SINE** (Lei 13.667/2018) | O SINE é rede federativa, não um canal do MTE |
| **Empregador e contador** | Aparecem só como restrição, não como atores com papel e risco no inventário |
| **Ouvidoria-Geral do MTE** | Segunda instância do lado concedente |

**Normas também omitidas:** Lei 13.303/2016, Lei 15.455/2026, Lei 15.399/2026, Lei 14.129/2021 (Governo Digital), Lei 13.146/2015 (LBI) e Decreto 9.094/2017.

---

## 6. Quadro-resumo

| # | Tipo | Gravidade | Tema |
|---|---|---|---|
| F1 | Erro factual | Grave | Lei 14.133 aplicada à Caixa (correto: Lei 13.303) |
| F2 | Atribuição incorreta | Grave | 6 parcelas do resgatado vêm da Lei 15.455/2026 |
| F3 | Lacuna de evidência | Grave | Conteúdo do Acórdão 1.621/2026 não confirmado |
| F4 | Inferência mal-suportada | Grave | Decreto do SAC aplicado ao CAIXA Cidadão |
| F5 | Erro factual / ator omitido | Grave | Justiça Federal, e não Justiça do Trabalho |
| F6 | Fontes ausentes | Grave | Premissas sem fonte e blindadas contra o Crítico |
| F7 | Fonte desatualizada | Relevante | MP 1.323 convertida na Lei 15.399/2026 |
| F8 | Inferência mal-suportada | Relevante | Acórdão limitado ao trabalhador formal e ao MTE |
| F9 | Inferência mal-suportada | Relevante | Encaminhamento ao 158 vs. troca de canal |
| F10 | Lacuna / inferência | Relevante | LGPD: Dataprev, regime público, "vedação" de voz |
| F11 | Lacuna | Relevante | Ouvidoria: CMN 4.860 vs. Lei 13.460 |
| F12 | Atribuição / ator omitido | Relevante | CODEFAT ausente |
| F13 | Lacuna | Relevante | Reemissão em 2 anos (art. 21, §2º) |
| F14 | Ator omitido | Relevante | Caixa como agente operador do FGTS |
| F15 | Fonte ausente | Menor | Horários dos canais |
| F16 | Fonte ausente / omissão | Menor | Sistemas internos; apps CAIXA Trabalhador e FGTS |
| F17 | Provável erro factual | Menor | "Cartão Social" vs. Cartão do Cidadão |
| F18 | Atribuição incorreta | Menor | MPT em repactuações; NR-17 omitida |
| F19 | Fonte ausente | Menor | Prioridade do idoso na fila telefônica |

---

## Fontes consultadas

- [Decreto nº 13.135/2026 (Planalto)](https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/decreto/d13135.htm)
- [Confidata: o que muda no SAC](https://confidata.com.br/blog/decreto-13135-2026-o-que-muda-no-sac)
- [Tecnoblog: 80% das chamadas em até 20 segundos](https://tecnoblog.net/noticias/sac-tera-de-atender-80-das-chamadas-em-ate-20-segundos/)
- [TCU: notícia sobre o serviço digital do seguro-desemprego](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais)
- [TCU: sumário executivo da auditoria](https://portal.tcu.gov.br/publicacoes-institucionais/sumario-executivo/auditoria-seguro-desemprego-emprega-brasil)
- [Folha PE: TCU dá 180 dias ao governo](https://www.folhape.com.br/economia/ha-falhas-estruturais-no-servico-de-seguro-desemprego-diz-tcu/496136/)
- [MP nº 1.323/2025 (Planalto)](https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2025/Mpv/mpv1323.htm)
- [Agência Gov: seguro-defeso passa ao MTE](https://agenciagov.ebc.com.br/noticias/202511/seguro-defeso-passa-a-ser-administrado-pelo-ministerio-do-trabalho-e-emprego)
- [MDS: Informe Cadastro Único 82](https://www.gov.br/mds/pt-br/acoes-e-programas/cadastro-unico/informes/informe-cadastro-unico-82)
- [COAD: CODEFAT atualiza parcelas do resgatado](https://coad.com.br/home/noticias-detalhe/139504/codefat-atualiza-quantidade-de-parcelas-do-seguro-desemprego-devidas-ao-trabalhador-resgatado)
- [Contábeis: até 6 parcelas para o resgatado](https://www.contabeis.com.br/noticias/79185/seguro-desemprego-de-trabalhador-resgatado-passa-a-ter-ate-6-parcelas/)
- [Lei 7.998/1990 (Planalto)](https://planalto.gov.br/ccivil_03/Leis/L7998.htm)
- [Caixa: perguntas frequentes do seguro-desemprego](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/)
- [gov.br: recurso do seguro-desemprego](https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego)
