---
titulo: AMD usa agentes de IA para converter 100 projetos de CUDA para ROCm
resumo: >-
  Projeto batizado de 'Moat' automatiza a dolorosa tarefa de portar código de
  GPUs NVIDIA para o ecossistema AMD, usando agentes de inteligência artificial
  em vez de trabalho manual.
data: '2026-12-12'
fonte_url: >-
  https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html
fonte_nome: Hacker News
tags:
  - AMD
  - ROCm
  - CUDA
  - Inteligência Artificial
  - GPU
---
A AMD apresentou um projeto interno chamado 'Moat', que utiliza agentes de inteligência artificial para automatizar a portabilidade de código escrito em CUDA — a plataforma proprietária da NVIDIA para computação em GPU — para o ROCm, o ecossistema aberto da própria AMD. Segundo o blog oficial da AMD, o experimento envolveu a conversão de cerca de 100 projetos reais, testando até que ponto agentes de IA conseguem lidar com uma tarefa historicamente trabalhosa e cheia de detalhes técnicos específicos de arquitetura de hardware.

Portar código de CUDA para ROCm sempre foi um dos principais obstáculos para desenvolvedores que querem rodar cargas de trabalho de machine learning e computação científica em GPUs AMD. Embora o ROCm tente oferecer compatibilidade com APIs similares às da NVIDIA, diferenças em kernels, otimizações de memória e bibliotecas auxiliares costumam exigir ajustes manuais extensos, o que desestimula boa parte da comunidade a migrar ou manter suporte dual.

Com o avanço de agentes de IA capazes de ler, interpretar e reescrever código de forma mais autônoma, a AMD decidiu testar se esse tipo de ferramenta poderia acelerar drasticamente esse processo. De acordo com a publicação, o objetivo do Moat não foi apenas traduzir sintaxe, mas também identificar padrões problemáticos, sugerir otimizações específicas para a arquitetura AMD e validar se o código portado mantinha o comportamento e desempenho esperados.

O resultado do experimento com 100 projetos serve como um indicativo de maturidade: se agentes de IA conseguem lidar com a complexidade real de bibliotecas usadas em produção, isso pode reduzir significativamente a barreira de entrada para empresas e pesquisadores que hoje dependem exclusivamente do ecossistema CUDA. Para a AMD, que vem tentando ganhar espaço no mercado de hardware para IA dominado pela NVIDIA, iniciativas como essa são estratégicas para tornar o ROCm uma alternativa mais viável e menos trabalhosa de adotar.
