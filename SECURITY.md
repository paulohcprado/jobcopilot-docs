# 🛡️ Política de Segurança / Security Policy

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

> **“Nenhuma automação deveria colocar em risco a segurança do navegador, suas chaves de API ou sua reputação profissional.”**

A segurança e a privacidade (*Privacy by Design*) são pilares fundamentais do **JobCopilot**.

### Versões suportadas

| Versão | Suporte de Segurança |
|---|---|
| `1.0.x` (branch `main`) | ✅ Suportada |
| `0.1.0` e anteriores | ❌ Não suportadas |

### Como relatar uma vulnerabilidade

**Não abra uma Issue pública** para vulnerabilidades de segurança ou privacidade ainda não corrigidas.

1. Utilize o canal oficial **[Private Vulnerability Reporting](https://github.com/paulohcprado/jobcopilot-docs/security/advisories/new)** na aba **Security** deste repositório.
2. Inclua sempre que possível:
   - Descrição clara do risco ou vetor de ataque;
   - Passos para reproduzir (URL/portal afetado, versão do Chrome e versão do JobCopilot);
   - Sugestão de mitigação, se houver.

### Compromisso de resposta
- **Confirmação inicial:** em até 72 horas.
- **Prioridade máxima:** qualquer falha envolvendo vazamento de API Key, XSS em conteúdo extraído de páginas de vagas, execução indevida de clique em envio de candidatura ou violação das políticas do Manifest V3.

### Garantias Arquiteturais e Controles Automatizados (DevSecOps)
- **Manifest V3 Estrito (Zero Código Remoto):** 100% do JavaScript é empacotado localmente; nenhum `eval()`, `new Function()` ou carregamento remoto de scripts.
- **Proteção contra XSS no Side Panel:** todos os textos extraídos de páginas externas e respostas da IA são escapados via `escapeHtml()` antes de qualquer renderização HTML.
- **Isolamento de Credenciais (BYOK):** chaves de API permanecem restritas ao `chrome.storage.local` do perfil do navegador, nunca são gravadas no `content.js` da página web e são automaticamente omitidas de arquivos de backup exportados (`exportFullBackup`).
- **Controle de Acesso Criptográfico (`ECDSA P-256` + `AES-256-GCM`):** chaves de acesso temporárias (`7`, `15`, `30`, `90`, `365` dias ou Vitalício) são assinadas digitalmente com `ECDSA P-256 / SHA-256`. A extensão embute apenas a chave pública (somente verificação) e o cofre criptografado da chave privada protegido pela Senha Mestre do administrador via **PBKDF2-HMAC-SHA256 (310.000 iterações) + AES-256-GCM**. A Senha Mestre nunca é salva em disco e a chave privada permanece apenas em memória RAM durante a sessão admin. Inclui ainda proteção anti-retrocesso de relógio (*Clock Rollback Guard*) e validação obrigatória no Service Worker.
- **Trava Anti-Envio (`DANGEROUS_SUBMIT`):** o executor de ações do Corretor Visual bloqueia programaticamente cliques em botões de envio final (`Enviar candidatura`, `Finalizar inscrição`, `Submit application`) — validado continuamente por teste integrado.
- **Resiliência a Contexto Invalidado (`safeSendMessage`):** encapsulamento obrigatório validado por guardrail estático para evitar exceções não tratadas ao recarregar a extensão.
- **Sanitização de Release (Chrome Web Store):** o script `scripts/package-cws.ps1` remove seeds pessoais, bloqueia `file://*/*` no manifesto de loja e executa varredura automática anti-PII antes de gerar o `.zip`.
- **Análise Contínua:** GitHub Actions **CI** (38 verificações estáticas, unitárias e integradas em Chrome Headless), **SAST Guardrails** (varredura contra `eval`, scripts remotos, segredos hardcoded e travas de segurança), **CodeQL** (ativado automaticamente em repositórios públicos / GHAS) e **Dependabot**.

---

## 🇺🇸 English

> **“No automation should ever put your browser security, API keys, or professional reputation at risk.”**

### Supported Versions

| Version | Security Support |
|---|---|
| `1.0.x` (`main` branch) | ✅ Supported |
| `0.1.0` and older | ❌ Not supported |

### Reporting a Vulnerability
Please **do not open a public Issue** for undisclosed vulnerabilities. Report privately via **[GitHub Private Vulnerability Reporting](https://github.com/paulohcprado/jobcopilot-docs/security/advisories/new)** under the **Security** tab. We acknowledge reports within 72 hours.

### Architectural Security Controls
- **Strict Manifest V3 (Zero Remote Code):** All scripts are bundled locally; zero `eval()` or remotely hosted code.
- **XSS Mitigation:** All DOM-scraped values and LLM outputs are escaped via `escapeHtml()` before rendering in the Side Panel.
- **Credential Isolation:** BYOK API keys stay strictly inside `chrome.storage.local`, are invoked only from the background Service Worker, and are automatically stripped from exported backups.
- **Anti-Submit Safety Lock (`DANGEROUS_SUBMIT`):** Automatically blocks clicks on final application submit buttons (continuously verified by integration tests).
- **Automated DevSecOps:** GitHub Actions CI (38 static, unit, and real-Chrome integration checks), **SAST Guardrails** (blocks `eval`, remote scripts, and hardcoded secrets), CodeQL (auto-enabled on public repos / GHAS), Dependabot, and automated PII sanitization in `scripts/package-cws.ps1`.
