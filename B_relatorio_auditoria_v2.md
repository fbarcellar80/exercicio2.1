# Segunda Auditoria (audit_v2) — Meta-Prompt v2 "Orquestrador de Mapeamento de Atores e Sistemas — URA Seguro-Desemprego (CAIXA)"

**Data da auditoria:** 19/12/2026
**Objeto:** versão 2 do meta-prompt, apresentada como revisão a partir do audit_v1 ([Auditoria_Orquestrador_URA_Seguro-Desemprego.md](Auditoria_Orquestrador_URA_Seguro-Desemprego.md)).
**Perguntas da auditoria:**
- (a) cada falha do audit_v1 foi de fato endereçada?
- (b) a v2 introduziu falhas novas?
- (c) que pontos continuam abertos?

## Método e limitações

- As defesas e os fatos novos da v2 foram conferidos na web (Planalto, TCU, gov.br, Caixa, Câmara, Senado e imprensa especializada).
- A auditoria também confere as contestações da v2 ao audit_v1. Quando a contestação procede, o erro está registrado na seção 1.
- **Limitações:**
  - não foi lido o inteiro teor do Acórdão TCU 1.621/2026;
  - não foi lida a versão consolidada da Res. CODEFAT 957/2022;
  - o texto da Lei 7.998/1990 foi lido em parte literalmente e em parte por resumo;
  - não foram feitas chamadas-teste à URA.

---

## Veredito

A v2 é bem melhor que a v1. Os erros jurídicos graves (F1, F2, F5) foram corrigidos de fato, e o desenho epistêmico melhorou.

Mas a v2 diz que "incorpora integralmente" a revisão e que "nenhuma falha foi omitida", e isso não se sustenta:

- **6 falhas da v1 foram resolvidas só em parte** (F3, F6, F9, F13, F16, F18).
- **Surgiram 11 falhas novas** (N1 a N11), entre elas um número de processo do TCU errado, uma audiência do MPT que não foi encontrada e fornecedores privados apontados como atuais sem fonte.
- **Os 6 portões binários do Agente Crítico copiam a lista de falhas do audit_v1.** Todas as falhas novas passariam por eles sem ser barradas.
- **As falhas novas estão quase todas fora do sistema de rótulos.** O "Referencial de Domínio", a tabela de atores e as "Tensões" não usam os rótulos de evidência criados na Seção 3.

---

## 1. Correções ao próprio audit_v1

Contestações da v2 que procedem:

| Item | O que o audit_v1 disse | O que foi verificado agora |
|---|---|---|
| **F13** | "prazo de 67 dias (Lei 7.998, art. 21)" | **Errado.** A Lei 7.998 não contém "67 dias" nem a reemissão em 2 anos, e o art. 21 trata de despesas do programa. A v2 tem razão. A fonte do audit_v1 foi um resumo de busca que confundiu os textos. |
| **F16** | Sugeriu que faltava o app "CAIXA Trabalhador" e disse que "não identificou" o Facilita | O app atual se chama **Benefícios Sociais CAIXA**, como diz a v2. O **Facilita** existe: plataforma federal lançada em dez/2025 e desenvolvida pela Dataprev. Era uma lacuna do audit_v1, não uma falha da v2. |
| **F17** | "Cartão Social: provavelmente errado" | Exagero. Fontes secundárias (Serasa, Tecnoblog) registram "Cartão Social" como opção do menu do 0800 726 0207. |
| **F2 (sigla)** | "a sigla CODEFAT/MTE também está errada" | Exagero. "Resolução CODEFAT/MTE" e "MTE/CODEFAT" são usadas em publicações oficiais e em bases de legislação. |
| **F4** | Parafraseou o art. 1º, II, como "ofertam" | O texto diz **"ofertem ou prestem"**. A v2 está certa. |
| **F9** | Escreveu que o decreto proíbe mandar a demanda para "outro canal dele mesmo" | Isso era **interpretação do auditor**, não texto do decreto. A v2 transformou essa interpretação em citação literal (ver F9 na seção 2). |

---

## 2. (a) As falhas do audit_v1 foram endereçadas?

| # | Status na v2 | Avaliação |
|---|---|---|
| **F1** Lei 14.133 vs. 13.303 | ✅ Resolvido | Troca correta pela Lei 13.303 e pelo RLCC. O detalhe novo "RLCC aprovado pelo Conselho de Administração sob o art. 40" tem problema (ver N9). |
| **F2** Fonte das 6 parcelas | ✅ Resolvido | Conferido no Planalto: o art. 2º-C da Lei 7.998 traz 6 parcelas, em redação dada pela Lei 15.455/2026. A pendência da data de corte é legítima. |
| **F3** Conteúdo do Acórdão 1.621 | ⚠️ Parcial | Rebaixar os detalhes para "fonte secundária" foi correto. Mas a fonte é uma "**reportagem especializada publicada em 06/07/2026**" **sem veículo, título ou link**, o que não permite conferir nada. E a v2 junta à mesma pendência algo que já está confirmado: a notícia oficial do TCU registra a falta de "base de conhecimento única", inclusive na rede SINE, como **constatação**, sem a Enap. A v2 deveria separar o que está confirmado do que é só relato. |
| **F4** Decreto do SAC no CAIXA Cidadão | ✅ Resolvido | O enquadramento híbrido virou [ZONA CINZENTA], e a redação do art. 1º está correta. |
| **F5** Foro judicial | ✅ Resolvido | — |
| **F6** Premissas sem fonte e Crítico bloqueado | ⚠️ Parcial | Os avanços são reais: há rótulos e o Crítico pode contestar as âncoras. Restam três problemas. **(i) Rótulos inflados:** blocos marcados [VERIFICADO] contêm afirmações sem fonte, como "Dataprev envia lotes à Caixa", o Facilita em "jul/2026", a "instância única" do recurso e a frase "do mesmo fornecedor". Contêm também interpretações, como "Controladora conjunta ou Operadora". **(ii) Seções sem rótulo:** o "Referencial de Domínio", a tabela de atores e as "Tensões" não usam o sistema de rótulos, e é ali que entram as afirmações novas. **(iii) Portões presos ao audit_v1:** cada portão confere um item do audit_v1, então um erro novo passa por todos. A autoavaliação continua sendo feita pelo mesmo modelo. |
| **F7** MP convertida em lei | ✅ Resolvido | A defesa sobre o INSS 135 **procede**: o art. 2º da Lei 15.399/2026 deixa com o INSS os defesos até 31/10/2025. Ressalva: a Agência Câmara fala em "relatório anual de comercialização do pescado", e a v2, em "relatório anual de atividade pesqueira". Também não há fonte para "teto de despesa em 2026" e "regime de transição de autenticação", que aparecem no registro de respostas. |
| **F8** Generalização do acórdão | ✅ Resolvido nas âncoras | Mas a v2 cometeu o mesmo tipo de erro com a Genesys (ver N4). |
| **F9** Encaminhamento ao 158 | ⚠️ Parcial | A separação de conceitos está certa, mas surgiram dois problemas. (1) O bloco [VERIFICADO] diz "vedado redirecionamento a outro canal **do mesmo fornecedor**", e os arts. 13 e 16 dizem apenas "outro canal de atendimento". Isso é interpretação (do audit_v1) apresentada como texto. (2) Ficou de fora a **exceção expressa** dos arts. 13 e 16: o encaminhamento para atendimento **presencial indispensável** é permitido. Essa exceção pesa justamente no handoff Telefone → Agência/SINE. |
| **F10** LGPD | ✅ Resolvido nas âncoras | A descrição do art. 52, §3º, está correta. Mas a tabela de atores tem erros de papel LGPD (ver N8). |
| **F11** Conflito de ouvidorias | ✅ Resolvido | — |
| **F12** CODEFAT | ✅ Resolvido | — |
| **F13** 67 dias e reemissão | ✅ Defesa procede, com ⚠️ ressalva | A defesa contra a Lei 7.998 procede. Mas a base alternativa (Res. CODEFAT 957/2022, art. 21) **não foi confirmada no texto**. A Caixa confirma os 67 dias, não o artigo. A Res. 957 foi alterada várias vezes: a Res. 1.027/2025 revogou um artigo, e as Res. 1.031/2025 e 1.043/2026 a modificaram. Citar números de artigo sem indicar a versão consolidada é arriscado, e a v2 ainda os marca como [VERIFICADO]. |
| **F14** Caixa como agente do FGTS | ✅ Resolvido | A ilustração "15 recolhimentos de FGTS do doméstico" não tem fonte (LC 150/2015). |
| **F15** Horários | ✅ Resolvido formalmente | A fonte e o alerta de revalidação foram incluídos. O rótulo "[VERIFICADO]" continua forte para horários que fontes secundárias registram de formas diferentes. |
| **F16** Sistemas e Facilita | ⚠️ Parcial | A defesa procede quanto ao Benefícios Sociais CAIXA e à existência do Facilita. Mas a data está errada: o Facilita foi lançado em **dez/2025**, não divulgado "em jul/2026" nem em "06/07/2026". A Dataprev, que o desenvolveu, ficou de fora. E a v2 **ampliou** a lista de siglas sem fonte (SIPAS, SIPBS, SIACC, SICSD), citando "Relatório de Sustentabilidade 2023 e auditorias 2013–2015" sem link. |
| **F17** Cartão Social | ✅ Resolvido | A defesa procede em parte, e a nova redação está adequada. |
| **F18** MPT e NR-17 | ⚠️ Parcial | A correção conceitual está certa. Mas o exemplo adicionado é uma "audiência no MPT-SP em outubro/2026 entre SINTETEL, Multservice e Caixa", que não foi encontrada (ver N3). |
| **F19** Prioridade do idoso | ✅ Resolvido | O art. 11 do decreto existe e remete à Lei 10.741/2003. A v2 condiciona corretamente o efeito dele ao F4. |
| **Seção 5** Atores omitidos | ✅ Resolvido | Os 13 atores foram incorporados. |

**Saldo:** 13 resolvidos e 6 parciais. Nenhuma falha ficou sem resposta.

---

## 3. (b) Falhas novas introduzidas na v2

### N1. Número de processo do TCU errado
> "TC 007.641/2022-2 sobre R$ 174 bilhões entre 2018 e 2022, que apontou 29.535 parcelas indevidas a servidores … R$ 147 milhões"

Os números 29.535 e R$ 147 milhões existem, mas pertencem à auditoria **TC 006.464/2022-0** (Aviso 50/2024 do TCU à Câmara). Não foi encontrada referência ao TC 007.641/2022-2. O valor "R$ 174 bilhões" não tem fonte, e os totais de irregularidade publicados divergem entre si (R$ 1,9 bi e R$ 1,02 bi). É um erro de atribuição num trecho usado para sustentar a hipótese de transbordo.

### N2. Data e autoria do Facilita
> "Plataforma Facilita — canal oficial remoto divulgado pelo MTE/Agência Gov em jul/2026"

A Agência Gov noticiou o lançamento em **dezembro de 2025**. A plataforma foi desenvolvida pela Dataprev e reúne cerca de 20 serviços. A data está errada, e o ator tecnológico ficou de fora.

### N3. Audiência no MPT não localizada, apresentada como fato
> "papel ilustrado na audiência de mediação no MPT-SP em outubro de 2026 entre SINTETEL, Multservice e Caixa sobre o piso salarial das telefonistas"

Não foi encontrado nenhum registro. A única mediação do MPT envolvendo a Caixa em 2026 que foi localizada é a da **greve dos bancários** (Contraf-CUT × Caixa), que é outra categoria. Pode ser confusão ou invenção. Sem fonte, isso deveria estar rotulado como [FONTE SECUNDÁRIA / PENDENTE] ou sair do texto.

### N4. Fornecedor real atribuído à jornada errada
> "Genesys / Claro Empresas (orquestração com IA apresentada no CONAREC 2026 com foco inicial em 10 mil gerentes)"

O projeto existe, mas é para **gerentes de relacionamento**, não para a URA do CAIXA Cidadão. Colocá-lo na pilha da URA e no inventário de "Fornecedores Externos" da jornada é o mesmo tipo de extrapolação que a v2 corrigiu para o TCU no F8. Para Stefanini ("fluxos conversacionais dinâmicos") não há fonte.

### N5. Empresas privadas apontadas como prestadoras atuais sem fonte
> "Registros públicos de execução contratual e noticiário setorial/sindical documentam prestadoras … como Plansul, Indra e Multservice"

Nenhum registro é citado. Foi localizado apenas um contrato Caixa–Indra de **2015** (R$ 71 milhões, 2 anos), que está desatualizado. Plansul e Multservice não foram encontradas. Nomear empresas como operadoras de uma fila pública sem fonte datada é um risco de atribuição. As siglas de unidades internas (CECOT, CEACRBH, SUATE, GECEB) também aparecem como fato, fora do sistema de rótulos.

### N6. Fato contestado usado para sustentar uma hipótese
> "dificuldades no 158 (cujas chamadas de celular são tarifadas pela operadora)"

Notícias de maio de 2023 registram que o 158 e o 135 passaram a ser **gratuitos também por celular**. Outras fontes afirmam o contrário. O ponto está em aberto, mas a v2 o afirma como fato para apoiar a hipótese de transbordo para a URA da Caixa.

### N7. Números financeiros com fonte errada ou fraca
> "o Relatório de Gestão Integrado do MTE de 2025 registra que o FAT executou R$ 119,3 bilhões … R$ 90 bilhões ao Seguro-Desemprego e ao Abono"; "uma publicação sindical … 7,85 milhões de trabalhadores … R$ 59,09 bilhões"

Os R$ 119,3 bi não foram encontrados. Os R$ 90 bi aparecem no **anexo do FAT na PLDO 2027**, e o trecho consultado não diz o ano. O dado de 7,85 milhões vem de uma "publicação sindical" sem nome. Nenhum desses números tem rótulo de evidência.

### N8. Papéis LGPD errados na tabela e no próprio esquema
- Na tabela, a linha de "Supervisores, QA, WFM, Preposto **e Sindicatos**" recebe "Operador (BPO)". Sindicato não trata dados por conta da Caixa.
- "Infraestrutura sob Poder Público" e "Infraestrutura do Controlador/Operador" não são papéis da LGPD.
- Anatel aparece como "Controlador (telecom)". A Anatel regula, mas não controla o conteúdo das chamadas.
- O esquema do Bloco B passou a aceitar "**Poder Público (Art. 24, par. único)**" como valor de `papel_lgpd`. O art. 24 define um **regime**, não um papel: o ente sob esse regime continua sendo controlador ou operador. É um erro de categoria no esquema que todas as saídas vão herdar.

### N9. Governança da Caixa com base legal imprecisa
> "AUDIT — que reporta via PAINT/RAINT à CGU"; "Conselho de Administração, que aprova o RLCC (… art. 40 da Lei nº 13.303/2016)"

- Pela Lei 13.303, art. 9º, §3º, a auditoria interna fica **vinculada ao Conselho de Administração**, diretamente ou pelo Comitê de Auditoria. O PAINT e o RAINT são enviados à CGU, mas a linha de reporte é o CA.
- O art. 40 obriga a estatal a **publicar e manter atualizado** o regulamento. Ele não atribui a aprovação ao CA. A afirmação pode até estar certa, mas a base citada é outra.

### N10. Afirmação nova sem fonte sobre o recurso
> "julga recursos administrativos em instância única no prazo de 120 dias da notificação (Res. CODEFAT nº 957/2022, art. 27, § 2º)"

O gov.br confirma os 120 dias. "**Instância única**" e o artigo citado são novos e não têm fonte, mesmo marcados como [VERIFICADO]. Vale o mesmo alerta do F13 sobre a numeração de uma resolução já alterada várias vezes.

### N11. O texto se autodeclara corrigido
> "incorpora integralmente a revisão decorrente da auditoria técnica independente"

- A auditoria foi feita pelo mesmo tipo de ferramenta (um assistente de IA), a pedido do usuário, e não por uma instância independente.
- "Incorpora integralmente" contradiz as próprias pendências da v2.
- Para uso acadêmico, a origem da revisão deveria aparecer como ela é.

---

## 4. (c) Pontos que continuam abertos

1. **Inteiro teor do Acórdão 1.621/2026.** É preciso separar determinações, recomendações e constatações e **identificar a "reportagem de 06/07/2026"** (veículo e link).
2. **Data de corte da Lei 15.455/2026** (02/06 ou 02/07/2026).
3. **Versão consolidada da Res. CODEFAT 957/2022**, para confirmar os arts. 21, 27 §2º e 50 depois das alterações de 2025 e 2026.
4. **Se o Decreto 13.135 se aplica ao CAIXA Cidadão.** Continua aberto por natureza, e a v2 trata o ponto corretamente.
5. **Publicação mensal de beneficiários do seguro-defeso.** Veio da cobertura da MP feita pela Agência Senado. Falta conferir se sobreviveu na Lei 15.399/2026.
6. **Prestadoras de BPO atuais** do CAIXA Cidadão, a conferir no Portal de Licitações da Caixa ou via LAI.
7. **Gratuidade do 158 por celular** em 2026.
8. **Siglas legadas dos sistemas da Caixa**, que eram 3 e agora são 7, todas sem fonte.
9. **Origem dos números do FAT e do total de beneficiários.**

---

## 5. Recomendações para uma v3

1. **Rotular cada afirmação**, e não cada bloco. Um bloco [VERIFICADO] não deve conter interpretação nem dado sem fonte.
2. **Levar o sistema de rótulos para todas as seções**, inclusive o Referencial de Domínio, a tabela de atores e as Tensões.
3. **Dar ao Agente Crítico uma regra geral**, além dos portões específicos: todo número, data, empresa, processo ou sigla precisa de fonte com link e data de acesso, ou recebe [PENDENTE].
4. **Separar texto literal de interpretação** quando citar artigos, como no caso de "do mesmo fornecedor" nos arts. 13 e 16.
5. **Corrigir N1, N2 e N8 antes de qualquer uso**, porque afetam diretamente as saídas do meta-prompt.

---

## 6. Quadro-resumo

| Grupo | Itens | Total |
|---|---|---|
| Falhas do audit_v1 resolvidas | F1, F2, F4, F5, F7, F8, F10, F11, F12, F14, F15, F17, F19 (e Seção 5) | 13 |
| Falhas do audit_v1 resolvidas em parte | F3, F6, F9, F13, F16, F18 | 6 |
| Falhas do audit_v1 sem resposta | — | 0 |
| Contestações da v2 que procedem | F13, F16, F17, F2 (sigla), F4 (redação), F9 (interpretação) | 6 |
| Falhas novas da v2 | N1 a N11 | 11 |
| Pontos em aberto | itens 1 a 9 da seção 4 | 9 |

---

## Fontes consultadas

- [Decreto nº 13.135/2026 (Planalto)](https://www.planalto.gov.br/ccivil_03/_Ato2023-2026/2026/decreto/d13135.htm)
- [Lei 7.998/1990 (Planalto)](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm)
- [Lei 15.399/2026 (Planalto)](https://planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/L15399.htm)
- [Contábeis: novas regras do seguro-defeso](https://www.contabeis.com.br/noticias/76539/seguro-defeso-novas-regras-sancionadas/)
- [Agência Câmara: nova lei do seguro-defeso](https://www.camara.leg.br/noticias/1268930-nova-lei-endurece-regras-do-seguro-defeso-para-combater-fraudes/)
- [MDS: Informe Cadastro Único 82](https://www.gov.br/mds/pt-br/acoes-e-programas/cadastro-unico/informes/informe-cadastro-unico-82)
- [Legisweb: Res. CODEFAT 957/2022](https://www.legisweb.com.br/legislacao/?id=436595)
- [Legisweb: Res. MTE/CODEFAT 1.027/2025](https://www.legisweb.com.br/legislacao/?id=486736)
- [Legisweb: Res. CODEFAT 1.031/2025](https://www.legisweb.com.br/legislacao/?id=488145)
- [COAD: CODEFAT atualiza parcelas do resgatado](https://coad.com.br/home/noticias-detalhe/139504/codefat-atualiza-quantidade-de-parcelas-do-seguro-desemprego-devidas-ao-trabalhador-resgatado)
- [Caixa: app Benefícios Sociais CAIXA](https://www.caixa.gov.br/atendimento/aplicativos/caixa-trabalhador/paginas/default.aspx)
- [Serasa: Caixa Trabalhador](https://www.serasa.com.br/score/blog/caixa-trabalhador-entenda-o-que-e-e-como-usar/)
- [Agência Gov: lançamento do Facilita (dez/2025)](https://agenciagov.ebc.com.br/noticias/202512/facilita-brasil-governo-federal-lanca-novo-canal-digital-para-simplificar-servicos-a-trabalhadores-e-empresas)
- [Fenacon: Facilita](https://fenacon.org.br/noticias/governo-lanca-novo-canal-digital-para-simplificar-servicos-a-trabalhadores-e-empresas/)
- [Tecnoblog: Cartão do Cidadão](https://tecnoblog.net/responde/como-consultar-o-saldo-do-cartao-do-cidadao/)
- [Caixa: perguntas frequentes do seguro-desemprego](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/)
- [Contábeis: Alô Trabalho com 1,7 milhão de atendimentos](https://www.contabeis.com.br/noticias/72162/alo-trabalho-bate-1-7-mi-de-atendimentos/)
- [MTE: relatório de gestão da Ouvidoria 2025](https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/relatorios/relatorio-de-gestao-2025.pdf)
- [Folha PE: TCU e irregularidades de R$ 1,9 bilhão](https://www.folhape.com.br/economia/seguro-desemprego-tcu-encontra-irregularidades-em-r-19-bilhao-pago/314709/)
- [Câmara: Aviso 50/2024 do TCU](https://www2.camara.leg.br/atividade-legislativa/comissoes/comissoes-permanentes/cssf/arquivos/12-02-2024-aviso-50-gp-tcu)
- [TCU: inconsistências no seguro-desemprego](https://portal.tcu.gov.br/imprensa/noticias/inconsistencias-no-seguro-desemprego-causaram-prejuizo-a-administracao-publica)
- [TCU: serviço digital do seguro-desemprego](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais)
- [Consumidor Moderno: Caixa, Genesys e IA](https://consumidormoderno.com.br/caixa-genesys-ia-orquestracao-gerente-cliente/)
- [Baguete: contrato Caixa–Indra (2015)](https://www.baguete.com.br/noticias/caixa-contrato-de-r-71-milhoes-com-indra)
- [Midiamax: MPT e a greve da Caixa](https://midiamax.com.br/cotidiano/economia/2026/sem-acordo-mpt-recorre-justica-tentar-encerrar-greve-caixa-chega-14o-dia/)
- [MOP: ligações gratuitas para o INSS e o 158](https://meutudo.com.br/blog/inss-ligacoes-para-central-135-serao-gratis-para-celulares/)
- [PLDO 2027: avaliação atuarial do FAT](https://www.gov.br/planejamento/pt-br/assuntos/orcamento/orcamentos-anuais/2027/pldo/anexo-iv-14-avaliacao-atuarial-fat.pdf)
- [gov.br: recurso do seguro-desemprego](https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego)
