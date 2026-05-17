# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 17/05/26 - 19:16h
**Empresa:** Abstergo Industries 
**Responsável:** Odair Souza

## Introdução
Este relatório apresenta o processo de implementação de ferramentas e infraestrutura em nuvem na empresa **Abstergo Industries**, desenvolvido pelo especialista responsável **Odair Souza**. O objetivo central do projeto consiste no planejamento e na estruturação de 3 serviços essenciais de armazenamento e gerenciamento de dados da AWS (Amazon Web Services). A estratégia foi desenhada em um modelo evolutivo de 3 etapas, visando a redução imediata de custos operacionais na fase inicial e garantindo uma transição escalável e performática até uma arquitetura de Big Data consolidada na terceira etapa.

## Resumo de Custos

| Etapa / Fase | Serviço AWS Principal | Volumetria Estimada | Custo Mensal Projetado (R$) |
| :--- | :--- | :--- | :--- |
| **Etapa 1:** Sistema Inicial | Amazon S3 + Intelligent-Tiering | 10 TB | R$ 1.200,00 |
| **Etapa 2:** Crescimento | Amazon S3 Glacier + Storage Gateway | 100 TB | R$ 2.650,00 |
| **Etapa 3:** Big Data & Analytics | Amazon Redshift Serverless + Lake Formation | 500 TB | R$ 19.500,00 |

## Descrição do Projeto
O projeto de implementação foi estruturado metodologicamente para mitigar os riscos de migração e otimizar o orçamento da empresa. As etapas refletem o nível de maturidade tecnológica:

### Etapa 1: Sistema Inicial (Migração e Otimização Core)
- **Nome da ferramenta:** Amazon S3 (Simple Storage Service) com recurso S3 Intelligent-Tiering.
- **Foco da ferramenta:** Centralização de ativos digitais, eliminação de custos com servidores físicos locais e automatização do ciclo de vida básico dos dados comerciais.
- **Descrição de caso de uso:** Migração completa do file-server local e dos sistemas de backup legados da Abstergo Industries para buckets estruturados no Amazon S3. Com a ativação do *Intelligent-Tiering*, a AWS monitora os padrões de acesso e move automaticamente os arquivos menos acessados para camadas de armazenamento mais baratas.
- **Custo Unitário Estimado:** ~R$ 0,12 por GB/mês | **Total Mensal (10 TB):** R$ 1.200,00

### Etapa 2: Crescimento Escalável e Governança (Data Lake Foundation)
- **Nome da ferramenta:** Amazon S3 Glacier (Flexible Retrieval) integrado ao AWS Storage Gateway.
- **Foco da ferramenta:** Retenção de longo prazo, conformidade com legislações de proteção de dados (LGPD) e arquivamento de baixo custo.
- **Descrição de caso de uso:** Com o crescimento do volume de transações, dados históricos são movidos por políticas automáticas para o *Amazon S3 Glacier*, reduzindo drasticamente o preço. O *AWS Storage Gateway* é implementado localmente para manter em cache os arquivos operacionais mais recentes, criando uma ponte híbrida.
- **Custo Mensal Estimado (100 TB):** R$ 2.650,00

### Etapa 3: Sistema Big Data e Analytics (Modern Data Architecture)
- **Nome da ferramenta:** Amazon Redshift Serverless & AWS Lake Formation.
- **Foco da ferramenta:** Processamento analítico massivo (MMP), criação de um Data Warehouse corporativo e Business Intelligence (BI) em tempo real sobre Petabytes de dados.
- **Descrição de caso de uso:** O ecossistema consolida-se como um Data Lake gerenciado pelo *AWS Lake Formation*. O *Amazon Redshift Serverless* é integrado para rodar queries analíticas complexas diretamente sobre os 500 TB de dados, permitindo a extração de relatórios preditivos de mercado e cruzamento de dados de vendas.
- **Custo Analítico Estimado (500 TB + Computação):** R$ 19.500,00 / mês

## Conclusão
A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado a redução imediata de até 45% nos custos de manutenção de infraestrutura local logo na Etapa 1, evoluindo de forma sustentável, o que aumentará a eficiência e a produtividade da empresa. 

Ao alcançar a terceira etapa, a organização conclui a transição para uma infraestrutura de Big Data de alta performance. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias (como IA preditiva) que possam melhorar ainda mais os processos da empresa.

## Anexos

- **Anexo A:** Planilha de Projeção Financeira e Cálculo de TCO (Total Cost of Ownership) para 36 meses.
- **Anexo B:** Mapeamento de Políticas de Ciclo de Vida de Dados (S3 Lifecycle Rules Configuration).
- **Anexo C:** Diagrama de Arquitetura de Redes e Segurança do Data Lake.

---
Assinatura do Responsável pelo Projeto:

<br><br>
___________________________________________________<br>
**Odair Souza**<br>
Responsável pelo Projeto de Infraestrutura em Nuvem<br>
Abstergo Industries
