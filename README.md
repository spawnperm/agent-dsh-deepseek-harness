# DeepSeek Harness (dsh) — Autonomous Coding Agent

**Статус**: ✅ Активен | **Версия**: 0.3.0-rc.4 | **Провайдер**: RouterAI via pi-ai adapter

## Назначение
Headless CLI агент для автоматизации кодинг-задач: написание/анализ/рефакторинг Python кода, выполнение bash команд, работа с файловой системой. Интегрирован с RouterAI (600+ моделей).

## Skills
This repository contains agent-specific skills under `skills/`:
- `dsh-headless-coding`: batch coding automation without interactive TUI

Shared cross-agent skills (knowledge-base, mermaid-diagrams-charts, office-documents, etc.) reside in the central [metaverse](https://github.com/spawnperm/metaverse) repository following the skill ownership principle documented in [agents-catalog.md](https://github.com/spawnperm/metaverse/blob/main/docs/agents-catalog.md).

## Быстрый старт
```bash
npm i -g @deepseek-ai/dsh@latest
export ROUTERAI_API_KEY="your-key"
dsh headless "напиши функцию быстрой сортировки"
```

## Конфигурация
See `config/dsh-cordis-patch.yml` for RouterAI provider setup with deepseek-v4-flash default model.

## Интеграция с экосистемой
- Центральный каталог: [metaverse/docs/agents-catalog.md](https://github.com/spawnperm/metaverse/blob/main/docs/agents-catalog.md)
- Health-check: `wiki-health --agent dsh`
- Wiki knowledge: reads ~/UnslothWiki/solutions/ before complex tasks

---
*External agent integrated into Unsloth Studio ecosystem.*
