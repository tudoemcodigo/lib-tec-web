# 📝 Changelog

Todas as mudanças relevantes do **@tudoemcodigo/tooling** são registradas aqui. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o projeto usa [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [Não lançado]

## [0.1.0] - 2026-11-24

Sem mudança funcional desde a `0.0.1`: alinha a versão com os demais pacotes do ecossistema e atualiza as dependências de desenvolvimento.

## [0.0.1] - 2026-11-04

Versão inaugural: configuração compartilhada dos frontends TEC.

### ✨ Adicionado

- **`@tudoemcodigo/tooling/eslint`**: `tecEslintConfig` com as regras de sinks de XSS, escrita em storage, HTTP fora do módulo único, texto fora do catálogo i18n e tipos estritos; opções `httpFiles`, `zodFiles`, `testFiles` e `nodeFiles`.
- **`@tudoemcodigo/tooling/vitest`**: `tecVitestConfig` com cobertura `v8` de 90% que só pode subir e exclusões com motivo.
- **`@tudoemcodigo/tooling/prettier`** e **`@tudoemcodigo/tooling/tsconfig/base.json`**.
- Testes de contrato (subcaminhos exportados) e testes negativos (limiar, exclusão sem motivo, código hostil em TS/TSX).

### 🐛 Corrigido

- A regra de escrita em storage só pegava `localStorage.setItem`; agora também pega `window.localStorage.setItem` e `globalThis.sessionStorage.setItem` (teste de regressão em `bad-storage.ts`).

### ⚠️ Limites e itens não verificados

- Regras são seletores de AST: formas indiretas (`window['eval']`, alias de `Function`) **não foram testadas**.
- Ainda não consumido por um sistema real (a migração do `web-templatetec` é uma etapa seguinte). Publicado em 2026-11-04 com atestado de procedência.
