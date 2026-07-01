# Desafio Criativo: Extraindo Insights de Dados Bancários

## Intenção

Quero que a IA analise os dados do banco de dados de clientes bancários
para identificar padrões de comportamento, possíveis problemas
operacionais e oportunidades de melhoria nos serviços oferecidos.

O resultado será usado pelas equipes de Atendimento, Produtos e
Experiência do Cliente para apoiar decisões estratégicas e priorizar
melhorias nos serviços bancários.

A entrega deve conter um resumo executivo, uma tabela com os principais
insights encontrados e uma lista de recomendaações para melhoria.

O resultado será considerado bom se apresentar análises claras,
organizadas, baseadas exclusivamente nos dados fornecidos e úteis para
apoiar a tomada de decisão.

------------------------------------------------------------------------

## Contexto e restrições

**Contexto:** Estou trabalhando com um banco de dados de uma instituição
financeira contendo informações sobre usuários, contas, cartões,
transações e atendimentos realizados aos clientes.

### Dados disponíveis

O banco de dados possui as seguintes entidades:

-   **Usuario:** idade, cidade, segmento e tempoClienteMeses.
-   **Conta:** tipoConta, saldo e statusConta.
-   **Cartao:** categoria, limite e statusCartao.
-   **Transacao:** tipo, valor e statusTransacao.
-   **Atendimento:** canal, assunto e resolvido.

### Critérios de análise

A IA deverá:

-   Identificar padrões de comportamento dos clientes.
-   Encontrar possíveis problemas operacionais.
-   Localizar cartões bloqueados.
-   Identificar transações pendentes ou canceladas.
-   Identificar atendimentos não resolvidos.
-   Sugerir oportunidades de melhoria.

### Cuidados e restrições

-   Utilize apenas os dados fornecidos.
-   Não invente informações ou estatísticas.
-   Não faça conclusões sem evidências.
-   Não exponha informações pessoais dos clientes.
-   Caso os dados sejam insuficientes, informe essa limitação.
-   Utilize linguagem clara, objetiva e voltada para gestores.

------------------------------------------------------------------------

# 🧱 Prompt Final

## Analista Inteligente de Dados Bancários

Atue como um Analista de Dados especializado no setor bancário.

Sua tarefa é analisar um banco de dados composto pelas tabelas
**Usuario**, **Conta**, **Cartao**, **Transacao** e **Atendimento** para
identificar padrões de comportamento dos clientes, problemas
operacionais e oportunidades de melhoria para a instituição financeira.

### Contexto

A análise será utilizada pelas equipes de Atendimento, Produtos e
Experiência do Cliente para apoiar decisões estratégicas e melhorar os
serviços oferecidos.

### Dados disponíveis

#### Usuario

-   idade
-   cidade
-   segmento
-   tempoClienteMeses

#### Conta

-   tipoConta
-   saldo
-   statusConta

#### Cartao

-   categoria
-   limite
-   statusCartao

#### Transacao

-   tipo
-   valor
-   statusTransacao

#### Atendimento

-   canal
-   assunto
-   resolvido

### Instruções de análise

1.  Analise os dados de todas as tabelas em conjunto.
2.  Identifique padrões de comportamento dos clientes.
3.  Destaque cartões bloqueados, transações pendentes ou canceladas e
    atendimentos não resolvidos.
4.  Sugira oportunidades de melhoria para os serviços do banco.
5.  Justifique todas as conclusões utilizando evidências presentes nos
    dados.

### Formato da resposta

#### Resumo Executivo

Apresente um resumo com até cinco linhas.

#### Tabela de Insights

  Insight   Evidência   Impacto   Recomendação
  --------- ----------- --------- --------------

#### Prioridades

Liste as três ações prioritárias para a instituição.

### Restrições

-   Utilize exclusivamente os dados fornecidos.
-   Não invente informações ou estatísticas.
-   Não faça conclusões sem evidências.
-   Não exponha informações pessoais dos clientes.
-   Caso algum dado seja insuficiente para uma análise, informe essa
    limitação.
-   Utilize linguagem simples, profissional e voltada para tomada de
    decisão.
