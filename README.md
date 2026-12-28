# The Sims 4 Legacy Tree Manager / 模拟人生4 十代挑战族谱管理器

[![Website](https://img.shields.io/website?url=https%3A%2F%2Fdaisukez665.github.io%2FSims4-legacy-tree%2F&label=website)](https://daisukez665.github.io/Sims4-legacy-tree/)
[![Last commit](https://img.shields.io/github/last-commit/Daisukez665/Sims4-legacy-tree)](https://github.com/Daisukez665/Sims4-legacy-tree/commits/main)

**Website / 网页地址: https://daisukez665.github.io/Sims4-legacy-tree/**

[English](#english) | [中文](#中文)

---

## English

A web tool for The Sims 4 legacy challenge. The game removes Sims who died long ago, so a long legacy loses its early generations. This tool reads your saves over time and keeps everyone in one family archive. Set a founder, mark each heir, and see the whole line.

Everything runs locally in your browser. Your save files are never uploaded.

### Features

- **Family archive.** Each save you read is merged into one archive. Dead Sims and Sims the game removes stay in it. You can read several old backups at once to bring back earlier Sims.
- **New saves.** If you move your family into a new save through the Gallery library, the tool lists Sims who may be the same people and lets you choose which to merge. Days in the new save continue after the last day in the archive.
- **Game days.** The archive records the game day each Sim died and the day each life stage began. Sims first seen as newborns or infants get an exact birth day. You can also enter birth and death days by hand.
- **Founder, generations and heirs.** Set the founder, and every descendant gets a generation number. Mark one heir per generation. Founder and heirs have a gold border in the family tree.
- **Legacy view.** One row per generation, with the heir, partners, children, the other Sims in that generation and your own notes. Copy it as text or export it as a CSV table.
- **Notes.** Write a note for any Sim and for each generation.
- **Family tree, Sims list, households and matchmaking**, as in the save viewer.
- **GEDCOM export** with game days, generations, heirs and notes in each person's notes.

### How to use

1. Open the website.
2. Choose or drag in one or more save files. Save files are in `Documents\Electronic Arts\The Sims 4\saves\`. Backups such as `.ver0`, `.week.ver0` and `.month.ver0` can be read too.
3. In the **族谱** (Family Tree) tab, click the first Sim of your legacy, then click **设为始祖** (Set as founder) below the tree.
4. In the **传承** (Legacy) tab, mark the heir of each generation.
5. Read your save again after each play session, so the archive keeps up.

### Keep your archive safe

The archive is stored in your browser. Clearing browser data removes it, and it does not move to another device. Click **导出档案** (Export archive) now and then to save a `.json` copy. Use **导入档案** (Import archive) to load it back.

### Notes

- The game does not record real dates or birthdays. Days are game days counted by the save. A year is counted as 28 days, the default with seasons of 7 days.
- Career, trait and aspiration IDs are kept in the archive, but the game stores only numbers, so names are not shown yet.
- This is a fan made tool. It is not affiliated with or endorsed by Electronic Arts or Maxis.

### Related

- [Sims 4 Save Viewer](https://daisukez665.github.io/Sims4-family-tree/): family tree, Sims, lots and households of one save.

---

## 中文

一个模拟人生4 十代挑战用的网页工具。游戏会清除去世很久的小人，玩到后面，前几代就看不到了。这个工具把你每个阶段的存档都读进来，所有人都存进同一份家族档案。设好始祖，标出每代继承人，就能看到完整的传承。

所有处理都在你的浏览器本地完成，存档不会上传到任何地方。

### 功能

- **家族档案。** 每次读取的存档都会合并进档案。去世的和被游戏清除的小人都会留着。可以一次读多个旧备份，把以前的人补回来。
- **新存档。** 用资料库把家族搬进新存档时，工具会列出可能是同一个人的小人，由你勾选要合并哪些。新存档的天数会接着档案的最后一天往下算。
- **游戏天数。** 档案会记下每个小人去世的那一天，以及进入每个年龄段的那一天。第一次读到时还是新生儿或婴儿的小人，会有准确的出生日。出生天和去世天也可以手动填写。
- **始祖、代数和继承人。** 设好始祖后，每个后代都会标上第几代。每代可以标一个继承人。族谱里始祖和继承人用金色边框标出。
- **传承视图。** 每代一行，列出继承人、配偶、子女、本代其他人和你写的说明。可以复制成文字，或导出成 CSV 表格。
- **说明。** 可以给每个小人和每一代写说明。
- **族谱、小人列表、家庭和配对助手**，和存档查看器一样。
- **导出 GEDCOM**，游戏天数、代数、继承人和说明都会写进每个人的备注。

### 使用方法

1. 打开网页。
2. 选择或拖入一个或多个存档文件。存档在 `文档\Electronic Arts\The Sims 4\saves\` 文件夹里。`.ver0`、`.week.ver0`、`.month.ver0` 这些备份也能读。
3. 在 **族谱** 标签页点第一代的小人，再点族谱下面的 **设为始祖**。
4. 在 **传承** 标签页标出每一代的继承人。
5. 每次玩完都读一下存档，档案就会一直跟上。

### 保存好档案

档案存在浏览器里。清除浏览器数据会把它删掉，换设备也不会跟着走。请隔一段时间点 **导出档案**，存一份 `.json` 文件。需要时用 **导入档案** 读回来。

### 说明

- 游戏不记录真实日期，也不记生日。这里的天数是存档里的游戏天数。一年按 28 天算，也就是每季 7 天的默认设置。
- 职业、特征和抱负的编号已经存进档案，但游戏只存编号，所以暂时不显示名称。
- 本工具是玩家自制，与 Electronic Arts 和 Maxis 无关。

### 相关工具

- [模拟人生4 存档查看器](https://daisukez665.github.io/Sims4-family-tree/)：查看一个存档里的族谱、小人、用地和家庭。
