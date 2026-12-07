# 🧭 JobCopilot — Documentação Oficial / Official Documentation

[![Platform](https://img.shields.io/badge/Platform-Chrome%20Extension%20(MV3)-4285F4?logo=googlechrome&logoColor=white)](https://paulohcprado.github.io/jobcopilot-docs/)
[![Privacy by Design](https://img.shields.io/badge/Culture-Privacy%20by%20Design-00C853)](./PRIVACY.md)
[![Security Policy](https://img.shields.io/badge/Security-SECURITY.md-1E88E5)](./SECURITY.md)
[![Testing Policy](https://img.shields.io/badge/Tests-59%20Automated%20Checks-10B981)](./TESTING_POLICY.md)
[![Version](https://img.shields.io/badge/Version-v2.0.2-6366F1)](./CHANGELOG.md)

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english) | [🔒 Política de Privacidade / Privacy Policy](./PRIVACY.md) | [🛡️ Segurança / Security](./SECURITY.md) | [🧪 Política de Testes](./TESTING_POLICY.md) | [📝 Changelog](./CHANGELOG.md) | [💬 Suporte / Issues](https://github.com/paulohcprado/jobcopilot-docs/issues)

---

## 🇧🇷 Português

> **“Automação inteligente nunca deveria sacrificar sua reputação profissional nem a soberania dos seus dados.”**

Este repositório reúne a **documentação oficial pública, política de privacidade (*Privacy by Design*), política de segurança, política de testes, changelog e canal de suporte** da extensão **JobCopilot** para Google Chrome. *(O código-fonte e os pacotes de build são mantidos em repositório privado.)*

### 💡 Como surgiu o JobCopilot

O **JobCopilot** nasceu da dor real de profissionais experientes — muitos com **10 ou mais experiências profissionais** — que perdem horas redigitando currículos em dezenas de portais (Gupy, Sólides, LinkedIn, Indeed, Glassdoor, Catho, InfoJobs, Vagas.com, InHire, Workday, Greenhouse e Lever), lidando com parsers que importam campos errados ou com ferramentas de disparo em massa que queimam a reputação com respostas genéricas de IA.

A proposta do **JobCopilot** é ser um **copiloto 100% local-first** no painel lateral do Chrome: seus dados ficam no seu navegador, a curadoria respeita os fatos reais do seu currículo e **você sempre tem a palavra final antes de enviar qualquer candidatura**.

### ✨ Principais Funcionalidades (`v2.0.0`)

- **🎯 Curadoria Inteligente por Vaga:** analisa o anúncio aberto, detecta idioma (`PT`/`EN`), ranqueia suas experiências mais aderentes e destaca visualmente cada campo preenchido (**verde** = dado exato/padrão, **azul** = IA/curadoria, **laranja** = revisar).
- **✍️ Redator IA Sob Medida (Anti-IA e Zero Bajulação):** responde perguntas específicas seguindo suas diretrizes, com avaliação honesta (`Match %` e gaps), regras contra clichês artificiais e controle dinâmico de caracteres no refinamento (`-100`, `+100`, `-30%`, `+30%`).
- **👁️ Corretor Visual Multimodal (Print + DOM):** identifica erros em formulários na tela e propõe correções passo a passo com **trava automática contra envio final da candidatura**.
- **🧠 Banco JSON Vivo & Padrões de Sites:** organiza perfil, experiências, graduação/MBAs, cursos livres, certificações e respostas de triagem, aprendendo novos portais conforme você preenche.
- **📄 Cofre Local de PDFs:** armazena versões do seu currículo localmente (`IndexedDB`) e anexa automaticamente em 1 clique, inclusive em sites que aceitam apenas PDF.
- **🤖 Multi-Provedor (BYOK) ou 100% Offline:** funciona no modo **Heurístico Offline gratuito**, **Ollama Local** ou com sua própria chave (**Gemini, OpenAI, Claude, Groq, DeepSeek, OpenRouter, Mistral, xAI, Perplexity ou Provedor Personalizado compatível OpenAI**).
- **🎨 Acessibilidade & Backup Local:** tema **Padrão do sistema / Escuro / Claro**, ajuste independente do tamanho das letras (`A-` / `100%` / `A+`) e **Backup Completo Local (Importar / Exportar `.json`)**.
- **❓ Aba Ajuda com IA & Guia Passo a Passo:** guia interativo em 4 etapas, FAQ 100% offline e assistente de ajuda com IA dentro da própria extensão.
- **🌍 Perfil Universal & Controle de Acesso:** atende de Estágio/Aprendiz/Trainee até Diretoria em qualquer profissão (com Conselhos OAB/CREA/CRM/COREN, NRs, CNH e importador de currículo com IA), além de licenciamento criptografado (`ECDSA P-256`) com auditoria de emissor.

### 📄 Documentos Oficiais
- **[Política de Privacidade (*Privacy by Design*)](./PRIVACY.md)** — como seus dados são tratados 100% localmente e justificativa de cada permissão do Chrome.
- **[Política de Segurança](./SECURITY.md)** — garantias arquiteturais, trava anti-envio e canal de divulgação responsável.
- **[Política de Testes Unitários e Integrados](./TESTING_POLICY.md)** — pirâmide de testes (58 verificações automatizadas) e regra de regressão.
- **[Histórico de Versões (Changelog)](./CHANGELOG.md)** — novidades e correções por versão.
- **[Código de Conduta](./CODE_OF_CONDUCT.md)** e **[Suporte / Reportar Bug](https://github.com/paulohcprado/jobcopilot-docs/issues/new/choose)**.

---

## 🇺🇸 English

> **“Smart automation should never compromise your professional reputation or ownership of your personal data.”**

This repository hosts the **official public documentation, Privacy Policy (*Privacy by Design*), Security Policy, Testing Policy, Changelog, and Support Issue Tracker** for the **JobCopilot** Google Chrome Extension. *(Source code and release packages remain in a private repository.)*

### Official Documents
- **[Privacy Policy (*Privacy by Design*)](./PRIVACY.md)** — 100% local storage, zero telemetry, BYOK model, and Chrome permission disclosures.
- **[Security Policy](./SECURITY.md)** — architectural security guarantees, anti-auto-submit lock, and responsible vulnerability disclosure.
- **[Testing Policy](./TESTING_POLICY.md)** — automated static, unit, and real-DOM Chrome integration test standards.
- **[Changelog](./CHANGELOG.md)** — full release history (`v2.0.0`).
- **[Support & Bug Reports](https://github.com/paulohcprado/jobcopilot-docs/issues/new/choose)**.
