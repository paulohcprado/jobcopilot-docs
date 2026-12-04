# Política de Testes Unitários e Integrados — JobCopilot

Este documento define os padrões obrigatórios de qualidade, cobertura e execução de testes do **JobCopilot**. Nenhuma nova funcionalidade, correção de bug ou pacote de publicação (Chrome Web Store / GitHub futuro) é considerado concluído sem atender integralmente a esta política.

---

## 1. Pirâmide de Testes Obrigatória

| Camada | Diretório / Ferramenta | O Que Valida | Frequência |
| :--- | :--- | :--- | :--- |
| **1. Validação Estática & Contratos** | `tests/run-tests.ps1` | JSONs válidos (`manifest.json`, `profile-paulo.json`), 100% dos IDs DOM (`sidepanel.js` ↔ `sidepanel.html`), ausência de chamadas inseguras (`chrome.runtime.sendMessage` sem `safeSendMessage` no `content.js`), presença da trava anti-envio. | Antes de toda alteração e recarga da extensão |
| **2. Testes Unitários (Isolados)** | `tests/unit/*.test.js` | Regras puras de negócio sem dependência de rede ou navegador externo: `curator.js`, `site-playbooks.js`, `ai-providers.js` (com `fetch` mockado) e `default-profile.js`. | Obrigatório a cada mudança em `extension/core/` |
| **3. Testes Integrados (DOM + Fluxos)** | `tests/integration/*.test.js` | Execução real em motor V8/Chrome (DOM real, eventos `input`/`change`/`blur`, `DataTransfer` para PDF, cenários Sólides/Indeed/Gupy, trava de segurança do Corretor IA, resiliência a `Extension context invalidated` e loop completo de aprendizado JSON + Playbook). | Obrigatório a cada mudança em `content.js`, `sidepanel.js` ou `service-worker.js` |
| **4. Smoke Test Manual (Pré-Release)** | `test-page/simulador-vagas.html` + 1 portal real | Validação visual no Side Panel do Chrome nos 3 cenários (Portal Completo, Somente PDF e Vaga EN) + 1 vaga real (Gupy, Sólides, Indeed ou LinkedIn). | Antes de gerar `.zip` de publicação |

---

## 2. Regras Inegociáveis (Definition of Done)

1. **Regra de Regressão Obrigatória (Bug → Teste):**
   - Todo bug encontrado em uso real **deve gerar pelo menos 1 teste automatizado de regressão** antes de ser marcado como resolvido.
   - *Exemplos já cobertos na suíte:*
     - `Extension context invalidated` no Indeed após recarregar a extensão → coberto em `tests/integration/content-dom.test.js`.
     - Campo `experiences.about` da Sólides mapeado incorretamente como *Competências* → coberto em `tests/unit/curator.test.js`.
     - Modelo Gemini descontinuado (`HTTP 404`) quebrando a curadoria → coberto pelo teste de fallback automático em `tests/unit/ai-providers.test.js`.
     - Erro de variável `language` na chamada de curadoria → coberto na validação de contratos e integração.
2. **Isolamento de Rede e Privacidade nos Testes:**
   - Testes unitários e integrados **nunca** fazem chamadas reais pagas à API do Gemini/OpenAI/Claude nem enviam candidaturas reais; toda chamada externa é mockada.
   - Dados reais sensíveis (chaves de API) nunca podem ser commitados ou gravados em arquivos de teste.
3. **Trava de Segurança Verificada por Teste:**
   - Um teste integrado obrigatório verifica continuamente que o **Corretor Visual IA** **bloqueia** qualquer clique em botões de envio final (`Enviar candidatura`, `Finalizar inscrição`, `Submit application`).
4. **Zero Regressão de Contratos de UI:**
   - Todos os seletores `#id` usados em `sidepanel.js` devem existir em `sidepanel.html` (100% verificado automaticamente).
5. **Política de Publicação:**
   - O empacotamento para Chrome Web Store só pode ser gerado quando **100% dos testes (estáticos + unitários + integrados)** passarem com `0 falhas` e o perfil seed estiver limpo (`EMPTY_PROFILE_TEMPLATE`).

---

## 3. Como Executar a Suíte Completa (1 Comando)

### Via PowerShell (Execução Automatizada — Estático + Unitário + Integrado em Chrome Headless)
```powershell
powershell -ExecutionPolicy Bypass -File c:\JobCopilot\tests\run-tests.ps1
```

### Via Navegador (Painel Visual Interativo)
Execute o runner acima ou abra `tests/test-runner.html` via servidor HTTP local (o próprio `run-tests.ps1` sobe um servidor local temporário em `127.0.0.1`, executa todos os testes no Google Chrome real e imprime o relatório detalhado no terminal com código de saída `0` para sucesso e `1` para falha).

---

## 4. Estrutura da Suíte de Testes

```text
c:\JobCopilot\tests\
├── run-tests.ps1                  # Quality Gate completo (Estático + Unitário + Integrado)
├── test-runner.html               # Runner ES Modules nativo do navegador (Chrome)
├── lib\
│   └── mini-test.js               # Framework minimalista de testes (describe, test, assert, summary)
├── unit\
│   ├── curator.test.js            # Testes unitários do motor de curadoria e ranking das 11 experiências
│   ├── site-playbooks.test.js     # Testes unitários de detecção de portais BR/Global e assinaturas
│   └── ai-providers.test.js       # Testes unitários de descoberta dinâmica /models, fallback 404/429 e Redator IA
└── integration\
    ├── content-dom.test.js        # Testes integrados de DOM real, upload PDF DataTransfer, Corretor IA e anti-crash
    └── learning-loop.test.js      # Teste integrado fim-a-fim do ciclo de aprendizado (JSON vivo + Playbook)
```
