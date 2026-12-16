---
titulo: >-
  Voyage AI apresenta método de compressão sem perdas muito mais rápido usando
  LLMs
resumo: >-
  Pesquisadores da Voyage AI dizem ter encontrado uma forma de usar modelos de
  linguagem para compressão de dados sem perdas com ganhos expressivos de
  velocidade, um dos principais obstáculos dessa abordagem até hoje.
data: '2026-12-16'
fonte_url: >-
  https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/
fonte_nome: Hacker News
tags:
  - inteligência artificial
  - LLM
  - compressão de dados
  - Voyage AI
  - machine learning
---
A ideia de usar modelos de linguagem para compressão sem perdas não é nova: como LLMs são excelentes em prever qual será o próximo token de um texto, essa capacidade pode ser combinada com técnicas clássicas de codificação por entropia, como a codificação aritmética, para representar dados de forma muito mais compacta do que algoritmos tradicionais. Quanto melhor o modelo prevê o próximo elemento de uma sequência, menos bits são necessários para codificá-la sem perda de informação.

O problema é que, até agora, essa abordagem esbarrava em um obstáculo prático significativo: a velocidade. Rodar um modelo de linguagem grande para gerar probabilidades token a token é um processo custoso computacionalmente, o que tornava a compressão baseada em LLMs interessante do ponto de vista acadêmico, mas inviável para uso em escala.

Segundo a Voyage AI, a empresa desenvolveu uma abordagem capaz de acelerar substancialmente esse processo, tornando a compressão sem perdas baseada em modelos de linguagem muito mais rápida do que as implementações anteriores. A proposta busca preservar os ganhos de taxa de compressão típicos de LLMs — geralmente superiores aos de compressores tradicionais como gzip ou zstd — sem o custo de desempenho que normalmente acompanha essa técnica.

A publicação, divulgada no blog da empresa e repercutida na comunidade do Hacker News, desperta interesse principalmente entre desenvolvedores que lidam com armazenamento e transmissão de grandes volumes de dados, já que uma compressão mais eficiente e rápida pode significar economia direta de espaço e custo de infraestrutura. Ainda não está claro em que medida a técnica poderá ser adotada comercialmente ou integrada a produtos existentes, mas o avanço reforça uma tendência de usar modelos de linguagem para tarefas além da geração de texto.
