# GB Gestão

**SaaS multiempresa em nuvem** que reúne, num só sistema, a gestão de negócios de áreas diferentes: restaurantes e bares, representação comercial, cartórios de notas e escritórios de legalização de empresas.

Projeto próprio, desenvolvido do zero e **em produção** em [gb.gbgestao.com](https://gb.gbgestao.com), com clientes reais usando no dia a dia.

> As imagens e exemplos deste repositório usam dados fictícios. O código-fonte fica em repositório privado e pode ser apresentado em entrevista técnica.

---

## Visão geral

Cada empresa cadastrada escolhe um **segmento**, e o sistema mostra só os módulos daquele negócio. Login, permissões, auditoria, backup e separação de dados são compartilhados por todos os módulos.

| Módulo | Para quem | Status |
|---|---|---|
| **GB Gestão (operação)** | Restaurantes, pizzarias, bares e padarias | Em produção |
| **GB Representação** | Representantes comerciais | Em produção |
| **GB Notas** | Tabelionatos de notas | Em produção (piloto em cartório) |
| **GB Legaliza** | Escritórios de abertura, alteração e baixa de empresas | Em produção (piloto com cliente) |

---

## Módulos

### GB Gestão: operação de restaurantes e bares
- **PDV:** registra pedidos, recebe pagamentos e baixa o estoque automaticamente.
- **Pedidos e cozinha:** do atendimento ao fechamento da conta. A tela da cozinha separa cozinha, forno e bar, com tempo, prioridade e observações.
- **Cardápio digital:** página pública por restaurante, onde o cliente monta o pedido; o preço vem sempre do cadastro e o pedido entra para aprovação.
- **Caixa:** abertura, movimentações, vendas e conferência do fechamento.
- **Financeiro:** contas a pagar e a receber, vencimentos e resultado.
- **Conciliação bancária:** importa o extrato (OFX/CSV), classifica por regras, fecha o mês e gera arquivos para a contabilidade.
- **Compras:** comparação de cotações por preço, prazo e pagamento.
- **Produtos, estoque e fichas técnicas:** custo real, rendimento, margem por item, perdas, ajustes e inventário com histórico por usuário.
- **Clientes:** histórico de compras e programa de fidelidade.
- **Relatórios:** receita líquida, consumo de estoque, perdas e margem.

### GB Representação
- Vendas por empresa representada, com parcelas e comissões.
- Importação de vendas por **planilha CSV** e por **XML de NF-e**.

### GB Notas: tabelionato de notas
- Atendimentos por protocolo, com partes, imóveis, documentos, pendências, orçamento e histórico.
- Análises por tipo de ato: compra e venda, doação, inventário, divórcio, união estável, procuração, análise fiscal e de registro.
- Gerador de minutas a partir de modelos (.docx), e fluxo de conferência: aguardando conferência, aprovado ou apontamentos, com quadro de reentrada.
- Pacote de pré-conferência para o conferente: minuta, fichas, qualificação, cálculos, checklist e pendências.
- Painel de gestão da equipe, plantões e emolumentos.
- **Conector com IA (Claude) via MCP**, protegido por **OAuth 2.1 com PKCE**.

### GB Legaliza: escritórios de legalização de empresas
- **Quadro Kanban** com arrastar e soltar, das etapas Entrada, Documentação, Viabilidade/Prefeitura e Junta Comercial até Órgãos e Concluído, com filtro por serviço e por responsável.
- **Modelos de processo** (abertura LTDA, SLU, MEI, alterações e baixa), com checklist copiado para cada processo.
- **Preenchimento pelo CNPJ:** razão social e endereço vêm da Receita (BrasilAPI, com CNPJ.ws de reserva) e o dígito do CNPJ é conferido antes.
- Cadastro de **escritórios contábeis** com **tabela de preços por escritório e por serviço**, ou modo "escritório único".
- **Portal do escritório:** link privado onde o contador acompanha os próprios processos, sem login.
- **Financeiro integrado:** o valor a receber nasce junto com o processo, com despesas, taxas reembolsáveis e fechamento do mês por escritório.
- **Importação de planilha com prévia:** modelo para baixar, conferência linha a linha antes de gravar e botão para desfazer a importação inteira.
- **Exportação para Excel** (.xlsx) dos processos.
- **Relatórios** de processos parados e prazos, e **avisos no sino** de prazo vencendo e processo parado.
- Motivo de parada, comentários, histórico e **biblioteca de modelos de documentos** com preenchimento automático.
- Funciona no celular (abas roláveis, tabela com rolagem lateral).

### Recursos comuns a todos os módulos
- Multiempresa: um usuário pode ter acesso a várias empresas e troca entre elas pelo menu.
- Usuários com **perfis e permissões individuais** por empresa; exclusões só para o gestor.
- **Login em dois fatores** com aplicativo autenticador (Google Authenticator, Authy), QR code e códigos de recuperação.
- Painel do administrador geral: empresas, segmentos, logo e gestão de contas.
- **Auditoria** das ações importantes.
- **Backup e restauração** dos dados da empresa em JSON.
- Notificações, aviso de conexão e funcionamento como app instalável (PWA).
- Cobrança de assinaturas pelo **Asaas**, com histórico de pagamentos.
- Endpoint `/api/health` para monitorar disponibilidade, sem expor dados.

---

## Ferramentas e tecnologias

| Camada | Tecnologias |
|---|---|
| **Linguagem** | TypeScript, SQL |
| **Front-end** | React 19, vinext (Next.js 16 sobre Vite 8), React Server Components e Server Actions |
| **Interface** | Tailwind CSS 4, shadcn/ui, Radix UI, lucide-react, Recharts (gráficos), Sonner (avisos) |
| **Formulários e validação** | React Hook Form, Zod |
| **Back-end e hospedagem** | Cloudflare Workers, com Smart Placement para rodar perto do banco |
| **Banco de dados** | Cloudflare D1 (SQLite), Drizzle ORM e migrações versionadas |
| **Arquivos** | Leitura e geração de .xlsx e .docx com fflate; armazenamento de arquivos no Cloudflare R2 |
| **Integrações** | Asaas (cobrança), BrasilAPI e CNPJ.ws (CNPJ), MCP com OAuth 2.1 e PKCE (conector do Claude), CSV e XML de NF-e |
| **Testes e CI** | Mais de 500 verificações automáticas: ponta a ponta com Miniflare (D1 em memória), unitários com o test runner do Node e navegador com Playwright, rodando no **GitHub Actions** a cada envio de código |
| **Ferramentas** | Git e GitHub, pnpm, Wrangler CLI, ESLint, PowerShell (script de publicação), Claude (IA) como apoio no desenvolvimento |

---

## Segurança

Segurança da informação foi tratada como requisito desde o início. O sistema guarda dados pessoais protegidos pela LGPD (CPF, endereços e documentos de clientes de cartório).

| O que o sistema faz | Tema de segurança |
|---|---|
| Senhas guardadas só como hash PBKDF2-SHA256 com sal (100 mil iterações) | Armazenamento seguro de credenciais |
| Limite de tentativas de login em três níveis: por IP, por e-mail+IP e por e-mail | Proteção contra força bruta e *password spraying* |
| Login em dois fatores (TOTP, RFC 6238) com anti-reuso do código, limite de 5 tentativas e códigos de recuperação guardados só como hash | Autenticação forte (MFA) |
| Token de sessão guardado só como hash SHA-256; cookie `HttpOnly`, `Secure`, `SameSite=Lax` | Gestão de sessão |
| Toda consulta filtrada pela empresa do usuário, com testes de ataque em todas as 44 rotas do GB Notas e nas ações do restaurante | Controle de acesso / IDOR (OWASP A01) |
| Perfis e permissões por usuário e por empresa | RBAC |
| Origem conferida em todo envio para a API (`proxy.ts`), além da checagem das Server Actions | Proteção contra CSRF |
| `frame-ancestors`, `X-Frame-Options`, HSTS, `nosniff`, `Referrer-Policy`, `Permissions-Policy` | Cabeçalhos de segurança / clickjacking |
| Limite de tamanho aberto de zip (.xlsx/.docx) e leitores de XML em tempo linear | Negação de serviço (zip bomb, ReDoS) |
| Envio de documento conferido pela assinatura do conteúdo, não pelo tipo informado; download só da empresa dona, com `attachment`, `nosniff` e CSP `sandbox` | Upload e download seguros |
| Consulta de CNPJ limitada a 60 por hora por usuário | Abuso de recurso |
| Mensagens de erro fora do endereço (cookie HttpOnly) | Injeção de conteúdo / phishing |
| Códigos do portal e do conector OAuth guardados só como hash | Segredos em repouso |
| Trilha de auditoria; senhas e chaves fora do repositório; Termos e Política de Privacidade | Rastreabilidade, segredos, LGPD |
| Monitor de hora em hora do site, do banco e dos cabeçalhos de segurança, com alerta por e-mail | Monitoramento |

### Revisões feitas como atacante

Em cada módulo, revisei o sistema do ponto de vista de quem quer atacar: reproduzi cada falha antes de corrigir e deixei um teste automático que impede a volta dela. Alguns exemplos reais:

| Falha encontrada | Correção |
|---|---|
| Errar a senha de um cliente 5 vezes trancava a conta dele, e uma senha comum podia ser testada em muitos e-mails | Limite em três níveis calculado no banco (5 por e-mail+IP, 20 por IP, 50 por e-mail) |
| Usuário de um restaurante conseguia marcar como pronto ou cancelar itens da cozinha de outro restaurante | Itens só mudam se o pedido for da empresa da pessoa (teste: antes 4 de 8 falhavam) |
| Um .xlsx de 300 KB abria 950 MB na memória; um .docx de 400 KB usava 440 MB | Tamanho aberto conferido antes de descompactar |
| XML malformado travava a leitura por mais de 1 minuto (expressões regulares com tempo quadrático) | Leitores reescritos em uma passada só: de minutos para milissegundos |
| O sistema podia ser aberto dentro de outro site (clickjacking) | Cabeçalhos de segurança em todas as respostas |
| Uma função interna ficava exposta como endpoint e revelava o perfil de pessoas de outras empresas | Movida para módulo só do servidor |

---

## Decisões de projeto

- **Um sistema, vários segmentos:** os módulos compartilham login, permissões e auditoria, e cada empresa vê só o que é do seu negócio.
- **Desempenho com o banco longe do Brasil:** consultas em paralelo, Smart Placement, atualização otimista e pré-carregamento das abas. A troca de aba caiu de cerca de 1,4 s para 0,07 s.
- **Custo baixo:** a infraestrutura serverless da Cloudflare permite começar com custo quase zero.
- **Mudanças em produção só com confirmação**, sempre com testes antes de publicar.

---

## Próximos passos

- Ativar os **anexos nos processos do GB Legaliza** (contrato, RG, comprovante): já implementados e testados, aguardando a ativação do armazenamento R2.
- Verificação contra robôs (Cloudflare Turnstile) depois de algumas senhas erradas.
- Cifrar a chave do autenticador com um segredo do Worker.
- Monitoramento de erros da aplicação (além da disponibilidade).

---

## Autor

**Guilherme Henrique Barreto Oliveira**: escrevente de tabelionato de notas há mais de 10 anos, estudante de Engenharia de Software e em transição para Segurança da Informação.

[LinkedIn](https://www.linkedin.com/in/guilherme-barreto-oliveira) · [GitHub](https://github.com/Gbo-barreto)
