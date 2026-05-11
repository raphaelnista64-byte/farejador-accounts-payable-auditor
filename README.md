# Farejador

Agente auditor de contas a pagar desenvolvido para validar notas fiscais, identificar pagamentos duplicados, apontar anomalias financeiras e apoiar a conferência operacional de despesas.

A solução foi concebida para reduzir falhas manuais no processo financeiro, aumentar a rastreabilidade dos pagamentos e oferecer uma visão mais segura sobre despesas, favorecidos, vencimentos, datas de pagamento e observações operacionais.

> Projeto estruturado por mim com foco em automação, validação de dados e apoio analítico no ecossistema Microsoft.

## 📌 Visão geral

O **Farejador** foi criado para atuar como um auditor operacional de contas a pagar, ajudando na leitura e validação de dados financeiros relacionados a despesas, fornecedores e pagamentos.

Seu papel é cruzar informações de pagamentos já realizados com registros operacionais, facilitando a identificação de inconsistências, duplicidades, anomalias e possíveis desvios no processo de conferência financeira.

## 🚨 Problema de negócio

Em rotinas de contas a pagar, a conferência manual pode gerar:

- Dificuldade para localizar pagamentos já realizados.
- Risco de duplicidade de pagamento.
- Falta de visibilidade sobre anomalias em despesas.
- Lentidão na auditoria de notas fiscais e parcelas.
- Dependência de planilhas para validação operacional.
- Baixa rastreabilidade sobre favorecido, vencimento, pagamento e observações.

## 🎯 Objetivo da solução

O projeto foi estruturado para:

- Validar registros de contas a pagar.
- Verificar notas fiscais e pagamentos já realizados.
- Identificar duplicidades e inconsistências.
- Consolidar informações financeiras relevantes em uma única consulta.
- Apoiar a auditoria operacional de despesas.
- Reduzir risco de erro humano em análises financeiras recorrentes.

## 🧠 Principais capacidades

- Consulta por favorecido.
- Filtragem por mês de pagamento.
- Leitura estruturada de despesas em planilha.
- Consolidação de valor total gasto.
- Retorno detalhado de favorecido, valor da parcela, mês, vencimento, data de pagamento, observação e filial.
- Apoio à identificação de padrões incomuns e inconsistências operacionais.

## ⚙️ Como a solução funciona

O fluxo do Farejador foi estruturado para receber entradas de consulta, processar dados de despesas e devolver informações financeiras consolidadas [file:185].

### Entradas principais
- **Favorecido**
- **Mês**

### Saídas principais
- Total gasto
- Favorecido
- Valor da parcela
- Mês
- Vencimento
- Data de pagamento
- Observação
- Filial

A automação utiliza leitura de dados em tabela, aplica filtros por favorecido e mês e retorna os resultados consolidados para consumo pelo agente [file:185].

## 🏗️ Arquitetura da solução

A solução foi estruturada com base em automação orientada a consulta e análise de registros financeiros.

### Componentes principais
- **Agente Farejador** — camada de interação e consulta.
- **Fluxo de automação** — processamento da lógica de busca, filtragem e consolidação.
- **Base tabular** — fonte de dados para leitura das despesas e pagamentos.
- **Resposta estruturada ao agente** — retorno padronizado para análise operacional [file:185].

## 🛠️ Stack tecnológica

O projeto foi construído no ecossistema Microsoft, com foco em automação e análise operacional [file:185][file:184].

- **Copilot Studio** — estruturação do agente.
- **Power Automate / Logic Workflow** — fluxo de processamento e resposta [file:185].
- **Excel Online (Business)** — leitura da tabela de despesas e pagamentos [file:185].
- **IA generativa com ações habilitadas** — suporte à consulta estruturada do agente [file:184].

## 📈 Valor para o negócio

O Farejador contribui para o processo financeiro ao:

- reduzir o esforço manual de auditoria;
- melhorar a visibilidade sobre pagamentos realizados;
- apoiar a detecção de duplicidades;
- aumentar a segurança na análise de despesas;
- facilitar a conferência de informações críticas do contas a pagar.

## 📂 Estrutura do repositório

```txt
farejador-accounts-payable-auditor/
├── README.md
├── json/
│   ├── farejador-configuration.json
│   └── farejador-accounts-payable-flow.json
├── bot/
│   └── farejador-bot-definition.xml
```

## 🗃️ Organização dos arquivos

Este repositório foi estruturado para separar configuração, lógica de automação e definição do agente:

- `README.md` — visão geral do projeto, contexto de negócio e arquitetura.
- `json/` — configuração do agente e fluxo de automação.
- `bot/` — definição estrutural do bot.

## 👨‍💻 Meu papel no projeto

Atuei na estruturação da solução com foco em automação de auditoria financeira e leitura operacional de dados de contas a pagar.

Minhas contribuições envolveram:

- definição da lógica funcional do agente;
- estruturação do fluxo de consulta e retorno;
- organização da leitura de dados financeiros;
- configuração da integração com base tabular;
- modelagem das entradas e saídas do processo;
- apoio à análise de pagamentos, duplicidades e inconsistências.

## 🚀 Possíveis evoluções

- identificação automática de pagamentos duplicados por regra de negócio;
- classificação de anomalias financeiras por criticidade;
- cruzamento entre nota fiscal, favorecido e histórico de pagamento;
- alertas proativos para inconsistências recorrentes;
- dashboards complementares para auditoria operacional.

## 📎 Documentação complementar

Os arquivos de configuração, definição do bot e automação principal estão organizados neste repositório para demonstrar a estrutura técnica do projeto.
