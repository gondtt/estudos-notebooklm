# estudos-notebooklm

Contexto e objetivos:
Criei este repositório com fim de tornar público meu aprendizado e impressões sobre Inteligência Artificial no curso oferecido pela Digital Innovation Online. 
O Curso trouxe como proposta o envio de fontes de estudo para a I.A "NotebookLM", a organização do conteúdo apresentado, o tratamento de informações e uso de prompts direcionados para obtenção de melhores respostas. 
À luz deste contexto, optei por aprender sobre Cognição Preditiva com NotebookLM.

Curadoria de fontes:
https://alexandrecosta.blog/2024/11/29/a-mente-extendida-e-preditiva-andy-clark-desafiando-paradigmas-cognitivos-e-comportamentais/
https://www.filosofas.org/post/a-interrela%C3%A7%C3%A3o-entre-o-modelo-dos-m%C3%BAltiplos-esbo%C3%A7os-da-consci%C3%AAncia-e-o-processamento-preditivo
https://www.teses.usp.br/teses/disponiveis/8/8133/tde-17052023-114613/publico/2023_MariaLuizaIennacoDeVasconcelos_VCorrig.pdf
https://pmc.ncbi.nlm.nih.gov/articles/PMC2904053/
https://camilaleporace.com.br/index.php/2017/12/09/o-cerebro-que-preve-the-predictive-brain/

Engenharia de Prompt's: 
Primeira Pergunta:

      Explique de forma clara como a análise preditiva pode ser aplicada em dois contextos profissionais:
      1. na previsão e prevenção de fraudes financeiras;
      2. no apoio à gestão profissional de pessoas dentro das organizações.
      
      Seguindo essas instruções:
      Primeiro, defina brevemente, em palavras enxutas, o que é análise preditiva.
      Depois, explique separadamente sua aplicação em fraudes financeiras e em gestão de pessoas.
      Em cada caso, apresente:
      a) quais dados costumam ser analisados;
      b) quais padrões ou comportamentos podem ser identificados;
      c) como os modelos preditivos ajudam na tomada de decisão;
      d) quais benefícios e limitações existem.
      Use exemplos práticos e realistas em cada contexto.
      Ao final, compare os dois usos da análise preditiva, mostrando semelhanças e diferenças. Organize as respostas em tópicos e use linguagem natural.
Com esse prompt, meu objetivo foi inserir few-shot(através da listagem abcd) e CTP(Chain of Thought Prompt).
A resposta que obtive foi:
    
    A análise preditiva é uma ferramenta poderosa que utiliza dados históricos e modelos estatísticos para inferir a probabilidade de eventos futuros
    Em termos simples, ela transforma o passado em uma bússola para antecipar riscos e oportunidades
    Abaixo, explico como ela se aplica aos contextos de fraudes financeiras e gestão de pessoas:
    1. Previsão e Prevenção de Fraudes Financeiras
    Neste campo, o objetivo central é identificar a probabilidade de uma transação ou contrato ser ilícito antes que o prejuízo se concretize
    a) Dados analisados: Cruzam-se variáveis demográficas como gênero, estado civil, escolaridade e localização geográfica (estado/cidade) com o histórico de transações e comportamento de crédito do cliente
    b) Padrões identificados: Modelos de detecção de outliers (desvios de comportamento) são fundamentais para perceber quando uma movimentação foge do padrão habitual do usuário ou de seu nicho
    Identificam-se perfis de alto risco, como grupos que apresentam probabilidade de fraude acima de 70%
    c) Tomada de decisão: Os modelos ajudam a balizar o score de crédito
    Se o risco previsto é alto, a instituição pode bloquear automaticamente uma transação ou exigir etapas extras de verificação de identidade
    d) Benefícios e limitações: O principal benefício é a mitigação de perdas bilionárias ao visualizar o montante total de capital em risco
    A limitação reside na acurácia; um modelo é considerado bom acima de 70%, o que significa que ainda há uma margem de erro que pode gerar "falsos positivos", bloqueando clientes legítimos
    Exemplo Prático: Um sistema detecta que um contrato de empréstimo em nome de um cliente solteiro em uma região de alta incidência de fraudes possui 85% de chance de ser falso, suspendendo a liberação do dinheiro até uma checagem manual

    --------------------------------------------------------------------------------
    2. Apoio à Gestão Profissional de Pessoas
    Aqui, a análise preditiva atua na organização estratégica das equipes e na alocação eficiente de capital humano para responder aos desafios do negócio
    a) Dados analisados: Volume de contratos por região, produtividade histórica, necessidade de pessoal de campo e dados sobre a eficácia de equipes de cobrança
    b) Padrões identificados: Identifica-se em quais estados ou setores há uma sobrecarga de contratos em risco que exige maior atenção humana percebe-se a correlação entre o perfil da equipe e o sucesso na recuperação de crédito ou validação de dados
    c) Tomada de decisão: O gestor utiliza os insights para mobilizar equipes de forma inteligente se o modelo aponta alto risco em São Paulo, Minas Gerais e Bahia, o decisor pode contratar ou deslocar mais pessoal para esses locais, mantendo equipes reduzidas onde o impacto previsto é baixo
    d) Benefícios e limitações: O benefício é tornar o RH um parceiro estratégico que indica exatamente onde agir para manter a estabilidade da empresa
    A limitação é que o modelo foca em tendências estatísticas e pode ignorar nuances individuais dos colaboradores ou mudanças bruscas de mercado que os dados passados ainda não capturaram
    Exemplo Prático: Um diretor de RH visualiza um dashboard preditivo que aponta um aumento de contratos suspeitos no Mato Grosso. Ele decide contratar uma equipe de campo terceirizada para validar endereços presencialmente naquela região antes de expandir a operação local
    
    --------------------------------------------------------------------------------
    Comparação entre os dois usos
    Características
    Fraudes Financeiras
    Gestão de Pessoas
    Foco Principal
    Validação da veracidade (Verdadeiro vs. Falso)
    Otimização de recursos e alocação de equipes
    Natureza da Ação
    Defensiva e de controle de crédito
    Estratégica e operacional
    Semelhança
    Ambos buscam reduzir a incerteza e manter a homeostase (estabilidade) financeira da organização
    Ambos usam modelos de classificação e agrupamento para segmentar o risco
    Diferença
    A fraude foca no comportamento do cliente externo
    A gestão de pessoas foca na resposta da equipe interna frente aos riscos detectados
    Em ambos os casos, o profissional que domina essas análises deixa de apenas descrever o passado e passa a ser prescritivo, indicando o que deve ser feito com base no conhecimento adquirido para proteger o negócio.
    <img width="590" height="290" alt="image" src="https://github.com/user-attachments/assets/b699c92e-68cc-4bbd-b9f8-        b53bb1b67c44" /> (Imagem da tabela a qual o texto foi extraído com perda de formatação).

Conclui, então, como satisfatória.

A fim de analisar a potência de análise de fontes da IA mesmo sobre uma informação vaga, enviei um prompt sem quaisquer compreensões de engenharia. Foi este "Como o erro de predição revela mentiras em conversas?"
A resposta que obtive foi: 

    O erro de predição atua como uma ferramenta biológica de detecção de mentiras ao sinalizar discrepâncias entre o comportamento esperado (modelo interno) e os estímulos sensoriais reais captados durante uma interação
    . Sob a ótica do processamento preditivo, seu cérebro não é um receptor passivo, mas um "cientista" que testa hipóteses constantes sobre a honestidade do interlocutor
    .
    Aqui estão os mecanismos pelos quais esse processo revela mentiras:
    1. Quebra do Modelo de "Normalidade" (Priors)
    Seu cérebro possui priors — dados estatísticos de experiências passadas sobre como uma pessoa honesta se comporta (tom de voz, fluidez na fala, contato visual)
    . Quando alguém mente, ela frequentemente produz sinais que não "encaixam" nesse modelo esperado. Essa diferença entre a previsão (honestidade) e a realidade (sinais de hesitação ou microexpressões) gera um sinal de erro de predição
    .
    2. Alto Valor Informativo da Surpresa
    No sistema nervoso, estímulos que confirmam nossas previsões têm baixo valor informativo e são suprimidos para economizar energia
    . No entanto, os erros de predição carregam grande valor e atraem imediatamente a atenção
    .
    Em uma mentira, um detalhe incoerente (um "ruído" na narrativa ou um gesto contraditório) funciona como uma "surprisal" estatística que força o cérebro a sair do "piloto automático" e focar intensamente naquilo que não foi previsto
    .
    3. Percepção "Floresta primeiro, árvores depois"
    O cérebro percebe primeiro a essência geral da conversa (a "floresta") baseada em expectativas
    . Se ocorre um erro de predição significativo na atitude do outro, o sistema redireciona os recursos cognitivos para os detalhes (as "árvores")
    . É nesse momento que você começa a notar inconsistências específicas que antes passariam despercebidas, como a dilatação das pupilas ou mudanças sutis no ritmo cardíaco do outro, que podem influenciar sua própria percepção da situação
    .
    4. Uso da Inferência Ativa para Testar a Mentira
    Para reduzir a incerteza gerada pelo erro de predição, você utiliza a inferência ativa
    . Isso significa que você age sobre o ambiente — por exemplo, fazendo uma pergunta "isca" ou mudando o tópico subitamente — para extrair novas amostras sensoriais
    . Se a resposta da pessoa gerar novos erros de predição (como uma gagueira inesperada ou uma história que muda), seu cérebro atualiza o modelo interno para a hipótese de que a pessoa está, de fato, mentindo
    .
    5. O Papel da Psicologia Popular
    Utilizamos a psicologia popular (folk psychology) para atribuir crenças e desejos aos outros e prever suas ações
    . A mentira cria uma "falha" nessa simulação mental. Como o cérebro busca manter a homeostase emocional e reduzir a incerteza, qualquer comportamento que viole a lógica de intenções que você projetou na pessoa causará um desconforto cognitivo, alertando-o de que a realidade manifesta do outro não condiz com seus estados internos
    .
    Em resumo, a mentira é detectada quando o fluxo ascendente de erros residuais (o que você realmente vê e ouve) é forte o suficiente para forçar seu cérebro a descartar a previsão de "verdade" e atualizar o modelo para "mentira"
Também foi satisfatória, apresentando baixo grau de alucinação e buscando unicamente nas fontes informadas.


Glossário compreendido com o projeto: 
Priori Bayesiana: Predição com base na expectativa e experiência geral;
Outliers: Indivíduos com capacidade de cognição fora da média;
Estágios de Piaget: Delimitam janelas de idade do ser-humano desde sua infância onde a cognição é desenvolvida;
Affordances: Possibilidades de interação como pistas do agente no ambiente.
