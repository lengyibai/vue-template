# PixiJS 开发规范

本规范适用于项目中的 PixiJS 页面、组件、场景和业务模块。文中的目录路径以采用 PixiJS 的项目源码为例。代码示例中的业务模块、尺寸和状态字段按实际项目选用。

## 目录规范

### 页面归属

- 完整页面统一放在 `src/screen`，每个页面使用独立目录，例如 `存档`、`鱼塘`；按页面归属组织，不将这些目录作为多个页面的分类目录。
- 页面目录只直接放置一个 `index.ts` 文件，作为页面入口与组合实现；页面专属组件或部件放入该页面的 `ui` 目录。
- 页面负责组合自身界面和场景能力。地图、实体行为、资源缓存等底层能力仍归属 `engine` 或 `features`，不因页面使用而整体迁入页面目录。

### 子部件递归组织

- 每个组件或部件使用独立目录，目录内只直接放置一个 `index.ts` 文件。
- 部件需要拆出专属子部件或组件时，在自身目录下创建 `ui`，子部件继续采用 `index.ts + ui/` 结构，逐层递归。
- 仅在职责或复杂度需要时拆分，不为满足目录形式强制创建空 `ui` 或增加无实际职责的层级。

### Features 目录模板

- `src/features` 按业务领域组织，不使用统一入口汇总导出；调用方直接从定义模块导入。
- 实体型功能以 `主体.ts` 为核心，按实际职责增加 `行为/`、`运行时/`、`渲染/` 或 `预览/`。
- 系统型功能使用职责明确的管理器或控制器，并仅在存在可复用纯函数时增加 `工具函数.ts`。
- 效果型功能使用具名图层或效果实现，纹理、噪声等生成逻辑仅在能够独立测试或复用时拆出。
- 工作流型功能使用 `业务.ts`、`显示.ts`；缺少其中某项职责时不创建占位文件。
- 功能实现不使用含义不明确的 `index.ts`，不创建空文件、空目录或单文件转发目录。小文件只有在职责相同且总是共同变化时合并，不按文件行数机械整理。
- 跨领域复用的几何、空间和渲染基础能力归入 `engine`，不得从另一个业务领域的内部目录借用通用算法。

### 三维模型目录

- 三维模型源码集中在 src/model，按植物、树木、动物、玩家、载具和工具归类。模型包含构造顶点、网格、部件和服装的实现。调用方直接导入定义模块。
- 图层、动画驱动和碰撞逻辑位于原功能目录。通用渲染及深度处理位于 engine，二维造型、投影栅格化和图集生成位于 baking。

### Config 目录模板

- `src/config` 集中存放业务静态配置。一级目录按业务大类划分，二级目录对应具体业务领域，领域内按实际职责保留子目录。同类文件按业务名称归组，领域通用配置直接放在领域目录下。
- 除独立模拟工程 `src/simulation` 外，`src` 其他目录不保留 `配置.ts` 或其他配置命名模块；模拟工程继续就近维护自身配置。
- `src/features` 不保留 `配置.ts`、`外观配置.ts` 或专用配置目录。配置依赖的类型、工具和派生常量仍直接从其定义模块导入。
- 配置文件保持现有职责粒度，不因集中归类而按大领域合并；领域根配置使用 `配置.ts`，子功能使用 `钓鱼.ts`、`鱼运行时.ts` 等具体业务名称。

### 共用组件

- 多个同目录部件共用的组件，在这些部件的同级目录下创建 `common` 存放，不放入其中某个使用方的专属 `ui`。
- `common` 是共用组件的容纳目录；其中每个组件使用独立目录，并遵循 `index.ts + ui/` 的递归规则，不要求 `common` 自身创建入口文件。
- 不同层级的部件需要共用时，将组件放入最近共同所属层的 `common`，避免复制实现或将局部共用组件提升为全局组件。
- 跨页面共用的通用组件保留在 `src/ui`，页面专属组件不放入全局目录。

### 结构示例

```text
src/screen/
├─ 存档/
│  ├─ index.ts
│  └─ ui/
│     └─ 存档列表/
│        ├─ index.ts
│        └─ ui/
│           └─ 存档卡片/
│              └─ index.ts
└─ 鱼塘/
   ├─ index.ts
   └─ ui/
      ├─ 工具栏/
      │  ├─ index.ts
      │  └─ ui/
      │     ├─ 投放按钮/
      │     │  └─ index.ts
      │     ├─ 钓鱼按钮/
      │     │  └─ index.ts
      │     └─ common/
      │        └─ 操作提示/
      │           └─ index.ts
      ├─ 状态栏/
      │  └─ index.ts
      └─ common/
         └─ 图标按钮/
            └─ index.ts
```

- `图标按钮` 由同级的 `工具栏`、`状态栏` 共用。
- `操作提示` 由同级的 `投放按钮`、`钓鱼按钮` 共用。
- 示例名称用于说明归属，实际按页面和部件职责命名。本规范不要求顺带迁移与当前任务无关的历史目录。

## 代码风格示例

本规范用于约束页面、弹窗、HUD 和普通业务组件的代码组织方式。目标不是让代码最短，而是让维护者从上到下阅读时，能够直接看到界面结构、状态来源、布局方式和释放路径。

示例保留人工编写代码的直接性，同时要求类型安全、事件按需触发、监听对称释放。不得照搬示例中的业务名称或固定尺寸。

### 完整示例

```ts
import { Container, type IDestroyOptions } from "pixi.js";

import { FooterBar } from "./ui/FooterBar";
import { GameList } from "./ui/GameList";
import { HeaderBar } from "./ui/HeaderBar";
import { NoticePanel } from "./ui/NoticePanel";

import { $uiObs } from "@/store/界面";
import { readUiViewport } from "@/ui/界面运行时";

/** @description 大厅页面，按视觉顺序组合顶部、主体、公告和底栏 */
export class HallScreen extends Container {
  /** 顶部导航 */
  private readonly _header: HeaderBar;
  /** 游戏列表 */
  private readonly _gameList: GameList;
  /** 右侧公告 */
  private readonly _notice: NoticePanel;
  /** 底部信息栏 */
  private readonly _footer: FooterBar;
  /** 页面订阅释放函数 */
  private readonly _disposeList: Array<() => void> = [];

  /** @description 按玩家看到的顺序创建页面内容并绑定动态更新 */
  constructor() {
    super();

    this.sortableChildren = true;

    //顶部栏
    this._header = new HeaderBar();
    this._header.zIndex = 3;
    this.addChild(this._header);

    //游戏列表
    this._gameList = new GameList();
    this._gameList.zIndex = 2;
    this.addChild(this._gameList);

    //公告
    this._notice = new NoticePanel();
    this._notice.zIndex = 4;
    this.addChild(this._notice);

    //底部栏
    this._footer = new FooterBar();
    this._footer.zIndex = 1;
    this.addChild(this._footer);

    this._disposeList.push($uiObs.onValue("viewportRevision", () => this._layout(), false));
    this._disposeList.push(
      $uiObs.onValue("inputBlocked", (blocked) => {
        this.interactiveChildren = !blocked;
      }),
    );

    this._layout();
  }

  /** @description 根据安全区集中排列页面直属区块 */
  private _layout() {
    const { width, height, inset } = readUiViewport();
    const contentLeft = inset.left + 24;
    const contentRight = width - inset.right - 24;

    this._header.position.set(contentLeft, inset.top + 20);
    this._gameList.position.set(contentLeft, inset.top + 116);
    this._gameList.resize(contentRight - contentLeft - 320, height - inset.top - inset.bottom - 188);

    this._notice.position.set(contentRight - 288, inset.top + 116);
    this._notice.resize(288, height - inset.top - inset.bottom - 188);

    this._footer.position.set(contentLeft, height - inset.bottom - 52);
    this._footer.resize(contentRight - contentLeft);
  }

  /** @description 先释放页面订阅，再销毁显示树 */
  override destroy(options?: IDestroyOptions | boolean) {
    if (this.destroyed) return;

    for (const dispose of this._disposeList) dispose();
    this._disposeList.length = 0;
    super.destroy(options ?? { children: true });
  }
}
```

这个示例有意保留以下特征：

- 构造函数按顶部、主体、公告、底栏的视觉顺序展开。
- class 属性区只声明成员类型，固定实例统一在构造函数中创建，不写 `private _panel = new Panel()`。
- 每个实例的创建、配置、事件和挂载连续写在一起，像组合式 API 一样按相关度组织，不按代码类型集中排列。
- 只有依赖多个实例的组合操作放在相关实例组之后，不把简单组装拆成多个私有工厂。
- 只有 `_layout()` 和 `destroy()` 需要再次访问的节点才成为属性。
- 直属区块的坐标只由 `_layout()` 修改，resize 订阅只负责触发布局。
- 订阅在哪里持有，就在哪里释放；不依赖外部调用方猜测清理顺序。

### 推荐写法与过度设计

#### 直接表达当前需求

```ts
const shop = new ShopPanel(port);
shop.position.set(layout.x, layout.y);
this.addChild(shop);
```

如果 `ShopPanel` 只有一个明确宿主，调用方可以直接传入真实依赖。不要仅为了“解耦”增加没有第二个实现的 `ShopPanelPortAdapter`、`ShopPanelFactory` 和转发服务。

#### 固定实例只在构造函数创建

```ts
class ShopScreen extends Container {
  /** 商品列表 */
  private readonly _list: ShopList;

  /** @description 创建商店页面 */
  constructor() {
    super();
    this._list = new ShopList();
    this.addChild(this._list);
  }
}
```

不要写成 `private readonly _list = new ShopList()`。属性区用于快速查看成员结构，构造函数用于按实际组装顺序查看实例创建、配置和挂载。运行时数据变化产生的动态列表项可以在对应更新方法中创建，但固定成员不得借此绕过构造函数。

#### 实例相关代码连续排列

```ts
this._list = new ShopList();
this._list.position.set(24, 96);
this._list.on("select", this._selectItem);
this.addChild(this._list);

this._detail = new ShopDetail();
this._detail.position.set(640, 96);
this.addChild(this._detail);
```

一个实例创建后，紧接着完成它的样式、事件、子节点、挂载和一次性配置，再开始下一个实例。不要先集中 `new` 所有实例，再分别写一段坐标、一段事件和一段 `addChild()`；那种按代码类别排列的写法会拆散同一实例的完整上下文。只有确实需要同时引用多个实例的组合操作，才放在这些实例组之后。

#### 只抽出真实重复或独立复杂度

```ts
const cardWidth = (availableWidth - gap * (columns - 1)) / columns;
```

只在多个页面共同使用同一套列数规则，或算法包含需要独立测试的边界时，才提取为公共网格计算。单个页面的一次简单计算留在 `_layout()` 中更容易阅读。

#### 不维护可推导状态

```ts
const insufficient = balance < price * count;
```

不要同时维护 `totalPrice`、`canBuy` 和 `insufficient` 三份可由现有状态得到的可变字段。需要展示时直接计算，只有昂贵计算才考虑缓存。

#### 不为不可能状态堆叠保护

构造函数已经创建且类型声明为必需的节点，后续方法直接使用。只有异步任务可能跨越销毁、外部数据不可信或接口明确允许为空时，才增加取消和空值分支。

### 判断清单

写完一个页面或组件后，按顺序检查：

1. 从构造函数向下阅读，能否直接看出界面的主要区块和顺序？
2. class 属性声明处是否只声明类型和简单状态，所有固定实例都在构造函数中创建？
3. 每个实例的创建、配置、事件和挂载是否连续排列，而不是按代码类别拆散？
4. 只使用一次的对象是否仍是局部变量，而不是无意义的 class 属性？
5. 同一层级的位置计算是否集中在一个布局入口？
6. 每个接口、适配器、工具函数和公共组件是否解决了已经存在的问题？
7. 动态状态是否来自唯一数据源，而不是手动同步多个副本？
8. 事件、订阅、Ticker 和计时器是否都有相邻职责中的释放路径？
9. 注释是否解释业务边界和原因，而不是重复下一行代码？
10. 为响应式、异步和销毁增加的分支是否对应真实可发生的状态？

任一问题需要跨越多个文件才能回答时，先考虑减少中间层或重新划分状态所有权，而不是继续补充注释。

### 存量代码整改路线

存量整改按以下顺序进行，每次只处理一个能够独立验证的职责闭环：

1. **页面与弹窗**：恢复视觉顺序，集中根布局，删除只服务单一调用方的工厂、端口和转发层。
2. **HUD 与复杂交互**：按可见区域拆分状态所有权，合并散落的布局回调，保留真实的输入互斥和安全区逻辑。
3. **控制器与管理器**：分离独立业务流程和生命周期，减少重复状态、布尔锁与无法到达的防御分支。
4. **渲染与批次**：只拆能够独立测试或复用的几何、缓存和提交算法，不因文件较长破坏连续的渲染流程。
5. **大型类型与配置**：按稳定业务领域拆分，保持调用方直接从定义模块导入，不建立汇总转发入口。

每批整改必须先记录当前行为并补齐对应测试，再调整结构。验证范围包括相关单元测试、类型检查、定向 ESLint 和 `git diff --check`。执行命令遵循根目录 `AGENTS.md` 的限制，测试须经用户明确授权。涉及玩家界面且用户明确要求浏览器验收时，检查目标尺寸和语言。不得在结构整改中顺带修改数值平衡、交互规则、存档字段或视觉设计。
