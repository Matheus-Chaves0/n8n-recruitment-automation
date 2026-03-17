# 🧠 Automação de Processo Seletivo com n8n

Este projeto utiliza o n8n para automatizar um fluxo completo de recrutamento, desde a captação de candidatos até o agendamento de entrevistas.

---

## 🚀 Funcionalidades

- 📋 Formulário de inscrição automatizado
- 📊 Armazenamento de candidatos no Google Sheets
- 📧 Envio automático de e-mails (aprovado/reprovado)
- 🧠 Filtro por pretensão salarial
- 🧑‍💻 Separação por cargo:
  - Desenvolvedor Júnior
  - Desenvolvedor Sênior
  - QA
  - Suporte
  - Banco de Dados
- 📅 Agendamento automático de entrevistas (Google Calendar)
- 🔔 Notificação para gestor da vaga

---

## 🔄 Fluxo da automação

1. Usuário preenche formulário
2. Sistema avalia pretensão salarial:
   - > 7000 → Reprovação automática
   - <= 7000 → Continua no processo
3. Dados são salvos no Google Sheets
4. Candidato recebe e-mail de aprovação
5. Sistema agenda entrevista automaticamente (se salário < 3000)
6. Gestor recebe notificação por e-mail

---

## 🛠️ Tecnologias utilizadas

- n8n
- Google Sheets API
- Gmail API
- Google Calendar API

---

## ⚙️ Como usar

1. Importe o arquivo `fluxo-entrevistas.json` no n8n
2. Configure suas credenciais:
   - Gmail
   - Google Sheets
   - Google Calendar
3. Execute o workflow

---

## ⚠️ Observações

- Credenciais não estão incluídas por segurança
- Configure manualmente no seu ambiente n8n

---

## 💼 Objetivo

Projeto desenvolvido para estudo de automação de processos e construção de portfólio para vagas de estágio/júnior em tecnologia.