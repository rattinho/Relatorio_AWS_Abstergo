# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
### Abstergo Industries

---

**Data de início:** Janeiro de 2026  
**Empresa:** Abstergo Industries  
**Responsável:** Felipe Guimarães Ratto  

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Felipe Guimarães Ratto. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar diminuição de custos imediatos, otimizar a infraestrutura tecnológica da rede de farmácias e garantir maior escalabilidade, segurança e eficiência operacional entre as filiais.

---

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1 — Amazon S3 (Simple Storage Service)

- **Foco:** Armazenamento seguro e escalável de arquivos
- **Caso de uso:** Centralização de documentos fiscais, receitas médicas digitalizadas e arquivos de backup de todas as filiais da rede Abstergo Industries. O Amazon S3 substitui servidores de arquivos locais, eliminando custos com hardware e manutenção física, com cobrança apenas pelo armazenamento efetivamente utilizado.

### Etapa 2 — Amazon SQS (Simple Queue Service)

- **Foco:** Sincronização de mensagens e pedidos entre filiais
- **Caso de uso:** Implementação de filas de mensagens para garantir a comunicação assíncrona e confiável entre as filiais da rede. O Amazon SQS gerencia o fluxo de pedidos, transferências de estoque e notificações entre unidades, evitando perdas de dados em caso de instabilidade na rede e reduzindo a necessidade de integrações ponto a ponto custosas.

### Etapa 3 — Amazon RDS (Relational Database Service)

- **Foco:** Banco de dados gerenciado e centralizado
- **Caso de uso:** Migração dos bancos de dados locais de cada filial para um banco de dados relacional centralizado na nuvem, gerenciado pela AWS. O Amazon RDS consolida o cadastro de clientes, controle de estoque e histórico de vendas em uma única fonte de verdade, eliminando custos com licenças de software, servidores dedicados e equipe de DBA.

---

## Conclusão

A implementação dos serviços Amazon S3, Amazon SQS e Amazon RDS na empresa Abstergo Industries tem como esperado resultado a redução significativa de custos operacionais com infraestrutura física, eliminação de gastos com manutenção de servidores locais, maior confiabilidade na troca de informações entre filiais e centralização dos dados da rede em um ambiente seguro, gerenciado e altamente disponível.

Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa, como a adoção futura de Amazon CloudWatch para monitoramento de custos e AWS Auto Scaling para elasticidade de recursos.

---

Assinatura do Responsável pelo Projeto:

**Felipe Guimarães Ratto**  
*Responsável pela Implementação AWS*  
Abstergo Industries — Janeiro de 2026