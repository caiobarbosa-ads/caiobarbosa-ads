# Caio Barbosa
### DevOps Júnior · Cloud · Infraestrutura · Automação
Goiânia, GO · [caiob.com.br](https://caiob.com.br)

#### Sobre mim

Sou DevOps júnior e meu foco é **infraestrutura e computação em nuvem**. Cuido de todo o caminho de um sistema até a produção: provisionamento de servidores, redes e firewall, containers, publicação automatizada, domínios e certificados, backup, monitoramento e controle de custos na nuvem.

Hoje opero a infraestrutura de sistemas reais de clientes, em produção, na **Oracle Cloud (OCI)**, e sigo me especializando em **AWS**, orquestração com **Kubernetes** e infraestrutura como código com **Terraform**.

Também trabalho com **desenvolvimento web e mobile**, o que me ajuda a entender as aplicações que opero, do código ao servidor, e a conversar bem com quem desenvolve.

No dia a dia uso **agentes de IA** (Claude Code, Codex e Antigravity) para desenvolver, automatizar tarefas de infraestrutura e investigar incidentes. Também mantenho um servidor de memória compartilhada entre esses agentes (MCP), hospedado na minha própria infraestrutura, para que eles continuem o trabalho entre sessões com o mesmo contexto.

#### Áreas de atuação

- **Cloud e infraestrutura:** provisionamento e administração de servidores Linux na nuvem
- **Containers:** empacotamento e execução de aplicações com Docker
- **CI/CD:** pipelines de teste, build e deploy automatizados
- **Redes e segurança:** VCN, sub-redes, firewall, DNS, TLS, proxy reverso e hardening de servidores
- **Backup e continuidade:** backups automáticos, verificação de integridade e testes de restauração
- **Observabilidade:** monitoramento de disponibilidade, logs e alertas
- **FinOps:** acompanhamento de custos e alertas de orçamento na nuvem
- **Automação com IA:** agentes de IA aplicados a desenvolvimento e operação

#### Em produção hoje

- **Servidores na Oracle Cloud** (Ubuntu, ARM e x86), cada um com rede, firewall e IP próprios, gerenciados pelo console e pela OCI CLI
- **Aplicações em containers** com Docker Compose, mais bancos PostgreSQL, Redis, filas e um servidor de vídeo em tempo real
- **Proxy reverso com Caddy**, com HTTPS automático e roteamento por domínio
- **DNS e proxy na Cloudflare** para os domínios dos clientes
- **Backup diário automático** de todos os sistemas num cofre próprio, com verificação de integridade por sha256 ([código aberto](https://github.com/caiobarbosa-ads/cofre-backups-publico))
- **CI/CD com GitHub Actions**: testes, checagem de migrations antes do deploy e build de app iOS publicado na App Store
- **Monitoramento** de disponibilidade, com alerta quando algum sistema sai do ar
- **Manutenção contínua**: atualizações de sistema, padronização entre servidores, rotação de logs, proteção contra força bruta e orçamento com alertas de custo

#### Competências

| Área | Ferramentas e conceitos | Nível |
|---|---|---|
| Cloud | Oracle Cloud (Compute, VCN, Security Lists, Block Volume, IP reservado, Budgets, OCI CLI) | Produção |
| Cloud | AWS (EC2, S3, IAM, VPC) | Estudando |
| Edge e hospedagem | Cloudflare (DNS, proxy, SSL) · Vercel | Produção |
| Sistema operacional | Linux Ubuntu · systemd · cron · journald · apt | Produção |
| Scripts | Bash · Python | Produção |
| Containers | Docker · Docker Compose | Produção |
| Orquestração | Kubernetes (k3s) | Laboratório |
| Infraestrutura como código | Terraform | Laboratório |
| Gerência de configuração | Ansible | Estudando |
| CI/CD | GitHub Actions · Git · GitHub | Produção |
| Redes | DNS · TLS/HTTPS · proxy reverso (Caddy) · sub-redes · rotas · firewall | Produção |
| Segurança | Hardening de SSH · fail2ban · iptables · MFA · autenticação por chave · segredos fora do repositório | Produção |
| Dados | PostgreSQL · Redis (operação, backup e restauração) | Produção |
| Backup e continuidade | Backup diário automatizado · verificação sha256 · testes de restauração | Produção |
| Observabilidade | Monitoramento de disponibilidade · alertas · análise de logs | Produção |
| Observabilidade | Prometheus · Grafana | Laboratório |
| FinOps | Orçamentos e alertas de custo · análise de faturamento na nuvem | Produção |
| Desenvolvimento | TypeScript · Node.js · Next.js · React · React Native (Expo) · Prisma | Projetos |
| IA e automação | Claude Code · Codex · Antigravity · MCP (memória compartilhada entre agentes) | Dia a dia |

> **Produção:** em uso em sistemas de clientes. **Laboratório:** praticado no meu ambiente de estudos na nuvem. **Estudando:** em formação.

#### Sistemas e apps em produção

| Projeto | O que é |
|---|---|
| [Núcleo Matriz Office](https://nucleomatriz.com.br) | Plataforma de relacionamento com arquitetos e designers parceiros: cadastro, pontos, vendas, benefícios e resgates, com painel administrativo e automações de e-mail. |
| [Guia da Chapada dos Veadeiros](https://chapada.caiob.com.br) | Guia de cachoeiras, pousadas, restaurantes e eventos da região: site, painel de gestão, API e app para iPhone. [Baixe na App Store](https://apps.apple.com/br/app/id6835622789). |
| [IQR](https://www.iqr.com.br) | Site institucional com sistema privado: drive corporativo, blog, currículos, canal de denúncias e gestão de usuários. |

Também opero sistemas internos de clientes, que não são públicos: atendimento por WhatsApp com CRM, agenda e disparos; plataforma de aulas on-line com vídeo ao vivo; emissor de propostas comerciais com geração de PDF; e bases de conhecimento com IA para atendimento.

#### Sites

| Site | O que é |
|---|---|
| [AM Car Suspensão](https://www.amcarsuspensao.com.br) | Site da oficina, com página de contato rápido. |
| [Max Conversões](https://www.maxconversoes.com.br) | Site institucional de uma agência de Google Meu Negócio. |

#### Laboratório

Mantenho um servidor próprio na Oracle Cloud dedicado a estudo, onde pratico Kubernetes, Terraform, pipelines de CI/CD e monitoramento antes de levar para produção.

#### Contato

[caiob.com.br](https://caiob.com.br)
