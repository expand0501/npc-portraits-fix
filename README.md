# NPC Portraits Fix

A mod for **S.T.A.L.K.E.R. Anomaly G.A.M.M.A.** by Expand.

**[Download the latest version](https://github.com/expand0501/npc-portraits-fix/releases/latest)** · [Русский](#русский)

Dux's Innemurable Characters Kit (part of GAMMA) adds over 2000 new NPC looks, but most of them have no portrait:
dialogs, the PDA contacts list and the PDA taskboard show a faction emblem instead of a face. This mod gives each of
those looks the closest existing portrait of the same faction.

## Features

- About 2300 NPC looks get a face instead of the faction emblem, everywhere the game shows a portrait.
- Picked per model: same faction, same head type where possible (open face, gas mask, exoskeleton), then similar
  outfit and rank. Faces are approximate: they come from other NPCs, not from the exact model.
- Renegades also use bandit portraits and ISG also uses military portraits, as vanilla Anomaly does.
- NPCs that already have a real portrait are not touched. No files of Dux's kit or GAMMA are replaced.
- Works on existing saves; no cost while playing (the swap happens once, when the game loads NPC profiles).

## Installation (Mod Organizer 2)

1. Install the zip from [Releases](https://github.com/expand0501/npc-portraits-fix/releases) as a new mod.
   Load order does not matter.
2. Restart the game (the game reads NPC profiles once per run).

Requires GAMMA's modded exes. No MCM options: remove the mod to get the emblems back.
Changes per version: [`CHANGELOG.md`](CHANGELOG.md).

## Bug reports

Open an [issue](https://github.com/expand0501/npc-portraits-fix/issues) with the lines containing `[DNP]` from
`Anomaly\appdata\logs\xray_*.log` and, for a wrong face, a screenshot and the NPC's faction.

## Credits

- DuxFortis: Dux's Innemurable Characters Kit.
- The authors of the portraits used here (vanilla Anomaly, GAMMA and their portrait mods).
- themrdemonized: modded exes and DXML, which provide the profile hook.

## License

[CC BY-NC-SA 4.0](LICENSE): you may share and change this mod, including in modpacks, if you credit Expand,
do not use it commercially and keep the same license.

---

## Русский

Мод для **S.T.A.L.K.E.R. Anomaly G.A.M.M.A.**, автор Expand.

**[Скачать последнюю версию](https://github.com/expand0501/npc-portraits-fix/releases/latest)**

Dux's Innemurable Characters Kit (входит в GAMMA) добавляет более 2000 новых обликов NPC, но у большинства из них
нет портрета: в диалогах, контактах КПК и на доске заданий КПК вместо лица показывается эмблема группировки. Этот мод
даёт каждому такому облику ближайший существующий портрет той же группировки.

### Возможности

- Около 2300 обликов NPC получают лицо вместо эмблемы группировки везде, где игра показывает портрет.
- Подбор по модели: та же группировка, по возможности тот же тип головы (открытое лицо, противогаз, экзоскелет),
  затем похожая броня и ранг. Лица примерные: они взяты у других NPC, а не сняты с самой модели.
- Ренегаты также получают портреты бандитов, а ISG - портреты военных, как в оригинальной Anomaly.
- NPC с настоящим портретом не меняются. Файлы набора Dux и GAMMA не заменяются.
- Работает на старых сохранениях и ничего не стоит во время игры (замена происходит один раз при загрузке профилей NPC).

### Установка (Mod Organizer 2)

1. Установите zip из [Releases](https://github.com/expand0501/npc-portraits-fix/releases) как новый мод.
   Порядок загрузки не важен.
2. Перезапустите игру (игра читает профили NPC один раз за запуск).

Нужны модифицированные exe GAMMA (modded exes). Настроек в MCM нет: чтобы вернуть эмблемы, удалите мод.

### Сообщить об ошибке

Создайте [issue](https://github.com/expand0501/npc-portraits-fix/issues) и приложите строки с `[DNP]` из
`Anomaly\appdata\logs\xray_*.log`, а для неверного лица - скриншот и группировку NPC.

### Лицензия

[CC BY-NC-SA 4.0](LICENSE): мод можно распространять и изменять, в том числе включать в сборки, если указать
автора (Expand), не использовать его в коммерческих целях и сохранить ту же лицензию.
