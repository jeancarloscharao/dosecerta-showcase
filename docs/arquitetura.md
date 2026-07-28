# 🧠 Arquitetura do DoseCerta

## Visão geral

O **DoseCerta** é um sistema web de controle de medicamentos, sinais vitais e acompanhamento por cuidadores (com módulo de clínicas), projetado para unir **agenda de doses**, **lembretes**, **estoque**, **auditoria** e **relatórios** em um único painel. A solução foi estruturada em torno do **paciente em foco**, com superfícies e permissões distintas para paciente, cuidador e equipe clínica.

---

## Objetivo arquitetural

A arquitetura do DoseCerta foi pensada para atender cinco objetivos principais:

* garantir que doses programadas gerem lembretes e registros confiáveis
* permitir que cuidadores acompanhem pacientes sem misturar dados
* registrar quem executou cada ação clínica (auditoria)
* isolar regras de negócio em serviços reutilizáveis
* permitir evolução do módulo de clínicas sem quebrar o cuidado em casa

---

## Domínios funcionais da plataforma

A solução está organizada em domínios que refletem o ciclo real de adesão e acompanhamento.

### 1. Medicamentos e horários

* medicamentos com dosagem, instruções e vigência
* horários com dias da semana e status ativo
* planner/geração de doses do dia
* histórico com status (pendente, notificado, tomado, esquecido)

### 2. Notificações e scheduler

* verificação de horários a cada minuto
* envio de lembretes por e-mail via fila
* marcação automática de doses esquecidas
* alertas de estoque baixo e pendências para cuidadores

### 3. Estoque

* controle opcional por medicamento
* movimentações com saldo antes/depois
* consumo automático ao confirmar dose
* limiar de alerta configurável

### 4. Sinais vitais

* pressão arterial por período com classificação
* glicemia por período com faixas de referência
* histórico filtrável e exportação PDF

### 5. Cuidadores e autorizações

* vínculos cuidador ↔ paciente (convite ou cadastro)
* tipos de vínculo com permissões padrão editáveis
* contexto de paciente ativo em sessão
* dashboard agregado e alertas

### 6. Clínicas

* clínicas, membros (dono / atendente / médico) e pacientes
* agenda e fila (agendado → aguardando → em atendimento → finalizado)
* atendimento com queixa, notas e receituário
* ponte receita → medicamentos de casa

### 7. Relatórios

* PDF por listagem (filtros da tela)
* relatório consolidado do paciente por período

---

## Arquitetura lógica da solução

### Camada de apresentação

* painel Filament (`/admin`)
* landing page pública
* páginas de auth (login / registro)
* widgets de dashboard e seletor de paciente

### Camada de aplicação

Serviços de domínio concentram regras, por exemplo:

* planejamento e registro de doses
* envio de lembretes e alertas
* ledger de estoque
* leituras de pressão e glicemia
* convites e vínculos de cuidado
* agenda, atendimento e aplicação de receitas

### Camada de domínio / persistência

* modelos Eloquent
* enums de status e períodos
* policies com checagem de acesso ao paciente
* middleware de contexto do paciente

### Camada de infraestrutura

* MySQL
* filas (driver database)
* scheduler (comandos Artisan)
* SMTP para e-mails
* DomPDF para exportações

---

## Contexto do paciente

O **PatientContext** define qual paciente está em foco:

| Perfil | Comportamento |
|--------|---------------|
| Paciente | Usa a própria conta |
| Cuidador | Usa o paciente ativo da sessão (com vínculo válido) |
| Sem seleção válida | Auto-seleciona quando há um único paciente, ou exige escolha |

Esse contexto alimenta queries dos resources, widgets e relatórios — evitando vazamento entre pacientes.

---

## Fluxo de dose e notificação

```text
scheduler (1/min)
└── medicine:check-schedules
    ├── identifica horários ativos no minuto
    ├── cria dose se ainda não existir
    └── enfileira lembrete por e-mail

scheduler (1/h)
└── medicine:mark-missed-doses
    └── marca pendentes fora da janela como esquecidas

scheduler (15/min)
└── medicine:notify-caregiver-alerts
    └── alerta cuidador sobre atrasos / esquecidas / estoque

scheduler (diário)
└── medicine:check-low-stock
    └── notifica estoque baixo
```

---

## Autorização

* autenticação no painel Filament
* policies por recurso clínico
* trait de acesso ao paciente (`canAccessPatient` + permissões do vínculo)
* cuidador sem permissão recebe bloqueio (403)

Permissões típicas do vínculo:

* gerenciar medicamentos
* marcar doses
* gerenciar estoque
* registrar sinais vitais

---

## Stack

| Camada | Tecnologia |
|--------|------------|
| Framework | Laravel 12 |
| PHP | 8.2+ |
| Painel | Filament 3 |
| Banco | MySQL 8 |
| Filas | Database queue |
| PDF | barryvdh/laravel-dompdf |
| Containers | Laravel Sail |

Locale padrão: `pt_BR` · timezone: `America/Sao_Paulo`.

---

## Estrutura de pastas (resumo)

```text
app/
├── Console/Commands/     # scheduler (doses, alertas, estoque)
├── Filament/             # resources, pages, widgets
├── Models/
├── Notifications/
├── Policies/
├── Reports/              # definições de colunas PDF
├── Services/             # regras de negócio
└── Support/              # helpers (ex.: período de relatório)
```

---

## Banco de dados (visão conceitual)

| Grupo | Conteúdo |
|-------|----------|
| Contas | usuários, papéis paciente/cuidador |
| Medicamentos | medicamentos, horários, doses, estoque |
| Vitais | pressão arterial, glicemia |
| Cuidado | vínculos e permissões |
| Clínicas | clínica, equipe, pacientes, agenda, receitas |
| Infra | jobs, notifications, sessions |

> Este showcase **não** publica credenciais, chaves de aplicação, dumps de banco nem dados reais de pacientes.

---

## Decisões relevantes

* serviços de domínio em vez de lógica espalhada nos resources
* snapshot operacional da dose (criação, notificação, confirmação)
* auditoria via `performed_by` / “Registrado por”
* clínicas como extensão do cuidado, com ponte explícita para medicamentos de casa
* exportações PDF alinhadas ao que o usuário está visualizando

---

## Status da arquitetura

A base (medicamentos, doses, vitais, cuidadores e relatórios) está consolidada. O módulo de clínicas evolui com foco em agenda, atendimento e integração com o cuidado domiciliar.
