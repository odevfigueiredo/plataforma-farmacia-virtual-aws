# Farmácia virtual na AWS · Guia técnico

[← Apresentação](../README.md)

[Diagrama de Arquitetura](#diagrama-de-arquitetura) · [Arquitetura da Solução](#arquitetura-da-solução) · [Segurança](#segurança) · [Escopo e validação](#escopo-e-validação)

## Visão Geral

_A aplicação simula um sistema de e-commerce farmacêutico, contemplando:_
- Autenticação de usuários  
- Catálogo de produtos  
- Carrinho de compras  
- Processamento de pedidos  
- Painel administrativo  
A solução aplica conceitos reais de computação em nuvem por meio de uma arquitetura em camadas utilizando serviços gerenciados da AWS.

## Diagrama de Arquitetura
```mermaid
flowchart TB
    U["Usuário / Navegador"]
    CF["Amazon CloudFront"]
    S3FE["Amazon S3 (Frontend)"]
    ALB["Application Load Balancer (opcional)"]
    APP["Amazon EC2 / AWS Elastic Beanstalk"]
    RDS["Amazon RDS (MySQL / PostgreSQL)"]

    U --> CF
    CF --> S3FE
    CF -->|API| ALB
    ALB --> APP
    APP --> RDS

    subgraph Apoio["Serviços de Apoio"]
        IAM["Amazon IAM - Controle de permissões"]
        COG["Amazon Cognito - Autenticação de usuários"]
        S3AS["Amazon S3 - Imagens e arquivos"]
        CW["Amazon CloudWatch - Monitoramento e logs"]
    end

    APP --- IAM
    APP --- COG
    APP --- S3AS
    APP --> CW
```
## Arquitetura da Solução

A proposta organiza três camadas da aplicação e duas áreas de apoio.
1. Frontend (Apresentação):
- Amazon S3 (Static Website Hosting)
- Amazon CloudFront (CDN)

2. Backend (Aplicação):
- Amazon EC2 ou AWS Elastic Beanstalk
- API REST (Node.js, Python ou Java)

3. Banco de Dados (Dados):
- Amazon RDS (MySQL ou PostgreSQL)

4. Segurança e Gerenciamento:
- AWS IAM, Security Groups e VPC
- HTTPS via CloudFront ou Load Balancer

5. Monitoramento:
- Amazon CloudWatch

## Relatório de Implementação (Caminho e Conteúdo)

[Abrir o relatório de custos](../RELATÓRIO.md)

O que o relatório contém:
- Contexto do projeto: objetivo de redução imediata de custos operacionais na AWS.
- Etapa 1 — Amazon EC2 Auto Scaling: ajuste automático de capacidade para eliminar recursos ociosos e reduzir custos de computação.
- Etapa 2 — Amazon S3 Intelligent-Tiering: otimização de armazenamento ao mover dados entre camadas de menor custo conforme padrão de acesso.
- Etapa 3 — AWS Cost Explorer & AWS Budgets: visibilidade, análise de consumo e controle proativo de gastos.
- Hipóteses a validar: economia, maior eficiência de infraestrutura e governança financeira.

_Este relatório documenta decisões de arquitetura e práticas de FinOps, servindo como evidência de competências em otimização de custos, governança e operação em nuvem._

## Tecnologias Utilizadas

- Frontend: HTML5, CSS3, JavaScript (ou React)
- Backend: Node.js / Python (Flask, Django) / Java (Spring Boot)
- Banco de Dados: MySQL ou PostgreSQL (Amazon RDS)
- Infraestrutura: AWS (EC2, S3, RDS, CloudFront, IAM, VPC, CloudWatch)

## Funcionalidades

- Cadastro e autenticação de usuários
- Listagem e busca de produtos
- Carrinho de compras
- Finalização de pedidos
- Administração de produtos e pedidos

## Implantação na AWS (Resumo)

1. Criar uma VPC com sub-redes públicas e privadas
2. Provisionar o Amazon RDS em sub-rede privada
3. Criar o Backend em EC2 ou Elastic Beanstalk
4. Hospedar o Frontend no Amazon S3
5. Configurar o CloudFront para distribuição global
6. Definir segurança com IAM e Security Groups
7. Ativar monitoramento com CloudWatch
8. O roteiro detalhado de implantação encontra-se na documentação do projeto.

## Segurança

- Acesso ao banco restrito apenas às instâncias da aplicação
- Permissões mínimas com IAM Roles
- Comunicação criptografada via HTTPS
- Monitoramento contínuo com CloudWatch

## Monitoramento

- Métricas de CPU, memória e rede
- Logs da aplicação
- Alarmes configuráveis para incidentes

## Escopo e validação

Este repositório contém a proposta e o relatório de arquitetura, não uma aplicação ou implantação reproduzível. Funcionalidades e economias são hipóteses de projeto; não representam serviços provisionados ou custos medidos. A validação futura deve considerar rede, IAM, orçamento, infraestrutura como código e destruição dos recursos de laboratório.
