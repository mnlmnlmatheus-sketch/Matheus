# Skills instalados

Biblioteca de skills importada de [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills).

- **Origem:** commit `19392f7a08264ed00486a251f5b2098321771f94` (2026-08-26)
- **Licença:** MIT (ver `LICENSE` no repositório de origem)
- **Skills instalados:** 375

Cada subdiretório é um skill no formato padrão (`SKILL.md` com frontmatter YAML,
mais `references/`, `assets/` e `scripts/` quando aplicável). O Claude Code
descobre automaticamente tudo que estiver em `.claude/skills/*/SKILL.md`.

## Ajustes feitos na importação

O repositório de origem publica os mesmos skills em vários caminhos (bundles de
plugin e diretórios por domínio). Ao achatar tudo em `.claude/skills/` foram
necessários estes ajustes:

| Ajuste | Detalhe |
| --- | --- |
| 12 duplicatas removidas | Cópias byte a byte idênticas do mesmo skill em caminhos diferentes; foi mantida uma de cada. |
| 4 skills renomeados | Nomes iguais com conteúdo diferente: `engineering-handoff` / `productivity-handoff` e `agenthub-run` / `autoresearch-agent-run`. |
| `pw` → `playwright-pro` | O diretório de origem não batia com o `name` do frontmatter. |
| 1 skill de exemplo omitido | `skill-tester/assets/sample-skill` é fixture interno de outro skill e continua dentro dele. |

O campo `name` do frontmatter foi alinhado ao nome do diretório instalado em
todos os casos. Nenhum outro conteúdo foi alterado.

## Atualizar

```bash
git clone --depth 1 https://github.com/alirezarezvani/claude-skills.git /tmp/claude-skills
# recopiar os diretórios de skills desejados para .claude/skills/
```

Alternativa nativa, sem versionar os arquivos neste repositório:

```
/plugin marketplace add alirezarezvani/claude-skills
/plugin install <bundle>@claude-code-skills
```
