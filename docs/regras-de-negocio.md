# 📋 DoseCerta — Regras de Negócio

> Documentação escrita para pessoas não técnicas.  
> Explica **como o sistema funciona**, quem faz o quê e o que acontece em cada etapa.

---

## 💊 O que é o DoseCerta?

O DoseCerta é um sistema de **controle de medicamentos** e **acompanhamento de saúde**, pensado para uso em casa e também por clínicas.

Ele conecta três tipos de pessoa:

| Quem | O que faz |
|---|---|
| **Paciente** | Cadastra medicamentos, confirma doses, registra pressão/glicemia e exporta relatórios |
| **Cuidador** | Acompanha um ou mais pacientes, com permissões definidas no vínculo |
| **Clínica** | Agenda consultas, registra atendimento/receita e pode aplicar a receita nos medicamentos de casa |

---

## 👤 Cadastro e perfis

1. A pessoa cria uma conta informando nome, e-mail e senha.
2. Escolhe o tipo principal:
   * **Paciente** — cuida da própria rotina
   * **Cuidador** — acompanha outra pessoa
   * **Clínica** — cadastra um consultório/equipe
3. Uma mesma pessoa pode ser paciente e cuidador ao mesmo tempo (ex.: cuida do pai e também controla os próprios remédios).

---

## 💊 Medicamentos e horários

### Como um medicamento entra no sistema

1. O paciente (ou cuidador autorizado) cadastra o medicamento.
2. Informa nome, dosagem e, se quiser, instruções e período de tratamento.
3. Define um ou mais horários (ex.: 08:00 e 20:00).
4. Pode limitar a dias específicos da semana; se não marcar dias, vale para todos.

### O que acontece no dia a dia

1. No horário certo, o sistema cria a dose do dia (se ainda não existir).
2. Um e-mail de lembrete é enviado.
3. O usuário confirma **Tomei** ou marca como **Esquecido**.
4. Se ninguém confirmar dentro da janela, a dose pode ser marcada automaticamente como esquecida.

### Status possíveis de uma dose

| Status | Significado |
|---|---|
| **Pendente** | Ainda não houve confirmação |
| **Notificado** | Lembrete enviado |
| **Tomado** | Confirmado com horário de registro |
| **Esquecido** | Não tomado / marcado como perdido |

---

## 📦 Estoque

O controle de estoque é **opcional** por medicamento.

Quando ativado:

* dá para registrar entradas e saídas
* ao marcar a dose como tomada, o saldo pode ser debitado automaticamente
* se o saldo ficar abaixo do limite, o sistema alerta

Cada movimentação guarda saldo anterior, saldo novo, motivo e quem registrou.

---

## 🩺 Pressão arterial e glicemia

### Pressão arterial

* registra-se por **data + período** (manhã, tarde ou noite)
* só uma leitura por período no mesmo dia
* a classificação (ex.: normal, elevada, alta) é calculada automaticamente

### Glicemia

* registra-se por período (ex.: manhã em jejum ou tarde)
* a classificação usa faixas diferentes conforme o período
* valores muito baixos são tratados como hipoglicemia

Tudo fica no histórico, com indicação de quem registrou.

---

## 👥 Cuidadores

### Como o vínculo nasce

Há dois caminhos comuns:

1. **Convite** — o cuidador convida um paciente já cadastrado; o paciente aceita ou recusa.
2. **Cadastro pelo cuidador** — o cuidador cria a conta do paciente quando a pessoa ainda não tem acesso.

### Tipos de vínculo (exemplos)

| Tipo | Ideia geral |
|---|---|
| Familiar | Acompanhar doses e vitais, com menos poder de edição |
| Cuidador / Enfermeiro / Médico | Mais permissões de gestão clínica do dia a dia |

As permissões podem ser ajustadas caso a caso (medicamentos, doses, estoque, sinais vitais).

### Paciente ativo

Quando o cuidador acompanha mais de uma pessoa, ele escolhe o **paciente ativo**.  
Todas as telas clínicas passam a mostrar os dados dessa pessoa.

### Alertas ao cuidador

O sistema pode avisar o cuidador quando:

* uma dose está atrasada
* uma dose foi esquecida
* o estoque está baixo

---

## 🏥 Clínicas (visão geral)

### Papéis

| Papel | Responsabilidade típica |
|---|---|
| **Dono** | Configura a clínica e tem visão ampla |
| **Atendente** | Agenda, organiza fila e registra chegada |
| **Médico** | Inicia atendimento, registra notas e receita |

### Fluxo do atendimento

```text
Agendar / encaixe → Chegou → Em atendimento → Finalizar
```

No atendimento, a equipe pode registrar:

* queixa / motivo
* observações clínicas
* itens de receituário (nome, dose, via, quantidade, posologia etc.)

### Ponte com o cuidado em casa

Depois que a consulta é finalizada, a receita pode ser **aplicada nos medicamentos de casa** do paciente.  
Assim, o que foi prescrito na clínica vira a rotina de doses no painel do paciente/cuidador — sem retrabalho de cadastro.

---

## 📄 Relatórios

### PDF da listagem

Em várias telas (medicamentos, doses, estoque, pressão, glicemia…), o botão **Exportar PDF** gera um arquivo com **exatamente o que está filtrado na tela**.

### Relatório consolidado

No dashboard, o **relatório consolidado** junta em um único PDF:

* medicamentos ativos
* histórico de doses
* estoque
* pressão
* glicemia

É possível escolher o período (ex.: 7, 30, 90 dias, personalizado ou tudo).

---

## 🔐 Privacidade e segurança (regras práticas)

* cada paciente só vê os próprios dados
* cuidador só acessa pacientes com vínculo **ativo**
* permissão negada bloqueia a ação (não basta estar logado)
* ações feitas por outra pessoa ficam auditáveis (“Registrado por”)
* o ambiente de demonstração **não deve receber dados reais de pacientes**

Este repositório de showcase **não inclui** senhas, chaves de API, arquivos `.env`, dumps de banco nem documentos clínicos reais.

---

## 🔄 Resumo do ciclo completo

1. Conta criada (paciente, cuidador ou clínica)
2. Medicamentos e horários definidos
3. Sistema gera doses e envia lembretes
4. Dose confirmada (ou marcada como esquecida)
5. Estoque e sinais vitais atualizados conforme a rotina
6. Cuidador acompanha e recebe alertas
7. Relatórios PDF apoiam consultas e acompanhamento

---

## 🧪 Ambiente de demonstração

Disponível em: https://dosecerta.jeancarlos.com.br

Use o ambiente apenas para conhecer o produto.  
Evite cadastrar informações sensíveis de saúde de pessoas reais.
