### Olá, eu sou o Caio

Desenvolvedor full stack júnior em Goiânia. Faço sites, sistemas sob medida e aplicativos para iPhone e Android, e acompanho cada projeto até depois de ele ir ao ar: hospedagem, domínio, backup e monitoramento.

#### Projetos no ar

| Projeto | O que é |
|---|---|
| [Núcleo Matriz Office](https://nucleomatriz.com.br) | Plataforma de relacionamento com arquitetos e designers parceiros: cadastro, pontos, vendas, benefícios e resgates, com painel administrativo e automações de e-mail. |
| [Guia da Chapada dos Veadeiros](https://chapada.caiob.com.br) | Guia de cachoeiras, pousadas, restaurantes e eventos da região. Site, painel de gestão, API e app. [Baixe na App Store](https://apps.apple.com/br/app/id6835622789). |
| [IQR](https://www.iqr.com.br) | Site institucional com painel privado: drive corporativo, blog, currículos, canal de denúncias e gestão de usuários. |
| [AM Car Suspensão](https://www.amcarsuspensao.com.br) | Site da oficina, com página de contato rápido. |
| [Max Conversões](https://www.maxconversoes.com.br) | Site institucional de uma agência de Google Meu Negócio. |

Também desenvolvi sistemas internos, que não são públicos: atendimento por WhatsApp com CRM, agenda e disparos para um colégio; uma plataforma de aulas on-line; um emissor de propostas comerciais com catálogo de indústrias e PDF; e bases de conhecimento com IA para atendimento.

#### Infraestrutura e DevOps

Cuido da infraestrutura dos sistemas que desenvolvo, sem depender de plataforma gerenciada:

- **Servidores próprios na Oracle Cloud** (ARM, Ubuntu), rodando as aplicações, os bancos PostgreSQL, Redis, filas e um servidor de vídeo ao vivo.
- **Docker Compose** em cada sistema, com **Caddy** na frente cuidando do HTTPS automático e do roteamento por domínio.
- **Domínios e DNS na Cloudflare**, com proxy e certificados.
- **Backups diários automáticos** enviados para um cofre próprio, com verificação de integridade por sha256 ([código aberto](https://github.com/caiobarbosa-ads/cofre-backups-publico)).
- **CI no GitHub Actions**: testes, checagem de migrations antes do deploy e build do app iOS direto para o TestFlight.
- **Monitoramento** de disponibilidade com alerta quando algum sistema sai do ar.
- Sites estáticos e institucionais publicados na **Vercel**.

#### Com o que trabalho

TypeScript · React · Next.js · Node.js · React Native (Expo) · PostgreSQL · Prisma · Redis · Supabase · Tailwind CSS · Docker · Caddy · Linux · Oracle Cloud · Cloudflare · Vercel · GitHub Actions

#### Contato

[caiob.com.br](https://caiob.com.br)
