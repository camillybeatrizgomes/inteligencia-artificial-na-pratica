# 💸 App de Finanças Pessoais do Venilton com Vibe Coding

Este projeto foi desenvolvido como um Desafio de Projeto da DIO de Vibe Coding utilizando o Lovable e o Copilot Web. A proposta é criar um aplicativo de organização financeira pessoal baseado em interações em linguagem natural.

---

## 📝 PRD Refinado no Copilot Web

```markdown
# PRD - App de Organização Financeira com Conversa Natural

## Visão Geral
Criar um aplicativo de organização de finanças pessoais que funcione por meio de conversas em linguagem natural.  
O objetivo é tornar o controle financeiro mais intuitivo, acessível e livre de burocracias como planilhas ou formulários complexos.

## Problema a Resolver
Muitas pessoas abandonam o controle financeiro por acharem os aplicativos atuais complicados, exigindo entradas manuais e oferecendo pouca personalização.  
Queremos resolver isso com uma experiência conversacional fluida e recomendações automáticas que se adaptam ao perfil do usuário.

## Público-Alvo
Pessoas que desejam começar a organizar suas finanças de forma prática e sem complicações — especialmente iniciantes que não têm familiaridade com apps financeiros tradicionais.

## Funcionalidades-Chave
1. Registro de gastos via chat: O usuário descreve seus gastos em linguagem natural, como “gastei R$ 30 no mercado”.
2. Classificação automática de transações: O app identifica e categoriza os gastos com base no texto.
3. Definição e acompanhamento de metas financeiras: O usuário pode criar metas como “economizar R$ 500 até o fim do mês”.
4. Dicas personalizadas do Agente Financeiro: Um assistente virtual que sugere formas de economizar com base nos hábitos do usuário.
5. Relatórios simples e personalizados: Visualizações claras dos gastos, metas e progresso, adaptadas ao estilo do usuário.

## Princípio de Design Universal
A solução será construída com base em Design Universal, garantindo que o aplicativo ofereça uma experiência acessível, intuitiva e inclusiva para o maior número possível de pessoas — independentemente de idade, nível de alfabetização digital, limitações físicas ou cognitivas.  
Isso inclui:
- Interface clara e legível
- Navegação simples e sem sobrecarga de informações
- Compatibilidade com leitores de tela e comandos por voz
- Feedbacks visuais e auditivos para facilitar o uso

## Entregável da IA
Gerar um plano de MVP contendo:
- As principais telas (chat, metas, relatórios)
- Recursos técnicos necessários (NLP, categorização automática, motor de recomendações)
- Estratégia de validação inicial com usuários reais
- Linguagem acessível e tom educativo, em português
- Aplicação dos princípios de Design Universal desde o protótipo
```

---

## 💬 Interações com o Lovable

> Crie um App de Finanças Pessoais com base no seguinte PRD (Product Requirements Document): {PRD}

> Não gostaria de um valor inicial, o valor disponível será acrescentado conforme eu mencionar o deposito de um valor. E outra coisa, quero que seja como um App de banco, com login e cadastro. Também quero uma parte de relatório, para que eu veja o processo de gasto (despesas).

> Localizei mais um problema, quando eu falo no chat que "depositei o valor 500", o valor está saindo pela despesas, e não é isso que eu quero, o deposito tem que entrar no saldo.

> Faça com que no chat, possa remover ou editar uma transação feita, com base no valor inserido. Adicione essa funcionando, faça isso deixando todo zerado, como no inicio, para agora ir testando as funcionalidades.

## 🎯 Resultado Final

Acesse o protótipo funcional no Lovable:  
**[seu-coach-dinheiro.lovable.app](https://seu-coach-dinheiro.lovable.app)**

<img alt="image" src="app-de-financas.png" />

---
## 🔍 Funcionalidades do App de Organização Financeira

### 🧾 Monitoramento Financeiro
- **Total Gasto**: Exibe quanto foi gasto no mês e o percentual do orçamento utilizado.
- **Saldo Disponível**: Mostra o valor restante no mês, indicando se o saldo é positivo ou negativo.
- **Transações**: Conta o número de transações registradas no período.

### 🎯 Controle de Orçamento
- **Meta Mensal**: Define um limite de gastos para o mês.
- **Saldo Atual**: Compara os gastos com a meta e indica se você está dentro do orçamento.
- **Indicador de Progresso**: Mostra o percentual já gasto e quanto ainda pode ser utilizado.

### 💬 Assistente Financeiro Inteligente
Você pode conversar com o assistente para:
- Registrar gastos: `gastei R$50 no supermercado`
- Registrar depósitos: `depositei R$1000`
- Remover transações: `remover R$50`
- Editar transações: `editar R$50 para R$60`

### 💡 Dicas e Incentivos
- **Dica Rápida**: Motivação para continuar registrando seus gastos.
- **Dicas para Você**: Feedback positivo como:
  - `Parabéns! Está economizando`
  - `Você está gastando menos que o planejado`

---

✅ Ideal para quem quer manter o controle financeiro com praticidade e clareza.

---
## 🧠 Reflexão

### O que funcionou bem?  
O refinamento do PRD feito no Copilot ajudou muito, pois os créditos do Lovable acabaram em apenas 2 interações.

### O que não funcionou como o esperado?  
A interação para corrigir o problema do depósito não foi perfeita, só foi possível resolver no dia seguinte pela falta de créditos, mas consegui contornar com instruções adicionais.

### O que aprendi sobre conversar com IAs?  
Aprendi que é como conversar com um humano, é preciso ser claro, objetivo e fornecer contexto suficiente para que a IA entenda o que você quer.