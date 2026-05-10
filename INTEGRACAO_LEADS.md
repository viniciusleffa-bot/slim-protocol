# SLIM PROTOCOL — Integração de Leads

## 📋 Visão Geral

A landing page está configurada para enviar automaticamente os dados do formulário para um banco de dados via webhook. Siga as instruções abaixo para ativar a integração.

---

## 🔧 Opção 1: Integração com Google Sheets (Recomendado)

### Passo 1: Criar um Google Sheet

1. Acesse [Google Sheets](https://sheets.google.com)
2. Crie uma nova planilha chamada "SLIM PROTOCOL - Leads"
3. Crie as seguintes colunas na primeira linha:
   - A: `Nome`
   - B: `WhatsApp`
   - C: `Cidade`
   - D: `Altura`
   - E: `Peso`
   - F: `Objetivo`
   - G: `Tentou Emagrecer Antes`
   - H: `Deseja Perder (kg)`
   - I: `Maior Dificuldade`
   - J: `Preferência`
   - K: `Data do Lead`
   - L: `Hora do Lead`

### Passo 2: Configurar Make.com (Automação)

1. Acesse [Make.com](https://make.com) e crie uma conta
2. Clique em "Create a new scenario"
3. Procure por "Webhooks" e selecione "Custom Webhook"
4. Copie a URL do webhook (exemplo: `https://hook.us.make.com/...`)
5. Configure a ação para "Google Sheets" → "Add a row"
6. Conecte sua conta Google e selecione a planilha criada
7. Mapeie os campos do webhook para as colunas do Google Sheets

### Passo 3: Atualizar o Hook no Código

1. Abra o arquivo `/client/src/hooks/useFormSubmit.ts`
2. Localize a linha com `https://hook.us.make.com/YOUR_WEBHOOK_URL`
3. Substitua `YOUR_WEBHOOK_URL` pela URL do seu webhook do Make.com
4. Salve o arquivo

**Exemplo:**
```typescript
const response = await fetch(
  'https://hook.us.make.com/abcdef123456789/webhooks/incoming/xyz',
  {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      ...data,
      timestamp: new Date().toISOString(),
      data_lead: new Date().toLocaleDateString('pt-BR'),
      hora_lead: new Date().toLocaleTimeString('pt-BR'),
    }),
  }
);
```

---

## 📱 Informações de Contato

**WhatsApp:** [51 98022-0376](https://wa.me/5551980220376)

Todos os botões de WhatsApp no site direcionam para este número com a mensagem:
> "Olá, quero receber meu plano personalizado da SLIM PROTOCOL."

---

## 💰 Informação de Preço

**Badge na Hero Section:** "Parcelas a partir de R$ 147"

Este valor está exibido de forma elegante e premium na seção hero, logo abaixo do CTA principal.

---

## 🎯 Campos do Formulário

O formulário coleta as seguintes informações em 4 etapas:

### Etapa 1: Dados Pessoais
- Nome completo
- WhatsApp
- Cidade

### Etapa 2: Perfil Físico
- Altura (cm)
- Peso atual (kg)

### Etapa 3: Objetivos
- Objetivo principal (select)
- Já tentou emagrecer antes? (select)

### Etapa 4: Detalhes
- Quanto deseja perder? (select)
- Qual sua maior dificuldade? (select)
- Preferência de atendimento (online/domiciliar)

---

## ✅ Fluxo de Conversão

1. **Usuário preenche o formulário** (4 etapas)
2. **Dados são enviados** para o webhook do Make.com
3. **Tela de carregamento** com animação (5 etapas)
4. **Tela de aprovação** com botão WhatsApp
5. **Especialista recebe o lead** automaticamente no Google Sheets

---

## 🚀 Próximos Passos

1. ✅ Configurar o webhook do Make.com
2. ✅ Atualizar a URL no arquivo `useFormSubmit.ts`
3. ✅ Testar o formulário preenchendo todos os campos
4. ✅ Verificar se os dados aparecem no Google Sheets
5. ✅ Publicar o site

---

## 📞 Suporte

Para dúvidas sobre a integração, consulte:
- [Documentação do Make.com](https://www.make.com/en/help)
- [Google Sheets API](https://developers.google.com/sheets/api)

---

**Data de Criação:** 10 de Maio de 2026  
**Versão:** 1.0  
**Status:** Pronto para integração
