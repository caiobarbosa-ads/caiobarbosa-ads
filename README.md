# Caio F. Barbosa
### DevOps & Cloud Engineer
Infraestrutura · SRE · Platform Engineering<br>
Goiânia, GO · [caiob.com.br](https://caiob.com.br) · [LinkedIn](https://www.linkedin.com/in/caiofonsecabarbosa)

#### Sobre mim

Sou DevOps & Cloud Engineer e meu foco é **infraestrutura e computação em nuvem**. Cuido de todo o caminho de um sistema até a produção: provisionamento de servidores, redes e firewall, containers, publicação automatizada, domínios e certificados, backup, monitoramento e controle de custos na nuvem.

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
- **Confiabilidade (SRE):** resposta a incidentes, pós-mortem e metas de disponibilidade (SLI e SLO)
- **Platform Engineering:** padronização de servidores e pipelines reutilizáveis para publicar sistemas do mesmo jeito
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

#### Projetos open source

| Projeto | O que é |
|---|---|
| [vps-tui](https://github.com/caiobarbosa-ads/vps-tui) | Painel no terminal para servidores Linux: containers Docker e logs ao vivo por SSH, sem instalar nada nos servidores. |
| [cofre-backups-publico](https://github.com/caiobarbosa-ads/cofre-backups-publico) | Cofre de backups auto-hospedado: recebe os backups dos sistemas, guarda os últimos N de cada um e confere a integridade por sha256, com upload em partes que retoma de onde parou. |
| [hipocampo](https://github.com/caiobarbosa-ads/hipocampo) | Memória de longo prazo compartilhada entre agentes de IA (Claude Code, Codex, Antigravity): servidor MCP, busca híbrida e painel web. |

#### Competências

| Área | Ferramentas e conceitos |
|---|---|
| Cloud | Oracle Cloud (Compute, VCN, Security Lists, Block Volume, IP reservado, Budgets, OCI CLI) · AWS (EC2, S3, IAM, VPC) · Google Cloud (GCP) |
| Edge e hospedagem | Cloudflare (DNS, proxy, SSL) · Vercel |
| Linux | Ubuntu · systemd · cron · journald · apt · permissões · processos · gerenciamento de disco |
| Redes | TCP/IP · DNS · HTTP/HTTPS · TLS · portas · sub-redes · rotas · firewall · proxy reverso (Caddy) |
| Scripts e linguagens | Bash · Python · Rust |
| Versionamento | Git · GitHub |
| Containers | Docker · Docker Compose |
| Orquestração | Kubernetes (k3s): pods, deployments, services, ingress · Helm |
| Infraestrutura como código | Terraform |
| Gerência de configuração | Ansible |
| CI/CD | GitHub Actions |
| Segurança | Autenticação por chave SSH · fail2ban · iptables · MFA · IAM com menor privilégio · segredos fora do repositório |
| Dados | PostgreSQL · Redis · SQL · backup e restauração |
| Backup e continuidade | Backup diário automatizado · verificação sha256 · testes de restauração |
| Observabilidade | Monitoramento de disponibilidade · logs · alertas · Prometheus · Grafana |
| Confiabilidade (SRE) | SLI e SLO · resposta a incidentes · pós-mortem |
| FinOps | Orçamentos e alertas de custo · análise de faturamento na nuvem |
| Desenvolvimento | TypeScript · Node.js · Next.js · React · React Native (Expo) · Prisma |
| IA e automação | Claude Code · Codex · Antigravity · MCP (memória compartilhada entre agentes) |

#### Sistemas e apps em produção

| Projeto | O que é |
|---|---|
| [Núcleo Matriz Office](https://nucleomatriz.com.br) | Plataforma de relacionamento com arquitetos e designers parceiros: cadastro, pontos, vendas, benefícios e resgates, com painel administrativo e automações de e-mail. |
| [Chapada dos Veadeiros Criativa](https://chapada.caiob.com.br) | Guia de cachoeiras, pousadas, restaurantes e eventos da região: site, painel de gestão, API e app para iPhone. [Baixe na App Store](https://apps.apple.com/br/app/id6835622789). |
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

[caiob.com.br](https://caiob.com.br) · [LinkedIn](https://www.linkedin.com/in/caiofonsecabarbosa)
