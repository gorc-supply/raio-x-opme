# Instruções para agentes (Codex, ChatGPT e outros)

As regras deste repositório estão no `CLAUDE.md`. Leia e siga o `CLAUDE.md` inteiro antes de qualquer mudança: ele vale para qualquer agente, não só para o Claude. Se este arquivo e o `CLAUDE.md` discordarem, vale o `CLAUDE.md`.

## Regras gerais

- Trabalhe numa branch própria e abra Pull Request para o Gabriel revisar. Nunca faça commit direto na `main`, push forçado, merge ou deploy.
- Rode as verificações do projeto (abaixo) antes de abrir o PR. PR com verificação falhando não sai: descreva o problema no PR.
- Nunca leia, grave ou peça segredos, chaves, tokens ou senhas.
- Não invente números, resultados, clientes ou textos de marketing. Todo número precisa de fonte.
- Fale com o Gabriel em português.

## Antes de começar

Leia `PROGRESS.md` e `PENDENCIAS.md`. A especificação completa está em `docs/SUPERPROMPT.md`.

## Verificações

```
uv sync
uv run pytest
uv run ruff check .
uv run ruff format --check .
```

## Lembretes deste projeto

- As regras estatísticas e de linguagem do `CLAUDE.md` são intocáveis (nunca "superfaturamento", "fraude" ou "roubo"; mediana, nunca média, como manchete).
- O painel nunca chama API: lê só `data/gold/` e `data/reference/`.
- Commits em Conventional Commits, em português.
