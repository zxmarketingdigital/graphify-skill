# graphify-skill

Skill `/graphify` do ZX Control — transforma qualquer pasta (código, docs, papers, imagens) em um **knowledge graph** navegável com detecção de comunidades e trilha de auditoria. Saídas: HTML interativo, JSON pronto pra GraphRAG e `GRAPH_REPORT.md`.

**Por que existe:** economiza 60–90% de tokens em perguntas sobre projetos — o Claude consulta o grafo pré-indexado em vez de reler arquivos.

## Instalação

Via Claude Code:

```
/skill install https://github.com/zxmarketingdigital/graphify-skill
```

Ou manual (copiar pra `~/.claude/skills/graphify/`):

```bash
git clone https://github.com/zxmarketingdigital/graphify-skill.git
mkdir -p ~/.claude/skills/graphify
cp graphify-skill/SKILL.md graphify-skill/reference.md graphify-skill/.graphify_version ~/.claude/skills/graphify/
```

> No Setup Semana 4 do ZX Control a skill já vem embutida e é instalada automaticamente — este repo é a fonte canônica / fallback.

## Uso

```
/graphify [path]            # pipeline completo → ./graphify-out/
/graphify [path] --update   # re-extrai só arquivos alterados
/graphify query "<pergunta>"
```

Pipeline detalhado, flags e subcomandos em **`reference.md`**.
