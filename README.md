# 📊 Sistema de Meritocracia - TechSoluções

Projeto desenvolvido para automatizar o processo de avaliação anual de desempenho da empresa fictícia **TechSoluções**, calculando reajustes salariais com base no cargo e no histórico do colaborador.

---

## 🚀 Objetivo

Criar um sistema simples e funcional utilizando **HTML, CSS e JavaScript**, capaz de:

- Receber dados do colaborador
- Calcular o percentual de reajuste de acordo com o cargo
- Verificar histórico de faltas e atrasos
- Exibir um relatório detalhado na tela
- Bloquear reajuste caso o histórico não esteja adequado

---

## 🧠 Regras de Negócio

### 📌 Percentual de Reajuste por Cargo

| Cargo            | Percentual |
|------------------|------------|
| Aprendiz         | 0%         |
| Analista de TI   | 10%        |
| Gerente de TI    | 15%        |
| Diretor de TI    | 20%        |

### 📌 Critério de Aprovação

- ✅ Se o colaborador **não possui faltas e nem atrasos**, o reajuste é aprovado.
- ❌ Se houver **faltas ou atrasos**, o reajuste é bloqueado automaticamente.

---

## 🖥️ Funcionalidades do Sistema

- Campo para inserir:
  - Nome
  - Salário atual
  - Cargo
  - Quantidade de faltas
  - Quantidade de atrasos
- Botão para calcular reajuste
- Painel lateral exibindo:
  - Relatório completo
  - Valor do aumento
  - Novo salário
  - Status da avaliação

---
O projeto está todo concentrado em um único arquivo contendo:

- Estrutura HTML
- Estilização interna com CSS
- Lógica em JavaScript

---

## 📷 Exemplo de Resultado

Quando o colaborador possui histórico limpo:

```
Status: REAJUSTE APROVADO ✅
```

Quando possui faltas ou atrasos:

```
O reajuste foi BLOQUEADO.
Favor procurar o RH para orientação.
```

