# 版画赛博废土风格画

一个 Codex Skill，用暖白纸底、靛蓝刻线和朱红套色创作赛博废土插画。支持生成新图、迭代已有画面，以及输出可交给生图工具的提示词。

## 标准效果

![朱红夹克拾荒者站在积水电车站与修理摊之间](cyber-wasteland-character.png)

以上是该技能的视觉标准。人物全身居中略偏下，左侧旧电车与右侧修理街区形成对照，轨道和倒影引向远处断桥与通讯塔。暖白纸底保留亮面，靛蓝排线刻出材质，朱红从衣装延伸到信号灯和水面。

### 新版生成示例

三张图以同一张标准图校准人物比例、靛蓝刻线和朱红套色，分别用潮闸、温室和索道构建不同的废土街景。

| 潮闸维修工 | 穹顶温室巡检员 | 高架索道信号员 |
| --- | --- | --- |
| [![潮闸维修工站在泵房与搁浅货船之间](cyber-wasteland-tidegate.png)](cyber-wasteland-tidegate.png) | [![巡检员站在破损温室的苗架与灌溉设施之间](cyber-wasteland-greenhouse.png)](cyber-wasteland-greenhouse.png) | [![信号员站在山城索道月台上](cyber-wasteland-cableway.png)](cyber-wasteland-cableway.png) |
| 盐蚀泵房、检修栈桥和搁浅货船。 | 水培苗架、旧玻璃穹顶与灌溉设备。 | 缆车车厢、维修平台和跨谷索道。 |

## 安装

下载仓库 ZIP 并解压。在解压后的根目录运行：

```sh
skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/chinese-landscape-print"
mkdir -p "$skill_dir"
cp SKILL.md cyber-wasteland-character.png "$skill_dir/"
```

已有同名技能时，复制会更新原有 `SKILL.md`。调用名仍为 `$chinese-landscape-print`。

## 使用

在 Codex 中输入技能名，再描述你要画的角色和地点。直接出图或修图需要当前环境提供图片工具。

```text
用 $chinese-landscape-print 画一张 2:3 竖版废土插画。
红夹克拾荒者全身居中略偏下，回望淹水的旧站台。
左侧停着废弃电车，右侧是机械修理摊，远处有断桥和通讯塔。
保留暖白纸底、靛蓝刻线和朱红套色。
```

也可以附上一张图片，指定要改的人物比例、服装、义体或街景。只需要生图提示词时，在请求中注明即可。

[查看完整技能规则](SKILL.md)
