# EngEnd Design Skill

Скилл для Claude Code, который помогает собирать интерфейсы EngEnd из компонентов существующей дизайн-системы.

- [Дизайн-система Figma](https://www.figma.com/design/6jqS0JyFSslX7tG6YOUc1i?node-id=30-587)
- [Веб-макеты EngEnd](https://www.figma.com/design/6jqS0JyFSslX7tG6YOUc1i?node-id=33-136)
- [Правила скилла](plugins/engend/skills/design/SKILL.md)

## Установка в Claude Code

```text
/plugin marketplace add erasyldoshan-netizen/engend-plugins
/plugin install engend@engend-marketplace
```

Для сборки макетов подключите Figma к Claude и откройте файл с правом редактирования. Пример задания для проверки:

> /engend:design Собери экран «Урок на доске» для Make / Do / Take. Покажи вопрос, три варианта ответа и состояние после нажатия «Показать ответ». Используй компоненты EngEnd.
