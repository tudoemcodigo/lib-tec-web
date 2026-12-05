# Instruções para agentes de IA: lib-tec-web

Monorepo dos pacotes `@tudoemcodigo/*` de frontend (React 19 + TypeScript). Antes de mudar qualquer coisa, leia o [README](README.md).

## Comandos que provam o trabalho

| Para                                           | Rode                                                        |
| ---------------------------------------------- | ----------------------------------------------------------- |
| Tudo de uma vez                                | `npm run verify`                                            |
| Tipos, lint e formatação                       | `npm run typecheck`, `npm run lint`, `npm run format:check` |
| `package.json` dos pacotes                     | `npm run check:packages`                                    |
| Build dos pacotes (`dist/`)                    | `npm run build`                                             |
| Testes e cobertura mínima de 90%               | `npm test`                                                  |
| E2E do tema nos 3 navegadores, sob CSP estrita | `npm run e2e`                                               |

## Regras do projeto

- Um pacote por pasta em `packages/`, nomeado `@tudoemcodigo/<pasta>`. Versão independente por pacote; contrato público (exports, tokens `--tec-*`, atributos `data-*`, chaves de storage, campos de manifesto, chaves de mensagem) só muda com versão e o teste de contrato do pacote.
- Identificadores e contrato público em **inglês**; nomes de domínio em português só nas features dos sistemas. Comentários e mensagens de lint seguem em pt-BR, dizendo a regra e o que fazer.
- Cobertura mínima de 90% no consolidado, sem baixar limiar nem excluir código para passar; toda exclusão tem motivo em `vitest.config.js`.
- Todo comportamento novo traz teste negativo (entrada hostil, limite, falha), não só o caminho feliz.
- `.npmrc` mantém `ignore-scripts=true`: não adicione dependência que precise de script de instalação.
- Fixtures de `packages/tooling/test/fixtures` têm código hostil de propósito: não "corrija" nem inclua no lint.
- **Não crie o repositório no GitHub, tag, release, nem publique pacote, nem faça push sem pedido explícito do dono**. Cada ação irreversível pede aprovação própria.
- Desvio de uma regra deste documento exige ADR; relate a divergência em vez de contornar.
