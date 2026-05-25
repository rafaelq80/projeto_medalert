# Documento de Requisitos - Cloud AWS

---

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

**Versão:** 1.0
**Data:** 2026-05-22
**Status:** Em elaboração

---

[TOC]

---

## 1. Arquitetura de Implantação e Infraestrutura na AWS

A estratégia de implantação adota uma abordagem de infraestrutura imutável e desacoplada em nível de dados, garantindo que o monólito Python/FastAPI opere de forma estritamente *stateless* para permitir o escalonamento horizontal previsível.

### Computação do Monólito: EC2 sob Auto Scaling Group (ASG) & Application Load Balancer (ALB)

A aplicação FastAPI será empacotada em containers (via Docker) ou implantada diretamente em instâncias EC2 utilizando o **AWS Elastic Beanstalk** (plataforma Python) para simplificar o ciclo de vida de implantação, mantendo o controle sob o **Auto Scaling Group (ASG)** subjacente.

- **Configuração:** O ASG operará em subnets privadas distribuídas em pelo menos duas Zonas de Disponibilidade (AZs). O tráfego de entrada será gerenciado por um **Application Load Balancer (ALB)** público posicionado nas subnets públicas.
- **Justificativa:** O uso do ALB em conjunto com o ASG garante a distribuição uniforme da carga de requisições e a resiliência do ecossistema. Caso uma instância sofra degradação ou uma AZ inteira fique indisponível, o ASG substitui a instância afetada automaticamente em uma zona saudável.

### Banco de Dados: Amazon RDS PostgreSQL 15

O armazenamento relacional de alta confiabilidade para os registros médicos, usuários e logs de auditoria será centralizado no **Amazon RDS PostgreSQL 15**.

- **Configuração Multi-AZ:** Ativada obrigatoriamente para espelhamento síncrono dos dados em uma AZ secundária. Os backups automáticos serão configurados com janela de retenção de 7 dias, além de *snapshots* diários.
- **Justificativa:** A configuração Multi-AZ é o pilar para o atendimento ao **RNF05 (99,5% de disponibilidade)**. Em caso de falha na instância principal, o failover para a instância de contingência ocorre de forma automatizada e transparente em menos de 60 segundos, sem perda de transações confirmadas (*commitadas*).

### Armazenamento e Distribuição: Amazon S3 & AWS Secrets Manager

- **Amazon S3 (Simple Storage Service):** Utilizado para o armazenamento de artefatos estáticos, como relatórios de aderência médica consolidados em PDF e logs de auditoria frios. As políticas de ciclo de vida (*Lifecycle Rules*) moverão dados antigos para a classe *S3 Glacier Flexbile Retrieval* após 90 dias para otimização de custos.
- **AWS Secrets Manager:** Centralizará o armazenamento e a rotação de credenciais sensíveis, incluindo a string de conexão do PostgreSQL, chaves privadas de assinatura do JWT e chaves de API/certificados dos gateways de notificação (FCM para Android e APNs para iOS). A aplicação recuperará esses valores em tempo de execução via SDK da AWS, eliminando variáveis de ambiente estáticas no servidor.

### Tratamento de Sessão e Cache: Amazon ElastiCache para Redis

Para que o monólito permaneça *stateless*, nenhuma informação de estado ou sessão pode residir na memória volátil das instâncias EC2.

- **Configuração:** Cluster gerenciado do **Amazon ElastiCache (Redis)** configurado em modo de replicação em subnets privadas.
- **Aplicações Práticas:**
  1. **Blocklist de Tokens JWT:** Como o sistema utiliza *refresh tokens* longos (30 dias), os tokens invalidados por *logout* ou revogação de acesso antecipada serão inseridos no Redis com tempo de expiração correspondente ao TTL (*Time To Live*) remanescente do token.
  2. **Rate-Limiting:** Proteção dos endpoints críticos (como `/auth/login` e requisições de envio de SMS/Push) contra abuso, contabilizando as requisições por IP ou ID de usuário em janelas de tempo deslizantes.
  3. **Cache de Leitura:** Armazenamento temporário de dados de baixa volatilidade, como o dicionário de medicamentos permitidos e bulas referenciadas, reduzindo a carga de queries repetitivas no RDS.

## 2. Requisitos Não-Funcionais Infraestruturais (Mapeamento AWS)

A tabela abaixo traduz as necessidades de negócio e conformidade em configurações explícitas na console e infraestrutura como código (IaC) na AWS.

### Segurança (RNF03, RNF04, RNF08, RNF10)

- **Criptografia em Trânsito (HTTPS):** Toda comunicação externa será criptografada utilizando TLS 1.2 ou superior. O certificado digital será emitido e renovado de forma automatizada via **AWS Certificate Manager (ACM)** e acoplado diretamente ao Application Load Balancer (ALB). O tráfego na porta 80 (HTTP) será permanentemente redirecionado pelo ALB para a porta 443 (HTTPS).
- **Criptografia em Repouso:** Ativação obrigatória de criptografia baseada no algoritmo AES-256 no Amazon RDS, nos buckets do Amazon S3 e nos volumes EBS das instâncias EC2. O gerenciamento das chaves criptográficas será realizado pelo **AWS KMS (Key Management Service)** utilizando chaves customizadas do cliente (*CMK - Customer Managed Keys*) para garantir trilha de auditoria de uso das chaves.
- **Segregação de Rede (VPC, Security Groups e IAM):**
  - A aplicação operará em uma **VPC (Virtual Private Cloud)** customizada. As instâncias de computação ficarão em subnets privadas e só aceitarão tráfego oriundo do *Security Group* do ALB.
  - O acesso aos recursos AWS (S3, Secrets Manager) será concedido por meio de **IAM Roles** associadas à instância de computação através do *EC2 Instance Profile*, aplicando rigorosamente o **Princípio do Menor Privilégio**. Não haverá chaves de acesso (`AWS_ACCESS_KEY_ID`) gravadas no código ou em arquivos de configuração.

### Desempenho, Confiabilidade e Localização (RNF02, RNF05, RNF09)

- **Políticas de Elasticidade Baseadas em Métricas:** O Auto Scaling Group será configurado com duas políticas principais:
  1. **Scale-Out (Expansão):** Disparado quando a utilização média de CPU do cluster ultrapassar **70%** por 3 minutos consecutivos ou quando a métrica `TargetResponseTime` do ALB ultrapassar 400ms, adicionando uma nova instância imediatamente.
  2. **Scale-In (Contração):** Redução gradual de instâncias quando o consumo de CPU estabilizar abaixo de **30%** por mais de 10 minutos, evitando flutuações agressivas (*thrashing*).
- **Padronização de Fuso Horário Universal (RNF09):** Para garantir a consistência clínica nos agendamentos de medicamentos de 5 em 5 minutos e evitar anomalias decorrentes de fusos horários locais dos dispositivos, todas as instâncias EC2 do monólito e a instância do Amazon RDS rodarão estritamente com a configuração de timezone configurada para **UTC (Coordinated Universal Time)**. A tradução do fuso horário para o horário local do idoso ou do responsável (ex: `America/Sao_Paulo`) será realizada exclusivamente na camada de aplicação (FastAPI) ou persistida como um atributo de fuso horário no cadastro do paciente.

## 3. Adaptação Técnica das Regras de Negócio e Processos Clínicos

### O Risco Técnico do Scheduler em Ambiente Horizontalizado

O escopo define um *Scheduler* interno encarregado de varrer o banco de dados a cada 5 minutos para disparar os alertas de tomada de medicamentos.

Se esse *Scheduler* rodar de forma nativa e ingênua na memória da aplicação FastAPI (ex: utilizando bibliotecas como `APScheduler` ou `Celery Beat` integradas no mesmo processo do monólito), o escalonamento horizontal gerará uma falha crítica de concorrência: **se o ASG possuir 3 instâncias ativas para suportar a carga de acessos, as 3 instâncias executarão a rotina de varredura simultaneamente no minuto cheio.**

Isso causará:

- Duplicidade ou triplicidade no envio de notificações push para o mesmo idoso.
- Condições de corrida (*Race Conditions*) e *Deadlocks* ao tentar inserir registros de tomada na tabela de histórico do PostgreSQL ao mesmo tempo.
- Desperdício severo de recursos computacionais e conexões com o banco.

Para mitigar esse comportamento e garantir a execução exclusiva da rotina, são apresentadas duas abordagens arquiteturais viáveis:

### Solução 1: Travas Lógicas na Camada de Dados (Distributed Locking)

Esta abordagem mantém o agendador dentro do monólito, mas delega a coordenação de execução ao banco de dados ou ao cache distribuído. Como a stack utiliza Python/FastAPI, implementa-se o conceito análogo ao *ShedLock* (comumente usado no ecossistema Spring) utilizando travas consultivas do PostgreSQL (*PostgreSQL Advisory Locks*) ou chaves atômicas no Redis.

![](https://i.imgur.com/DcrKl27.png)

- **Mecanismo:** Ao atingir o intervalo de 5 minutos, a instância tenta executar um comando atômico no Redis: `SET medalert:job:scheduler_5min "locked" EX 240 NX`.
- **Funcionamento:** A flag `NX` garante que a chave só será criada se não existir. A instância que conseguir criar a chave ganha o direito exclusivo de executar a varredura médica pelos próximos 5 minutos. As demais instâncias falharão ao tentar criar a chave e abortarão a rotina imediatamente, sem processar dados duplicados.

### Solução 2: Desacoplamento de Gatilho via AWS EventBridge (Recomendada)

Esta solução remove a responsabilidade do *timing* interno do monólito, transformando a rotina cron em uma arquitetura orientada a eventos externos conduzida pela AWS de forma altamente gerenciada.

![](https://i.imgur.com/0QVx6W7.png)

- **Mecanismo:** Configura-se uma regra no **Amazon EventBridge (antigo CloudWatch Events)** com a expressão cron `rate(5 minutes)`. O alvo (*target*) dessa regra será uma chamada HTTP POST direcionada ao endpoint privado/restrito do monólito: `[https://api.medalert.internal/admin/jobs/process-medications](https://api.medalert.internal/admin/jobs/process-medications)`.
- **Funcionamento:** O EventBridge dispara uma única requisição a cada 5 minutos. Essa requisição atinge o Application Load Balancer (ALB), que por sua vez roteia a chamada para **apenas uma** das instâncias EC2 saudáveis do Auto Scaling Group, utilizando o algoritmo padrão de *Round Robin*.
- **Segurança:** O endpoint de administração será protegido por um token de autenticação estático de alta entropia armazenado no AWS Secrets Manager e validado via *Middleware* na aplicação, além de ter o acesso restrito via regras de *Security Group* para aceitar chamadas vindas apenas do bloco CIDR da infraestrutura ou do serviço da AWS.

## 4. Riscos de Infraestrutura e Mitigação (Foco AWS)

A matriz abaixo mapeia os riscos técnicos e infraestruturais que ameaçam a estabilidade e a integridade operacional do sistema MedAlert, detalhando suas respectivas estratégias de engenharia e mitigação na AWS.

| **Identificador** | **Cenário de Risco Identificado**                            | **Impacto Operacional / Técnico**                            | **Estratégia de Mitigação na Nuvem AWS**                     |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **R-INF-01**      | **Exaustão do Pool de Conexões no RDS PostgreSQL.** O aumento rápido de tráfego dispara o Auto Scaling do monólito. Cada nova instância abre um novo pool de conexões com o banco de dados, estourando o limite máximo configurado no arquivo `postgresql.conf`. | Queda generalizada da API, impossibilitando idosos de confirmarem tomadas de medicamentos e gerando erros `500 Internal Server Error`. | **Implantação do Amazon RDS Proxy:** Posicionar o RDS Proxy entre o ALB/EC2 e o banco RDS. O Proxy gerenciará e otimizará o reaproveitamento de conexões (*connection pooling*), preservando a CPU do banco de dados mesmo com centenas de conexões simultâneas originadas pelo escalonamento agressivo das instâncias FastAPI. |
| **R-INF-02**      | **Latência e Timeout no Envio de Notificações Push (FCM/APNs).** Problemas de conectividade ou degradação temporária nos servidores do Google (FCM) ou Apple (APNs) fazem com que as requisições síncronas do monólito aguardem até estourarem o timeout, travando as threads de execução da aplicação. | Efeito cascata (*Cascading Failure*). A retenção de threads consome a memória e a CPU das instâncias EC2, indisponibilizando o monólito inteiro para outras operações simples, como login ou consulta de históricos. | **Assincronismo com Amazon SQS e Timeouts Estritos:** A camada FastAPI não fará chamadas HTTP diretas aos servidores do FCM/APNs durante a requisição do usuário. O Scheduler postará uma mensagem estruturada em uma fila do **Amazon SQS (Simple Queue Service)**. Um worker em background (rodando em um processo separado ou *thread pool* dedicado) consumirá as mensagens da fila e efetuará o envio com timeouts HTTP agressivos (máximo 3 segundos). Se o gateway falhar, a mensagem retorna para a fila para tentativas futuras (*retries*) com *backoff* exponencial, isolando o monólito principal do problema. |
| **R-INF-03**      | **Ataques de Força Bruta e DDoS nos Endpoints de Autenticação.** Atores maliciosos realizam requisições em massa no endpoint `/auth/login` para adivinhar senhas de responsáveis ou indisponibilizar a infraestrutura por saturação de banda. | Vazamento de credenciais de responsáveis, indisponibilidade do ecossistema por negação de serviço e elevação drástica nos custos de computação da AWS (*Inbound Data Transfer* e sobrecarga de CPU). | **Ativação do AWS WAF (Web Application Firewall):** Acoplar o AWS WAF diretamente no Application Load Balancer (ALB). Configurar regras gerenciadas pela AWS (*AWS Managed Rules*) para proteção contra as vulnerabilidades do OWASP Top 10 e aplicar uma regra estrita de restrição de taxa (*Rate-based Rule*) limitando, por exemplo, a um máximo de 20 requisições por minuto por endereço IP no caminho específico do recurso `/auth/login`. |
| **R-INF-04**      | **Perda ou Corrupção de Arquivos Históricos de Auditoria.** Exclusão acidental ou modificação maliciosa de relatórios médicos consolidados ou logs de auditoria de uso do sistema por parte de usuários ou processos com privilégios excessivos. | Perda de conformidade regulatória para auditorias clínicas, impossibilidade de comprovação jurídica de envio de alertas em caso de incidentes graves de saúde com os idosos atendidos. | **S3 Versioning e Object Lock:** Ativar o versionamento de objetos no bucket do Amazon S3 destinado aos arquivos de auditoria. Adicionalmente, implementar a política de **S3 Object Lock** configurada em modo de conformidade (*Compliance Mode*), estabelecendo uma retenção imutável que impede que qualquer usuário (incluindo a conta root da AWS) delete ou altere os arquivos históricos durante o período legal estipulado. |

Este detalhamento técnico fornece os subsídios arquiteturais necessários para o início imediato do provisionamento da infraestrutura via código (Terraform ou AWS CloudFormation), alinhando a entrega do Grupo 06 com os padrões de excelência do framework *AWS Well-Architected*.