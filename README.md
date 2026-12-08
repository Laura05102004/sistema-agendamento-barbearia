cd frontend
cp .env.example .env
npm install
npm run dev

# Sistema de Agendamento para Rede de Barbearias e Estúdios de Beleza

**Autora:** Laura Pamela Ribeiro Miranda Matias  
**Matrícula:** 2024006863  
**Disciplina:** ECOT11A — Laboratório de Engenharia de Software I (UNIFEI)

---

## Sobre o Projeto

Protótipo funcional (MVP) de um sistema web de agendamento online desenvolvido para substituir marcações manuais por telefone ou mensagens em uma rede de barbearias e estúdios de beleza.

Principais características previstas no escopo:
* Consulta pública de unidades, serviços, profissionais e horários livres sem exigência de login prévio.
* Cadastro e autenticação de clientes (nome, e-mail e telefone) no momento de efetivar a reserva.
* Pagamento realizado presencialmente no estabelecimento após o atendimento (sem cobrança online no sistema).
* Cancelamento ou reagendamento online permitido apenas com antecedência mínima de 2 horas.
* Visualização da agenda diária e bloqueio de horários para a equipe interna.

---

## Como Executar Localmente

> Caso a aplicação esteja publicada online, substitua ou complemente esta seção com o link direto de acesso.

### Pré-requisitos
* Node.js (versão 18 ou superior)
* npm ou yarn
* Banco de dados configurado (ex.: PostgreSQL ou SQLite, conforme o projeto)

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/SEU-USUARIO/sistema-agendamento-barbearia.git](https://github.com/SEU-USUARIO/sistema-agendamento-barbearia.git)
   cd sistema-agendamento-barbearia


 cd backend
cp .env.example .env
npm install
npm run dev
