# 📝 Changelog

Todas as mudanças relevantes do **JobCopilot** são documentadas neste arquivo seguindo o padrão [Keep a Changelog](https://keepachangelog.com/) e [Versionamento Semântico](https://semver.org/).

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

### [2.0.2] — 2026-12-07

#### Adicionado
- **Barra Superior de Sessão e Licença (`#top-license-bar`):** exibe no topo fixo da extensão o **nome do usuário logado**, o selo de **dias restantes da licença** (ou `VIP`, mudando para alerta laranja nos últimos 3 dias) e o botão direto **Sair** (com confirmação segura preservando currículo e PDFs locais).

### [2.0.1] — 2026-12-07

#### Corrigido & Configurado
- **Painel Web do Servidor de Licenças (`license-server/worker.js`):** corrigido erro de escape de aspas nos botões inline da tabela substituindo por delegação de eventos (`data-*`), adicionado fallback visual de erro no carregamento e teste unitário de compilação do `<script>` (`59` verificações).
- **Schema D1 (`license-server/schema.sql`):** removidos comentários `--` de topo para compatibilidade direta com colagem em linha única no Console D1 da Cloudflare.
- **Extensão conectada ao Servidor Oficial:** `DEFAULT_LICENSE_SERVER_URL` configurado para o Worker oficial de licenciamento (`JC2`).

### [2.0.0] — 2026-12-07 (Servidor Central de Licenças Cloudflare Workers + D1 & Modo Híbrido JC2)

#### Adicionado
- **☁️ Servidor Central de Licenças (`license-server/` — Cloudflare Workers + D1):**
  - Arquitetura **serverless** gratuita na faixa inicial (até 100 mil validações/dia no plano Free da Cloudflare), sem precisar manter PC ligado nem instalar Node.js (`license-server/DEPLOY_CLOUDFLARE.md`).
  - **Banco SQL D1 (`schema.sql`):** tabelas `issuers`, `licenses` e `activations` armazenando apenas metadados de licença e IDs anônimos de dispositivo (zero currículo/PDF/vaga).
  - **Controle de Perfis (RBAC):** **Super Admin** vê em tempo real todas as chaves emitidas por toda a equipe, cria/desativa contas de **Consultoras de Carreira** em 1 clique (revogando a sessão ativa na hora), emite VIP, revoga/reativa/estende prazos (`+30d`), desvincula PCs (`Soltar PCs`) e exporta CSV; **Consultora** gera e gerencia apenas os próprios clientes.
  - **Painel Web Embutido (`GET /`):** funciona no PC e no celular, com configuração inicial protegida (`BOOTSTRAP_SECRET`), senhas com hash `PBKDF2-HMAC-SHA256` e comparação em tempo constante (`timingSafeEqual`).
- **🔌 Licenciamento Híbrido na Extensão (`extension/core/cloud-license.js`):**
  - Suporte simultâneo a **chaves online (`JC2-XXXX-XXXX-XXXX-XXXX`)** — com revogação instantânea, limite configurável de dispositivos (ex.: 1 ou 2 PCs) e **tolerância offline de 24h** — e às **chaves offline assinadas (`JC1-...`)**.
  - Enforced também no `service-worker.js` e configurável no Painel Admin da extensão (com atalho direto para abrir o Painel Web Central).
- **🧪 Suíte de Testes (`58` verificações):** 3 novos testes ponta a ponta (`tests/unit/cloud-license.test.js`) executando o Worker real contra mock em memória de D1 (Bootstrap, RBAC Super Admin vs. Consultora, limite de PCs, revogação instantânea, desativação de sessão da consultora, CSV e tolerância offline de 24h).

### [1.3.0] — 2026-12-07 (Aba Ajuda com IA, Guia Passo a Passo & Auditoria de Emissor)

#### Adicionado
- **❓ Nova Aba `Ajuda` (Guia Interativo + FAQ Offline + Assistente de Ajuda com IA):**
  - **Passo a Passo em 4 Etapas:** guia visual de onboarding (*Estruturar currículo no Banco JSON* → *Salvar PDF no Cofre* → *Configurar IA ou Offline* → *Preencher vagas, redigir e corrigir*) com botões de atalho direto para abrir cada aba.
  - **Assistente de Ajuda com IA (e Fallback Offline):** o usuário pode fazer perguntas livres sobre como usar ou configurar o JobCopilot e recebe respostas diretas usando a IA configurada (`RUN_HELP_ASSISTANT`) — inclusive com botão de atalho para a aba recomendada — ou resposta instantânea via busca local no FAQ quando estiver sem API Key.
  - **FAQ Expansível 100% Offline:** 10 perguntas frequentes cobrindo chave gratuita do Google Gemini, importação automática de currículo, significado das cores, trava anti-envio (`DANGEROUS_SUBMIT`), Redator IA, Corretor Visual, estágio/trainee/conselhos, privacidade/backup, tema/zoom e renovação de licença.
- **👥 Auditoria de Emissor e Consolidação de Chaves no Painel Admin:**
  - Campo **`Emitido por`** (`iss`) assinado criptograficamente dentro da própria chave `JC1-...` (impossível de adulterar) e exibido no status da licença e no histórico de emissões.
  - **Filtro por Emissor/Destinatário**, **Exportação CSV** (UTF-8 com BOM para abrir direto no Excel/Planilhas), **Exportação JSON** e **Mesclagem de JSON (`Mesclar JSON`)** para consolidar chaves emitidas pelo administrador principal e por consultores de carreira parceiros sem duplicatas.
- **🧪 Suíte de Testes (`55` verificações):** 6 novos testes unitários cobrindo Guia/FAQ Offline (`tests/unit/help-kb.test.js`), assinatura de `iss` e consolidação/CSV de chaves (`tests/unit/license.test.js`).

### [1.2.0] — 2026-12-07 (Produto Comercial Universal)

#### Adicionado & Melhorado
- **🌍 Perfil Universal para Qualquer Profissão e Momento de Carreira:**
  - Removido o campo específico `Anos Exp. Ágil` e todos os exemplos/chips presos a PMO/TI, tornando a extensão 100% comercializável para qualquer área (Engenharia, Saúde, Direito, Finanças, Marketing, Vendas, RH, Administrativo, Logística, Indústria, Educação, TI).
  - **Estágio, Jovem Aprendiz & Trainee:** adicionados **Nível de Carreira**, **Tipo de Vaga/Contrato** (`Estágio`, `Trainee`, `Jovem Aprendiz`, `CLT`, `PJ`, `Freelancer`), **Turno Disponível**, **Bolsa-Auxílio**, **Status da Formação** (`Concluído`, `Cursando`, `Trancado`), **Semestre Atual**, **Previsão de Conclusão** e **Turno das Aulas**.
  - **Formação Acadêmica Completa:** suporte a *Ensino Médio*, *Curso Técnico*, *Tecnólogo*, *Bacharelado*, *Licenciatura*, *Pós/Especialização*, *MBA*, *Mestrado* e *Doutorado*.
  - **Experiências Inclusivas (1º emprego e transição):** suporte a *Emprego*, *Estágio*, *Trainee*, *Jovem Aprendiz*, *Projeto Acadêmico / Iniciação Científica / Empresa Jr.*, *Voluntariado* e *Freelancer*.
  - **Certificações, Licenças & Conselhos Profissionais:** suporte a **OAB, CREA, CRM, COREN, CRC, CRP, CRA**, **Normas Regulamentadoras (NR-10, NR-35, CIPA)**, certificações financeiras (**CPA-10/20, CEA**), técnicas e idiomas + **CNH**, **PCD** e **Idiomas editáveis** direto na interface.
  - **✨ Estruturador Automático de Currículo com IA (`Banco → JSON / IA`):** novos usuários colam o texto do próprio currículo (PDF/Word/LinkedIn) e a IA preenche e categoriza automaticamente todo o banco JSON em 1 clique.
  - **Redator IA & Curadoria adaptativos:** chips universais e prompts que ajustam o tom automaticamente ao nível real do candidato (do estagiário ao executivo).

### [1.1.0] — 2026-12-07

#### Adicionado
- **🔐 Controle de Acesso por Chave Temporária (`ECDSA P-256`) & Painel Admin (Senha Mestre):**
  - **Tela de Bloqueio (`Gatekeeper`):** a extensão só desbloqueia ao inserir uma chave de acesso assinada (`JC1-...`) dentro da validade, com enforcement também no `service-worker.js` para bloquear chamadas de IA sem licença ativa.
  - **Criptografia Assimétrica 100% Offline (Web Crypto nativa):** chaves assinadas com `ECDSA P-256 / SHA-256`; apenas a chave pública (verificação) e o cofre cifrado da chave privada (`AES-256-GCM` + `PBKDF2-HMAC-SHA256`, 310.000 iterações) ficam na extensão — impossível forjar chaves sem a Senha Mestre.
  - **Proteção Anti-Retrocesso de Relógio (*Clock Rollback Guard*):** impede burlar a expiração atrasando o relógio do sistema.
  - **Painel Admin dentro da própria Extensão:** desbloqueado em memória RAM via **Senha Mestre**, permite emitir chaves de **7, 15, 30, 90, 365 dias, Vitalício (VIP) ou prazo livre em dias**, copiar chave ou mensagem pronta para WhatsApp/E-mail, ativar acesso vitalício local e consultar histórico das chaves emitidas.
  - **Script Local Seguro (`scripts/set-master-password.ps1`):** gera um par ECDSA P-256 exclusivo com entrada mascarada (`AsSecureString`) e guardrail no `scripts/package-cws.ps1` bloqueando publicação na loja com chave temporária de teste.
  - **Suíte de Testes (`47` verificações):** 7 novos testes unitários de criptografia, expiração, adulteração e rollback de relógio em `tests/unit/license.test.js`.

### [1.0.2] — 2026-12-04

#### Melhorado
- **Redator IA — Modelo Padrão Executivo (`Apresentação + Tópicos por Requisito`):**
  - Padronizada a estrutura de saída do **Redator IA**: saudação curta + **introdução objetiva de apresentação profissional** (1 parágrafo) + **tópicos (`• Requisito/Tema: ...`)** conectando diretamente cada requisito da vaga às experiências reais do JSON + fechamento breve (*"Obrigado!"*), mantendo proibição estrita de bajulação e clichês de IA.
  - Seletor **Estilo / Tom de Voz** atualizado com opções dedicadas (*Apresentação + Tópicos por Requisito (Padrão)*, *Tópicos Técnicos*, *LinkedIn/Curto* e *Texto Corrido Sóbrio*).

### [1.0.1] — 2026-12-04

#### Corrigido & Melhorado
- **Redator (`Puxar da Aba`):** corrigido bug de cache que reutilizava dados de uma aba anterior (ex.: Gmail) ao trocar de aba sem re-escanear; agora `Puxar da Aba` sempre lê a aba ativa em tempo real e o cache é invalidado automaticamente ao trocar de aba (`chrome.tabs.onActivated` / `onUpdated`).
- **Extrator Inteligente de Vaga (`extractJobContext`):**
  - Extração estruturada de **Título da Vaga**, **Nome da Empresa** (limpando notas como `4.2★`) e **Descrição Limpa** priorizando `JSON-LD (schema.org/JobPosting)`, seletores específicos de portais (Glassdoor, LinkedIn, Indeed, Gupy, etc.) e curadoria semântica que descarta menus, cabeçalhos e barras laterais (*"Mais vagas como esta"*).
- **Testes Integrados (`40` verificações totais):** adicionados testes de regressão simulando Glassdoor com barra lateral e `JSON-LD JobPosting`.

### [1.0.0] — 2026-12-04 (Release Ready & Chrome Web Store)

#### Adicionado
- **✍️ Aba `Redator` (Estúdio de Respostas & Curadoria Sob Medida):**
  - Importação em 1 clique do título e descrição da vaga aberta na aba atual (`Puxar da Aba`).
  - Pedidos específicos livres + atalhos de foco (`+ Liderança`, `+ Indústrias`, `+ PMO & ROI`, `+ Transf. Digital & IA`, `+ Agilidade`, `+ Segurança & Cloud`).
  - **Avaliação estratégica da IA:** exibe `Match %`, estratégia aplicada, experiências selecionadas e pontos de atenção/gaps honestos.
  - **Regras rígidas anti-IA e zero bajulação:** proíbe clichês artificiais e puxa-saquismo, exigindo conexão objetiva entre requisitos da vaga e experiências reais do JSON.
  - **Controle dinâmico de caracteres durante o refinamento:** limite a partir de 20 caracteres, contador ao vivo, botões `-100` / `+100`, `-30% Mais curto`, `+30% Mais detalhado` e `Mais direto / menos IA`, além de copiar e salvar direto no JSON.
- **👁️ Aba `Corretor` (Agente Multimodal com Print + DOM + Ações):**
  - Captura automática de print da aba (`chrome.tabs.captureVisibleTab`) ou colagem manual (`Ctrl+V`) / anexo de imagem.
  - Coleta inteligente de botões, campos, modais abertos, contexto de cards e erros em vermelho no DOM (ex.: Sólides/Gupy).
  - Execução segura passo a passo (`Executar Ações` e `Executar e Continuar`) com trava `DANGEROUS_SUBMIT` contra envio automático de candidatura.
- **🤖 Multi-Provedor de IA + Descoberta Dinâmica + Provedor Personalizado:**
  - Suporte a **Heurístico Offline**, **Google Gemini**, **OpenAI**, **Anthropic Claude**, **Groq**, **DeepSeek**, **OpenRouter**, **Mistral AI**, **xAI (Grok)**, **Perplexity**, **Ollama Local** e **Outro / Provedor Personalizado (compatível OpenAI)**.
  - Descoberta automática de modelos ativos via `/models` (modos *Rápido / Free Tier*, *Máxima Qualidade* e *Manual*) com **fallback automático anti-quebra** em HTTP `404`/`429`/`503` e cooldown por modelo.
- **🎨 Aparência & Acessibilidade no Topo:**
  - Seletor de tema (**Padrão do sistema / Escuro / Claro**) com reação em tempo real ao tema do SO.
  - Controle independente de tamanho das letras (**`A-` / `100%` / `A+`**, de `85%` a `150%`) usando escala `rem` sem alterar o zoom da aba do Chrome.
- **💾 Backup Local Completo (Importar / Exportar `.json`):**
  - Exporta e restaura perfil JSON, padrões de sites gravados, histórico e preferências visuais em um único arquivo, omitindo a API Key por segurança.
- **🧪 Política de Testes Unitários e Integrados (`38` verificações) & DevSecOps:**
  - [TESTING_POLICY.md](./TESTING_POLICY.md) + runner automatizado [tests/run-tests.ps1](./tests/run-tests.ps1) rodando 5 guardrails estáticos + 33 testes unitários e integrados em Google Chrome Headless real.
  - Governança GitHub completa: CI (`ci.yml`), **CodeQL** (`codeql.yml`), Dependabot, Issue Forms, PR Template, `PRIVACY.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.
- **🛒 Prontidão para Chrome Web Store:**
  - Guia completo [CHROME_WEB_STORE.md](./CHROME_WEB_STORE.md) e script sanitizado [scripts/package-cws.ps1](./scripts/package-cws.ps1) (remove PII pessoal e `file://*/*` antes de empacotar o `.zip`).

#### Corrigido
- **Indeed (`Extension context invalidated`):** encapsulado `chrome.runtime.sendMessage` em `safeSendMessage()` com limpeza automática de listeners órfãos ao recarregar a extensão.
- **Sólides (`experiences.about` e `language is not defined`):** corrigida variável de idioma na curadoria IA e prioridade semântica de campos `about`/`resumo`.
- **Gemini HTTP 404 / 429:** substituído modelo fixo por descoberta dinâmica via API com fallback entre famílias de modelos e cooldown de cota.
- **PowerShell 5.1 encoding:** normalizado `tests/run-tests.ps1` para ASCII puro evitando erro de parser em Windows PT-BR.

---

### [0.1.0] — 2026-12-02 (MVP Inicial)

#### Adicionado
- Estrutura inicial Manifest V3 com Side Panel em 5 abas (`Vaga`, `Banco JSON`, `PDFs`, `Sites`, `IA & Config`).
- Banco JSON estruturado com categorias `perfil_profissional`, `experiencias`, `graduacao`, `cursos_livres`, `certificacoes`, `voluntariado`, `preferencias_vaga` e `respostas_aprendidas`.
- Playbooks nativos para Gupy, LinkedIn, Indeed, Glassdoor, Catho, InfoJobs, Vagas.com, Sólides, InHire, Workday, Greenhouse e Lever + gravador universal de padrões.
- Cofre local de PDFs em `IndexedDB` com injeção automática via `DataTransfer` e simulador offline (`test-page/simulador-vagas.html`).

---

## 🇺🇸 English

### [2.0.2] — 2026-12-07

#### Added
- **Top Session & License Bar (`#top-license-bar`):** shows the **licensed user name**, **remaining license days badge** (or `VIP`, turning amber within 3 days of expiry), and a quick **Sign out (`Sair`)** button right in the sticky header (preserving local resume JSON and PDFs).

### [2.0.1] — 2026-12-07

#### Fixed & Configured
- **Embedded Web Admin Panel (`license-server/worker.js`):** replaced inline `onclick` quote escaping with clean `data-*` event delegation, added visible error state fallback, and added a syntax-compilation regression test (`59` total checks).
- **D1 Schema (`license-server/schema.sql`):** removed top `--` comments so single-line pasting into Cloudflare D1 Console executes cleanly.
- **Default License Server URL:** configured the live Cloudflare Workers license endpoint as default in `license-server-config.js`.

### [2.0.0] — 2026-12-07 (Central License Server on Cloudflare Workers + D1 & Hybrid JC2 Mode)

#### Added
- **☁️ Central License Server (`license-server/` — Cloudflare Workers + D1):**
  - Serverless, zero-dependency Cloudflare Worker + D1 SQLite database (`schema.sql`, `worker.js`, `wrangler.jsonc`, `DEPLOY_CLOUDFLARE.md`) with built-in dark-mode Web Admin Dashboard (`GET /`), PBKDF2-HMAC-SHA256 password hashing, constant-time secret verification, and structured JSON logging/observability.
  - **Role-Based Access Control (RBAC):** **Super Admin** views all keys across every issuer in real time, creates/disables **Career Consultant** accounts (immediately invalidating active sessions), revokes/restores/extends keys, resets bound devices, and exports CSV; **Consultants** manage only their own clients.
- **🔌 Hybrid Licensing in Chrome Extension (`extension/core/cloud-license.js`):**
  - Supports both **online cloud keys (`JC2-XXXX-XXXX-XXXX-XXXX`)** with instant revocation, device limits, and a **24-hour offline grace period**, and **offline ECDSA P-256 keys (`JC1-...`)**, enforced in both Side Panel and Service Worker.
- **🧪 Test Suite (`58` checks):** added end-to-end Worker + D1 mock + hybrid client tests in `tests/unit/cloud-license.test.js`.

### [1.3.0] — 2026-12-07 (AI Help Assistant, Step-by-Step Guide & Issuer Audit)

#### Added
- **❓ New `Ajuda` (Help) Tab — Interactive Guide + Offline FAQ + Built-in AI Assistant:**
  - **4-Step Interactive Getting Started Guide** with 1-click navigation buttons jumping straight to each tab.
  - **Built-in AI Help Assistant (with Seamless Offline Fallback):** lets users ask free-form questions about how to configure or use JobCopilot, powered by the configured AI provider (`RUN_HELP_ASSISTANT`) with recommended-tab shortcuts, or instant local FAQ matching when offline.
  - **Collapsible 100% Offline FAQ:** 10 curated questions covering free Gemini API setup, 1-click AI resume parsing, field colors, anti-auto-submit guard, Writer, Visual Troubleshooter, internships/professions, privacy/backup, appearance, and license renewal.
- **👥 Issuer Audit & Multi-Issuer Key Consolidation in Admin Panel:**
  - Cryptographically signed **`issuer` (`iss`)** claim embedded inside `JC1-...` license keys and displayed in license status and issuance logs.
  - **Filter by Issuer/Recipient**, **CSV Export** (Excel-ready UTF-8 BOM), **JSON Export**, and **JSON Merge** to deduplicate and consolidate keys issued across the primary administrator and delegated career consultants.
- **🧪 Test Suite (`55` checks):** 6 new unit tests covering Help KB/offline FAQ (`tests/unit/help-kb.test.js`) and issuer signing, CSV export, and log merging (`tests/unit/license.test.js`).

### [1.2.0] — 2026-12-07 (Universal Commercial Edition)

#### Added & Improved
- **🌍 Universal Profile for Every Profession & Career Stage:**
  - Removed agile/PMO-specific fields and chips so JobCopilot works out-of-the-box for any profession and seniority (Internship, Apprentice, Trainee, Junior, Mid, Senior, Specialist, Management, Executive).
  - **Internship & Trainee Support:** added Career Level, Contract Type, Shift Availability, Stipend/Salary, Education Status (`Completed`, `In Progress`), Current Semester, Expected Graduation, Class Shift, Academic Projects / Student Org / Volunteering experience types.
  - **Universal Education, Licenses & Languages:** High School through PhD, professional council/license fields (Bar/Engineering/Medical/Accounting/Safety NRs), Driver's License (CNH), editable Languages UI, and **1-Click AI Resume-to-JSON Importer**.

### [1.1.0] — 2026-12-07

#### Added
- **🔐 Time-Limited Access Key Licensing (`ECDSA P-256`) & In-Extension Admin Panel (Master Password):**
  - **Access Gatekeeper:** locks the extension UI and background Service Worker AI endpoints until a valid, non-expired `JC1-...` access key is activated.
  - **100% Offline Asymmetric Cryptography:** keys signed with `ECDSA P-256 / SHA-256`; private signing key protected inside an `AES-256-GCM` + `PBKDF2-HMAC-SHA256` (310,000 iterations) vault unlocked strictly in RAM via Master Password.
  - **Clock Rollback Guard:** detects system clock rollbacks attempting to bypass key expiration.
  - **In-Extension Admin Key Generator:** quick durations (`7`, `15`, `30`, `90`, `365` days, Lifetime VIP, or custom days), one-click copy key / ready-to-send invite message, and local issued-key log.
  - **Secure Local Master Password Setup (`scripts/set-master-password.ps1`)** + CWS packager guardrail blocking accidental store uploads with temporary test keys.

### [1.0.2] — 2026-12-04

#### Improved
- **Custom AI Writer — Executive Standard Format (`Intro + Requirement-Mapped Bullets`):**
  - Standardized default output structure: brief greeting + objective professional introduction paragraph + `• [Requirement/Topic]: ...` bullets directly tying each job requirement to real JSON experience + brief sign-off, while preserving strict anti-AI-slop and zero-sycophancy rules.

### [1.0.1] — 2026-12-04

#### Fixed & Improved
- **Custom Writer (`Pull from Tab`):** fixed stale tab-cache bug that could import text from a previously viewed tab; now always re-scans the active tab and clears cache automatically on tab switches (`chrome.tabs.onActivated` / `onUpdated`).
- **Smart Job Extractor (`extractJobContext`):** extracts clean **Job Title**, **Company Name** (stripping ratings like `4.2★`), and **Clean Job Description** using `JSON-LD (JobPosting)`, portal-specific selectors (Glassdoor, LinkedIn, Indeed, etc.), and semantic block scoring that strips headers, menus, and *"More jobs like this"* sidebars.
- **Integration Tests (`40` total checks):** added regression tests for Glassdoor sidebar filtering and `JSON-LD JobPosting` extraction.

### [1.0.0] — 2026-12-04 (Release Ready & Chrome Web Store)

#### Added
- **✍️ Custom AI Writer Tab (`Redator`):** 1-click job import from active tab, strategic match & gap evaluation, strict anti-AI-slop / zero-sycophancy prompting, live character counter, and interactive length refinement (`-100`, `+100`, `-30%`, `+30%`).
- **👁️ Multimodal Visual Troubleshooter (`Corretor`):** Automatic visible-tab screenshot or `Ctrl+V` paste + interactive DOM/error snapshot + step-by-step action executor with `DANGEROUS_SUBMIT` safety lock.
- **🤖 Multi-Provider AI + Custom OpenAI-Compatible Provider:** Offline Heuristic, Gemini, OpenAI, Claude, Groq, DeepSeek, OpenRouter, Mistral, xAI, Perplexity, local Ollama, and Custom OpenAI-compatible endpoints with dynamic `/models` discovery and `404`/`429`/`503` self-healing fallback.
- **🎨 Top Appearance Bar:** System Default / Dark / Light theme selector + independent `A-` / `100%` / `A+` (`85%`–`150%`) font scaling.
- **💾 Full Local JSON Backup (Import / Export):** Exports/restores profile, learned playbooks, history, and UI preferences while stripping API keys.
- **🧪 Automated Testing Policy (38 Checks) & DevSecOps:** Static contract guardrails + 33 unit & real-DOM integration tests in Headless Chrome (`tests/run-tests.ps1`), GitHub Actions CI, CodeQL SAST, Dependabot, bilingual governance docs, and sanitized Chrome Web Store packaging (`scripts/package-cws.ps1` + `CHROME_WEB_STORE.md`).

#### Fixed
- `Extension context invalidated` crash on Indeed after extension reload (`safeSendMessage`).
- Sólides semantic mapping for `experiences.about` and `language` reference bug.
- Deprecated Gemini model HTTP `404` and free-tier `429` quota errors via dynamic model discovery and cooldown fallback.

### [0.1.0] — 2026-12-02 (Initial MVP)
- Initial Chrome Manifest V3 Side Panel extension, living JSON profile database, 12+ native job portal playbooks, IndexedDB PDF vault with `DataTransfer` upload, and offline simulator.
