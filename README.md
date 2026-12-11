# P2P · Prototype to Product

P2P е умение за Codex, което води UI задача от кратко задание през интерактивни прототипи до избран вариант, интеграционен план и реализация след изрично разрешение.

## Зависимости

Нужни са Codex и Node.js 22.20 или по-нов. P2P използва три отделно инсталирани зависимости.

1. **Impeccable** задава визуалната рамка и води доработката. Изпълни `npx impeccable install` и избери Codex. [Инструкции за Impeccable](https://impeccable.style/docs).
2. **Ponytail** помага за избор на най-малката реализация, която покрива заданието и проверките. Добави го с `codex plugin marketplace add DietrichGebert/ponytail` и `codex plugin add ponytail@ponytail`. [Инструкции за Ponytail в Codex](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md#codex).
3. **Superpowers** се използва при планиране, проверка и интеграция. Инсталирай **Superpowers** от **Plugins** в Codex или от `/plugins` в Codex CLI. [Инструкции за Superpowers в Codex](https://github.com/obra/superpowers#codex-app).

## Инсталиране на P2P

```powershell
npx skills add dvem4e/prototype-2-product --skill p2p --agent codex --global
```

Отвори нов Codex чат в проекта. Стартирай нова задача с `$p2p init`, например:

```text
$p2p init Три варианта за екран за проследяване на поръчка в стила на проекта.
```

Използвай `$p2p`, за да продължиш текуща задача. При липсваща зависимост P2P посочва кое умение е нужно за текущия етап.

[Работен процес](skills/p2p/SKILL.md) · [Ръководство за интеграционния план](skills/p2p/references/integration-plan.md)
