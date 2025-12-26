# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 26 de outubro de 2023  
**Empresa:** Abstergo Industries  
**Responsável:** Daniel Hespanhol  

---

### Introdução
Este relatório descreve o processo de implementação de serviços AWS na Abstergo Industries, uma empresa do setor farmacêutico, com o objetivo de reduzir custos operacionais de forma imediata e escalável. O projeto foi conduzido em três etapas, cada uma correspondendo a um serviço AWS estratégico para otimização de infraestrutura, armazenamento e processamento de dados.

---

### Descrição do Projeto
O projeto foi dividido em 3 etapas, cada uma focada em um serviço AWS específico, com casos de uso aplicados ao contexto farmacêutico.

#### Etapa 1: Amazon EC2 Auto Scaling
**Foco da ferramenta:** Otimização de custos com servidores sob demanda

**Descrição de caso de uso:**
Substituição de servidores físicos subutilizados por instâncias EC2 com Auto Scaling, garantindo que a capacidade computacional seja ajustada automaticamente conforme a demanda de processamento de dados clínicos e simulações moleculares. Isso elimina o custo de servidores ociosos e paga apenas pelo uso real.

#### Etapa 2: Amazon S3 Intelligent-Tiering
**Foco da ferramenta:** Redução de custos de armazenamento de dados

**Descrição de caso de uso:**
Migração de arquivos de pesquisa, documentação regulatória e backups de laboratório para o Amazon S3 com tiering inteligente. O serviço move automaticamente os dados entre tiers de acesso frequente e infrequente, reduzindo custos de armazenamento em até 40% sem perda de disponibilidade.

#### Etapa 3: AWS Lambda
**Foco da ferramenta:** Processamento sem servidor (serverless)

**Descrição de caso de uso:**
Automatização de processos de validação de dados de ensaios clínicos e geração de relatórios regulatórios. Com o Lambda, a empresa executa códigos sob demanda sem provisionar servidores, pagando apenas pelo tempo de execução, o que reduz custos com ambientes de desenvolvimento e teste.

---

### Conclusão
A implementação dos serviços AWS na **Abstergo Industries** tem como benefícios principais:

- Redução imediata de custos com infraestrutura e armazenamento
- Maior escalabilidade e flexibilidade para projetos de P&D
- Otimização automática de recursos, reduzindo a necessidade de intervenção manual
- Melhoria na eficiência operacional e na velocidade de processamento de dados

Recomenda-se a continuidade do uso dessas ferramentas e a avaliação periódica de novos serviços AWS, como Amazon RDS para bancos de dados gerenciados e AWS Cost Explorer para monitoramento detalhado de gastos.

---

### Anexos
1. [Manual de configuração do Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
2. [Política de tiering do Amazon S3 Intelligent-Tiering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering.html)
3. [Exemplos de scripts AWS Lambda para processamento de dados farmacêuticos](https://github.com/aws-samples)
4. [Dashboard de monitoramento de custos no AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)

---

**Assinatura do Responsável pelo Projeto:**  
**Daniel Hespanhol**  
*Cloud Solutions*
