# 版画赛博废土风格画

一个 Codex Skill，用暖白纸底、靛蓝刻线和朱红套色创作赛博废土插画。支持生成新图、迭代已有画面，以及输出可交给生图工具的提示词。

## 标准效果

![朱红夹克拾荒者站在积水电车站与修理摊之间](cyber-wasteland-character.png)

以上是该技能的视觉标准。人物全身居中略偏下，左侧旧电车与右侧修理街区形成对照，轨道和倒影引向远处断桥与通讯塔。暖白纸底保留亮面，靛蓝排线刻出材质，朱红从衣装延伸到信号灯和水面。

### 新版生成示例

| 潮闸抢修 · 横幅 3:2 | 地下种子库 · 方幅 1:1 | 峡谷索道 · 竖幅 2:3 |
| --- | --- | --- |
| [![维修工蹲姿操作潮闸阀轮](cyber-wasteland-tidegate.png)](cyber-wasteland-tidegate.png) | [![拾荒者坐在箱子上检查种子瓶](cyber-wasteland-greenhouse.png)](cyber-wasteland-greenhouse.png) | [![信使在索道峡谷攀爬梯架](cyber-wasteland-cableway.png)](cyber-wasteland-cableway.png) |
| 低重心抢修动作，海堤和潮水横向展开。 | 坐姿检视种子瓶，环形抽屉与楼梯构成室内纵深。 | 攀爬动作和斜向梯架，缆车与山城拉开高差。 |

## 安装

下载仓库 ZIP 并解压。在解压后的根目录运行：

```sh
skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/cyber-wasteland-print"
mkdir -p "$skill_dir"
cp SKILL.md cyber-wasteland-character.png "$skill_dir/"
```

从旧版升级时，可以用新版目录替换旧的 `chinese-landscape-print` 技能目录。新版调用名为 `$cyber-wasteland-print`。

## 使用

在 Codex 中输入技能名，再描述你要画的角色和地点。直接出图或修图需要当前环境提供图片工具。

```text
用 $cyber-wasteland-print 画一张 2:3 竖版废土插画。
红夹克拾荒者全身居中略偏下，回望淹水的旧站台。
左侧停着废弃电车，右侧是机械修理摊，远处有断桥和通讯塔。
保留暖白纸底、靛蓝刻线和朱红套色。
```

也可以附上一张图片，指定要改的人物比例、服装、义体或街景。只需要生图提示词时，在请求中注明即可。

[查看完整技能规则](SKILL.md)
