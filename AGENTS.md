# AGENTS.md — New-Begginings 开发指南

本文件给在本仓库干活的 AI 助手看。动手前先读完，尤其是「约定与红线」。

## 项目速览

- Minecraft（Spigot/Bukkit）插件，**Slimefun4 的 Addon**（附属插件），硬依赖 Slimefun，没有 Slimefun 就不加载。
- 内容主题：新增 Slimefun 物品分类「新生」（END_CRYSTAL 图标），围绕秘银（Mythril）矿脉与锻造、光辉（Radiant）/噩梦（Nightmare）两套后期装备、梦境之刃、熊猫火箭筒、末影珍珠发电机、噩梦生物等玩法。
- ⚠️ 拼写不统一是历史遗留，**不要顺手"修正"**：仓库目录 `New-Begginings`、artifactId `NewBeginnings`、plugin.yml 的 `name: NewBegginings`。改任何一个标识都可能破坏现有引用与玩家认知。

## 技术栈

- Java 16（`maven.compiler.source/target=16`），Maven 构建，无测试、无 CI、无前端。
- Spigot API `1.16.5-R0.1-SNAPSHOT`（provided）。
- CS-CoreLib、Slimefun4（均走 jitpack，provided 作用域；两者都**有意排除了** `cscorelib2` 和 `bstats-bukkit`，不要删这些 exclusion）。
- Maven 仓库：`spigot-repo`（hub.spigotmc.org）+ `jitpack.io`。

## 构建与产物

```bash
mvn clean package
```

- `defaultGoal` 已配为 `clean package`，直接 `mvn` 也行。
- 产物：`target/NewBeginnings v1.0.0.jar`（`finalName = ${project.name} v${project.version}`，未声明 `<name>` 时取 artifactId；注意中间有空格）。
- `plugin.yml` 的 `version: ${project.version}` 由资源过滤自动注入，**不要手改**。
- 部署：把 jar 丢进 1.16.x 服务端 `plugins/`，与 Slimefun4 共存启动。

## 代码结构

```
src/main/java/me/slimeyderp/newbeginnings/
├── NewBeginnings.java             # 插件主类（JavaPlugin + SlimefunAddon）
├── NewCategory.java               # Slimefun 物品分类「新生」
├── materials/
│   ├── ExtraItemStack.java        # 所有物品的 ItemStack 静态常量
│   ├── ExtraItems.java            # 所有 SlimefunItem / 自定义物品的静态定义
│   ├── ExtraRecipes.java          # 配方
│   └── ExtraRecipetellers.java    # 配方书（RecipeTeller）
├── armor_weapons/
│   ├── NonDisenchantableSlimefunItem.java  # 装备基类（防砂轮/铁砧祛魔）
│   ├── ElytraChestplate.java      # 鞘翅胸甲双向转换
│   ├── MythrilBlade.java / DreamNail.java / PandaBazooka.java
├── electricity/EnderPearlGenerator.java    # 末影珍珠发电机
├── tools/InfiniteFirework.java              # 无限烟花
├── tasks/PandaBazookaTask.java              # 定时任务
├── mobs/Nightmare.java                      # 自定义生物
├── resources/MythrilResource.java           # GEO 矿机资源
└── listeners/MainListener.java              # 事件监听注册入口
src/main/resources/
├── plugin.yml                    # 插件清单（main/author 勿改）
└── config.yml                    # 配置（目前只有 auto-update）
```

## 新增一个物品的标准流程

按这个顺序改，漏一步就注册不上或行为不对：

1. `ExtraItemStack` 加 ItemStack 常量；
2. 需要配方的在 `ExtraRecipes` 加配方；
3. 需要自定义行为的，在对应包新建类，继承 `NonDisenchantableSlimefunItem` 或合适的 Slimefun 基类；
4. `ExtraItems` 加静态定义（挂 `NewCategory.CUSTOM_CATEGORY` + `RecipeType` + 配方）；
5. `NewBeginnings.registerItems()` 里注册；
6. 需要预附魔的，在 `enchantItems()` 里加（**附魔在注册前完成**，主类已保证调用顺序）；
7. 需要研究点的，在 `registerResearches()` 加 `Research`；
8. 事件监听加在 `MainListener`。

主类 `onEnable()` 的执行链：`enchantItems()` → `registerItems()` → `registerResearches()` → `new MainListener(this)`。

## 约定与红线

- `pom.xml`：groupId 约定 `me.<作者名>`；动依赖前先看清上面的 exclusion。
- `plugin.yml`：`author: SlimeyDerp`、`main: me.slimeyderp.newbeginnings.NewBeginnings` **不可改**；`api-version: 1.14`。
- 代码注释风格随现有代码（英文短注释即可），不用强行写文档注释。
- 不要引入测试框架、CI、新构建插件——除非主人明确要求。
- **AI 不得自行启动任何浏览器/渲染引擎做验证**；本项目的验收手段只有 `mvn clean package` 编译通过 + 静态代码审查。真机玩法验证由主人在服务端目测。
- 提交权归主人：AI **不 commit、不 push、不改 git 历史**。工作区留到可通过验收的状态即可，可顺带给一条建议的提交信息。
- **改完即通知**：实质性改动完成且 `mvn clean package` 通过后，主动推一条 QQ 结论给主人（编译通过即推；涉及玩法表现的注明「待主人在服目测确认」）。

## 已知小坑

- `NewBeginnings.getInstance()` 在 `onEnable()` 里赋值，**类加载阶段的静态字段初始化拿不到实例**——`NewCategory` 这类静态常量类之所以能工作，是因为它在 `registerItems()` 调用链里才被首次触达。新增静态初始化时注意这个时序。
- CS-CoreLib 与 Slimefun4 都排除了 `cscorelib2`/`bstats-bukkit`，如果将来升级依赖版本，冲突会从这里冒出来。
- Slimefun 的 `RecipeType.NULL` 表示无配方（用于鞘翅胸甲的隐藏形态等场景），不是 bug。
