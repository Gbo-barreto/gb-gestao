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
- **Cardápio digital:** página pública por empresa, onde o cliente monta o pedido, com limite de pedidos em aberto.
- **Caixa:** abertura, movimentações, vendas e conferência do fechamento.
- **Financeiro:** contas a pagar e a receber, vencimentos e resultado.
- **Conciliação bancária:** importa o extrato, classifica por regras, fecha o mês e gera arquivos para a contabilidade.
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
- Gerador de minutas a partir de modelos, e fluxo de conferência: aguardando conferência, aprovado ou apontamentos, com quadro de reentrada.
- Pacote de pré-conferência para o conferente: minuta, fichas, qualificação, cálculos, checklist e pendências.
- Painel de gestão da equipe, plantões e emolumentos.
- **Conector com IA (Claude) via MCP**, protegido por **OAuth 2.1 com PKCE**. Ferramentas para localizar atendimentos, entregar o pacote de pré-conferência, consultar apontamentos e cálculos, registrar emolumentos e plantões e atualizar o andamento.

### GB Legaliza: escritórios de legalização de empresas
- **Quadro Kanban** com arrastar e soltar, das etapas Entrada, Documentação, Viabilidade/Prefeitura e Junta Comercial até Órgãos e Concluído.
- **Modelos de processo** (abertura LTDA, SLU, MEI, alterações e baixa), com checklist copiado para cada processo.
- Cadastro de **escritórios contábeis** com **tabela de preços por escritório e por serviço**.
- **Financeiro integrado:** o valor a receber nasce junto com o processo, e há despesas, taxas reembolsáveis e fechamento do mês por escritório.
- Motivo de parada, comentários e histórico por processo.
- **Biblioteca de modelos de documentos** (contratos, alterações, procurações), com preenchimento automático pelos dados do processo.
- **Logo da empresa cliente** no topo do módulo.

### Recursos comuns a todos os módulos
- Multiempresa: um usuário pode ter acesso a várias empresas e troca entre elas pelo menu.
- Usuários com **perfis e permissões individuais** por empresa.
- Painel do administrador geral: empresas, segmentos, logo e gestão de contas (redefinir senha, inativar e excluir conta sem histórico).
- **Auditoria** das ações importantes.
- **Backup e restauração** dos dados da empresa em JSON.
- Notificações, aviso de conexão e funcionamento como app instalável (PWA).
- Cobrança de assinaturas pelo **Asaas** (em sandbox).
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
| **Integrações** | Asaas (cobrança), MCP com OAuth 2.1 e PKCE (conector do Claude), importação de CSV e XML de NF-e |
| **Testes** | Testes de ponta a ponta com Miniflare (D1 em memória), testes unitários com o test runner do Node e testes de navegador com Playwright |
| **Ferramentas** | Git e GitHub, pnpm, Wrangler CLI, ESLint, PowerShell (script de publicação), Claude (IA) como apoio no desenvolvimento |

---

## Segurança

Segurança da informação foi tratada como requisito desde o início. O sistema guarda dados pessoais protegidos pela LGPD (CPF, endereços e documentos de clientes de cartório).

| O que o sistema faz | Tema de segurança |
|---|---|
| Senhas guardadas só como hash PBKDF2-SHA256 com sal (100 mil iterações) | Armazenamento seguro de credenciais |
| Limite de tentativas de login em três níveis: por IP, por e-mail+IP e por e-mail (bloqueio de 15 minutos) | Proteção contra força bruta e *password spraying* |
| O token de sessão fica no banco só como hash SHA-256; o usuário é desconectado ao inativar a conta ou trocar a senha | Gestão de sessão |
| Toda consulta é filtrada pela empresa do usuário, com testes que tentam acessar dados de outra empresa pelo endereço e pelos formulários | Controle de acesso / IDOR (OWASP A01) |
| Perfis e permissões por usuário e por empresa | RBAC |
| Trilha de auditoria de quem fez o quê | Registro e rastreabilidade |
| Validação de todos os dados recebidos (CNPJ, valores, datas, senhas, imagens) | Validação de entrada |
| Verificação de origem nos envios de formulário | Proteção contra CSRF |
| Endpoint antigo do conector sem autenticação desativado e substituído por OAuth 2.1 com PKCE | Correção de vulnerabilidade |
| Senhas e chaves fora do repositório | Gestão de segredos |
| Termos de Uso e Política de Privacidade | LGPD |

### Caso real: falhas encontradas e corrigidas no próprio login

Revisando o sistema como atacante, encontrei duas falhas no limite de tentativas de login, que antes era só por e-mail:

1. **Trancar a conta de outra pessoa:** bastava errar a senha de um cliente 5 vezes para que ele ficasse 15 minutos sem conseguir entrar, de qualquer lugar.
2. **Password spraying:** testar uma senha comum em muitos e-mails diferentes não era barrado, porque o limite contava cada e-mail separadamente.

**Correção:** o limite passou a ter três níveis, calculados no próprio banco para valer mesmo com tentativas simultâneas:

| Nível | Limite | O que barra |
|---|---|---|
| E-mail + IP | 5 erros | Força bruta numa conta, sem trancar o dono, que entra de outro lugar |
| IP | 20 erros | Uma senha testada em vários e-mails a partir do mesmo IP |
| E-mail (qualquer IP) | 50 erros | Ataque espalhado por muitos IPs contra a mesma conta |

Acertar a senha zera os erros do e-mail, mas não os do IP, para que um atacante com conta própria não consiga "limpar" o IP entrando nela. O IP vem da Cloudflare e não pode ser falsificado pelo visitante. Um teste automatizado simula cada ataque: força bruta, tentativa de trancar a conta alheia, *password spraying*, ataque espalhado e expiração do bloqueio.

---

## Decisões de projeto

- **Um sistema, vários segmentos:** os módulos compartilham login, permissões e auditoria, e cada empresa vê só o que é do seu negócio.
- **Desempenho com o banco longe do Brasil:** o D1 não tem servidor na América do Sul. Para compensar, as consultas rodam em paralelo, o Smart Placement leva o processamento para perto do banco, a tela responde na hora com atualização otimista e cada aba é pré-carregada quando o mouse passa por cima. A troca de aba caiu de cerca de 1,4 s para 0,07 s.
- **Custo baixo:** a infraestrutura serverless da Cloudflare permite começar com custo quase zero.
- **Mudanças em produção só com confirmação**, sempre com testes antes de publicar.

---

## Próximos passos

- Portal do cliente no GB Legaliza, onde o cliente acompanha o andamento por link.
- Anexos de documentos (Cloudflare R2).
- Verificação contra robôs (Cloudflare Turnstile) depois de algumas senhas erradas.
- Autenticação em dois fatores (MFA).
- CI com testes automáticos a cada envio.
- Monitoramento com alertas.

---

## Autor

**Guilherme Henrique Barreto Oliveira**: escrevente de tabelionato de notas há mais de 10 anos, estudante de Engenharia de Software e em transição para Segurança da Informação.

[LinkedIn](https://www.linkedin.com/in/guilherme-barreto-oliveira) · [GitHub](https://github.com/Gbo-barreto)
