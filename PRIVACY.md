# 🔒 Privacy by Design — Política e Manifesto de Privacidade / Privacy Policy & Manifesto

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

> **“Seus dados de carreira pertencem exclusivamente a você — não a um servidor intermediário.”**

O **JobCopilot** foi arquitetado desde a primeira linha sob os princípios de **Privacy by Design** (Ann Cavoukian), em alinhamento com a **LGPD** (Brasil) e o **GDPR** (União Europeia), e atende integralmente às **Políticas do Programa para Desenvolvedores da Chrome Web Store**.

### 1. Onde seus dados ficam armazenados
- **100% Local no seu navegador:**
  - `chrome.storage.local`: perfil JSON categorizado, padrões de sites gravados (*Playbooks*), histórico local de preenchimentos, preferências de aparência (tema e tamanho da fonte) e configurações do provedor de IA escolhido por você.
  - `IndexedDB` (`JobCopilotVaultDB`): arquivos PDF do seu Cofre de Currículos.
- **Zero telemetria e zero coleta de dados de carreira:** o JobCopilot não coleta analytics, não usa cookies de rastreamento, não vende nem compartilha dados com terceiros.
- **Validação de Chave de Acesso (Licenciamento Híbrido):**
  - **Chaves Offline (`JC1-...`):** validadas 100% localmente via criptografia assimétrica `ECDSA P-256`, sem nenhuma chamada de rede.
  - **Chaves Online (`JC2-...`):** enviam exclusivamente o **código da chave** e um **UUID aleatório anônimo do navegador** ao servidor oficial de licenciamento (Cloudflare Workers + D1) para checar validade, revogação e limite de dispositivos. **Nenhum currículo, PDF, vaga, texto ou API Key de IA jamais é enviado ao servidor de licenças.**

### 2. Como os provedores de IA são acionados (Modelo BYOK)
- **Modo Heurístico Offline (padrão):** nenhuma informação sai da sua máquina.
- **Modo IA sob demanda (BYOK — *Bring Your Own Key*):** somente quando você aciona explicitamente **Curadoria IA**, **Redator IA**, **Corretor Visual** ou **Testar Conexão**, a extensão envia diretamente do Service Worker do Chrome para o endpoint oficial do provedor escolhido por você (**Google Gemini, OpenAI, Anthropic Claude, Groq, DeepSeek, OpenRouter, Mistral, xAI, Perplexity, Ollama local ou seu Provedor Personalizado**) apenas os dados necessários para gerar a resposta solicitada.
- **Ollama / Servidor Local:** quando você usa Ollama ou um servidor local compatível com OpenAI (ex.: LM Studio), todo o processamento de IA ocorre integralmente na sua própria máquina.
- **Proteção de chaves no Backup:** a função **Exportar Backup Completo** omite automaticamente sua `apiKey` para impedir exposição acidental em arquivos compartilhados.

### 3. Os 7 Princípios de *Privacy by Design* no JobCopilot
1. **Proativo e não reativo:** trava arquitetural (`DANGEROUS_SUBMIT`) bloqueia envio automático de candidaturas; script de empacotamento (`scripts/package-cws.ps1`) audita e bloqueia qualquer vazamento de PII antes da publicação na loja.
2. **Privacidade como padrão:** inicia em modo **Heurístico Offline**, sem conta, sem login e sem sincronização automática em nuvem.
3. **Privacidade incorporada ao design:** armazenamento estritamente local, chamadas de IA isoladas no Service Worker (MV3) e zero scripts remotos.
4. **Funcionalidade total (soma positiva):** curadoria de currículo, redação sob medida, anexo automático de PDF e correção visual sem exigir entrega dos seus dados a plataformas fechadas.
5. **Segurança de ponta a ponta:** você controla todo o ciclo de vida dos seus dados (editar, exportar backup local, limpar base com 1 clique ou desinstalar a extensão apagando tudo).
6. **Visibilidade e transparência:** destaques visuais na página (verde/azul/laranja), diagnóstico legível antes de qualquer clique do Corretor Visual e código auditável com CI + CodeQL.
7. **Respeito pelo usuário:** o usuário sempre tem a decisão final de revisar e enviar qualquer candidatura.

### 4. Permissões do Chrome (`manifest.json`) e finalidade exata
| Permissão | Finalidade Única |
|---|---|
| `storage` | Salvar localmente o banco JSON do currículo, padrões de sites, histórico e preferências visuais. |
| `sidePanel` | Exibir a interface do JobCopilot no Painel Lateral nativo do Google Chrome ao lado da vaga. |
| `activeTab` | Ler e preencher a aba de vaga atualmente aberta somente quando você interage com a extensão (e capturar print sob demanda no Corretor Visual). |
| `tabs` | Identificar a aba ativa para direcionar o escaneamento, preenchimento e captura de tela solicitados por você. |
| `scripting` | Injetar o script de leitura/preenchimento caso a aba da vaga já estivesse aberta antes da instalação ou recarga da extensão. |
| `host_permissions` (`<all_urls>`) | Permitir gravar padrões e preencher formulários em portais de vagas corporativos de qualquer domínio (além de comunicar diretamente do Service Worker com o provedor de IA escolhido por você sem bloqueio de CORS). |

---

## 🇺🇸 English

> **“Your career data belongs solely to you — never to a middleman server.”**

**JobCopilot** is built from line one on **Privacy by Design** (Ann Cavoukian), aligned with **LGPD** and **GDPR**, and fully compliant with the **Chrome Web Store Developer Program Policies**.

### 1. Data Storage & Zero Telemetry
- **100% Local Storage:** All structured resume JSON data, learned site playbooks, application history, UI preferences, and AI provider settings live exclusively in `chrome.storage.local`. Uploaded PDF resumes live locally in browser `IndexedDB`.
- **Zero Telemetry & Zero Career Data Collection:** JobCopilot collects zero analytics or tracking cookies and never sells or shares user data.
- **Access Key Licensing (Hybrid Mode):**
  - **Offline Keys (`JC1-...`):** verified 100% locally using `ECDSA P-256` with zero network requests.
  - **Online Keys (`JC2-...`):** send solely the **access key code** and a **random anonymous browser UUID** to the official license verification server (Cloudflare Workers + D1) to check validity, revocation, and device limits. **No resume, PDF, job posting, prompt, or AI API key is ever transmitted to the license server.**

### 2. AI Processing (BYOK & Local-First)
- **Offline Heuristic Mode (Default):** Zero network calls; everything runs locally inside Chrome.
- **On-Demand AI (BYOK):** Only when you explicitly trigger AI Curation, Custom Writer, Visual Troubleshooter, or Connection Test does the extension send the necessary prompt/context directly from Chrome's Service Worker to the AI provider you configured (or to your local Ollama / OpenAI-compatible server).
- **Safe Backups:** Local JSON exports automatically strip your API key so secrets are never accidentally written to backup files.

### 3. Chrome Permissions Explained
- `storage`: Persists your local resume JSON, site playbooks, history, and UI preferences.
- `sidePanel`: Renders the JobCopilot workspace in Chrome's native Side Panel alongside job postings.
- `activeTab` & `tabs`: Targets the active job application tab on explicit user action (scan, fill, PDF attach, or on-demand visual screenshot).
- `scripting`: Injects the content script on already-open tabs when needed.
- `host_permissions` (`<all_urls>`): Enables form pattern recording/autofill across arbitrary corporate career portals and direct BYOK API calls from the Service Worker.
