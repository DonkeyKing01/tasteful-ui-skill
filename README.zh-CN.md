# Tasteful UI 3.1

[English](README.md) · **中文** · [安装](#安装) · [示例](docs/README.md) · [Skill 原文](tasteful-ui/SKILL.md)

给 Codex 和 Claude Code 用的前端设计 Skill。可以交给它一张已有页面、一份设计需求，或两张待选截图。它会检查画面重点与实际操作，判断哪些细节值得保留、哪一处改动最有用。

<table>
  <tr><th width="50%">直接生成</th><th width="50%">使用 Tasteful UI 3.1</th></tr>
  <tr>
    <td><a href="docs/examples/cinema-direct.jpg"><img src="docs/examples/cinema-direct.jpg" alt="Soft Focus 影院，黑色背景上的三张风景海报"></a></td>
    <td><a href="docs/examples/cinema-skill.jpg"><img src="docs/examples/cinema-skill.jpg" alt="Soft Focus 影院，楼梯、眼睛和黑猫构成三张带片名的海报"></a></td>
  </tr>
</table>

**Soft Focus 影院**。同一份排片需求，右侧用楼梯、眼睛和黑猫让三部电影各有辨识度。左侧的亮绿色场次时间更容易扫读。[手机首屏](docs/examples/cinema-phone.jpg) · [查看收藏](docs/examples/cinema-active.jpg)

## 安装

把仓库里的 `tasteful-ui` 文件夹复制到对应工具的技能目录。升级时先将旧版文件夹移到技能目录外备份。

```sh
git clone https://github.com/DonkeyKing01/tasteful-ui-skill.git
cd tasteful-ui-skill
mkdir -p ~/.codex/skills
cp -R tasteful-ui ~/.codex/skills/
```

Claude Code 的目标目录为 `~/.claude/skills/`。Windows 用户可在仓库根目录运行以下 PowerShell 命令。

```powershell
New-Item -ItemType Directory -Force "$HOME/.codex/skills" | Out-Null
Copy-Item -Recurse -LiteralPath ./tasteful-ui -Destination "$HOME/.codex/skills/"
```

## 用法

Codex 用 `$tasteful-ui` 调用，Claude Code 用 `/tasteful-ui` 调用。

```text
$tasteful-ui 重做当前的项目列表，保留已有筛选和快捷键。用真实的最长标题检查手机布局。

$tasteful-ui 只评这两版截图，保持文件原样。哪版更好看？你会选哪版上线？指出最值得动的一处。
```

## 3.1 改了什么

- **保留首稿的优点。** 构图拿不准时，针对有分歧的区域试另一版。方向明确时，把精力用在最容易出错的操作上。
- **根据内容选重点。** 图片看裁切后能否读懂主体关系，表格看同类数值能否纵向对比，操作页面看用户能否在做决定的位置直接动手。
- **看实际使用效果。** 浏览器可用时，检查桌面和手机画面，走完主要操作再返回。说清楚改动带来的收益和代价。

[主指令](tasteful-ui/SKILL.md)可以独立使用。遇到具体设计问题时，再按需查看[构图练习](tasteful-ui/references/art-direction.md)和 [68 份风格参考](tasteful-ui/references/catalog.md)。

## 回笼面包店

<table>
  <tr><th width="50%">直接生成</th><th width="50%">使用 Tasteful UI 3.1</th></tr>
  <tr>
    <td><a href="docs/examples/bakery-direct.jpg"><img src="docs/examples/bakery-direct.jpg" alt="回笼面包店，面包列表和预订单并排"></a></td>
    <td><a href="docs/examples/bakery-skill.jpg"><img src="docs/examples/bakery-skill.jpg" alt="回笼面包店，暖黄招牌、四款手绘面包和售罄印章"></a></td>
  </tr>
</table>

右侧把招牌、面包和售罄章画成一套手绘图形。手机上可以同屏核对数量、自取时段和合计。[手机首屏](docs/examples/bakery-phone.jpg) · [选择两份后](docs/examples/bakery-active.jpg)

两组示例均选自 GPT-6.3 Astra 的实际生成结果，每次独立生成文案和图形。[原始需求与往期示例](docs/README.md)

## 来源与许可

风格参考受 [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 启发。早期流程参考 [Google DESIGN.md](https://github.com/google-labs-code/design.md)、[21st.dev](https://21st.dev/) 和 [Refactoring UI](https://www.refactoringui.com/)。

[MIT 许可](LICENSE)
