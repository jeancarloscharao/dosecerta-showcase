# 💊 DoseCerta — Controle de medicamentos, sinais vitais e cuidadores

O DoseCerta é um sistema web de **controle de medicamentos**, **sinais vitais** e **acompanhamento por cuidadores**, criado para resolver um problema comum no dia a dia de quem faz tratamento contínuo:

👉 esquecer doses, perder o histórico, não ter quem acompanhe à distância e depender de anotações soltas no papel ou no WhatsApp.

[![🎥 Assista à demonstração](https://img.youtube.com/vi/HvPiZeZo77o/maxresdefault.jpg)](https://www.youtube.com/watch?v=HvPiZeZo77o)

A proposta é simples: **centralizar medicamentos, horários, lembretes, estoque, pressão, glicemia e vínculos de cuidado** em um único painel — com auditoria de quem registrou cada ação e relatórios em PDF.

---

## 🎯 Problema que resolve

Na rotina de medicamentos e acompanhamento clínico em casa:

* o horário da dose depende da memória (ou de um alarme genérico)
* o histórico de adesão fica incompleto ou inexistente
* o cuidador não sabe se a dose foi tomada sem ligar ou mandar mensagem
* pressão e glicemia ficam em cadernos separados, sem classificação
* o estoque do remédio acaba sem aviso
* levar um resumo organizado para a consulta médica dá trabalho

O DoseCerta organiza esse cenário com agenda do dia, lembretes por e-mail, confirmação de dose, estoque, sinais vitais e acompanhamento por cuidadores com permissões.

---

## ⚙️ Principais funcionalidades

### 💊 Medicamentos e doses

* Cadastro de medicamentos com dosagem, instruções e período de tratamento
* Um ou mais horários por medicamento, com dias da semana
* Geração automática das doses do dia
* Status: pendente, notificado, tomado ou esquecido
* Lembretes por e-mail no horário configurado
* Marcação de doses esquecidas após janela configurada

### 📦 Estoque

* Controle opcional de saldo por medicamento
* Ledger de entradas e saídas com saldo antes/depois
* Debito automático ao marcar dose como tomada
* Alerta de estoque baixo

### 🩺 Sinais vitais

* Pressão arterial por período (manhã / tarde / noite) com classificação automática
* Glicemia por período (jejum / pós-prandial) com faixas de referência
* Histórico filtrável e exportável

### 👥 Cuidadores

* Convites por e-mail com tipo de vínculo (familiar, cuidador, enfermeiro, médico)
* Permissões granulares (medicamentos, doses, estoque, sinais vitais)
* Seletor de paciente ativo no painel
* Dashboard agregado com pendências e alertas
* Coluna **Registrado por** em doses, estoque e vitais

### 🏥 Clínicas

* Cadastro de clínica com papéis (dono, atendente, médico)
* Agenda e fila de atendimento
* Queixa, notas clínicas e receituário
* Aplicação da receita nos medicamentos de casa do paciente

### 📄 Relatórios

* Exportação PDF das listagens (respeitando filtros ativos)
* Relatório consolidado do paciente por período

---

## 🧠 Diferenciais técnicos

* ⏰ **Scheduler + filas**
  * checagem de horários a cada minuto, lembretes assíncronos e alertas ao cuidador

* 🔐 **Isolamento por contexto de paciente**
  * paciente vê os próprios dados; cuidador só acessa vínculos ativos e permissões

* 🧾 **Auditoria operacional**
  * cada registro clínico pode indicar quem executou a ação

* 🧩 **Arquitetura em serviços**
  * painel Filament + serviços de domínio + policies de autorização

---

## 🏗️ Arquitetura

* **Backend:** Laravel 12 / PHP 8.2+
* **Painel:** FilamentPHP 3 (`/admin`)
* **Banco:** MySQL 8
* **PDF:** DomPDF
* **Infra:** Docker / Laravel Sail (filas + scheduler)

📄 Detalhes completos: [Arquitetura do sistema](./docs/arquitetura.md)

📋 Regras de negócio (linguagem acessível): [Regras de negócio](./docs/regras-de-negocio.md)

---

## 🔄 Fluxo de uso

1. Cadastro como paciente, cuidador ou clínica
2. Paciente cadastra medicamentos e horários (ou cuidador/clínica aplica receita)
3. O sistema gera as doses do dia e dispara lembretes
4. Usuário (ou cuidador autorizado) confirma a dose como tomada
5. Opcionalmente registra pressão, glicemia e movimentações de estoque
6. Cuidador acompanha pendências e recebe alertas
7. Relatórios PDF acompanham a adesão e o histórico clínico

---

## 📸 Demonstração

![Landing](./assets/landing.png)

![Como funciona](./assets/como-funciona.png)

![Dashboard](./assets/dashboard.png)

![Resumo do painel](./assets/painel-resumo.png)

![Medicamentos](./assets/medicamentos.png)

![Cadastro de medicamento](./assets/cadastro-medicamento.png)

![Doses de hoje](./assets/doses-hoje.png)

![Histórico de doses](./assets/historico-doses.png)

---

## 🔗 Acesso

👉 Disponível para testes: https://dosecerta.jeancarlos.com.br

| Área | Caminho |
|------|---------|
| Landing page | `/` |
| Painel | `/admin` |
| Login | `/admin/login` |
| Cadastro | `/admin/register` |

> O ambiente de demonstração é público para exploração do produto.  
> **Não utilize dados reais de pacientes** nem senhas reutilizadas de outros serviços.

---

## 🧠 Decisões arquiteturais

* Contexto de paciente centralizado para filtrar todas as telas clínicas
* Lembretes e alertas fora do request HTTP (fila + scheduler)
* Policies por permissão de vínculo, não só por autenticação
* Relatórios alinhados aos filtros da listagem (o que você vê é o que exporta)
* Módulo de clínicas conectado ao cuidado em casa via aplicação de receitas

---

## 🚧 Status

Em evolução contínua, com foco em adesão ao tratamento, experiência do cuidador e operação de clínicas.

---

## 👨‍💻 Autor

Jean Carlos Charão Sabino  
🔗 https://jeancarlos.com.br  
🔗 https://www.linkedin.com/in/jeancarloscharaosabino/
