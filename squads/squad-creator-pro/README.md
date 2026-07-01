# Squad Creator Pro

> Toolkit de autoria de squads AIOX — analisar, projetar, criar, estender, validar, migrar e publicar squads.

## O que é este squad

`squad-creator-pro` empacota o agente **`squad-creator`** (Craft 🏗️) e suas tasks
como um squad **autocontido** no formato AIOX 2.1 (task-first), pronto para ser
copiado/distribuído para dentro de qualquer projeto AIOX.

> **Escopo — leia antes de usar:** este squad empacota o toolkit **open-core** do
> `squad-creator` (agente + tasks que já existem em `.aiox-core/development/`).
> Ele **não** contém os internos proprietários distribuídos via o pacote
> `@aiox-squads/pro` ou o submódulo privado `pro/`. Se você tem licença Pro, o
> carregamento condicional continua sendo feito por `bin/utils/pro-detector.js`.

## Instalação

Copie a pasta do squad para o diretório `squads/` do seu projeto:

```bash
cp -r squads/squad-creator-pro /seu-projeto/squads/squad-creator-pro
```

Substitua `/seu-projeto` pelo caminho real do seu projeto AIOX. Após copiar,
valide:

```bash
@squad-creator
*validate-squad ./squads/squad-creator-pro
```

## Conteúdo

| Componente | Arquivo |
|-----------|---------|
| Agente | `agents/squad-creator.md` |
| Task — analisar | `tasks/squad-creator-analyze.md` |
| Task — projetar | `tasks/squad-creator-design.md` |
| Task — criar | `tasks/squad-creator-create.md` |
| Task — estender | `tasks/squad-creator-extend.md` |
| Task — validar | `tasks/squad-creator-validate.md` |
| Task — migrar | `tasks/squad-creator-migrate.md` |
| Task — publicar | `tasks/squad-creator-publish.md` |
| Task — listar | `tasks/squad-creator-list.md` |
| Task — baixar | `tasks/squad-creator-download.md` |
| Task — sync IDE command | `tasks/squad-creator-sync-ide-command.md` |
| Task — sync Synkra | `tasks/squad-creator-sync-synkra.md` |

## Uso

Ative o agente e use os comandos com prefixo `*`:

```bash
@squad-creator
*help              # Listar comandos disponíveis
*create-squad      # Criar novo squad
*validate-squad    # Validar squad contra o schema 2.1
*migrate-squad     # Migrar squad legado (config.yaml) para 2.1 (squad.yaml)
*publish-squad     # Publicar squad
```

## Manifesto

O manifesto `squad.yaml` segue o schema oficial em
`.aiox-core/schemas/squad-schema.json` (task-first: `components.tasks` como
ponto de entrada primário).

## Referências

- Guia de desenvolvimento de squad: `docs/pt/guides/squads-guide.md`
- Guia de migração de squad: `docs/pt/guides/squad-migration.md`
- Agente original: `.aiox-core/development/agents/squad-creator.md`
- Detecção Pro: `bin/utils/pro-detector.js`

---

**Versão:** 1.0.0 | **Formato:** AIOX 2.1 (task-first) | **Licença:** UNLICENSED
