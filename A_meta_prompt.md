# A — Meta-prompt

> **Nota de transparência:** este arquivo é a **versão estruturada do pedido original**, reorganizado depois do fato nas subseções do modelo do exercício. O conteúdo é o mesmo que foi pedido ao assistente 1. A única adição é a lista de seções do prompt gerado, em *Formato de saída esperado*, tirada da orientação da Aula 03 (slide 53) e marcada como tal. O texto exatamente como foi enviado ao assistente 1 está preservado no fim, em [Pedido original enviado](#pedido-original-enviado).

## Objetivo

Elabore um **meta-prompt**, isto é, um prompt que outro assistente de IA com Deep Research vai executar. A pesquisa resultante deve **mapear os atores** envolvidos no Atendimento ao Seguro-Desemprego pela URA da Caixa: quem está presente na jornada e qual o papel de cada um. Ela vai servir de contexto para uma etapa seguinte, a construção de um mapa de atores com o `/grill-me`.

## Contexto do serviço público

- **Serviço:** Atendimento ao Seguro-Desemprego.
- **Canal:** URA (Unidade de Resposta Audível) da Caixa Econômica Federal.
- **Jornada:** o cidadão liga, navega pelos menus de voz e é roteado entre canais automatizados e atendentes. Ao final, eventualmente obtém uma resposta: status do benefício, agendamento ou encaminhamento ao posto físico.
- **Atores esperados:** cidadãos na ponta, operadores, supervisores, auditores, fornecedores de tecnologia e órgãos de controle, além dos sistemas automatizados na retaguarda.

## Papel do assistente

Atue como **engenheiro de prompts**. Transforme o objetivo e o contexto acima em um prompt estruturado e completo, pronto para ser executado por um assistente de pesquisa profunda.

## Instruções e restrições

1. O prompt gerado deve pedir a identificação de **todos** os atores da jornada: humanos, institucionais e sistemas automatizados, inclusive os que ficam fora do contato direto com o cidadão.
2. Para cada ator, a pesquisa deve descrever o **papel** que ele exerce na jornada.
3. O foco é o serviço indicado (Seguro-Desemprego pela URA da Caixa), sem desviar para outros serviços.

## Formato de saída esperado

Um prompt pronto para execução que produza um **mapeamento estruturado dos atores e de seus papéis**. *(Adição da versão estruturada, conforme a Aula 03, slide 53:)* o prompt deve ser organizado em seções (papel, contexto, entradas, passos, formato de saída e critérios de qualidade).

---

## Pedido original enviado

> Elabore um meta-prompt a respeito do Atendimento ao Seguro-Desemprego pela URA da Caixa, que é um serviço público em que o cidadão liga, navega menus de voz, é roteado entre canais automatizados e atendentes, e eventualmente obtém uma resposta (status do benefício, agendamento, encaminhamento ao posto físico). A jornada envolve uma diversidade de atores — cidadãos na ponta, operadores, supervisores, auditores, fornecedores de tecnologia, órgãos de controle — e sistemas automatizados na retaguarda. Mapear quem está ali e o papel de cada um é o trabalho.
