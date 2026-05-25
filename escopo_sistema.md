# Documento de Escopo - Projeto Python

------

**Grupo:** 06

**Integrantes:**

- André Matos
- Antony Bruno
- Hiego Huta
- João Vitor
- Juliana Cavalcante
- Karina Krygsman
- Mariana Smith
- Rafael Queiróz
- Raphael Adonis
- Ramiro Sousa

**Versão:** 2.1 **Data:** 2026-05-23 **Status:** Em elaboração

> **Histórico de versões**
>
> | Versão | Data       | Alterações                                                   |
> | ------ | ---------- | ------------------------------------------------------------ |
> | 1.0    | 2026-05-13 | Versão inicial                                               |
> | 2.0    | 2026-05-22 | Padronização de nomenclatura (REGISTRO_TOMADA), inclusão de push_token, correção dos casos de uso, adição de RN09/RN10, alinhamento de instrucoes como obrigatório, definição de stack tecnológica, estratégia de geração de registros, endpoints REST e fuso horário |
> | 2.1    | 2026-05-23 | Alteração de stack do backend: Java/Spring Boot substituído por Python/FastAPI; adição de SQLAlchemy, Alembic e APScheduler |

------

## Sumário

1. [Introdução](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#introdução)
2. [Problema](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#problema)
3. [Solução Proposta](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#solução-proposta)
4. [Personas](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#personas)
5. [Requisitos Funcionais](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#requisitos-funcionais)
6. [Requisitos Não Funcionais](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#requisitos-não-funcionais)
7. [Regras de Negócio](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#regras-de-negócio)
8. [Diagrama de Casos de Uso](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#diagrama-de-casos-de-uso)
9. [Diagrama de Classes](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#diagrama-de-classes)
10. [DER — Diagrama Entidade-Relacionamento](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#der--diagrama-entidade-relacionamento)
11. [Dicionário de Dados](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#dicionário-de-dados)
12. [Fluxo Principal do Sistema](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#fluxo-principal-do-sistema)
13. [Arquitetura da Solução](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#arquitetura-da-solução)
14. [Endpoints da API](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#endpoints-da-api)
15. [Fora do Escopo](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#fora-do-escopo)
16. [Riscos](https://claude.ai/chat/b1507484-563f-49da-8938-4e175618fce5#riscos)

------

## Introdução

O **Aplicativo de Alertas de Medicamentos (MedAlert)** é um aplicativo móvel voltado ao controle e acompanhamento do uso de medicamentos por idosos. O sistema permite o cadastro de medicamentos, agendamento de lembretes, confirmação de tomadas e notificação remota de responsáveis em caso de falha, promovendo mais segurança, autonomia e adesão ao tratamento.

O projeto nasce da necessidade crescente de soluções digitais para o cuidado da saúde de pessoas idosas, segmento que cresce ano a ano no Brasil e no mundo, e que frequentemente enfrenta dificuldades na gestão de tratamentos medicamentosos contínuos e complexos.

------

## Problema

O envelhecimento da população aumentou significativamente o número de idosos em uso contínuo de múltiplos medicamentos, com horários e instruções distintas. Esse cenário gera quatro problemas centrais:

**1. Esquecimento de horários** Idosos com comprometimento cognitivo leve ou sem acompanhamento constante frequentemente esquecem de tomar medicamentos no horário correto, comprometendo a eficácia do tratamento.

**2. Confusão com dosagens e instruções** Troca de medicamentos, dose errada ou ingestão fora das condições indicadas (ex.: tomar em jejum um medicamento que deveria ser pós-refeição) são erros comuns e potencialmente graves.

**3. Falta de acompanhamento remoto** Familiares e cuidadores nem sempre estão presentes fisicamente e não têm como saber se a medicação foi tomada, percebendo falhas apenas quando surgem complicações.

**4. Ausência de controle sobre medicação contínua** Medicamentos de uso contínuo exigem retorno periódico ao médico para renovação de receita e ajuste de dose. Sem controle, o paciente pode perder o prazo ou continuar o uso sem reavaliação.

------

## Solução Proposta

O MedAlert resolve esses problemas por meio de:

- Lembretes automáticos por horário e frequência configurados pelo responsável ou pelo próprio paciente
- Confirmação de tomada via app pelo paciente, responsável ou cuidador
- Notificação automática ao responsável quando uma tomada não for confirmada dentro do prazo
- Controle de retorno médico com alerta de vencimento da prescrição
- Histórico completo de adesão ao tratamento por medicamento
- Vínculo entre paciente e responsável com controle de vigência

------

## Personas

### Paciente — Dona Maria, 72 anos

Aposentada, mora sozinha, toma 4 medicamentos diários em horários diferentes. Tem dificuldade em lembrar qual já tomou e qual ainda falta. Usa smartphone de forma básica.

### Responsável — Carlos, 45 anos

Filho de Dona Maria, trabalha fora e não consegue acompanhar presencialmente. Quer saber se a mãe tomou os remédios sem precisar ligar toda hora.

### Cuidador — Ana, 38 anos

Cuidadora profissional que atende múltiplos pacientes. Confirma as tomadas no app e aciona familiares quando há falhas.

------

## Requisitos Funcionais

### Gestão de Usuários

| ID   | Requisito                                                    |
| ---- | ------------------------------------------------------------ |
| RF01 | O sistema deve permitir cadastro de usuários com tipo `PACIENTE`, `RESPONSAVEL` ou `CUIDADOR` |
| RF02 | O sistema deve permitir login por e-mail e senha             |
| RF03 | O sistema deve permitir que um responsável ou cuidador se vincule a um ou mais pacientes |
| RF04 | O sistema deve registrar a vigência do vínculo (data de início e fim) |
| RF05 | O sistema deve armazenar o token de dispositivo (push token) do usuário para envio de notificações |

### Gestão de Medicamentos

| ID   | Requisito                                                    |
| ---- | ------------------------------------------------------------ |
| RF06 | O sistema deve permitir cadastro de medicamentos com nome, dosagem, instruções e categoria |
| RF07 | O sistema deve indicar se o medicamento é de uso contínuo    |
| RF08 | O sistema deve controlar a data do próximo retorno médico para medicamentos contínuos |
| RF09 | O sistema deve registrar auditoria de criação e alterações em medicamentos (quem e quando) |

### Agenda e Lembretes

| ID   | Requisito                                                    |
| ---- | ------------------------------------------------------------ |
| RF10 | O sistema deve permitir configurar horários e frequência de tomada por medicamento |
| RF11 | O sistema deve enviar notificação push no horário agendado   |
| RF12 | O sistema deve suportar frequências: diária, semanal e personalizada (dias da semana) |

### Confirmação de Tomada

| ID   | Requisito                                                    |
| ---- | ------------------------------------------------------------ |
| RF13 | O sistema deve permitir confirmar a tomada pelo paciente, por um responsável ou por um cuidador |
| RF14 | O sistema deve registrar status da tomada: `PENDENTE`, `CONFIRMADO`, `ATRASADO` ou `IGNORADO` |
| RF15 | O sistema deve marcar como `ATRASADO` após tolerância configurável sem confirmação |

### Notificações

| ID   | Requisito                                                    |
| ---- | ------------------------------------------------------------ |
| RF16 | O sistema deve notificar o responsável quando uma tomada não for confirmada no prazo |
| RF17 | O sistema deve notificar sobre vencimento próximo do retorno médico |
| RF18 | O sistema deve registrar data de envio e leitura de cada notificação |

### Histórico e Relatórios

| ID   | Requisito                                                    |
| ---- | ------------------------------------------------------------ |
| RF19 | O sistema deve exibir histórico de adesão por paciente e por medicamento |
| RF20 | O sistema deve indicar percentual de adesão no período       |

------

## Requisitos Não Funcionais

| ID    | Requisito                                                    | Categoria       |
| ----- | ------------------------------------------------------------ | --------------- |
| RNF01 | O app deve funcionar em Android 10+ e iOS 14+                | Compatibilidade |
| RNF02 | As notificações push devem ser entregues em até 30 segundos do horário agendado | Desempenho      |
| RNF03 | As senhas devem ser armazenadas com hash bcrypt              | Segurança       |
| RNF04 | A comunicação entre app e servidor deve usar HTTPS/TLS 1.2+  | Segurança       |
| RNF05 | O sistema deve estar disponível 99,5% do tempo (mensal)      | Disponibilidade |
| RNF06 | A interface deve ser acessível para usuários com baixa familiaridade tecnológica | Usabilidade     |
| RNF07 | O banco de dados deve ser PostgreSQL 15+                     | Tecnologia      |
| RNF08 | Os dados de saúde devem estar em conformidade com a LGPD     | Privacidade     |
| RNF09 | Todos os timestamps devem ser armazenados em UTC e convertidos para o fuso local na apresentação | Tecnologia      |
| RNF10 | A autenticação deve usar JWT com expiração de 24h; refresh token com expiração de 30 dias | Segurança       |
| RNF11 | O backend deve ser implementado em Python com FastAPI; o app mobile em React Native | Tecnologia      |

------

## Regras de Negócio

| ID   | Regra                                                        |
| ---- | ------------------------------------------------------------ |
| RN01 | Um paciente pode ter múltiplos responsáveis e cuidadores vinculados simultaneamente |
| RN02 | Um responsável ou cuidador só recebe notificações se `recebe_notificacoes = TRUE` no cadastro |
| RN03 | Apenas um vínculo ativo por par responsável/cuidador–paciente pode existir ao mesmo tempo |
| RN04 | Medicamentos inativos não geram novos registros de tomada nem notificações |
| RN05 | O prazo de tolerância para confirmação de tomada é de 30 minutos por padrão, configurável por agenda |
| RN06 | O alerta de retorno médico deve ser gerado com 7 dias de antecedência |
| RN07 | Alterações em nome, dosagem ou instruções de medicamento devem ser auditadas |
| RN08 | O histórico de tomadas nunca deve ser excluído, apenas arquivado |
| RN09 | Campos `data_nascimento`, `obs_medicas` e `nivel_autonomia` são obrigatórios quando `tipo = PACIENTE` |
| RN10 | Campos `grau_parentesco` e `recebe_notificacoes` são obrigatórios quando `tipo = RESPONSAVEL` ou `tipo = CUIDADOR` |

------

## Diagrama de Casos de Uso

```mermaid
graph TD
    Paciente([Paciente])
    Responsavel([Responsável])
    Cuidador([Cuidador])

    Paciente --> UC01[Confirmar tomada de medicamento]
    Paciente --> UC02[Visualizar agenda do dia]
    Paciente --> UC03[Visualizar histórico de adesão]
    Paciente --> UC04[Atualizar perfil]

    Responsavel --> UC05[Cadastrar medicamento]
    Responsavel --> UC06[Configurar agenda]
    Responsavel --> UC07[Vincular-se a paciente]
    Responsavel --> UC08[Visualizar histórico de adesão]
    Responsavel --> UC01

    Cuidador --> UC01
    Cuidador --> UC02
    Cuidador --> UC07
    Cuidador --> UC08
```

```mermaid
graph TD
    Sistema([«sistema»\nScheduler])

    Sistema --> UC09[Gerar registro de tomada pendente]
    Sistema --> UC10[Enviar lembrete push ao paciente]
    Sistema --> UC11[Marcar tomada como atrasada]
    Sistema --> UC12[Notificar responsável por falha]
    Sistema --> UC13[Alertar sobre retorno médico]

    UC09 -->|«include»| UC10
    UC11 -->|«include»| UC12
```



------

## Diagrama de Classes

```mermaid
classDiagram
    class Usuario {
        +Long id
        +String nome
        +String email
        +String telefone
        +String senha
        +TipoUsuario tipo
        +Boolean ativo
        +LocalDateTime criadoEm
        +Date dataNascimento
        +String obsMedicas
        +NivelAutonomia nivelAutonomia
        +String grauParentesco
        +Boolean recebeNotificacoes
        +String pushToken
        +autenticar()
    }

    class Vinculo {
        +Long id
        +Long responsavelId
        +Long pacienteId
        +Date dataInicio
        +Date dataFim
        +Boolean ativo
        +desativar()
    }

    class Categoria {
        +Long id
        +String nome
        +String descricao
    }

    class Medicamento {
        +Long id
        +Long pacienteId
        +Long categoriaId
        +String nome
        +String dosagem
        +String instrucoes
        +Boolean usoContinuo
        +Boolean necessitaRetorno
        +Integer intervaloRetornoDias
        +Date dataInicioTratamento
        +Date dataProximoRetorno
        +Boolean retornoRealizado
        +Date dataRetornoRealizado
        +Boolean ativo
        +LocalDateTime criadoEm
        +Long criadoPor
        +LocalDateTime atualizadoEm
        +Long atualizadoPor
        +verificarRetorno()
        +desativar()
    }

    class Agenda {
        +Long id
        +Long medicamentoId
        +Time horario
        +FrequenciaTomada frequencia
        +String diasSemana
        +Integer toleranciaMinutos
        +Date dataInicio
        +Date dataFim
        +Boolean ativo
        +gerarProximaOcorrencia()
    }

    class RegistroTomada {
        +Long id
        +Long agendaId
        +Long pacienteId
        +LocalDateTime dataHoraPrevista
        +LocalDateTime dataHoraConfirmacao
        +StatusTomada status
        +Long usuarioConfirmacaoId
        +confirmar()
        +marcarAtrasado()
        +marcarIgnorado()
    }

    class Notificacao {
        +Long id
        +Long usuarioId
        +Long registroTomadaId
        +TipoNotificacao tipo
        +LocalDateTime enviadoEm
        +LocalDateTime lidoEm
        +marcarComoLida()
    }

    class TipoUsuario {
        <<enumeration>>
        PACIENTE
        RESPONSAVEL
        CUIDADOR
    }

    class NivelAutonomia {
        <<enumeration>>
        TOTAL
        PARCIAL
        DEPENDENTE
    }

    class FrequenciaTomada {
        <<enumeration>>
        DIARIA
        SEMANAL
        PERSONALIZADA
    }

    class StatusTomada {
        <<enumeration>>
        PENDENTE
        CONFIRMADO
        ATRASADO
        IGNORADO
    }

    class TipoNotificacao {
        <<enumeration>>
        LEMBRETE
        FALHA_TOMADA
        RETORNO_MEDICO
    }

    Usuario "1" --> "0..*" Vinculo : responsavel
    Usuario "1" --> "0..*" Vinculo : paciente
    Usuario "1" --> "0..*" Medicamento : possui
    Usuario "1" --> "0..*" RegistroTomada : confirma
    Usuario "1" --> "0..*" Notificacao : recebe
    Categoria "1" --> "0..*" Medicamento : classifica
    Medicamento "1" --> "0..*" Agenda : agenda
    Agenda "1" --> "0..*" RegistroTomada : registra
    RegistroTomada "1" --> "0..*" Notificacao : gera
    Usuario ..> TipoUsuario
    Usuario ..> NivelAutonomia
    Agenda ..> FrequenciaTomada
    RegistroTomada ..> StatusTomada
    Notificacao ..> TipoNotificacao
```

------

## DER — Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    USUARIO {
        BIGINT id PK
        VARCHAR nome
        VARCHAR email
        VARCHAR telefone
        VARCHAR senha
        ENUM tipo
        BOOLEAN ativo
        TIMESTAMP criado_em
        DATE data_nascimento
        TEXT obs_medicas
        ENUM nivel_autonomia
        VARCHAR grau_parentesco
        BOOLEAN recebe_notificacoes
        VARCHAR push_token
    }

    VINCULO {
        BIGINT id PK
        BIGINT responsavel_id FK
        BIGINT paciente_id FK
        DATE data_inicio
        DATE data_fim
        BOOLEAN ativo
    }

    CATEGORIA {
        BIGINT id PK
        VARCHAR nome
        TEXT descricao
    }

    MEDICAMENTO {
        BIGINT id PK
        BIGINT paciente_id FK
        BIGINT categoria_id FK
        VARCHAR nome
        VARCHAR dosagem
        TEXT instrucoes
        BOOLEAN uso_continuo
        BOOLEAN necessita_retorno
        INT intervalo_retorno_dias
        DATE data_inicio_tratamento
        DATE data_proximo_retorno
        BOOLEAN retorno_realizado
        DATE data_retorno_realizado
        BOOLEAN ativo
        TIMESTAMP criado_em
        BIGINT criado_por FK
        TIMESTAMP atualizado_em
        BIGINT atualizado_por FK
    }

    AGENDA {
        BIGINT id PK
        BIGINT medicamento_id FK
        TIME horario
        ENUM frequencia
        VARCHAR dias_semana
        INT tolerancia_minutos
        DATE data_inicio
        DATE data_fim
        BOOLEAN ativo
    }

    REGISTRO_TOMADA {
        BIGINT id PK
        BIGINT agenda_id FK
        BIGINT paciente_id FK
        TIMESTAMP data_hora_prevista
        TIMESTAMP data_hora_confirmacao
        ENUM status
        BIGINT usuario_confirmacao_id FK
    }

    NOTIFICACAO {
        BIGINT id PK
        BIGINT usuario_id FK
        BIGINT registro_tomada_id FK
        ENUM tipo
        TIMESTAMP enviado_em
        TIMESTAMP lido_em
    }

    USUARIO ||--o{ VINCULO : "responsavel"
    USUARIO ||--o{ VINCULO : "paciente"
    USUARIO ||--o{ MEDICAMENTO : "possui"
    USUARIO ||--o{ MEDICAMENTO : "criou"
    USUARIO ||--o{ MEDICAMENTO : "atualizou"
    USUARIO ||--o{ REGISTRO_TOMADA : "confirma"
    USUARIO ||--o{ NOTIFICACAO : "recebe"
    CATEGORIA ||--o{ MEDICAMENTO : "classifica"
    MEDICAMENTO ||--o{ AGENDA : "agenda"
    AGENDA ||--o{ REGISTRO_TOMADA : "registra"
    REGISTRO_TOMADA ||--o{ NOTIFICACAO : "gera"
```

------

## Dicionário de Dados

### Tabela `USUARIO`

| Campo                 | Tipo                                        | Nulo | Descrição                                                    |
| --------------------- | ------------------------------------------- | ---- | ------------------------------------------------------------ |
| `id`                  | `BIGSERIAL` PK                              | NÃO  | Identificador único gerado automaticamente                   |
| `nome`                | `VARCHAR(255)`                              | NÃO  | Nome completo do usuário                                     |
| `email`               | `VARCHAR(255)`                              | NÃO  | E-mail único, usado no login                                 |
| `telefone`            | `VARCHAR(20)`                               | SIM  | Telefone para contato                                        |
| `senha`               | `VARCHAR(255)`                              | NÃO  | Hash bcrypt da senha                                         |
| `tipo`                | `ENUM('PACIENTE','RESPONSAVEL','CUIDADOR')` | NÃO  | Define o perfil do usuário no sistema                        |
| `ativo`               | `BOOLEAN`                                   | NÃO  | Indica se o cadastro está ativo. Padrão: `TRUE`              |
| `criado_em`           | `TIMESTAMP` (UTC)                           | NÃO  | Data e hora do cadastro. Padrão: `NOW()`                     |
| `data_nascimento`     | `DATE`                                      | SIM  | Obrigatório quando `tipo = PACIENTE` (ver RN09)              |
| `obs_medicas`         | `TEXT`                                      | SIM  | Obrigatório quando `tipo = PACIENTE`. Observações médicas gerais |
| `nivel_autonomia`     | `ENUM('TOTAL','PARCIAL','DEPENDENTE')`      | SIM  | Obrigatório quando `tipo = PACIENTE` (ver RN09)              |
| `grau_parentesco`     | `VARCHAR(100)`                              | SIM  | Obrigatório quando `tipo = RESPONSAVEL` ou `CUIDADOR` (ver RN10) |
| `recebe_notificacoes` | `BOOLEAN`                                   | SIM  | Obrigatório quando `tipo = RESPONSAVEL` ou `CUIDADOR`. Padrão: `TRUE` |
| `push_token`          | `VARCHAR(255)`                              | SIM  | Token do dispositivo para envio de notificações FCM/APNs. Atualizado a cada login |

------

### Tabela `VINCULO`

| Campo            | Tipo                  | Nulo | Descrição                                      |
| ---------------- | --------------------- | ---- | ---------------------------------------------- |
| `id`             | `BIGSERIAL` PK        | NÃO  | Identificador único                            |
| `responsavel_id` | `BIGINT` FK → USUARIO | NÃO  | Usuário com `tipo = RESPONSAVEL` ou `CUIDADOR` |
| `paciente_id`    | `BIGINT` FK → USUARIO | NÃO  | Usuário com `tipo = PACIENTE`                  |
| `data_inicio`    | `DATE`                | NÃO  | Início da vigência do vínculo                  |
| `data_fim`       | `DATE`                | SIM  | Fim da vigência. Nulo = vínculo ativo          |
| `ativo`          | `BOOLEAN`             | NÃO  | Flag de atividade. Padrão: `TRUE`              |

**Restrição:** par `(responsavel_id, paciente_id)` com `ativo = TRUE` deve ser único.

------

### Tabela `CATEGORIA`

| Campo       | Tipo           | Nulo | Descrição                                             |
| ----------- | -------------- | ---- | ----------------------------------------------------- |
| `id`        | `BIGSERIAL` PK | NÃO  | Identificador único                                   |
| `nome`      | `VARCHAR(100)` | NÃO  | Nome da categoria (ex.: Anti-hipertensivo, Diurético) |
| `descricao` | `TEXT`         | SIM  | Descrição da classe terapêutica                       |

------

### Tabela `MEDICAMENTO`

| Campo                    | Tipo                    | Nulo | Descrição                                                    |
| ------------------------ | ----------------------- | ---- | ------------------------------------------------------------ |
| `id`                     | `BIGSERIAL` PK          | NÃO  | Identificador único                                          |
| `paciente_id`            | `BIGINT` FK → USUARIO   | NÃO  | Paciente ao qual o medicamento pertence                      |
| `categoria_id`           | `BIGINT` FK → CATEGORIA | SIM  | Categoria terapêutica                                        |
| `nome`                   | `VARCHAR(255)`          | NÃO  | Nome do medicamento                                          |
| `dosagem`                | `VARCHAR(100)`          | NÃO  | Dosagem (ex.: 50mg, 10ml)                                    |
| `instrucoes`             | `TEXT`                  | NÃO  | Instruções de uso (ex.: Tomar após o café). Obrigatório      |
| `uso_continuo`           | `BOOLEAN`               | NÃO  | Indica uso contínuo sem prazo definido                       |
| `necessita_retorno`      | `BOOLEAN`               | NÃO  | Exige retorno médico periódico                               |
| `intervalo_retorno_dias` | `INT`                   | SIM  | Intervalo em dias entre retornos. Preenchido quando `necessita_retorno = TRUE` |
| `data_inicio_tratamento` | `DATE`                  | NÃO  | Data de início do tratamento                                 |
| `data_proximo_retorno`   | `DATE`                  | SIM  | Data calculada do próximo retorno médico                     |
| `retorno_realizado`      | `BOOLEAN`               | SIM  | Indica se o último retorno foi realizado                     |
| `data_retorno_realizado` | `DATE`                  | SIM  | Data em que o retorno foi realizado                          |
| `ativo`                  | `BOOLEAN`               | NÃO  | Indica se o medicamento está em uso. Padrão: `TRUE`          |
| `criado_em`              | `TIMESTAMP` (UTC)       | NÃO  | Data e hora do cadastro. Padrão: `NOW()`                     |
| `criado_por`             | `BIGINT` FK → USUARIO   | NÃO  | Usuário que cadastrou o medicamento                          |
| `atualizado_em`          | `TIMESTAMP` (UTC)       | SIM  | Data da última alteração do registro                         |
| `atualizado_por`         | `BIGINT` FK → USUARIO   | SIM  | Usuário que realizou a última alteração                      |

------

### Tabela `AGENDA`

| Campo                | Tipo                                       | Nulo | Descrição                                                    |
| -------------------- | ------------------------------------------ | ---- | ------------------------------------------------------------ |
| `id`                 | `BIGSERIAL` PK                             | NÃO  | Identificador único                                          |
| `medicamento_id`     | `BIGINT` FK → MEDICAMENTO                  | NÃO  | Medicamento vinculado                                        |
| `horario`            | `TIME`                                     | NÃO  | Horário da tomada (ex.: 08:00)                               |
| `frequencia`         | `ENUM('DIARIA','SEMANAL','PERSONALIZADA')` | NÃO  | Frequência de repetição                                      |
| `dias_semana`        | `VARCHAR(20)`                              | SIM  | Dias para `SEMANAL` ou `PERSONALIZADA` (ex.: `1,3,5` = seg/qua/sex) |
| `tolerancia_minutos` | `INT`                                      | NÃO  | Minutos de tolerância para confirmação. Padrão: `30` (ver RN05) |
| `data_inicio`        | `DATE`                                     | NÃO  | Data de início da agenda                                     |
| `data_fim`           | `DATE`                                     | SIM  | Data de término. Nulo = sem prazo                            |
| `ativo`              | `BOOLEAN`                                  | NÃO  | Padrão: `TRUE`                                               |

------

### Tabela `REGISTRO_TOMADA`

| Campo                    | Tipo                                                  | Nulo | Descrição                                                 |
| ------------------------ | ----------------------------------------------------- | ---- | --------------------------------------------------------- |
| `id`                     | `BIGSERIAL` PK                                        | NÃO  | Identificador único                                       |
| `agenda_id`              | `BIGINT` FK → AGENDA                                  | NÃO  | Agenda que originou o registro                            |
| `paciente_id`            | `BIGINT` FK → USUARIO                                 | NÃO  | Paciente (desnormalizado para performance)                |
| `data_hora_prevista`     | `TIMESTAMP` (UTC)                                     | NÃO  | Data e hora esperada da tomada                            |
| `data_hora_confirmacao`  | `TIMESTAMP` (UTC)                                     | SIM  | Data e hora da confirmação. Nulo se não confirmado        |
| `status`                 | `ENUM('PENDENTE','CONFIRMADO','ATRASADO','IGNORADO')` | NÃO  | Status atual da tomada. Padrão: `PENDENTE`                |
| `usuario_confirmacao_id` | `BIGINT` FK → USUARIO                                 | SIM  | Usuário que confirmou (paciente, responsável ou cuidador) |

------

### Tabela `NOTIFICACAO`

| Campo                | Tipo                                               | Nulo | Descrição                                                    |
| -------------------- | -------------------------------------------------- | ---- | ------------------------------------------------------------ |
| `id`                 | `BIGSERIAL` PK                                     | NÃO  | Identificador único                                          |
| `usuario_id`         | `BIGINT` FK → USUARIO                              | NÃO  | Destinatário da notificação                                  |
| `registro_tomada_id` | `BIGINT` FK → REGISTRO_TOMADA                      | SIM  | Registro que originou a notificação. Nulo para alertas de retorno médico |
| `tipo`               | `ENUM('LEMBRETE','FALHA_TOMADA','RETORNO_MEDICO')` | NÃO  | Tipo da notificação                                          |
| `enviado_em`         | `TIMESTAMP` (UTC)                                  | NÃO  | Data e hora do envio                                         |
| `lido_em`            | `TIMESTAMP` (UTC)                                  | SIM  | Data e hora da leitura. Nulo se não lida                     |

------

### ENUMs do sistema

| ENUM                | Valores                                          | Uso                    |
| ------------------- | ------------------------------------------------ | ---------------------- |
| `tipo_usuario`      | `PACIENTE`, `RESPONSAVEL`, `CUIDADOR`            | Tabela USUARIO         |
| `nivel_autonomia`   | `TOTAL`, `PARCIAL`, `DEPENDENTE`                 | Tabela USUARIO         |
| `frequencia_tomada` | `DIARIA`, `SEMANAL`, `PERSONALIZADA`             | Tabela AGENDA          |
| `status_tomada`     | `PENDENTE`, `CONFIRMADO`, `ATRASADO`, `IGNORADO` | Tabela REGISTRO_TOMADA |
| `tipo_notificacao`  | `LEMBRETE`, `FALHA_TOMADA`, `RETORNO_MEDICO`     | Tabela NOTIFICACAO     |

------

## Fluxo Principal do Sistema

### Geração automática de registros de tomada

O Scheduler executa a cada 5 minutos e varre todas as agendas ativas. Para cada combinação de `(agenda, horário)` cujo `data_hora_prevista` esteja dentro da janela dos próximos 5 minutos e ainda não possua um `REGISTRO_TOMADA` correspondente, o sistema cria o registro com status `PENDENTE` e envia a notificação push ao paciente. Essa abordagem evita duplicatas e garante que registros sejam criados de forma antecipada mesmo sob carga.

### Fluxo de confirmação de tomada

```mermaid
flowchart TD
    A([Scheduler gera REGISTRO_TOMADA\ncom status PENDENTE]) --> B[Envia notificação push ao paciente]
    B --> C{Paciente, responsável\nou cuidador confirmou\ndentro da tolerância?}
    C -- Sim --> D[Atualiza status para CONFIRMADO\nregistra usuario_confirmacao_id]
    C -- Não --> E[Atualiza status para ATRASADO]
    E --> F{Responsável ou cuidador\nvinculado ativo com\nrecebe_notificacoes = TRUE?}
    F -- Sim --> G[Envia notificação FALHA_TOMADA]
    F -- Não --> I([Fim])
    G --> H{Responsável ou cuidador\nconfirmou em até 2h?}
    H -- Sim --> D
    H -- Não --> J[Atualiza status para IGNORADO]
    D --> I
    J --> I
```

### Fluxo de controle de retorno médico

```mermaid
flowchart TD
    A([Job diário — 06h UTC]) --> B{Medicamento com\nnecessita_retorno = TRUE\ne ativo = TRUE?}
    B -- Não --> F([Fim])
    B -- Sim --> C{data_proximo_retorno\nestá a 7 dias ou menos?}
    C -- Não --> F
    C -- Sim --> D{Já existe NOTIFICACAO\ntipo RETORNO_MEDICO\npara este medicamento\nnos últimos 7 dias?}
    D -- Sim --> F
    D -- Não --> E[Cria NOTIFICACAO tipo RETORNO_MEDICO\npara o responsável vinculado]
    E --> F
```

------

## Arquitetura da Solução

```mermaid
graph TD
    subgraph Mobile
        APP[App Mobile\nReact Native\nAndroid e iOS]
    end

    subgraph Backend["Backend — FastAPI (monolito modular)"]
        API[API REST\nJWT Auth]
        JOBS[Scheduler\nAPScheduler]
        PUSH[Serviço de Push\nNotifications]
    end

    subgraph Dados
        DB[(PostgreSQL 15)]
    end

    APP -->|HTTPS / TLS 1.2+| API
    JOBS --> PUSH
    API --> PUSH
    PUSH -->|FCM / APNs| APP
    API --> DB
    JOBS --> DB
```

### Estilo arquitetural

O MedAlert adota o padrão **monolito modular** — uma única aplicação organizada internamente em módulos independentes por domínio (usuário, medicamento, agenda, tomada, notificação). Cada módulo possui suas próprias camadas de controller, serviço, repositório e modelos, sem acesso direto às classes internas dos demais.

Esse modelo foi escolhido por ser o mais adequado para um MVP: simples de desenvolver, testar e fazer deploy, sem abrir mão de uma organização interna que permita evoluir para microsserviços no futuro, se necessário.

### Stack tecnológica

| Camada             | Tecnologia                                                   |
| ------------------ | ------------------------------------------------------------ |
| App mobile         | React Native (Android 10+ / iOS 14+)                         |
| Backend            | Python 3.12 + FastAPI                                        |
| Banco de dados     | PostgreSQL 15+                                               |
| ORM                | SQLAlchemy 2 + Alembic (migrations)                          |
| Autenticação       | JWT (access token 24h + refresh token 30 dias) via `python-jose` |
| Push notifications | Firebase Cloud Messaging (FCM) — Android; APNs — iOS         |
| Scheduler          | APScheduler 3 (embutido na aplicação)                        |

### Componentes principais

**API REST** é o núcleo do sistema. Implementada com FastAPI, recebe as requisições do aplicativo mobile, executa as regras de negócio e persiste os dados via SQLAlchemy. Toda comunicação é autenticada via token JWT (biblioteca `python-jose`), garantindo que cada requisição identifica o usuário e seu tipo (paciente, responsável ou cuidador). O FastAPI gera automaticamente a documentação interativa da API via Swagger UI em `/docs`.

**Scheduler** é um processo interno gerenciado pelo APScheduler, executando tarefas automáticas em horários programados dentro da própria aplicação FastAPI. Possui duas responsabilidades: gerar registros de tomada pendentes (job a cada 5 minutos) e executar o job diário de alertas de retorno médico (job às 06h UTC).

**Serviço de Push** é uma camada de abstração responsável por enviar notificações para os dispositivos móveis. Recebe o pedido de notificação da API ou do Scheduler e o entrega ao FCM (Android) ou APNs (iOS), utilizando o `push_token` armazenado no cadastro do usuário e atualizado a cada login.

------

## Endpoints da API

Lista de recursos REST de alto nível. Todos os endpoints (exceto `/auth`) exigem header `Authorization: Bearer <token>`.

### Autenticação

| Método | Endpoint        | Descrição                                                    |
| ------ | --------------- | ------------------------------------------------------------ |
| POST   | `/auth/login`   | Autenticação por e-mail e senha. Retorna access token e refresh token |
| POST   | `/auth/refresh` | Renova o access token usando o refresh token                 |
| POST   | `/auth/logout`  | Invalida o refresh token                                     |

### Usuários

| Método | Endpoint                  | Descrição                              |
| ------ | ------------------------- | -------------------------------------- |
| POST   | `/usuarios`               | Cadastra novo usuário                  |
| GET    | `/usuarios/me`            | Retorna dados do usuário autenticado   |
| PUT    | `/usuarios/me`            | Atualiza perfil do usuário autenticado |
| PUT    | `/usuarios/me/push-token` | Atualiza o push token do dispositivo   |

### Vínculos

| Método | Endpoint         | Descrição                                                |
| ------ | ---------------- | -------------------------------------------------------- |
| POST   | `/vinculos`      | Cria vínculo entre responsável/cuidador e paciente       |
| GET    | `/vinculos`      | Lista vínculos do usuário autenticado                    |
| DELETE | `/vinculos/{id}` | Encerra um vínculo (define `data_fim` e `ativo = FALSE`) |

### Medicamentos

| Método | Endpoint                       | Descrição                                      |
| ------ | ------------------------------ | ---------------------------------------------- |
| POST   | `/pacientes/{id}/medicamentos` | Cadastra medicamento para um paciente          |
| GET    | `/pacientes/{id}/medicamentos` | Lista medicamentos de um paciente              |
| PUT    | `/medicamentos/{id}`           | Atualiza dados do medicamento (gera auditoria) |
| DELETE | `/medicamentos/{id}`           | Inativa o medicamento (`ativo = FALSE`)        |

### Agenda

| Método | Endpoint                     | Descrição                                 |
| ------ | ---------------------------- | ----------------------------------------- |
| POST   | `/medicamentos/{id}/agendas` | Cria agenda de tomada para um medicamento |
| GET    | `/medicamentos/{id}/agendas` | Lista agendas de um medicamento           |
| PUT    | `/agendas/{id}`              | Atualiza configuração da agenda           |
| DELETE | `/agendas/{id}`              | Inativa a agenda                          |

### Registros de Tomada

| Método | Endpoint                           | Descrição                                               |
| ------ | ---------------------------------- | ------------------------------------------------------- |
| GET    | `/pacientes/{id}/registros-tomada` | Lista registros de tomada com filtros de data e status  |
| PUT    | `/registros-tomada/{id}/confirmar` | Confirma uma tomada (paciente, responsável ou cuidador) |

### Notificações

| Método | Endpoint                  | Descrição                                 |
| ------ | ------------------------- | ----------------------------------------- |
| GET    | `/notificacoes`           | Lista notificações do usuário autenticado |
| PUT    | `/notificacoes/{id}/lida` | Marca notificação como lida               |

------

## Fora do Escopo

Os itens abaixo **não fazem parte** desta versão do projeto:

- Integração com prontuários eletrônicos ou sistemas hospitalares
- Prescrição ou validação médica de medicamentos
- Geração de relatórios em PDF para médicos
- Multi-idioma (versão inicial somente em português)
- Funcionalidade de chat entre paciente e responsável
- Controle de estoque de medicamentos
- Integração com farmácias ou delivery
- Envio de notificações por SMS (pode ser considerado em versões futuras como fallback)

------

## Riscos

| ID   | Risco                                                        | Probabilidade | Impacto | Mitigação                                                    |
| ---- | ------------------------------------------------------------ | ------------- | ------- | ------------------------------------------------------------ |
| R01  | Notificações push não entregues por restrições do sistema operacional | Alta          | Alto    | Retry automático via FCM; notificação in-app na próxima abertura do app |
| R02  | Resistência de idosos ao uso do app                          | Média         | Alto    | Interface simplificada e onboarding assistido                |
| R03  | Dados de saúde expostos por falha de segurança               | Baixa         | Alto    | HTTPS/TLS 1.2+, bcrypt, JWT, auditoria de acessos, conformidade LGPD |
| R04  | Responsável não recebe alertas por falha de rede             | Média         | Médio   | Retry automático no Serviço de Push; registro de falha de envio em log |
| R05  | Cadastro incorreto de medicamentos por leigos                | Alta          | Alto    | Validações no formulário; campo `instrucoes` obrigatório; campo de categoria para contexto |
| R06  | Push token desatualizado causando falha silenciosa de entrega | Média         | Médio   | Token atualizado a cada login; FCM retorna erro de token inválido que aciona limpeza automática |