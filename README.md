# Simulado AWS Certified Cloud Practitioner (CLF-C02)

Material de estudo com 300 questoes no estilo da prova, com resposta comentada para revisao rapida.

![Capa do Simulado AWS](77936b77-27cc-498f-b54f-6b1311400d93.png)

## Estrutura da Prova

| Dominio | Peso | Questoes |
|---|---:|---:|
| 1. Conceitos de Nuvem | 24% | 1-72 |
| 2. Seguranca e Conformidade | 30% | 73-162 |
| 3. Tecnologia e Servicos de Nuvem | 34% | 163-264 |
| 4. Cobranca, Precos e Suporte | 12% | 265-300 |

Prova real: 65 questoes (50 pontuadas), 90 minutos, nota de corte 700/1000.

---


## Domínio 1 — Conceitos de Nuvem (Q1–72)

### Questao 1

**Pergunta:** Qual benefício da computação em nuvem permite trocar despesas de capital (CapEx) por despesas operacionais (OpEx)?

**Alternativas:**
- A) Elasticidade
- B) Pagamento por uso
- C) Alta disponibilidade
- D) Tolerância a falhas

> **Resposta comentada:** B — Pagar somente pelos recursos consumidos elimina o investimento antecipado em hardware.

---

### Questao 2

**Pergunta:** Quantos pilares compõem o AWS Well-Architected Framework?

**Alternativas:**
- A) 4
- B) 5
- C) 6
- D) 7

> **Resposta comentada:** C — Excelência Operacional, Segurança, Confiabilidade, Eficiência de Performance, Otimização de Custos e Sustentabilidade.

---

### Questao 3

**Pergunta:** Qual pilar do Well-Architected Framework trata da redução do impacto ambiental das cargas de trabalho?

**Alternativas:**
- A) Otimização de Custos
- B) Eficiência de Performance
- C) Sustentabilidade
- D) Confiabilidade

> **Resposta comentada:** C — O pilar de Sustentabilidade foi adicionado em 2021 e foca em minimizar consumo de energia e recursos.

---

### Questao 4

**Pergunta:** Uma empresa quer aumentar automaticamente o número de instâncias EC2 em picos de acesso. Esse conceito é chamado de:

**Alternativas:**
- A) Escalabilidade vertical
- B) Elasticidade
- C) Durabilidade
- D) Redundância

> **Resposta comentada:** B — Elasticidade é a capacidade de provisionar e liberar recursos automaticamente conforme a demanda.

---

### Questao 5

**Pergunta:** Qual das opções descreve escalabilidade vertical?

**Alternativas:**
- A) Adicionar mais instâncias ao Auto Scaling Group
- B) Aumentar o tipo/tamanho da instância para mais CPU e memória
- C) Distribuir tráfego com um Load Balancer
- D) Replicar dados entre regiões

> **Resposta comentada:** B — Escalar verticalmente ("scale up") significa aumentar a capacidade do recurso existente.

---

### Questao 6

**Pergunta:** No modelo de nuvem híbrida, o que ocorre?

**Alternativas:**
- A) Todos os recursos ficam na AWS
- B) Todos os recursos ficam on-premises
- C) Recursos on-premises são integrados a recursos de nuvem pública
- D) Recursos são distribuídos entre dois provedores de nuvem pública

> **Resposta comentada:** C — Nuvem híbrida conecta o data center próprio à nuvem pública, normalmente via VPN ou Direct Connect.

---

### Questao 7

**Pergunta:** Qual serviço AWS permite estender a infraestrutura AWS para o data center do cliente?

**Alternativas:**
- A) AWS Outposts
- B) Amazon EC2
- C) AWS Lambda
- D) Amazon Lightsail

> **Resposta comentada:** A — O Outposts entrega racks gerenciados pela AWS instalados no local do cliente.

---

### Questao 8

**Pergunta:** Qual é o modelo de implantação em que a aplicação é totalmente construída e executada na nuvem?

**Alternativas:**
- A) Híbrido
- B) On-premises / nuvem privada
- C) Cloud-native
- D) Colocation

> **Resposta comentada:** C — Aplicações cloud-native são projetadas e executadas inteiramente na nuvem.

---

### Questao 9

**Pergunta:** Qual das alternativas é um dos seis benefícios da computação em nuvem citados pela AWS?

**Alternativas:**
- A) Eliminar totalmente os custos de TI
- B) Deixar de adivinhar a capacidade necessária
- C) Garantir 100% de disponibilidade
- D) Remover a necessidade de segurança

> **Resposta comentada:** B — "Stop guessing capacity" é um dos seis benefícios oficiais.

---

### Questao 10

**Pergunta:** O que significa "Go global in minutes" no contexto AWS?

**Alternativas:**
- A) Migrar aplicações em minutos
- B) Implantar aplicações em múltiplas regiões rapidamente para atender usuários globais
- C) Contratar suporte global
- D) Traduzir a aplicação automaticamente

> **Resposta comentada:** B — A infraestrutura global permite provisionar recursos em outras regiões em minutos.

---

### Questao 11

**Pergunta:** Qual perspectiva do AWS Cloud Adoption Framework (CAF) trata de habilidades, cultura e treinamento das equipes?

**Alternativas:**
- A) Business
- B) People
- C) Governance
- D) Platform

> **Resposta comentada:** B — A perspectiva People cuida de cultura organizacional, capacitação e mudança.

---

### Questao 12

**Pergunta:** Quais são as seis perspectivas do AWS CAF?

**Alternativas:**
- A) Business, People, Governance, Platform, Security, Operations
- B) Compute, Storage, Network, Security, Cost, People
- C) Plan, Build, Test, Deploy, Operate, Monitor
- D) Strategy, Design, Transition, Operation, Improvement, Governance

> **Resposta comentada:** A — São exatamente essas seis perspectivas.

---

### Questao 13

**Pergunta:** Uma empresa move uma aplicação para EC2 sem alterar seu código. Qual estratégia dos 7 R's foi utilizada?

**Alternativas:**
- A) Refactor
- B) Replatform
- C) Rehost
- D) Repurchase

> **Resposta comentada:** C — Rehost é o "lift and shift", sem mudanças na aplicação.

---

### Questao 14

**Pergunta:** Migrar um banco de dados MySQL on-premises para o Amazon RDS for MySQL, sem reescrever a aplicação, é um exemplo de:

**Alternativas:**
- A) Rehost
- B) Replatform
- C) Retire
- D) Retain

> **Resposta comentada:** B — Replatform ("lift, tinker and shift") troca a plataforma por um serviço gerenciado.

---

### Questao 15

**Pergunta:** Substituir um CRM próprio por uma solução SaaS é qual estratégia de migração?

**Alternativas:**
- A) Repurchase
- B) Refactor
- C) Relocate
- D) Retire

> **Resposta comentada:** A — Repurchase é trocar por um produto comercial/SaaS.

---

### Questao 16

**Pergunta:** Desativar sistemas que não são mais necessários durante a migração corresponde a:

**Alternativas:**
- A) Retain
- B) Retire
- C) Relocate
- D) Rehost

> **Resposta comentada:** B — Retire é descomissionar o que não tem mais valor.

---

### Questao 17

**Pergunta:** Uma aplicação será mantida no data center por exigência regulatória. Qual estratégia se aplica?

**Alternativas:**
- A) Retire
- B) Retain
- C) Rehost
- D) Refactor

> **Resposta comentada:** B — Retain significa manter a aplicação onde está, por ora.

---

### Questao 18

**Pergunta:** Qual conceito descreve a capacidade de um sistema continuar operando mesmo com falha de um componente?

**Alternativas:**
- A) Elasticidade
- B) Tolerância a falhas
- C) Agilidade
- D) Escalabilidade

> **Resposta comentada:** B — Tolerância a falhas é a resiliência a falhas de componentes individuais.

---

### Questao 19

**Pergunta:** Qual é a principal vantagem de usar múltiplas Zonas de Disponibilidade?

**Alternativas:**
- A) Reduzir custo de transferência de dados
- B) Aumentar a alta disponibilidade da aplicação
- C) Diminuir a latência para usuários globais
- D) Melhorar a criptografia dos dados

> **Resposta comentada:** B — AZs são isoladas fisicamente, o que protege contra falhas localizadas.

---

### Questao 20

**Pergunta:** O que é uma Região AWS?

**Alternativas:**
- A) Um data center individual
- B) Uma localização geográfica com múltiplas Zonas de Disponibilidade
- C) Um ponto de presença de CDN
- D) Um rack de servidores

> **Resposta comentada:** B — Cada Região contém várias AZs isoladas e independentes.

---

### Questao 21

**Pergunta:** Qual componente da infraestrutura global AWS é usado pelo Amazon CloudFront para cachear conteúdo próximo ao usuário?

**Alternativas:**
- A) Zonas de Disponibilidade
- B) Regiões
- C) Edge Locations
- D) Local Zones

> **Resposta comentada:** C — Edge Locations são os pontos de presença da CDN.

---

### Questao 22

**Pergunta:** Uma empresa em São Paulo precisa de latência de milissegundos de um dígito para uma aplicação de jogos. Qual recurso ajuda?

**Alternativas:**
- A) AWS Local Zones
- B) AWS Snowball
- C) Amazon S3 Glacier
- D) AWS Budgets

> **Resposta comentada:** A — Local Zones aproximam compute e storage de grandes centros urbanos.

---

### Questao 23

**Pergunta:** Qual fator NÃO deve ser considerado ao escolher uma Região AWS?

**Alternativas:**
- A) Latência para os usuários
- B) Conformidade e soberania de dados
- C) Preço dos serviços
- D) A cor do console AWS

> **Resposta comentada:** D — Os critérios reais são latência, conformidade, disponibilidade de serviços e custo.

---

### Questao 24

**Pergunta:** O que caracteriza o modelo de serviço IaaS?

**Alternativas:**
- A) O provedor gerencia a aplicação inteira
- B) O cliente gerencia SO, middleware e aplicação sobre infraestrutura virtualizada
- C) O cliente apenas consome um software pela web
- D) O provedor gerencia o runtime e o cliente só publica código

> **Resposta comentada:** B — Em IaaS (ex.: EC2) o cliente controla o sistema operacional para cima.

---

### Questao 25

**Pergunta:** Amazon RDS é melhor classificado como:

**Alternativas:**
- A) IaaS
- B) PaaS
- C) SaaS
- D) FaaS

> **Resposta comentada:** B — É uma plataforma gerenciada de banco de dados; o cliente não administra o SO.

---

### Questao 26

**Pergunta:** Qual serviço é um exemplo de SaaS na AWS?

**Alternativas:**
- A) Amazon EC2
- B) Amazon WorkMail
- C) Amazon VPC
- D) Amazon EBS

> **Resposta comentada:** B — WorkMail é software entregue como serviço pronto para uso.

---

### Questao 27

**Pergunta:** AWS Lambda representa qual modelo?

**Alternativas:**
- A) Serverless / FaaS
- B) IaaS
- C) Colocation
- D) Bare metal

> **Resposta comentada:** A — Function as a Service, sem gerenciamento de servidores.

---

### Questao 28

**Pergunta:** O que significa "serverless" na AWS?

**Alternativas:**
- A) Não existem servidores envolvidos
- B) O cliente não provisiona nem gerencia servidores; a AWS cuida disso
- C) Os servidores ficam no data center do cliente
- D) Os servidores são gratuitos

> **Resposta comentada:** B — Existem servidores, mas a gestão é abstraída pela AWS.

---

### Questao 29

**Pergunta:** Qual pilar do Well-Architected Framework recomenda "realizar operações como código"?

**Alternativas:**
- A) Excelência Operacional
- B) Segurança
- C) Confiabilidade
- D) Otimização de Custos

> **Resposta comentada:** A — Automatizar operações via código é princípio central desse pilar.

---

### Questao 30

**Pergunta:** Qual princípio de design do Well-Architected sugere testar procedimentos de recuperação?

**Alternativas:**
- A) Otimização de Custos
- B) Confiabilidade
- C) Sustentabilidade
- D) Eficiência de Performance

> **Resposta comentada:** B — Testar recuperação é essencial para confiabilidade.

---

### Questao 31

**Pergunta:** "Pare de gastar dinheiro operando e mantendo data centers" é um benefício relacionado a:

**Alternativas:**
- A) Foco no negócio em vez de infraestrutura
- B) Aumento de segurança
- C) Melhora de latência
- D) Compliance automático

> **Resposta comentada:** A — A empresa passa a investir em diferenciação, não em racks.

---

### Questao 32

**Pergunta:** O que é o conceito de "economias de escala massivas" na AWS?

**Alternativas:**
- A) Descontos por volume negociados individualmente
- B) Custos unitários menores por causa do uso agregado de milhares de clientes
- C) Preços fixos por região
- D) Isenção fiscal

> **Resposta comentada:** B — A escala agregada da AWS reduz o preço repassado aos clientes.

---

### Questao 33

**Pergunta:** Qual das opções melhor descreve agilidade na nuvem?

**Alternativas:**
- A) Contratar mais pessoas rapidamente
- B) Provisionar recursos em minutos, acelerando experimentação e inovação
- C) Reduzir o número de regiões usadas
- D) Diminuir o uptime da aplicação

> **Resposta comentada:** B — Reduzir o tempo de provisionamento de semanas para minutos.

---

### Questao 34

**Pergunta:** Qual atividade é responsabilidade da AWS no modelo de infraestrutura global?

**Alternativas:**
- A) Configurar security groups
- B) Manter a segurança física dos data centers
- C) Criptografar dados do cliente no S3
- D) Aplicar patches no SO da instância EC2

> **Resposta comentada:** B — Segurança física é sempre da AWS.

---

### Questao 35

**Pergunta:** Uma startup quer testar uma ideia sem investir em hardware. Qual característica da nuvem viabiliza isso?

**Alternativas:**
- A) Alta durabilidade
- B) Baixo custo de experimentação com pagamento por uso
- C) Criptografia em repouso
- D) Multi-região

> **Resposta comentada:** B — O modelo pay-as-you-go elimina barreira de entrada.

---

### Questao 36

**Pergunta:** O que é "rightsizing" na otimização de custos?

**Alternativas:**
- A) Comprar mais instâncias que o necessário
- B) Ajustar o tipo e tamanho dos recursos ao consumo real
- C) Migrar tudo para serverless
- D) Reservar capacidade por 3 anos

> **Resposta comentada:** B — Adequar o recurso à carga real evita desperdício.

---

### Questao 37

**Pergunta:** Qual das alternativas descreve o conceito de "loose coupling" (baixo acoplamento)?

**Alternativas:**
- A) Componentes fortemente dependentes entre si
- B) Componentes independentes que se comunicam via filas ou APIs
- C) Instâncias na mesma AZ
- D) Uso de um único banco monolítico

> **Resposta comentada:** B — Baixo acoplamento reduz o efeito em cascata das falhas.

---

### Questao 38

**Pergunta:** Qual serviço ajuda a implementar baixo acoplamento entre microsserviços?

**Alternativas:**
- A) Amazon SQS
- B) Amazon EBS
- C) AWS IAM
- D) Amazon Route 53

> **Resposta comentada:** A — Filas SQS desacoplam produtores e consumidores.

---

### Questao 39

**Pergunta:** O conceito de "design for failure" recomenda:

**Alternativas:**
- A) Assumir que componentes vão falhar e projetar para isso
- B) Evitar redundância para reduzir custos
- C) Usar apenas uma AZ
- D) Desativar monitoramento

> **Resposta comentada:** A — Presumir falhas e planejar recuperação automática.

---

### Questao 40

**Pergunta:** Qual característica da nuvem permite pagar apenas pelo tempo em que a instância está ligada?

**Alternativas:**
- A) Elasticidade
- B) Consumo sob demanda
- C) Durabilidade
- D) Multi-tenancy

> **Resposta comentada:** B — On-demand cobra por segundo/hora de uso.

---

### Questao 41

**Pergunta:** Qual é a diferença entre alta disponibilidade e tolerância a falhas?

**Alternativas:**
- A) São sinônimos
- B) HA minimiza indisponibilidade; tolerância a falhas opera sem interrupção mesmo com falha
- C) HA é só para bancos de dados
- D) Tolerância a falhas é mais barata

> **Resposta comentada:** B — HA busca minimizar downtime; fault tolerance elimina o impacto da falha.

---

### Questao 42

**Pergunta:** Qual serviço AWS ajuda a avaliar a maturidade de adoção de nuvem de uma organização?

**Alternativas:**
- A) AWS CAF
- B) AWS Config
- C) AWS CloudTrail
- D) AWS Artifact

> **Resposta comentada:** A — O Cloud Adoption Framework orienta a jornada de adoção.

---

### Questao 43

**Pergunta:** Uma empresa quer reduzir dependência de licenças proprietárias após migrar. Isso se relaciona a qual benefício econômico?

**Alternativas:**
- A) Redução de custos de licenciamento com serviços gerenciados e open source
- B) Aumento de CapEx
- C) Redução de elasticidade
- D) Melhora de latência

> **Resposta comentada:** A — Substituir licenças por serviços gerenciados reduz o TCO.

---

### Questao 44

**Pergunta:** O que é TCO (Total Cost of Ownership)?

**Alternativas:**
- A) Apenas o custo mensal da AWS
- B) O custo total de propriedade, incluindo hardware, energia, pessoal e manutenção
- C) O custo de suporte Enterprise
- D) O custo de transferência de dados

> **Resposta comentada:** B — TCO considera custos diretos e indiretos.

---

### Questao 45

**Pergunta:** Qual pilar do Well-Architected recomenda usar arquiteturas serverless para melhorar eficiência?

**Alternativas:**
- A) Eficiência de Performance
- B) Segurança
- C) Excelência Operacional
- D) Confiabilidade

> **Resposta comentada:** A — Um dos princípios é "go serverless" para eliminar sobrecarga operacional.

---

### Questao 46

**Pergunta:** Qual é o objetivo principal da automação na nuvem?

**Alternativas:**
- A) Aumentar o trabalho manual
- B) Reduzir erros humanos e aumentar a consistência e velocidade
- C) Elevar o CapEx
- D) Reduzir a segurança

> **Resposta comentada:** B — Automação traz repetibilidade e menos erro operacional.

---

### Questao 47

**Pergunta:** O que representa RPO (Recovery Point Objective)?

**Alternativas:**
- A) Tempo máximo aceitável para restaurar o serviço
- B) Volume máximo aceitável de perda de dados, medido em tempo
- C) O custo da recuperação
- D) O número de AZs usadas

> **Resposta comentada:** B — RPO define quanto dado se pode perder.

---

### Questao 48

**Pergunta:** O que representa RTO (Recovery Time Objective)?

**Alternativas:**
- A) Tempo máximo aceitável de indisponibilidade até a recuperação
- B) Perda de dados aceitável
- C) Tempo de backup
- D) Tempo de resposta da API

> **Resposta comentada:** A — RTO é o tempo alvo para restaurar o serviço.

---

### Questao 49

**Pergunta:** Qual estratégia de DR tem o menor RTO e o maior custo?

**Alternativas:**
- A) Backup and Restore
- B) Pilot Light
- C) Warm Standby
- D) Multi-Site Active/Active

> **Resposta comentada:** D — Ambiente completo em produção nas duas pontas, recuperação quase imediata.

---

### Questao 50

**Pergunta:** Qual estratégia de DR mantém uma cópia mínima do ambiente sempre ligada, pronta para escalar?

**Alternativas:**
- A) Backup and Restore
- B) Pilot Light
- C) Multi-Site
- D) Cold Standby

> **Resposta comentada:** B — Pilot Light mantém apenas os componentes críticos ativos.

---

### Questao 51

**Pergunta:** Qual estratégia de DR é a mais econômica, porém com maior RTO?

**Alternativas:**
- A) Multi-Site
- B) Warm Standby
- C) Backup and Restore
- D) Pilot Light

> **Resposta comentada:** C — Restaurar de backups é mais lento, mas mais barato.

---

### Questao 52

**Pergunta:** Qual característica torna a nuvem adequada para cargas de trabalho imprevisíveis?

**Alternativas:**
- A) Contratos de longo prazo
- B) Elasticidade e provisionamento automático
- C) Hardware dedicado fixo
- D) Licenciamento perpétuo

> **Resposta comentada:** B — A capacidade acompanha a demanda em tempo real.

---

### Questao 53

**Pergunta:** O que é multi-tenancy na nuvem pública?

**Alternativas:**
- A) Vários clientes compartilhando infraestrutura física com isolamento lógico
- B) Um cliente por data center
- C) Múltiplas contas de um mesmo cliente
- D) Uso de múltiplos provedores

> **Resposta comentada:** A — Recursos compartilhados com isolamento garantido pelo hipervisor.

---

### Questao 54

**Pergunta:** Uma empresa quer evitar aprisionamento tecnológico usando containers portáveis. Isso se relaciona a:

**Alternativas:**
- A) Portabilidade e redução de vendor lock-in
- B) Aumento de latência
- C) Redução de segurança
- D) Elasticidade vertical

> **Resposta comentada:** A — Containers facilitam mover cargas entre ambientes.

---

### Questao 55

**Pergunta:** Qual princípio do pilar de Otimização de Custos envolve atribuir custos a áreas de negócio?

**Alternativas:**
- A) Expenditure awareness (consciência de gastos)
- B) Design for failure
- C) Encryption at rest
- D) Immutable infrastructure

> **Resposta comentada:** A — Usar tags e relatórios para atribuir custo a cada área.

---

### Questao 56

**Pergunta:** Qual serviço fornece recomendações automatizadas alinhadas às boas práticas do Well-Architected?

**Alternativas:**
- A) AWS Trusted Advisor
- B) AWS Artifact
- C) Amazon Inspector
- D) AWS Batch

> **Resposta comentada:** A — Trusted Advisor verifica custo, performance, segurança, tolerância a falhas, limites e sustentabilidade operacional.

---

### Questao 57

**Pergunta:** Qual ferramenta permite revisar formalmente uma carga de trabalho contra os pilares do framework?

**Alternativas:**
- A) AWS Well-Architected Tool
- B) AWS CloudFormation
- C) AWS Systems Manager
- D) AWS Organizations

> **Resposta comentada:** A — A Well-Architected Tool guia a revisão e gera plano de melhoria.

---

### Questao 58

**Pergunta:** Qual afirmação sobre nuvem privada é correta?

**Alternativas:**
- A) É infraestrutura dedicada a uma única organização, podendo ser on-premises
- B) É sempre gerenciada pela AWS
- C) É sinônimo de nuvem pública
- D) Não permite virtualização

> **Resposta comentada:** A — Recursos exclusivos de uma organização.

---

### Questao 59

**Pergunta:** Um benefício direto de usar serviços gerenciados AWS é:

**Alternativas:**
- A) Menor esforço operacional de patching e manutenção
- B) Necessidade de mais administradores de servidor
- C) Maior CapEx
- D) Perda de escalabilidade

> **Resposta comentada:** A — A AWS assume tarefas operacionais rotineiras.

---

### Questao 60

**Pergunta:** O que significa "infraestrutura como código"?

**Alternativas:**
- A) Provisionar recursos por meio de templates versionáveis
- B) Escrever código dentro da instância
- C) Usar somente o console
- D) Comprar hardware programável

> **Resposta comentada:** A — Ex.: CloudFormation e CDK, com versionamento e repetibilidade.

---

### Questao 61

**Pergunta:** Qual serviço AWS é o mecanismo nativo de infraestrutura como código declarativa?

**Alternativas:**
- A) AWS CloudFormation
- B) AWS CodeDeploy
- C) Amazon EventBridge
- D) AWS Glue

> **Resposta comentada:** A — Templates JSON/YAML descrevem os recursos desejados.

---

### Questao 62

**Pergunta:** Qual afirmação sobre a responsabilidade de capacidade na nuvem é verdadeira?

**Alternativas:**
- A) O cliente deve comprar capacidade de pico antecipadamente
- B) A capacidade pode ser ajustada dinamicamente, evitando superprovisionamento
- C) A AWS define a capacidade automaticamente sem configuração
- D) A capacidade é fixa por região

> **Resposta comentada:** B — Auto Scaling permite acompanhar a demanda.

---

### Questao 63

**Pergunta:** O que caracteriza uma arquitetura orientada a eventos?

**Alternativas:**
- A) Componentes reagem a eventos publicados, de forma assíncrona
- B) Componentes se chamam apenas por conexões síncronas diretas
- C) Não há mensageria
- D) Requer servidores dedicados

> **Resposta comentada:** A — Ex.: S3 → EventBridge/Lambda.

---

### Questao 64

**Pergunta:** Qual das opções é uma vantagem de usar containers?

**Alternativas:**
- A) Portabilidade e inicialização rápida com isolamento de dependências
- B) Necessidade de um SO completo por aplicação
- C) Impossibilidade de escalar
- D) Exige hardware bare metal

> **Resposta comentada:** A — Containers empacotam a aplicação e suas dependências.

---

### Questao 65

**Pergunta:** Qual conceito descreve substituir servidores em vez de atualizá-los no lugar?

**Alternativas:**
- A) Infraestrutura imutável
- B) Escalabilidade vertical
- C) Multi-tenancy
- D) Backup incremental

> **Resposta comentada:** A — Infraestrutura imutável recria recursos a partir de imagens novas.

---

### Questao 66

**Pergunta:** Uma empresa quer reduzir emissões de carbono da TI migrando para AWS. Qual pilar apoia essa meta?

**Alternativas:**
- A) Sustentabilidade
- B) Segurança
- C) Confiabilidade
- D) Excelência Operacional

> **Resposta comentada:** A — O pilar de Sustentabilidade endereça eficiência de recursos e impacto ambiental.

---

### Questao 67

**Pergunta:** Qual é o principal ganho de negócio ao reduzir o time-to-market com a nuvem?

**Alternativas:**
- A) Capacidade de lançar e iterar produtos mais rápido que a concorrência
- B) Redução do número de regiões
- C) Aumento do downtime
- D) Eliminação de auditorias

> **Resposta comentada:** A — Velocidade de entrega é vantagem competitiva.

---

### Questao 68

**Pergunta:** Uma carga de trabalho batch pode tolerar interrupções. Qual conceito de nuvem é aproveitado para reduzir custo nesse caso?

**Alternativas:**
- A) Uso de capacidade excedente com preço reduzido
- B) Reserva de 3 anos obrigatória
- C) Hardware dedicado
- D) Multi-região ativa

> **Resposta comentada:** A — É o princípio por trás das Spot Instances.

---

### Questao 69

**Pergunta:** O que é "operational excellence" na prática?

**Alternativas:**
- A) Executar, monitorar e melhorar continuamente processos e procedimentos
- B) Criptografar todos os dados
- C) Usar apenas uma AZ
- D) Reduzir o número de contas AWS

> **Resposta comentada:** A — Foco em processos, automação e melhoria contínua.

---

### Questao 70

**Pergunta:** Qual métrica indica melhor a eficiência de performance de uma arquitetura?

**Alternativas:**
- A) Uso eficiente dos recursos para atender aos requisitos, mantendo essa eficiência com a mudança de demanda
- B) Número de contas AWS
- C) Volume de tags aplicadas
- D) Quantidade de usuários IAM

> **Resposta comentada:** A — É a definição do pilar de Eficiência de Performance.

---

### Questao 71

**Pergunta:** Um cliente pergunta se a nuvem elimina a necessidade de governança. A resposta correta é:

**Alternativas:**
- A) Sim, a AWS governa tudo
- B) Não; a governança continua sendo responsabilidade do cliente, com apoio de ferramentas AWS
- C) Sim, se usar apenas serverless
- D) Não se aplica à nuvem

> **Resposta comentada:** B — Governança é papel do cliente (Organizations, Control Tower, SCPs).

---

### Questao 72

**Pergunta:** Qual serviço facilita a criação de um ambiente multi-conta com governança desde o início?

**Alternativas:**
- A) AWS Control Tower
- B) Amazon Athena
- C) AWS Snowcone
- D) Amazon Kinesis

> **Resposta comentada:** A — Control Tower provisiona uma landing zone com guardrails.

---


## Domínio 2 — Segurança e Conformidade (Q73–162)

### Questao 73

**Pergunta:** No Modelo de Responsabilidade Compartilhada, a AWS é responsável pela:

**Alternativas:**
- A) Segurança "na" nuvem
- B) Segurança "da" nuvem
- C) Configuração de security groups
- D) Criptografia de dados do cliente

> **Resposta comentada:** B — A AWS protege a infraestrutura ("of the cloud"); o cliente protege o que coloca nela.

---

### Questao 74

**Pergunta:** Qual item é responsabilidade do CLIENTE?

**Alternativas:**
- A) Segurança física dos data centers
- B) Patching do sistema operacional convidado em uma instância EC2
- C) Manutenção do hardware de rede
- D) Descarte seguro de discos

> **Resposta comentada:** B — Em EC2, o SO convidado é do cliente.

---

### Questao 75

**Pergunta:** Em uma solução totalmente gerenciada como Amazon S3, quem aplica patches ao sistema operacional subjacente?

**Alternativas:**
- A) O cliente
- B) A AWS
- C) Um parceiro APN
- D) Ninguém

> **Resposta comentada:** B — Serviços gerenciados têm a camada de SO sob responsabilidade da AWS.

---

### Questao 76

**Pergunta:** Qual é sempre responsabilidade do cliente, independentemente do serviço?

**Alternativas:**
- A) Gerenciamento de dados, classificação e controle de acesso
- B) Virtualização
- C) Energia elétrica dos data centers
- D) Firmware dos servidores

> **Resposta comentada:** A — Dados e permissões são sempre do cliente.

---

### Questao 77

**Pergunta:** Qual serviço AWS gerencia identidades e permissões de acesso aos recursos?

**Alternativas:**
- A) AWS IAM
- B) Amazon Cognito
- C) AWS Shield
- D) AWS WAF

> **Resposta comentada:** A — IAM controla autenticação e autorização para recursos AWS.

---

### Questao 78

**Pergunta:** Qual é a melhor prática para o usuário root da conta AWS?

**Alternativas:**
- A) Usá-lo para tarefas diárias
- B) Habilitar MFA e usá-lo apenas para tarefas que o exigem
- C) Compartilhar as credenciais com a equipe
- D) Criar access keys permanentes para ele

> **Resposta comentada:** B — Root deve ser protegido com MFA e usado excepcionalmente.

---

### Questao 79

**Pergunta:** O que é MFA?

**Alternativas:**
- A) Autenticação com múltiplos fatores, além da senha
- B) Um tipo de política IAM
- C) Um serviço de firewall
- D) Um formato de log

> **Resposta comentada:** A — Multi-Factor Authentication exige um segundo fator (token, app, chave física).

---

### Questao 80

**Pergunta:** Qual entidade IAM deve ser usada para conceder permissões a uma aplicação rodando em EC2?

**Alternativas:**
- A) IAM user com access key embutida no código
- B) IAM role atribuída à instância
- C) Usuário root
- D) Chave SSH

> **Resposta comentada:** B — Roles fornecem credenciais temporárias e rotacionadas automaticamente.

---

### Questao 81

**Pergunta:** O que é uma IAM policy?

**Alternativas:**
- A) Um documento JSON que define permissões
- B) Um usuário federado
- C) Uma chave de criptografia
- D) Um grupo de segurança

> **Resposta comentada:** A — Políticas descrevem ações, recursos e condições permitidas ou negadas.

---

### Questao 82

**Pergunta:** Qual princípio de segurança recomenda conceder apenas as permissões estritamente necessárias?

**Alternativas:**
- A) Privilégio mínimo
- B) Segregação de rede
- C) Defesa em profundidade
- D) Alta disponibilidade

> **Resposta comentada:** A — Least privilege reduz a superfície de ataque.

---

### Questao 83

**Pergunta:** Em uma política IAM, o que acontece se houver um Allow e um Deny explícito para a mesma ação?

**Alternativas:**
- A) O Allow prevalece
- B) O Deny explícito sempre prevalece
- C) Ocorre erro
- D) Depende da ordem das declarações

> **Resposta comentada:** B — Deny explícito sempre vence.

---

### Questao 84

**Pergunta:** Qual é o comportamento padrão do IAM para um novo usuário sem políticas anexadas?

**Alternativas:**
- A) Acesso total
- B) Nenhuma permissão (deny implícito)
- C) Acesso somente leitura
- D) Acesso de faturamento

> **Resposta comentada:** B — IAM é "deny by default".

---

### Questao 85

**Pergunta:** Qual serviço permite gerenciar múltiplas contas AWS de forma centralizada com faturamento consolidado?

**Alternativas:**
- A) AWS Organizations
- B) AWS Config
- C) AWS IAM Identity Center
- D) AWS Systems Manager

> **Resposta comentada:** A — Organizations agrupa contas em OUs com governança central.

---

### Questao 86

**Pergunta:** O que faz uma Service Control Policy (SCP)?

**Alternativas:**
- A) Define o limite máximo de permissões disponíveis para contas em uma organização
- B) Concede permissões diretamente a usuários
- C) Criptografa dados
- D) Monitora custos

> **Resposta comentada:** A — SCPs são guardrails: limitam, mas não concedem permissões.

---

### Questao 87

**Pergunta:** Qual serviço permite login único (SSO) corporativo em várias contas AWS?

**Alternativas:**
- A) AWS IAM Identity Center
- B) Amazon Cognito
- C) AWS Directory Service
- D) AWS Secrets Manager

> **Resposta comentada:** A — Antigo AWS SSO, integra provedores de identidade corporativos.

---

### Questao 88

**Pergunta:** Qual serviço é usado para autenticar usuários finais de aplicativos móveis e web?

**Alternativas:**
- A) Amazon Cognito
- B) AWS IAM
- C) AWS Shield
- D) AWS KMS

> **Resposta comentada:** A — Cognito gerencia user pools e identity pools para apps.

---

### Questao 89

**Pergunta:** Qual serviço registra chamadas de API na conta AWS para fins de auditoria?

**Alternativas:**
- A) AWS CloudTrail
- B) Amazon CloudWatch
- C) AWS Config
- D) Amazon Inspector

> **Resposta comentada:** A — CloudTrail é o log de "quem fez o quê, quando e de onde".

---

### Questao 90

**Pergunta:** Qual serviço avalia se os recursos estão em conformidade com regras de configuração desejadas?

**Alternativas:**
- A) AWS Config
- B) AWS CloudTrail
- C) Amazon GuardDuty
- D) AWS Artifact

> **Resposta comentada:** A — Config registra o histórico de configuração e avalia conformidade.

---

### Questao 91

**Pergunta:** Qual serviço faz detecção inteligente de ameaças analisando logs de VPC, DNS e CloudTrail?

**Alternativas:**
- A) Amazon GuardDuty
- B) AWS WAF
- C) Amazon Macie
- D) AWS Firewall Manager

> **Resposta comentada:** A — GuardDuty usa ML e inteligência de ameaças, sem agentes.

---

### Questao 92

**Pergunta:** Qual serviço identifica e classifica dados sensíveis (como PII) armazenados no Amazon S3?

**Alternativas:**
- A) Amazon Macie
- B) Amazon Inspector
- C) AWS Config
- D) Amazon Detective

> **Resposta comentada:** A — Macie usa machine learning para descobrir dados sensíveis no S3.

---

### Questao 93

**Pergunta:** Qual serviço faz varredura automatizada de vulnerabilidades em instâncias EC2, imagens ECR e funções Lambda?

**Alternativas:**
- A) Amazon Inspector
- B) Amazon Macie
- C) AWS Shield
- D) AWS Artifact

> **Resposta comentada:** A — Inspector avalia CVEs e exposição de rede continuamente.

---

### Questao 94

**Pergunta:** Qual serviço protege contra ataques DDoS de camada 3 e 4 sem custo adicional para todos os clientes?

**Alternativas:**
- A) AWS Shield Standard
- B) AWS Shield Advanced
- C) AWS WAF
- D) Amazon GuardDuty

> **Resposta comentada:** A — Shield Standard é habilitado automaticamente e gratuito.

---

### Questao 95

**Pergunta:** Qual recurso do AWS Shield Advanced NÃO está no Standard?

**Alternativas:**
- A) Acesso ao AWS Shield Response Team (SRT) e proteção de custos
- B) Proteção contra SYN flood
- C) Mitigação automática de camada 4
- D) Cobertura para CloudFront

> **Resposta comentada:** A — SRT, relatórios detalhados e cost protection são exclusivos do Advanced.

---

### Questao 96

**Pergunta:** Qual serviço filtra requisições HTTP/HTTPS maliciosas como SQL injection e XSS?

**Alternativas:**
- A) AWS WAF
- B) AWS Shield
- C) Security Group
- D) Network ACL

> **Resposta comentada:** A — Web Application Firewall atua na camada 7.

---

### Questao 97

**Pergunta:** Qual serviço centraliza a administração de regras de WAF e Shield em várias contas?

**Alternativas:**
- A) AWS Firewall Manager
- B) AWS Organizations
- C) AWS Control Tower
- D) AWS Config

> **Resposta comentada:** A — Firewall Manager aplica políticas de firewall em escala.

---

### Questao 98

**Pergunta:** Qual serviço fornece relatórios de conformidade como SOC, ISO e PCI DSS sob demanda?

**Alternativas:**
- A) AWS Artifact
- B) AWS Audit Manager
- C) AWS Config
- D) AWS Trusted Advisor

> **Resposta comentada:** A — Artifact é o portal de download de documentos de conformidade.

---

### Questao 99

**Pergunta:** Qual serviço automatiza a coleta de evidências para auditorias de conformidade?

**Alternativas:**
- A) AWS Audit Manager
- B) AWS Artifact
- C) AWS CloudTrail
- D) Amazon Detective

> **Resposta comentada:** A — Audit Manager mapeia recursos a frameworks de controle.

---

### Questao 100

**Pergunta:** Qual serviço gerencia chaves de criptografia com integração aos serviços AWS?

**Alternativas:**
- A) AWS KMS
- B) AWS Secrets Manager
- C) AWS Certificate Manager
- D) AWS Systems Manager

> **Resposta comentada:** A — Key Management Service cria e controla chaves (CMKs).

---

### Questao 101

**Pergunta:** Qual serviço oferece módulos de segurança de hardware dedicados e validados FIPS 140-2 Nível 3?

**Alternativas:**
- A) AWS CloudHSM
- B) AWS KMS
- C) AWS Shield
- D) AWS Artifact

> **Resposta comentada:** A — CloudHSM entrega HSM dedicado, de controle exclusivo do cliente.

---

### Questao 102

**Pergunta:** Qual serviço armazena e rotaciona automaticamente senhas de banco de dados e chaves de API?

**Alternativas:**
- A) AWS Secrets Manager
- B) AWS KMS
- C) Parameter Store (sem rotação nativa)
- D) Amazon S3

> **Resposta comentada:** A — Secrets Manager suporta rotação automática integrada.

---

### Questao 103

**Pergunta:** Qual serviço provisiona e renova certificados SSL/TLS gratuitamente para uso em serviços AWS?

**Alternativas:**
- A) AWS Certificate Manager (ACM)
- B) AWS KMS
- C) AWS WAF
- D) Route 53

> **Resposta comentada:** A — ACM emite e renova certificados públicos sem custo.

---

### Questao 104

**Pergunta:** O que é criptografia em repouso?

**Alternativas:**
- A) Proteção dos dados armazenados em disco ou objeto
- B) Proteção dos dados em trânsito na rede
- C) Proteção da memória RAM
- D) Assinatura digital de código

> **Resposta comentada:** A — Ex.: SSE-S3, EBS encryption, RDS encryption.

---

### Questao 105

**Pergunta:** O que garante criptografia em trânsito?

**Alternativas:**
- A) TLS/SSL nas conexões de rede
- B) Snapshots criptografados
- C) Buckets privados
- D) MFA

> **Resposta comentada:** A — TLS protege os dados durante a transmissão.

---

### Questao 106

**Pergunta:** Qual afirmação sobre Security Groups é correta?

**Alternativas:**
- A) São stateful e só permitem regras de allow
- B) São stateless e suportam deny
- C) Operam na camada de sub-rede
- D) Bloqueiam por padrão todo tráfego de saída

> **Resposta comentada:** A — SGs são stateful, atuam na ENI e só têm regras de permissão.

---

### Questao 107

**Pergunta:** Qual afirmação sobre Network ACLs é correta?

**Alternativas:**
- A) São stateless, atuam na sub-rede e suportam regras de allow e deny
- B) São stateful
- C) Atuam apenas em instâncias
- D) Não têm numeração de regras

> **Resposta comentada:** A — NACLs avaliam entrada e saída separadamente, por número de regra.

---

### Questao 108

**Pergunta:** Um administrador quer bloquear um IP específico de atacante. Qual recurso é mais adequado?

**Alternativas:**
- A) Network ACL com regra de deny
- B) Security Group com regra de deny
- C) IAM policy
- D) KMS key policy

> **Resposta comentada:** A — Security Groups não suportam deny explícito.

---

### Questao 109

**Pergunta:** Qual é a configuração padrão de acesso público de um bucket S3 novo?

**Alternativas:**
- A) Público para leitura
- B) Bloqueado para acesso público
- C) Público para escrita
- D) Depende da região

> **Resposta comentada:** B — S3 Block Public Access está habilitado por padrão.

---

### Questao 110

**Pergunta:** Qual recurso ajuda a identificar buckets S3 e recursos compartilhados externamente?

**Alternativas:**
- A) IAM Access Analyzer
- B) Amazon Macie
- C) AWS Config
- D) CloudTrail Insights

> **Resposta comentada:** A — Access Analyzer detecta acesso concedido fora da zona de confiança.

---

### Questao 111

**Pergunta:** Qual serviço ajuda a investigar e analisar a causa raiz de achados de segurança correlacionando dados?

**Alternativas:**
- A) Amazon Detective
- B) Amazon Inspector
- C) AWS Artifact
- D) AWS Config

> **Resposta comentada:** A — Detective monta grafos de comportamento para investigação.

---

### Questao 112

**Pergunta:** Qual serviço agrega e prioriza achados de segurança de vários serviços AWS em um só painel?

**Alternativas:**
- A) AWS Security Hub
- B) Amazon GuardDuty
- C) AWS Trusted Advisor
- D) AWS Control Tower

> **Resposta comentada:** A — Security Hub centraliza findings e verifica padrões (CIS, PCI).

---

### Questao 113

**Pergunta:** Onde encontrar orientações da AWS sobre testes de penetração permitidos?

**Alternativas:**
- A) Na política de Customer Support para pentest, no site da AWS
- B) No AWS Artifact
- C) No AWS Marketplace
- D) No console do IAM

> **Resposta comentada:** A — A AWS permite pentest em serviços elegíveis sem aprovação prévia.

---

### Questao 114

**Pergunta:** Qual serviço deve ser acionado ao suspeitar de uma credencial AWS comprometida?

**Alternativas:**
- A) Rotacionar/desativar a credencial e contatar o AWS Support
- B) Abrir um caso no AWS Marketplace
- C) Aguardar 24 horas
- D) Criar um novo bucket S3

> **Resposta comentada:** A — Revogação imediata e abertura de caso de segurança.

---

### Questao 115

**Pergunta:** Qual serviço permite compartilhar recursos AWS entre contas de forma controlada?

**Alternativas:**
- A) AWS Resource Access Manager (RAM)
- B) AWS Organizations
- C) AWS Transit Gateway
- D) Amazon VPC Peering

> **Resposta comentada:** A — RAM compartilha sub-redes, Transit Gateways, licenças, etc.

---

### Questao 116

**Pergunta:** O que é federação de identidade?

**Alternativas:**
- A) Permitir que usuários usem um provedor de identidade externo para acessar a AWS
- B) Criar usuários IAM para cada colaborador
- C) Compartilhar a senha do root
- D) Usar chaves de acesso estáticas

> **Resposta comentada:** A — Federação evita duplicar identidades na AWS.

---

### Questao 117

**Pergunta:** Qual protocolo é comumente usado na federação corporativa com a AWS?

**Alternativas:**
- A) SAML 2.0
- B) SMTP
- C) FTP
- D) SNMP

> **Resposta comentada:** A — SAML 2.0 (e OIDC) são padrões suportados.

---

### Questao 118

**Pergunta:** Qual serviço fornece credenciais temporárias para acesso à AWS?

**Alternativas:**
- A) AWS STS (Security Token Service)
- B) AWS KMS
- C) AWS Config
- D) Amazon Cognito Sync

> **Resposta comentada:** A — STS emite tokens temporários usados por roles e federação.

---

### Questao 119

**Pergunta:** Qual é a vantagem de credenciais temporárias sobre access keys de longo prazo?

**Alternativas:**
- A) Expiram automaticamente, reduzindo risco em caso de vazamento
- B) São mais rápidas
- C) Não precisam de permissões
- D) Funcionam sem IAM

> **Resposta comentada:** A — Menor janela de exposição.

---

### Questao 120

**Pergunta:** Qual documento define os compromissos de disponibilidade de um serviço AWS?

**Alternativas:**
- A) Service Level Agreement (SLA)
- B) AWS Acceptable Use Policy
- C) AWS Artifact Report
- D) Shared Responsibility Model

> **Resposta comentada:** A — O SLA descreve o compromisso e os créditos por descumprimento.

---

### Questao 121

**Pergunta:** Qual documento define o que é permitido fazer com os serviços AWS?

**Alternativas:**
- A) AWS Acceptable Use Policy
- B) SLA
- C) AWS CAF
- D) Well-Architected Framework

> **Resposta comentada:** A — A AUP proíbe usos abusivos e ilegais.

---

### Questao 122

**Pergunta:** Qual recurso do IAM permite agrupar usuários para aplicar permissões em conjunto?

**Alternativas:**
- A) IAM Group
- B) IAM Role
- C) SCP
- D) Trust Policy

> **Resposta comentada:** A — Grupos simplificam a gestão de permissões.

---

### Questao 123

**Pergunta:** Um IAM group pode conter outro IAM group?

**Alternativas:**
- A) Sim, com aninhamento ilimitado
- B) Não, grupos não podem ser aninhados
- C) Sim, até 3 níveis
- D) Somente em contas Organizations

> **Resposta comentada:** B — IAM não suporta grupos aninhados.

---

### Questao 124

**Pergunta:** Qual serviço fornece um relatório de credenciais com o status de senhas, MFA e access keys?

**Alternativas:**
- A) IAM Credential Report
- B) AWS Config
- C) Amazon Inspector
- D) AWS Health Dashboard

> **Resposta comentada:** A — Relatório CSV com o estado das credenciais da conta.

---

### Questao 125

**Pergunta:** Qual recurso mostra quando uma permissão foi usada por último, ajudando a aplicar privilégio mínimo?

**Alternativas:**
- A) IAM Access Advisor (last accessed information)
- B) CloudTrail Insights
- C) AWS Budgets
- D) Trusted Advisor

> **Resposta comentada:** A — Permite remover permissões não utilizadas.

---

### Questao 126

**Pergunta:** Qual afirmação sobre a criptografia no Amazon S3 é correta?

**Alternativas:**
- A) Todos os novos objetos são criptografados em repouso por padrão (SSE-S3)
- B) A criptografia deve ser sempre configurada manualmente
- C) Só é possível com CloudHSM
- D) Só é possível em buckets públicos

> **Resposta comentada:** A — Desde 2023, SSE-S3 é aplicado por padrão a novos objetos.

---

### Questao 127

**Pergunta:** O que é SSE-KMS?

**Alternativas:**
- A) Criptografia no lado do servidor com chaves gerenciadas no AWS KMS
- B) Criptografia no lado do cliente
- C) Criptografia em trânsito
- D) Assinatura de código

> **Resposta comentada:** A — Permite controle de chave, auditoria via CloudTrail e políticas de chave.

---

### Questao 128

**Pergunta:** Qual serviço registra eventos de nível de dados (data events) do S3, como GetObject?

**Alternativas:**
- A) AWS CloudTrail (com data events habilitados)
- B) Amazon CloudWatch Metrics
- C) AWS Config
- D) Amazon Macie

> **Resposta comentada:** A — Data events precisam ser explicitamente ativados.

---

### Questao 129

**Pergunta:** Qual afirmação sobre logs do CloudTrail é correta?

**Alternativas:**
- A) Podem ser entregues a um bucket S3 e integrados ao CloudWatch Logs
- B) Ficam disponíveis apenas por 24 horas
- C) Não podem ser centralizados entre contas
- D) São exclusivos do usuário root

> **Resposta comentada:** A — Trilhas organizacionais permitem centralização multi-conta.

---

### Questao 130

**Pergunta:** Uma empresa precisa garantir que logs de auditoria não possam ser alterados. Qual recurso ajuda?

**Alternativas:**
- A) S3 Object Lock e validação de integridade de log do CloudTrail
- B) EBS snapshots
- C) Security Groups
- D) AWS Batch

> **Resposta comentada:** A — WORM no S3 e digest files garantem imutabilidade e integridade.

---

### Questao 131

**Pergunta:** Qual serviço notifica sobre eventos operacionais e de manutenção que afetam seus recursos?

**Alternativas:**
- A) AWS Health Dashboard
- B) AWS Config
- C) Amazon Inspector
- D) AWS Artifact

> **Resposta comentada:** A — Health Dashboard mostra eventos personalizados da sua conta.

---

### Questao 132

**Pergunta:** Qual afirmação sobre a segurança física da AWS é verdadeira?

**Alternativas:**
- A) O cliente não tem acesso físico; a AWS fornece atestados por meio de auditorias de terceiros
- B) O cliente pode visitar e auditar o data center livremente
- C) A segurança física é do cliente
- D) Não há controles físicos

> **Resposta comentada:** A — Conformidade é comprovada via relatórios SOC/ISO no Artifact.

---

### Questao 133

**Pergunta:** Qual conceito descreve a aplicação de várias camadas de controles de segurança?

**Alternativas:**
- A) Defesa em profundidade
- B) Escalabilidade horizontal
- C) Multi-tenancy
- D) Elasticidade

> **Resposta comentada:** A — Rede, host, aplicação, dados e identidade em camadas.

---

### Questao 134

**Pergunta:** Uma aplicação precisa acessar o S3 sem trafegar pela internet pública. Qual recurso usar?

**Alternativas:**
- A) VPC Gateway Endpoint para S3
- B) NAT Gateway
- C) Internet Gateway
- D) Elastic IP

> **Resposta comentada:** A — Endpoints mantêm o tráfego na rede AWS.

---

### Questao 135

**Pergunta:** Qual serviço é usado para inspecionar tráfego de rede na VPC com regras de IDS/IPS?

**Alternativas:**
- A) AWS Network Firewall
- B) Security Group
- C) AWS WAF
- D) Amazon Route 53

> **Resposta comentada:** A — Network Firewall oferece filtragem stateful e IPS na VPC.

---

### Questao 136

**Pergunta:** Qual recurso registra o tráfego IP que entra e sai das interfaces de rede da VPC?

**Alternativas:**
- A) VPC Flow Logs
- B) CloudTrail
- C) AWS Config
- D) CloudWatch Alarms

> **Resposta comentada:** A — Flow Logs capturam metadados de fluxo, não o payload.

---

### Questao 137

**Pergunta:** Uma organização exige que dados nunca saiam do Brasil. O que garante isso?

**Alternativas:**
- A) Selecionar a Região de São Paulo e aplicar controles de residência de dados
- B) Habilitar CloudFront global
- C) Usar apenas serviços gerenciados
- D) Ativar MFA

> **Resposta comentada:** A — Os dados permanecem na Região escolhida, salvo ação do cliente.

---

### Questao 138

**Pergunta:** A AWS move dados do cliente entre Regiões automaticamente?

**Alternativas:**
- A) Não, o cliente controla a replicação entre Regiões
- B) Sim, sempre
- C) Sim, apenas para backup
- D) Apenas em contas Enterprise

> **Resposta comentada:** A — Nenhuma replicação inter-região ocorre sem configuração do cliente.

---

### Questao 139

**Pergunta:** Qual serviço ajuda a aplicar padrões de configuração em novas contas automaticamente?

**Alternativas:**
- A) AWS Control Tower
- B) AWS Artifact
- C) Amazon Macie
- D) AWS Batch

> **Resposta comentada:** A — Account Factory provisiona contas com guardrails.

---

### Questao 140

**Pergunta:** Qual tipo de guardrail do Control Tower impede ações não conformes?

**Alternativas:**
- A) Preventivo (implementado via SCP)
- B) Detectivo
- C) Corretivo
- D) Informativo

> **Resposta comentada:** A — Guardrails preventivos bloqueiam a ação; detectivos apenas alertam.

---

### Questao 141

**Pergunta:** Qual serviço da AWS pode ser usado para gerenciar patches de sistemas operacionais em escala?

**Alternativas:**
- A) AWS Systems Manager Patch Manager
- B) AWS Config
- C) Amazon GuardDuty
- D) AWS Shield

> **Resposta comentada:** A — Patch Manager automatiza a aplicação de correções.

---

### Questao 142

**Pergunta:** Uma empresa quer eliminar o uso de chaves SSH para acesso a instâncias. Qual solução usar?

**Alternativas:**
- A) AWS Systems Manager Session Manager
- B) Elastic IP
- C) NAT Gateway
- D) AWS Direct Connect

> **Resposta comentada:** A — Session Manager dá shell auditado sem portas abertas nem chaves.

---

### Questao 143

**Pergunta:** Qual serviço fornece proteção de credenciais de aplicação com rotação e sem código embutido?

**Alternativas:**
- A) AWS Secrets Manager
- B) Amazon S3
- C) AWS Glue
- D) Amazon SNS

> **Resposta comentada:** A — A aplicação busca o segredo em runtime via API.

---

### Questao 144

**Pergunta:** No modelo de responsabilidade compartilhada, quem é responsável pela configuração de firewall de rede na VPC?

**Alternativas:**
- A) O cliente
- B) A AWS
- C) Ambos igualmente
- D) O parceiro

> **Resposta comentada:** A — Security Groups e NACLs são configurados pelo cliente.

---

### Questao 145

**Pergunta:** Qual afirmação sobre GuardDuty é correta?

**Alternativas:**
- A) É baseado em logs, não requer agentes e é ativado com poucos cliques
- B) Requer instalação de agente em cada instância
- C) Substitui o WAF
- D) É gratuito indefinidamente

> **Resposta comentada:** A — Detecção agentless a partir de fontes de log da AWS.

---

### Questao 146

**Pergunta:** Qual das opções é um achado típico do GuardDuty?

**Alternativas:**
- A) Instância EC2 comunicando-se com um IP conhecido de mineração de criptomoeda
- B) Bucket S3 sem versionamento
- C) Instância superprovisionada
- D) Certificado expirando

> **Resposta comentada:** A — GuardDuty foca em atividade maliciosa e comportamento anômalo.

---

### Questao 147

**Pergunta:** Qual serviço ajudaria a detectar um bucket S3 contendo números de cartão de crédito?

**Alternativas:**
- A) Amazon Macie
- B) Amazon GuardDuty
- C) AWS Shield
- D) AWS Config

> **Resposta comentada:** A — Macie classifica dados sensíveis, incluindo dados financeiros.

---

### Questao 148

**Pergunta:** Uma política IAM com `"Effect": "Allow", "Action": "s3:*", "Resource": "*"` viola qual princípio?

**Alternativas:**
- A) Privilégio mínimo
- B) Alta disponibilidade
- C) Elasticidade
- D) Imutabilidade

> **Resposta comentada:** A — Permissões amplas demais para todos os buckets.

---

### Questao 149

**Pergunta:** O que é uma resource-based policy?

**Alternativas:**
- A) Política anexada diretamente ao recurso, como um bucket policy
- B) Política anexada a um usuário
- C) Um SCP
- D) Uma trust policy de role

> **Resposta comentada:** A — Ex.: bucket policy, key policy do KMS, policy de fila SQS.

---

### Questao 150

**Pergunta:** Qual é a diferença entre autenticação e autorização?

**Alternativas:**
- A) Autenticação valida quem você é; autorização define o que você pode fazer
- B) São a mesma coisa
- C) Autorização usa senha; autenticação usa política
- D) Autenticação só existe em SSO

> **Resposta comentada:** A — Identidade versus permissão.

---

### Questao 151

**Pergunta:** Qual serviço permite hospedar um Active Directory gerenciado na AWS?

**Alternativas:**
- A) AWS Directory Service (AWS Managed Microsoft AD)
- B) Amazon Cognito
- C) AWS IAM
- D) AWS Artifact

> **Resposta comentada:** A — Diretório gerenciado compatível com AD.

---

### Questao 152

**Pergunta:** Qual boa prática se aplica a access keys de usuários IAM?

**Alternativas:**
- A) Rotacionar periodicamente e remover as não utilizadas
- B) Nunca rotacionar
- C) Publicar em repositórios para facilitar o time
- D) Compartilhar entre aplicações

> **Resposta comentada:** A — Rotação e remoção reduzem risco.

---

### Questao 153

**Pergunta:** Qual das opções descreve corretamente o AWS Trusted Advisor na categoria segurança?

**Alternativas:**
- A) Verifica MFA no root, buckets com acesso público e portas abertas
- B) Faz varredura de CVEs no SO
- C) Substitui o GuardDuty
- D) Executa pentest

> **Resposta comentada:** A — São checagens de configuração baseadas em boas práticas.

---

### Questao 154

**Pergunta:** Um cliente quer garantir que apenas conexões HTTPS acessem seu bucket. Qual recurso usar?

**Alternativas:**
- A) Bucket policy com condição `aws:SecureTransport`
- B) Security Group
- C) NACL
- D) Route 53

> **Resposta comentada:** A — Condição de política que nega tráfego não criptografado.

---

### Questao 155

**Pergunta:** Qual serviço protege aplicações contra bots maliciosos e scraping?

**Alternativas:**
- A) AWS WAF (Bot Control)
- B) AWS Shield Standard
- C) Amazon Inspector
- D) AWS Config

> **Resposta comentada:** A — O WAF possui regras gerenciadas de Bot Control.

---

### Questao 156

**Pergunta:** Qual é o papel do AWS Abuse Team?

**Alternativas:**
- A) Tratar denúncias de uso abusivo de recursos AWS
- B) Emitir certificados SSL
- C) Gerenciar cobranças
- D) Aplicar patches

> **Resposta comentada:** A — Recebe e investiga relatos de abuso.

---

### Questao 157

**Pergunta:** Uma empresa precisa comprovar conformidade PCI DSS aos auditores. Onde obter a documentação?

**Alternativas:**
- A) AWS Artifact
- B) AWS Support Center
- C) AWS Marketplace
- D) AWS Health Dashboard

> **Resposta comentada:** A — Artifact disponibiliza o AoC e outros documentos.

---

### Questao 158

**Pergunta:** Qual afirmação sobre conformidade na AWS é correta?

**Alternativas:**
- A) A conformidade é herdada parcialmente, mas o cliente deve garantir a sua própria camada
- B) Usar a AWS torna o cliente automaticamente compliant
- C) A AWS assume a responsabilidade legal do cliente
- D) Conformidade não se aplica à nuvem

> **Resposta comentada:** A — Herança de controles não elimina obrigações do cliente.

---

### Questao 159

**Pergunta:** Qual recurso limita o número de tentativas de login com senha fraca em usuários IAM?

**Alternativas:**
- A) Password policy da conta
- B) Security Group
- C) SCP
- D) KMS key policy

> **Resposta comentada:** A — Define complexidade, expiração e reuso de senha.

---

### Questao 160

**Pergunta:** Qual serviço ajuda a identificar recursos criados fora dos padrões após a criação?

**Alternativas:**
- A) AWS Config Rules (detectivo)
- B) SCP (preventivo)
- C) IAM policy
- D) AWS Budgets

> **Resposta comentada:** A — Config detecta desvios de configuração.

---

### Questao 161

**Pergunta:** Qual combinação melhor descreve uma estratégia de proteção de dados completa?

**Alternativas:**
- A) Criptografia em repouso e em trânsito, controle de acesso, versionamento e backup
- B) Apenas senha forte
- C) Apenas firewall
- D) Apenas MFA

> **Resposta comentada:** A — Camadas complementares de proteção.

---

### Questao 162

**Pergunta:** Qual serviço centraliza backups e políticas de retenção entre serviços AWS?

**Alternativas:**
- A) AWS Backup
- B) Amazon S3 Glacier
- C) AWS DataSync
- D) AWS Storage Gateway

> **Resposta comentada:** A — AWS Backup orquestra backups de EBS, RDS, DynamoDB, EFS e mais.

---


## Domínio 3 — Tecnologia e Serviços de Nuvem (Q163–264)

### Questao 163

**Pergunta:** Quais são as três formas principais de interagir com a AWS?

**Alternativas:**
- A) Console, AWS CLI e SDKs/APIs
- B) SSH, FTP e RDP
- C) Console, e-mail e telefone
- D) CLI, SNMP e SMTP

> **Resposta comentada:** A — Interface web, linha de comando e programática.

---

### Questao 164

**Pergunta:** Qual serviço fornece capacidade de computação virtual redimensionável?

**Alternativas:**
- A) Amazon EC2
- B) Amazon S3
- C) Amazon VPC
- D) AWS IAM

> **Resposta comentada:** A — EC2 são máquinas virtuais na nuvem.

---

### Questao 165

**Pergunta:** Qual tipo de instância EC2 é otimizada para cargas com uso intensivo de CPU?

**Alternativas:**
- A) Compute Optimized (família C)
- B) Memory Optimized (família R)
- C) Storage Optimized (família I)
- D) General Purpose (família T)

> **Resposta comentada:** A — Famílias C são para processamento intensivo.

---

### Questao 166

**Pergunta:** Qual família de instâncias é indicada para bancos de dados in-memory?

**Alternativas:**
- A) Memory Optimized (R, X)
- B) Compute Optimized (C)
- C) Accelerated Computing (P)
- D) Storage Optimized (D)

> **Resposta comentada:** A — Alta proporção de memória por vCPU.

---

### Questao 167

**Pergunta:** Qual família de instâncias possui GPUs para machine learning?

**Alternativas:**
- A) Accelerated Computing (P, G)
- B) T
- C) M
- D) I

> **Resposta comentada:** A — Instâncias com aceleradores de hardware.

---

### Questao 168

**Pergunta:** O que é uma AMI?

**Alternativas:**
- A) Um modelo com SO e configuração usado para lançar instâncias EC2
- B) Um tipo de volume
- C) Um serviço de rede
- D) Uma política IAM

> **Resposta comentada:** A — Amazon Machine Image.

---

### Questao 169

**Pergunta:** Qual serviço de armazenamento em bloco é anexado a instâncias EC2?

**Alternativas:**
- A) Amazon EBS
- B) Amazon S3
- C) Amazon EFS
- D) Amazon FSx

> **Resposta comentada:** A — Elastic Block Store fornece volumes persistentes.

---

### Questao 170

**Pergunta:** Qual afirmação sobre volumes EBS é verdadeira?

**Alternativas:**
- A) Estão vinculados a uma única Zona de Disponibilidade
- B) São replicados globalmente
- C) Podem ser anexados a instâncias em qualquer Região
- D) São efêmeros por padrão

> **Resposta comentada:** A — Volume e instância devem estar na mesma AZ.

---

### Questao 171

**Pergunta:** O que acontece com um instance store ao parar a instância?

**Alternativas:**
- A) Os dados são perdidos
- B) Os dados persistem
- C) É convertido em EBS
- D) É copiado para o S3

> **Resposta comentada:** A — Instance store é armazenamento efêmero.

---

### Questao 172

**Pergunta:** Qual serviço fornece sistema de arquivos compartilhado NFS elástico para Linux?

**Alternativas:**
- A) Amazon EFS
- B) Amazon EBS
- C) Amazon S3
- D) Amazon FSx for Windows

> **Resposta comentada:** A — EFS é compartilhável entre múltiplas instâncias e AZs.

---

### Questao 173

**Pergunta:** Qual serviço fornece sistema de arquivos gerenciado compatível com SMB para Windows?

**Alternativas:**
- A) Amazon FSx for Windows File Server
- B) Amazon EFS
- C) Amazon EBS
- D) Amazon S3

> **Resposta comentada:** A — FSx entrega file system nativo Windows.

---

### Questao 174

**Pergunta:** Qual é a durabilidade projetada do Amazon S3 Standard?

**Alternativas:**
- A) 99,999999999% (11 noves)
- B) 99,9%
- C) 99,99%
- D) 100%

> **Resposta comentada:** A — Onze noves de durabilidade.

---

### Questao 175

**Pergunta:** Qual classe de armazenamento S3 é ideal para dados acessados com frequência imprevisível, otimizando custo automaticamente?

**Alternativas:**
- A) S3 Intelligent-Tiering
- B) S3 Standard
- C) S3 Glacier Deep Archive
- D) S3 One Zone-IA

> **Resposta comentada:** A — Move objetos entre camadas conforme o padrão de acesso.

---

### Questao 176

**Pergunta:** Qual classe S3 tem o menor custo de armazenamento e maior tempo de recuperação?

**Alternativas:**
- A) S3 Glacier Deep Archive
- B) S3 Glacier Flexible Retrieval
- C) S3 Standard-IA
- D) S3 Express One Zone

> **Resposta comentada:** A — Recuperação em até 12 horas, custo mínimo.

---

### Questao 177

**Pergunta:** Qual classe S3 armazena dados em uma única AZ, com custo menor e menor resiliência?

**Alternativas:**
- A) S3 One Zone-IA
- B) S3 Standard
- C) S3 Glacier
- D) S3 Intelligent-Tiering

> **Resposta comentada:** A — Adequada para dados recriáveis.

---

### Questao 178

**Pergunta:** Qual recurso do S3 protege contra exclusão acidental mantendo versões anteriores dos objetos?

**Alternativas:**
- A) Versionamento
- B) Lifecycle policy
- C) Replicação
- D) Transfer Acceleration

> **Resposta comentada:** A — Cada sobrescrita ou exclusão preserva a versão anterior.

---

### Questao 179

**Pergunta:** Qual recurso do S3 move objetos automaticamente entre classes conforme a idade?

**Alternativas:**
- A) Lifecycle policy
- B) Bucket policy
- C) Object Lock
- D) Event notification

> **Resposta comentada:** A — Regras de ciclo de vida por transição e expiração.

---

### Questao 180

**Pergunta:** Qual recurso do S3 acelera uploads de longa distância usando as edge locations?

**Alternativas:**
- A) S3 Transfer Acceleration
- B) S3 Select
- C) Multipart Upload
- D) S3 Batch Operations

> **Resposta comentada:** A — Usa a rede da borda do CloudFront.

---

### Questao 181

**Pergunta:** Qual serviço permite consultar dados diretamente no S3 usando SQL, sem servidores?

**Alternativas:**
- A) Amazon Athena
- B) Amazon Redshift
- C) Amazon RDS
- D) AWS Glue

> **Resposta comentada:** A — Athena é serverless e cobra por dados escaneados.

---

### Questao 182

**Pergunta:** Qual serviço é um data warehouse gerenciado para análise em petabytes?

**Alternativas:**
- A) Amazon Redshift
- B) Amazon DynamoDB
- C) Amazon ElastiCache
- D) Amazon Neptune

> **Resposta comentada:** A — Redshift é colunar e otimizado para OLAP.

---

### Questao 183

**Pergunta:** Qual serviço é um banco de dados NoSQL de chave-valor com latência de milissegundos de um dígito?

**Alternativas:**
- A) Amazon DynamoDB
- B) Amazon RDS
- C) Amazon Aurora
- D) Amazon Redshift

> **Resposta comentada:** A — DynamoDB é serverless e escala automaticamente.

---

### Questao 184

**Pergunta:** Qual serviço oferece bancos relacionais gerenciados compatíveis com MySQL e PostgreSQL com performance superior?

**Alternativas:**
- A) Amazon Aurora
- B) Amazon DynamoDB
- C) Amazon DocumentDB
- D) Amazon Keyspaces

> **Resposta comentada:** A — Aurora é o engine proprietário de alta performance da AWS.

---

### Questao 185

**Pergunta:** Qual recurso do Amazon RDS aumenta a disponibilidade com uma réplica sincronizada em outra AZ?

**Alternativas:**
- A) Multi-AZ deployment
- B) Read Replica
- C) Snapshot
- D) Aurora Serverless

> **Resposta comentada:** A — Multi-AZ é para alta disponibilidade, com failover automático.

---

### Questao 186

**Pergunta:** Qual recurso do RDS é usado para escalar leitura?

**Alternativas:**
- A) Read Replicas
- B) Multi-AZ
- C) Backup automatizado
- D) Parameter Group

> **Resposta comentada:** A — Réplicas de leitura distribuem consultas SELECT.

---

### Questao 187

**Pergunta:** Qual serviço fornece cache em memória compatível com Redis e Memcached?

**Alternativas:**
- A) Amazon ElastiCache
- B) Amazon DynamoDB Accelerator
- C) Amazon Neptune
- D) Amazon Timestream

> **Resposta comentada:** A — ElastiCache reduz latência e carga no banco.

---

### Questao 188

**Pergunta:** Qual serviço é um banco de dados de grafos gerenciado?

**Alternativas:**
- A) Amazon Neptune
- B) Amazon DocumentDB
- C) Amazon QLDB
- D) Amazon Timestream

> **Resposta comentada:** A — Neptune é otimizado para relacionamentos e consultas de grafo.

---

### Questao 189

**Pergunta:** Qual serviço é compatível com MongoDB?

**Alternativas:**
- A) Amazon DocumentDB
- B) Amazon DynamoDB
- C) Amazon Aurora
- D) Amazon Keyspaces

> **Resposta comentada:** A — DocumentDB é orientado a documentos.

---

### Questao 190

**Pergunta:** Qual serviço migra bancos de dados para a AWS com mínima indisponibilidade?

**Alternativas:**
- A) AWS Database Migration Service (DMS)
- B) AWS DataSync
- C) AWS Snowball
- D) AWS Glue

> **Resposta comentada:** A — DMS suporta migrações homogêneas e heterogêneas (com SCT).

---

### Questao 191

**Pergunta:** Qual serviço é uma CDN global da AWS?

**Alternativas:**
- A) Amazon CloudFront
- B) AWS Global Accelerator
- C) Amazon Route 53
- D) Elastic Load Balancing

> **Resposta comentada:** A — CloudFront distribui conteúdo pelas edge locations.

---

### Questao 192

**Pergunta:** Qual serviço melhora a performance de aplicações TCP/UDP usando a rede global da AWS com IPs anycast?

**Alternativas:**
- A) AWS Global Accelerator
- B) Amazon CloudFront
- C) AWS Direct Connect
- D) Amazon VPC Peering

> **Resposta comentada:** A — Global Accelerator otimiza roteamento até o endpoint mais próximo.

---

### Questao 193

**Pergunta:** Qual serviço é o DNS gerenciado da AWS, com registro de domínios?

**Alternativas:**
- A) Amazon Route 53
- B) AWS Directory Service
- C) Amazon CloudFront
- D) AWS Certificate Manager

> **Resposta comentada:** A — Route 53 também faz health checks e roteamento avançado.

---

### Questao 194

**Pergunta:** Qual política de roteamento do Route 53 direciona usuários ao endpoint com menor latência?

**Alternativas:**
- A) Latency-based routing
- B) Weighted routing
- C) Failover routing
- D) Geolocation routing

> **Resposta comentada:** A — Escolhe a Região com melhor tempo de resposta.

---

### Questao 195

**Pergunta:** Qual política do Route 53 divide o tráfego em percentuais entre endpoints?

**Alternativas:**
- A) Weighted
- B) Simple
- C) Multivalue
- D) Geoproximity

> **Resposta comentada:** A — Útil para deploys canário e testes A/B.

---

### Questao 196

**Pergunta:** O que é uma Amazon VPC?

**Alternativas:**
- A) Uma rede virtual isolada logicamente na AWS
- B) Um serviço de CDN
- C) Um firewall gerenciado
- D) Um banco de dados

> **Resposta comentada:** A — Virtual Private Cloud é a rede definida pelo cliente.

---

### Questao 197

**Pergunta:** Qual componente permite que instâncias em sub-rede privada acessem a internet para atualizações, sem receber conexões de entrada?

**Alternativas:**
- A) NAT Gateway
- B) Internet Gateway
- C) VPC Endpoint
- D) Transit Gateway

> **Resposta comentada:** A — NAT permite tráfego de saída apenas.

---

### Questao 198

**Pergunta:** Qual componente conecta uma VPC à internet?

**Alternativas:**
- A) Internet Gateway
- B) NAT Gateway
- C) Virtual Private Gateway
- D) Customer Gateway

> **Resposta comentada:** A — IGW é o ponto de saída e entrada para a internet pública.

---

### Questao 199

**Pergunta:** Qual serviço fornece conexão de rede dedicada e privada entre o data center e a AWS?

**Alternativas:**
- A) AWS Direct Connect
- B) AWS Site-to-Site VPN
- C) AWS Transit Gateway
- D) AWS PrivateLink

> **Resposta comentada:** A — Conexão física dedicada, com banda consistente.

---

### Questao 200

**Pergunta:** Qual é a principal vantagem do Direct Connect sobre uma VPN pela internet?

**Alternativas:**
- A) Latência mais consistente e maior largura de banda dedicada
- B) É mais barato para pequenos volumes
- C) É configurado em minutos
- D) Não requer equipamento

> **Resposta comentada:** A — VPN é mais rápida de implantar; DX é mais estável.

---

### Questao 201

**Pergunta:** Qual serviço simplifica a conexão de centenas de VPCs e redes on-premises em um hub central?

**Alternativas:**
- A) AWS Transit Gateway
- B) VPC Peering
- C) Internet Gateway
- D) AWS Global Accelerator

> **Resposta comentada:** A — Evita a malha complexa de peerings.

---

### Questao 202

**Pergunta:** Qual recurso conecta duas VPCs diretamente?

**Alternativas:**
- A) VPC Peering
- B) NAT Gateway
- C) Internet Gateway
- D) Route 53

> **Resposta comentada:** A — Peering permite comunicação privada entre VPCs.

---

### Questao 203

**Pergunta:** Qual serviço expõe um serviço privado da sua VPC para outras VPCs sem usar a internet?

**Alternativas:**
- A) AWS PrivateLink
- B) VPC Peering
- C) Direct Connect
- D) CloudFront

> **Resposta comentada:** A — PrivateLink usa interface endpoints.

---

### Questao 204

**Pergunta:** Qual serviço distribui tráfego entre múltiplos destinos, aumentando disponibilidade?

**Alternativas:**
- A) Elastic Load Balancing
- B) Auto Scaling
- C) Route 53 Resolver
- D) AWS Batch

> **Resposta comentada:** A — ELB balanceia entre instâncias, containers e IPs.

---

### Questao 205

**Pergunta:** Qual tipo de load balancer opera na camada 7 e faz roteamento por path e host?

**Alternativas:**
- A) Application Load Balancer
- B) Network Load Balancer
- C) Gateway Load Balancer
- D) Classic Load Balancer

> **Resposta comentada:** A — ALB entende HTTP/HTTPS.

---

### Questao 206

**Pergunta:** Qual load balancer é indicado para altíssima performance TCP/UDP com IP estático?

**Alternativas:**
- A) Network Load Balancer
- B) Application Load Balancer
- C) Gateway Load Balancer
- D) Nenhum

> **Resposta comentada:** A — NLB opera na camada 4 com latência ultrabaixa.

---

### Questao 207

**Pergunta:** Qual serviço ajusta automaticamente a quantidade de instâncias EC2 conforme a demanda?

**Alternativas:**
- A) Amazon EC2 Auto Scaling
- B) Elastic Load Balancing
- C) AWS Lambda
- D) Amazon CloudWatch

> **Resposta comentada:** A — Auto Scaling Groups com políticas de escalonamento.

---

### Questao 208

**Pergunta:** O que é uma política de target tracking scaling?

**Alternativas:**
- A) Manter uma métrica (ex.: 60% de CPU) em um valor alvo, ajustando a capacidade
- B) Escalar em horários fixos
- C) Escalar manualmente
- D) Escalar por passos definidos

> **Resposta comentada:** A — A mais simples e recomendada para a maioria dos casos.

---

### Questao 209

**Pergunta:** Qual serviço executa código sem provisionar servidores, cobrando por requisição e duração?

**Alternativas:**
- A) AWS Lambda
- B) Amazon EC2
- C) AWS Batch
- D) Amazon Lightsail

> **Resposta comentada:** A — Lambda é FaaS orientado a eventos.

---

### Questao 210

**Pergunta:** Qual é o tempo máximo de execução de uma função Lambda?

**Alternativas:**
- A) 15 minutos
- B) 5 minutos
- C) 1 hora
- D) Ilimitado

> **Resposta comentada:** A — Timeout máximo de 900 segundos.

---

### Questao 211

**Pergunta:** Qual serviço orquestra containers Docker de forma gerenciada e nativa da AWS?

**Alternativas:**
- A) Amazon ECS
- B) Amazon EKS
- C) AWS Fargate
- D) Amazon EC2

> **Resposta comentada:** A — Elastic Container Service é o orquestrador proprietário AWS.

---

### Questao 212

**Pergunta:** Qual serviço fornece Kubernetes gerenciado?

**Alternativas:**
- A) Amazon EKS
- B) Amazon ECS
- C) AWS Batch
- D) Amazon Lightsail

> **Resposta comentada:** A — Elastic Kubernetes Service.

---

### Questao 213

**Pergunta:** O que é AWS Fargate?

**Alternativas:**
- A) Mecanismo de compute serverless para containers, sem gerenciar EC2
- B) Um tipo de instância
- C) Um registro de imagens
- D) Um balanceador

> **Resposta comentada:** A — Fargate remove a gestão de nós.

---

### Questao 214

**Pergunta:** Qual serviço armazena imagens de container na AWS?

**Alternativas:**
- A) Amazon ECR
- B) Amazon S3
- C) AWS CodeArtifact
- D) Amazon EFS

> **Resposta comentada:** A — Elastic Container Registry.

---

### Questao 215

**Pergunta:** Qual serviço oferece servidores virtuais simplificados com preço mensal fixo, ideal para sites pequenos?

**Alternativas:**
- A) Amazon Lightsail
- B) Amazon EC2
- C) AWS Elastic Beanstalk
- D) AWS App Runner

> **Resposta comentada:** A — Lightsail agrupa compute, storage e rede em planos fixos.

---

### Questao 216

**Pergunta:** Qual serviço implanta e gerencia automaticamente a infraestrutura de uma aplicação web a partir do código?

**Alternativas:**
- A) AWS Elastic Beanstalk
- B) AWS CloudFormation
- C) AWS CodeDeploy
- D) AWS OpsWorks

> **Resposta comentada:** A — Beanstalk é PaaS: você envia o código, ele provisiona o ambiente.

---

### Questao 217

**Pergunta:** Qual serviço executa jobs de processamento em lote em escala?

**Alternativas:**
- A) AWS Batch
- B) AWS Lambda
- C) Amazon SQS
- D) AWS Step Functions

> **Resposta comentada:** A — Batch gerencia filas e provisionamento para jobs.

---

### Questao 218

**Pergunta:** Qual serviço orquestra fluxos de trabalho com máquinas de estado visuais?

**Alternativas:**
- A) AWS Step Functions
- B) Amazon SQS
- C) Amazon EventBridge
- D) AWS Glue

> **Resposta comentada:** A — Step Functions coordena etapas com retry e tratamento de erro.

---

### Questao 219

**Pergunta:** Qual serviço é um barramento de eventos serverless que conecta aplicações SaaS e AWS?

**Alternativas:**
- A) Amazon EventBridge
- B) Amazon SQS
- C) Amazon SNS
- D) Amazon MQ

> **Resposta comentada:** A — EventBridge roteia eventos por regras.

---

### Questao 220

**Pergunta:** Qual serviço é uma fila de mensagens totalmente gerenciada com modelo de polling?

**Alternativas:**
- A) Amazon SQS
- B) Amazon SNS
- C) Amazon Kinesis
- D) AWS Step Functions

> **Resposta comentada:** A — Simple Queue Service desacopla componentes.

---

### Questao 221

**Pergunta:** Qual serviço usa o modelo publish/subscribe para enviar notificações a múltiplos assinantes?

**Alternativas:**
- A) Amazon SNS
- B) Amazon SQS
- C) Amazon SES
- D) Amazon Connect

> **Resposta comentada:** A — Simple Notification Service faz fan-out.

---

### Questao 222

**Pergunta:** Qual serviço é usado para envio de e-mails transacionais em escala?

**Alternativas:**
- A) Amazon SES
- B) Amazon SNS
- C) Amazon WorkMail
- D) Amazon Pinpoint

> **Resposta comentada:** A — Simple Email Service.

---

### Questao 223

**Pergunta:** Qual serviço processa dados de streaming em tempo real?

**Alternativas:**
- A) Amazon Kinesis Data Streams
- B) Amazon Athena
- C) AWS Glue
- D) Amazon Redshift

> **Resposta comentada:** A — Kinesis ingere e processa fluxos contínuos.

---

### Questao 224

**Pergunta:** Qual serviço entrega dados de streaming diretamente a destinos como S3 e Redshift, sem código?

**Alternativas:**
- A) Amazon Data Firehose
- B) Kinesis Data Streams
- C) Amazon MSK
- D) AWS DataSync

> **Resposta comentada:** A — Firehose é totalmente gerenciado e near-real-time.

---

### Questao 225

**Pergunta:** Qual serviço é um Apache Kafka gerenciado?

**Alternativas:**
- A) Amazon MSK
- B) Amazon SQS
- C) Amazon MQ
- D) Amazon Kinesis

> **Resposta comentada:** A — Managed Streaming for Apache Kafka.

---

### Questao 226

**Pergunta:** Qual serviço é um ETL serverless com catálogo de dados?

**Alternativas:**
- A) AWS Glue
- B) Amazon Athena
- C) AWS Lambda
- D) Amazon EMR

> **Resposta comentada:** A — Glue descobre, cataloga e transforma dados.

---

### Questao 227

**Pergunta:** Qual serviço executa frameworks de big data como Spark e Hadoop em clusters gerenciados?

**Alternativas:**
- A) Amazon EMR
- B) Amazon Redshift
- C) AWS Glue
- D) Amazon Athena

> **Resposta comentada:** A — Elastic MapReduce.

---

### Questao 228

**Pergunta:** Qual serviço cria dashboards e relatórios de BI na nuvem?

**Alternativas:**
- A) Amazon QuickSight
- B) Amazon Athena
- C) AWS Glue
- D) Amazon CloudWatch

> **Resposta comentada:** A — QuickSight é o serviço de business intelligence.

---

### Questao 229

**Pergunta:** Qual serviço é a plataforma gerenciada para construir, treinar e implantar modelos de machine learning?

**Alternativas:**
- A) Amazon SageMaker
- B) Amazon Rekognition
- C) Amazon Comprehend
- D) Amazon Bedrock

> **Resposta comentada:** A — SageMaker cobre todo o ciclo de vida de ML.

---

### Questao 230

**Pergunta:** Qual serviço analisa imagens e vídeos para detectar objetos, faces e texto?

**Alternativas:**
- A) Amazon Rekognition
- B) Amazon Textract
- C) Amazon Polly
- D) Amazon Lex

> **Resposta comentada:** A — Visão computacional pronta para uso.

---

### Questao 231

**Pergunta:** Qual serviço extrai texto e dados estruturados de documentos digitalizados?

**Alternativas:**
- A) Amazon Textract
- B) Amazon Rekognition
- C) Amazon Transcribe
- D) Amazon Translate

> **Resposta comentada:** A — Textract faz OCR com extração de formulários e tabelas.

---

### Questao 232

**Pergunta:** Qual serviço converte texto em fala natural?

**Alternativas:**
- A) Amazon Polly
- B) Amazon Transcribe
- C) Amazon Lex
- D) Amazon Comprehend

> **Resposta comentada:** A — Polly é text-to-speech.

---

### Questao 233

**Pergunta:** Qual serviço transcreve áudio em texto?

**Alternativas:**
- A) Amazon Transcribe
- B) Amazon Polly
- C) Amazon Translate
- D) Amazon Kendra

> **Resposta comentada:** A — Speech-to-text, com suporte a múltiplos idiomas.

---

### Questao 234

**Pergunta:** Qual serviço faz tradução automática de idiomas?

**Alternativas:**
- A) Amazon Translate
- B) Amazon Comprehend
- C) Amazon Polly
- D) Amazon Lex

> **Resposta comentada:** A — Tradução neural gerenciada.

---

### Questao 235

**Pergunta:** Qual serviço faz processamento de linguagem natural para extrair entidades e sentimento de textos?

**Alternativas:**
- A) Amazon Comprehend
- B) Amazon Translate
- C) Amazon Textract
- D) Amazon Forecast

> **Resposta comentada:** A — NLP com análise de sentimento e tópicos.

---

### Questao 236

**Pergunta:** Qual serviço cria chatbots conversacionais com voz e texto?

**Alternativas:**
- A) Amazon Lex
- B) Amazon Connect
- C) Amazon Polly
- D) Amazon Kendra

> **Resposta comentada:** A — Lex é o motor de conversação (mesma tecnologia da Alexa).

---

### Questao 237

**Pergunta:** Qual serviço é um contact center na nuvem?

**Alternativas:**
- A) Amazon Connect
- B) Amazon Chime
- C) Amazon SES
- D) Amazon Lex

> **Resposta comentada:** A — Connect é a central de atendimento omnichannel.

---

### Questao 238

**Pergunta:** Qual serviço fornece busca inteligente empresarial com linguagem natural?

**Alternativas:**
- A) Amazon Kendra
- B) Amazon Athena
- C) Amazon OpenSearch Service
- D) Amazon Comprehend

> **Resposta comentada:** A — Kendra é busca corporativa baseada em ML.

---

### Questao 239

**Pergunta:** Qual serviço permite acessar modelos de fundação (foundation models) de vários provedores via API gerenciada?

**Alternativas:**
- A) Amazon Bedrock
- B) Amazon SageMaker Studio
- C) Amazon Q
- D) Amazon Personalize

> **Resposta comentada:** A — Bedrock oferece FMs serverless para IA generativa.

---

### Questao 240

**Pergunta:** Qual serviço é um assistente de IA generativa da AWS para negócios e desenvolvimento?

**Alternativas:**
- A) Amazon Q
- B) Amazon Lex
- C) Amazon Kendra
- D) Amazon Polly

> **Resposta comentada:** A — Amazon Q atua em desenvolvimento e em dados corporativos.

---

### Questao 241

**Pergunta:** Qual serviço gera recomendações personalizadas em tempo real?

**Alternativas:**
- A) Amazon Personalize
- B) Amazon Forecast
- C) Amazon Fraud Detector
- D) Amazon Comprehend

> **Resposta comentada:** A — Mesma tecnologia de recomendação da Amazon.com.

---

### Questao 242

**Pergunta:** Qual serviço monitora métricas, coleta logs e dispara alarmes?

**Alternativas:**
- A) Amazon CloudWatch
- B) AWS CloudTrail
- C) AWS Config
- D) AWS X-Ray

> **Resposta comentada:** A — CloudWatch é a plataforma de observabilidade.

---

### Questao 243

**Pergunta:** Qual serviço faz rastreamento distribuído para depurar aplicações de microsserviços?

**Alternativas:**
- A) AWS X-Ray
- B) Amazon CloudWatch Logs
- C) AWS CloudTrail
- D) Amazon Inspector

> **Resposta comentada:** A — X-Ray mostra o caminho da requisição e gargalos.

---

### Questao 244

**Pergunta:** Qual é a diferença central entre CloudWatch e CloudTrail?

**Alternativas:**
- A) CloudWatch monitora performance; CloudTrail audita chamadas de API
- B) São o mesmo serviço
- C) CloudTrail monitora CPU
- D) CloudWatch registra logins

> **Resposta comentada:** A — "O que está acontecendo" versus "quem fez o quê".

---

### Questao 245

**Pergunta:** Qual serviço automatiza operações em frotas de servidores, como inventário e execução de comandos?

**Alternativas:**
- A) AWS Systems Manager
- B) AWS Config
- C) AWS OpsWorks
- D) AWS Batch

> **Resposta comentada:** A — SSM inclui Run Command, Inventory, Patch Manager e Parameter Store.

---

### Questao 246

**Pergunta:** Qual serviço é um repositório Git gerenciado da AWS?

**Alternativas:**
- A) AWS CodeCommit
- B) AWS CodeBuild
- C) AWS CodeArtifact
- D) AWS CodePipeline

> **Resposta comentada:** A — Repositório privado compatível com Git.

---

### Questao 247

**Pergunta:** Qual serviço compila código e executa testes em um pipeline?

**Alternativas:**
- A) AWS CodeBuild
- B) AWS CodeDeploy
- C) AWS CodeCommit
- D) AWS CodePipeline

> **Resposta comentada:** A — Build serverless com cobrança por minuto.

---

### Questao 248

**Pergunta:** Qual serviço automatiza a implantação de aplicações em EC2, Lambda e ECS?

**Alternativas:**
- A) AWS CodeDeploy
- B) AWS CodeBuild
- C) AWS CloudFormation
- D) AWS Amplify

> **Resposta comentada:** A — Suporta blue/green e canário.

---

### Questao 249

**Pergunta:** Qual serviço orquestra o fluxo completo de CI/CD entre etapas?

**Alternativas:**
- A) AWS CodePipeline
- B) AWS CodeBuild
- C) AWS CodeCommit
- D) AWS Step Functions

> **Resposta comentada:** A — Pipeline com estágios de source, build, test e deploy.

---

### Questao 250

**Pergunta:** Qual serviço facilita a criação de aplicações web e mobile full-stack com hosting e backend?

**Alternativas:**
- A) AWS Amplify
- B) AWS App Runner
- C) Amazon Lightsail
- D) AWS Elastic Beanstalk

> **Resposta comentada:** A — Amplify integra frontend, hosting e serviços de backend.

---

### Questao 251

**Pergunta:** Qual serviço cria, publica e gerencia APIs REST, HTTP e WebSocket?

**Alternativas:**
- A) Amazon API Gateway
- B) AWS AppSync
- C) Elastic Load Balancing
- D) Amazon CloudFront

> **Resposta comentada:** A — API Gateway inclui throttling, cache e autorização.

---

### Questao 252

**Pergunta:** Qual serviço fornece APIs GraphQL gerenciadas?

**Alternativas:**
- A) AWS AppSync
- B) Amazon API Gateway
- C) AWS Amplify
- D) Amazon Cognito

> **Resposta comentada:** A — AppSync é o serviço GraphQL da AWS.

---

### Questao 253

**Pergunta:** Qual dispositivo é usado para transferir petabytes de dados fisicamente para a AWS?

**Alternativas:**
- A) AWS Snowball Edge
- B) AWS DataSync
- C) AWS Storage Gateway
- D) AWS Direct Connect

> **Resposta comentada:** A — Appliance físico enviado ao cliente.

---

### Questao 254

**Pergunta:** Qual dispositivo da família Snow é o menor e mais portátil?

**Alternativas:**
- A) AWS Snowcone
- B) AWS Snowball
- C) AWS Snowmobile
- D) AWS Outposts

> **Resposta comentada:** A — Snowcone é pequeno e resistente, para campo.

---

### Questao 255

**Pergunta:** Qual serviço replica dados entre on-premises e AWS pela rede, de forma automatizada?

**Alternativas:**
- A) AWS DataSync
- B) AWS Snowball
- C) AWS Transfer Family
- D) Amazon S3 Replication

> **Resposta comentada:** A — DataSync acelera transferências online.

---

### Questao 256

**Pergunta:** Qual serviço permite que sistemas on-premises usem armazenamento AWS com protocolos locais (NFS, SMB, iSCSI)?

**Alternativas:**
- A) AWS Storage Gateway
- B) Amazon EFS
- C) AWS DataSync
- D) Amazon FSx

> **Resposta comentada:** A — Gateway híbrido com cache local.

---

### Questao 257

**Pergunta:** Qual serviço oferece transferência de arquivos via SFTP, FTPS e FTP para o S3?

**Alternativas:**
- A) AWS Transfer Family
- B) AWS DataSync
- C) AWS Snowball
- D) Amazon Lightsail

> **Resposta comentada:** A — Endpoints gerenciados de transferência de arquivos.

---

### Questao 258

**Pergunta:** Qual serviço fornece desktops virtuais gerenciados?

**Alternativas:**
- A) Amazon WorkSpaces
- B) Amazon AppStream 2.0
- C) Amazon Connect
- D) Amazon Lightsail

> **Resposta comentada:** A — VDI gerenciado pela AWS.

---

### Questao 259

**Pergunta:** Qual serviço faz streaming de aplicações individuais para o navegador?

**Alternativas:**
- A) Amazon AppStream 2.0
- B) Amazon WorkSpaces
- C) Amazon CloudFront
- D) AWS Amplify

> **Resposta comentada:** A — Entrega apenas a aplicação, não o desktop completo.

---

### Questao 260

**Pergunta:** Qual serviço ajuda a descobrir e planejar migrações a partir do inventário on-premises?

**Alternativas:**
- A) AWS Application Discovery Service
- B) AWS DMS
- C) AWS Migration Hub Refactor Spaces
- D) AWS Snowball

> **Resposta comentada:** A — Coleta dados de utilização e dependências.

---

### Questao 261

**Pergunta:** Qual serviço centraliza o acompanhamento do progresso de migrações?

**Alternativas:**
- A) AWS Migration Hub
- B) AWS Config
- C) AWS Control Tower
- D) AWS Artifact

> **Resposta comentada:** A — Visão única de todas as migrações.

---

### Questao 262

**Pergunta:** Qual serviço automatiza o rehost de servidores para a AWS (lift-and-shift)?

**Alternativas:**
- A) AWS Application Migration Service (MGN)
- B) AWS DMS
- C) AWS DataSync
- D) AWS Backup

> **Resposta comentada:** A — MGN faz replicação em bloco e cutover automatizado.

---

### Questao 263

**Pergunta:** Qual serviço permite comprar e implantar software de terceiros com faturamento na conta AWS?

**Alternativas:**
- A) AWS Marketplace
- B) AWS Artifact
- C) AWS Service Catalog
- D) AWS Partner Network

> **Resposta comentada:** A — Catálogo de AMIs, SaaS e containers de parceiros.

---

### Questao 264

**Pergunta:** Qual serviço permite que a TI publique um catálogo aprovado de produtos para os usuários internos provisionarem?

**Alternativas:**
- A) AWS Service Catalog
- B) AWS Marketplace
- C) AWS Config
- D) AWS Organizations

> **Resposta comentada:** A — Governança de autoatendimento com templates aprovados.

---


## Domínio 4 — Cobrança, Preços e Suporte (Q265–300)

### Questao 265

**Pergunta:** Qual modelo de precificação do EC2 oferece o maior desconto em troca de compromisso de 1 ou 3 anos?

**Alternativas:**
- A) Reserved Instances / Savings Plans
- B) On-Demand
- C) Spot Instances
- D) Dedicated Hosts

> **Resposta comentada:** A — Até cerca de 72% de desconto com compromisso.

---

### Questao 266

**Pergunta:** Qual modelo de precificação usa capacidade excedente com desconto de até 90%, podendo ser interrompido?

**Alternativas:**
- A) Spot Instances
- B) On-Demand
- C) Reserved Instances
- D) Savings Plans

> **Resposta comentada:** A — Ideal para cargas tolerantes a interrupção.

---

### Questao 267

**Pergunta:** Qual modelo é mais adequado para uma carga de trabalho nova, imprevisível e de curta duração?

**Alternativas:**
- A) On-Demand
- B) Reserved Instances de 3 anos
- C) Dedicated Hosts
- D) Spot com carga crítica

> **Resposta comentada:** A — Flexibilidade sem compromisso.

---

### Questao 268

**Pergunta:** Qual opção oferece servidor físico dedicado, útil para licenças por socket?

**Alternativas:**
- A) Dedicated Hosts
- B) Dedicated Instances
- C) Spot Instances
- D) Savings Plans

> **Resposta comentada:** A — Dá visibilidade de sockets e cores para BYOL.

---

### Questao 269

**Pergunta:** Qual é a diferença entre Savings Plans e Reserved Instances?

**Alternativas:**
- A) Savings Plans comprometem gasto por hora com mais flexibilidade de família/região
- B) São idênticos
- C) RI é serverless
- D) Savings Plans só valem para S3

> **Resposta comentada:** A — Savings Plans são mais flexíveis; RIs são atreladas a atributos específicos.

---

### Questao 270

**Pergunta:** Qual tipo de Savings Plan cobre EC2, Lambda e Fargate?

**Alternativas:**
- A) Compute Savings Plans
- B) EC2 Instance Savings Plans
- C) SageMaker Savings Plans
- D) Reserved Capacity

> **Resposta comentada:** A — Compute SP é o mais flexível.

---

### Questao 271

**Pergunta:** Quais são os três fatores principais de custo na AWS?

**Alternativas:**
- A) Computação, armazenamento e transferência de dados de saída
- B) Usuários, contas e regiões
- C) Suporte, tags e alarmes
- D) Licenças, energia e refrigeração

> **Resposta comentada:** A — O tráfego de entrada geralmente é gratuito.

---

### Questao 272

**Pergunta:** A transferência de dados de entrada (inbound) para a AWS normalmente é:

**Alternativas:**
- A) Gratuita
- B) Cobrada por GB
- C) Cobrada por hora
- D) Cobrada apenas em regiões novas

> **Resposta comentada:** A — O custo relevante é o egress.

---

### Questao 273

**Pergunta:** Qual ferramenta ajuda a estimar o custo de uma arquitetura antes de implantá-la?

**Alternativas:**
- A) AWS Pricing Calculator
- B) AWS Cost Explorer
- C) AWS Budgets
- D) AWS Billing Conductor

> **Resposta comentada:** A — Estimativas de custo baseadas em configuração.

---

### Questao 274

**Pergunta:** Qual ferramenta permite visualizar e analisar histórico de custos e prever gastos futuros?

**Alternativas:**
- A) AWS Cost Explorer
- B) AWS Pricing Calculator
- C) AWS Artifact
- D) AWS Trusted Advisor

> **Resposta comentada:** A — Gráficos, filtros e previsão de até 12 meses.

---

### Questao 275

**Pergunta:** Qual serviço envia alertas quando o gasto ou o uso ultrapassa um limite definido?

**Alternativas:**
- A) AWS Budgets
- B) AWS Cost Explorer
- C) Amazon CloudWatch Logs
- D) AWS Config

> **Resposta comentada:** A — Suporta orçamentos de custo, uso, RI/SP e alertas.

---

### Questao 276

**Pergunta:** Qual relatório oferece o maior nível de detalhe sobre o uso e a cobrança, linha por linha?

**Alternativas:**
- A) AWS Cost and Usage Report (CUR)
- B) Cost Explorer
- C) Budgets Report
- D) Trusted Advisor

> **Resposta comentada:** A — CUR é entregue no S3 e usado em BI.

---

### Questao 277

**Pergunta:** Qual recurso do AWS Organizations combina o uso de várias contas para obter descontos por volume?

**Alternativas:**
- A) Consolidated Billing
- B) Service Control Policies
- C) Account Factory
- D) Tag Policies

> **Resposta comentada:** A — O uso agregado ajuda a atingir faixas de preço melhores.

---

### Questao 278

**Pergunta:** Qual benefício adicional a cobrança consolidada oferece?

**Alternativas:**
- A) Compartilhamento de Reserved Instances e Savings Plans entre contas da organização
- B) Desativação de auditoria
- C) Suporte Enterprise gratuito
- D) Isenção de impostos

> **Resposta comentada:** A — Benefícios de compromisso são compartilhados.

---

### Questao 279

**Pergunta:** Qual recurso ajuda a atribuir custos a departamentos ou projetos?

**Alternativas:**
- A) Cost allocation tags
- B) Security Groups
- C) IAM roles
- D) VPC Flow Logs

> **Resposta comentada:** A — Tags ativadas no console de faturamento aparecem nos relatórios.

---

### Questao 280

**Pergunta:** Qual é a diferença entre AWS-generated tags e user-defined tags?

**Alternativas:**
- A) As primeiras são criadas automaticamente pela AWS (ex.: createdBy); as segundas são definidas pelo cliente
- B) Não há diferença
- C) User-defined não aparecem em relatórios
- D) AWS-generated custam a mais

> **Resposta comentada:** A — Ambas podem ser ativadas para alocação de custos.

---

### Questao 281

**Pergunta:** Qual serviço detecta gastos anômalos usando machine learning?

**Alternativas:**
- A) AWS Cost Anomaly Detection
- B) AWS Budgets
- C) Amazon GuardDuty
- D) AWS Config

> **Resposta comentada:** A — Alerta sobre desvios inesperados de custo.

---

### Questao 282

**Pergunta:** Qual categoria do Trusted Advisor identifica instâncias EC2 subutilizadas?

**Alternativas:**
- A) Otimização de custos
- B) Segurança
- C) Tolerância a falhas
- D) Limites de serviço

> **Resposta comentada:** A — Recomenda redimensionar ou desligar recursos ociosos.

---

### Questao 283

**Pergunta:** Quais checagens do Trusted Advisor estão disponíveis em todos os planos, inclusive Basic?

**Alternativas:**
- A) Um conjunto limitado, incluindo checagens de segurança e de cotas de serviço
- B) Todas as checagens
- C) Nenhuma
- D) Apenas custo

> **Resposta comentada:** A — O conjunto completo requer Business ou superior.

---

### Questao 284

**Pergunta:** Quais são os planos de suporte AWS?

**Alternativas:**
- A) Basic, Developer, Business, Enterprise On-Ramp e Enterprise
- B) Free, Silver, Gold, Platinum
- C) Basic, Pro, Premium
- D) Standard e Advanced

> **Resposta comentada:** A — Cinco níveis.

---

### Questao 285

**Pergunta:** Qual é o plano de suporte incluído gratuitamente em todas as contas?

**Alternativas:**
- A) Basic
- B) Developer
- C) Business
- D) Enterprise

> **Resposta comentada:** A — Inclui documentação, fóruns e suporte a faturamento e conta.

---

### Questao 286

**Pergunta:** A partir de qual plano de suporte o cliente tem acesso a um Technical Account Manager (TAM) designado?

**Alternativas:**
- A) Enterprise On-Ramp (pool) e Enterprise (designado)
- B) Developer
- C) Business
- D) Basic

> **Resposta comentada:** A — TAM designado é exclusivo do Enterprise.

---

### Questao 287

**Pergunta:** Qual plano de suporte é o mínimo para abrir casos técnicos com resposta em menos de 1 hora para sistema de produção inoperante?

**Alternativas:**
- A) Business
- B) Developer
- C) Basic
- D) Nenhum

> **Resposta comentada:** A — Business atende produção inoperante em até 1 hora.

---

### Questao 288

**Pergunta:** Qual plano de suporte é o mínimo que permite abrir casos técnicos?

**Alternativas:**
- A) Developer
- B) Basic
- C) Business
- D) Enterprise

> **Resposta comentada:** A — Developer oferece suporte técnico em horário comercial por e-mail.

---

### Questao 289

**Pergunta:** Qual plano de suporte inclui acesso 24x7 a engenheiros por telefone, chat e e-mail, além do Trusted Advisor completo?

**Alternativas:**
- A) Business
- B) Developer
- C) Basic
- D) Nenhum

> **Resposta comentada:** A — Business é o primeiro nível com suporte 24x7.

---

### Questao 290

**Pergunta:** Qual benefício é exclusivo dos planos Enterprise On-Ramp e Enterprise?

**Alternativas:**
- A) Suporte a gerenciamento de incidentes críticos e revisões arquiteturais aprofundadas
- B) Acesso ao console
- C) Cobrança consolidada
- D) Uso do Cost Explorer

> **Resposta comentada:** A — Inclui Incident Detection and Response e apoio proativo.

---

### Questao 291

**Pergunta:** Qual tempo de resposta o suporte Enterprise garante para um caso crítico de negócio inoperante?

**Alternativas:**
- A) 15 minutos
- B) 1 hora
- C) 4 horas
- D) 12 horas

> **Resposta comentada:** A — Business-critical system down: 15 minutos.

---

### Questao 292

**Pergunta:** Qual recurso do AWS Free Tier oferece uso gratuito perpétuo dentro de limites?

**Alternativas:**
- A) Always Free (ex.: 1 milhão de requisições Lambda/mês)
- B) 12 meses gratuitos
- C) Trials de curta duração
- D) Créditos promocionais

> **Resposta comentada:** A — O Free Tier tem três tipos: 12 meses, trials e always free.

---

### Questao 293

**Pergunta:** Qual serviço permite criar faturamento personalizado para unidades de negócio ou revendedores?

**Alternativas:**
- A) AWS Billing Conductor
- B) AWS Budgets
- C) AWS Cost Explorer
- D) AWS Organizations

> **Resposta comentada:** A — Permite taxas e agrupamentos customizados de cobrança.

---

### Questao 294

**Pergunta:** Um cliente quer reduzir custos de armazenamento de logs antigos raramente acessados. O que recomendar?

**Alternativas:**
- A) Regras de ciclo de vida movendo objetos para Glacier Deep Archive
- B) Aumentar a classe para S3 Standard
- C) Habilitar Transfer Acceleration
- D) Migrar para EBS io2

> **Resposta comentada:** A — Arquivamento reduz drasticamente o custo por GB.

---

### Questao 295

**Pergunta:** Qual ação reduz custos de uma instância EC2 usada apenas em horário comercial?

**Alternativas:**
- A) Desligar ou usar agendamento de start/stop fora do horário
- B) Comprar RI de 3 anos
- C) Adicionar Elastic IP
- D) Habilitar Multi-AZ

> **Resposta comentada:** A — On-demand cobra somente pelo tempo em execução.

---

### Questao 296

**Pergunta:** Qual é a implicação de custo de um Elastic IP não associado a uma instância em execução?

**Alternativas:**
- A) Gera cobrança por hora enquanto ficar ocioso
- B) É sempre gratuito
- C) É cobrado por GB
- D) É cobrado apenas na criação

> **Resposta comentada:** A — A AWS cobra IPs públicos ociosos para incentivar liberação.

---

### Questao 297

**Pergunta:** Onde o cliente acompanha faturas, métodos de pagamento e detalhes de cobrança?

**Alternativas:**
- A) AWS Billing and Cost Management Console
- B) AWS Artifact
- C) AWS Support Center
- D) AWS Marketplace

> **Resposta comentada:** A — Console dedicado a faturamento.

---

### Questao 298

**Pergunta:** Qual serviço fornece cotas de serviço e permite solicitar aumentos de limites?

**Alternativas:**
- A) Service Quotas
- B) AWS Config
- C) AWS Budgets
- D) Trusted Advisor

> **Resposta comentada:** A — Visualização e solicitação centralizada de aumento de cotas.

---

### Questao 299

**Pergunta:** Qual programa reúne consultorias e ISVs certificados para apoiar clientes AWS?

**Alternativas:**
- A) AWS Partner Network (APN)
- B) AWS Marketplace
- C) AWS Activate
- D) AWS Artifact

> **Resposta comentada:** A — Consulting e Technology Partners.

---

### Questao 300

**Pergunta:** Qual programa oferece créditos e suporte para startups na AWS?

**Alternativas:**
- A) AWS Activate
- B) AWS Artifact
- C) AWS Educate
- D) AWS Skill Builder

> **Resposta comentada:** A — Activate concede créditos, treinamento e suporte técnico a startups.

---

### Questao 1

**Pergunta:** Primeira passada: responda 65 questões por vez, cronometrando 90 minutos.

**Alternativas:**
### Questao 2

**Pergunta:** Meta: acertar consistentemente 85%+ antes de agendar a prova real (a nota de corte é 70%).

**Alternativas:**
### Questao 3

**Pergunta:** Erros: anote o *domínio* de cada erro, não só a questão. Se errar muito no Domínio 2, revise o Modelo de Responsabilidade Compartilhada e IAM — é o maior peso da prova.

**Alternativas:**
### Questao 4

**Pergunta:** Palavras-chave que definem a resposta: "menor custo" → Spot/Glacier/rightsizing; "sem gerenciar servidores" → Lambda/Fargate; "auditoria de API" → CloudTrail; "conformidade/relatórios" → Artifact; "ameaças" → GuardDuty; "dados sensíveis" → Macie.

**Alternativas:**
### Questao 5

**Pergunta:** Complemento oficial gratuito: AWS Skill Builder (curso Cloud Practitioner Essentials) e o Exam Guide CLF-C02.

**Alternativas:**

