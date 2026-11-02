# 追踪检查与示例

仅在相关问题需要更多细节时读取。本文件提供检查线索，不要求每次逐项执行。

## 来源与选择表达式

```js
const response = { count: 0, title: '', enabled: false };
const count = response.count ?? 10;  // 0
const title = response.title || '未命名'; // '未命名'
const enabled = response.enabled ?? true; // false
```

`??` 只在左值为 `null` 或 `undefined` 时使用右值；`||` 在左值为 falsy 时使用右值。
其他 falsy 值还包括 `NaN`、`0n`。可选链 `obj?.field` 在 `obj` 为空值时返回 `undefined`，本身不提供默认值。
对象属性缺失、值为 `null`、空字符串、零是不同输入，按实际表达式解释。
参数默认值及解构默认值只对 `undefined` 生效，不能套用 `||` 的规则。

```js
const title = response.title ?? cache.title ?? '未命名';
```

这里只能先确认静态优先级：非空值的响应字段优先，其次缓存，再次文案。
要说某次来自缓存，需要知道当时两个字段的值；要说页面显示该值，还需看到消费点。
“首次无缓存”只有在用户关心或代码确实涉及这一场景时才需要分析。

## 变量读写与跨组件通道

逆推来源前，先把目标变量的写入点找全，再判断观察时刻谁最后写入。在所属文件内一次 `rg -n` 拿全命中，按命中读片段。

**同一个变量，除了名字本身还要搜：**

| 范式 | 容易漏的读写形式 |
| --- | --- |
| Vue 2 Options | `this.x`、模板里的 `x`、字符串键（`watch: { 'form.x' }`、`$set(obj, 'x')`、`mapState(['x'])`）、`.sync` / `update:x`、mixins / extends 中的同名定义 |
| Vue 3 组合式 | `x.value`、模板中自动解包的 `x`、`toRefs` / `storeToRefs` 解构出的别名、`defineModel`、`defineExpose`、composable 返回值的重命名 |
| React Hooks | setter（`setX`）才是写入者、reducer 里对应的 action、`xRef.current`、自定义 hook 返回值的解构重命名、Context value |
| 通用 | 原地修改（`push` / `splice` / `sort` / `reverse` / `Object.assign(target, …)` / 属性赋值）；别名（`const list = this.rows` 与原数组同一引用）；副本（`{ ...form }` 改了不会回写原对象） |

**跨组件找另一端：** 名字常在边界改变，按通道搜对端，不按原名硬搜。

| 通道 | 搜什么 |
| --- | --- |
| props | 父模板的 `:propName` 与 kebab-case `:prop-name`、JSX `propName=`；子组件里的 prop 名可能和父级变量名完全不同；prop 默认值只在父级未传或传 `undefined` 时生效 |
| 事件 / 回调 | `$emit('evt')` ↔ `@evt` / `v-on:evt`；React 的 `onXxx` prop ↔ 子组件内的调用处 |
| v-model | Vue 2：`value` + `input`（或组件 `model` 选项）、`.sync` → `update:x`；Vue 3：`modelValue` + `update:modelValue`，`v-model:x` → `x` + `update:x` |
| provide / inject、Context | 注入 key（字符串或 Symbol）、Provider 的 value |
| store | 模块命名空间 + state / getter / mutation / action 名；`mapXxx`、`useStore`、`storeToRefs`、`useSelector` |
| 父调子方法 | `$refs.x.method()`、`ref.current.method()` ↔ `defineExpose` / `useImperativeHandle` |
| 事件总线、全局 | 事件名字符串（`$on` / `emit` / mitt）、`window.x`、storage key |
| 路由 | query / params 名、`$route.query.x`、`useSearchParams` |
| 作用域插槽 | `v-slot="{ row }"`、`#default="scope"` 暴露的字段 |

没有 import 却能用的标识符，查自动导入配置与声明文件（如 `auto-imports.d.ts`、`components.d.ts`）、全局注册（`Vue.component`、`app.component`、`Vue.prototype.$x`）或框架约定目录。

## 多写入渠道与观察时间

复杂页面先确认最终消费对象、实例和 key，再分开同一状态的写入：

- `v-model` 展开 prop、草稿、更新事件和回写；reset、watch、store 或延迟 emit 可能在仍挂载时覆盖。
- 回显、reset 等程序赋值同样会触发 watch / effect，而它们在本轮同步赋值之后才执行，可能把刚回显的值改掉；“显示的不是接口值”常是这一类。
- 缓存、刷新和编辑都可能写同一字段；分别确认读取、失效和 key，命中缓存不等于跳过刷新。
- `setTimeout` / `setInterval` 区分捕获值与执行时读取；注册顺序不证明先于请求完成，并检查清理、停用和 reset。
- `data/error/loading` 共享身份时一起解释，独立资源按 key 分开追踪。

用最短交错表达一次观察：`初值/缓存 → 用户或父级写入 → 异步/timer → 消费`；无完成顺序或运行记录时，保留“若 A 最后写入则…”的条件结论。

## 异步覆盖：按观察时间解释

以下是完整的局部状态逻辑，`renderText()` 表示调用时的字符串求值，不假设任何框架渲染机制：

```js
const state = { name: '缓存用户' };
function renderText() {
  return state.name ?? '未命名';
}
async function load(id) {
  const result = await getProfile(id);
  state.name = result.name;
}
load('A');
load('B');
```

如果已知实际记录是 B 响应先写入、A 后写入，而且期间没有其他写入：

| 观察阶段 | `renderText()` 的来源 |
| --- | --- |
| 两个请求写入前 | 初始的“缓存用户” |
| B 已写入，A 未写入 | B 的 `name`，为空值时为“未命名” |
| A 随后写入，下一次写入前 | A 的 `name`，为空值时为“未命名” |

代码没有检查响应对应的请求是否仍然有效，晚写入的响应能覆盖早写入的响应。
如果只有 `load('A'); load('B');` 的源码而没有完成顺序，就不能断言 B 或 A 一定是最后一次写入。
若后续还有订阅、重试或用户编辑，结论只适用于已说明的时间段。
真实 UI 还要核对状态是否触发更新、批处理、渲染和提交时机；状态写入不等于用户已经看见。

带请求序号时，再检查守卫实际保护的范围：

```js
let latest = 0;
async function load(id) {
  const ticket = ++latest;
  const result = await getProfile(id);
  if (ticket !== latest) {
    return;
  }
  state.name = result.name;
}
```

在这段逻辑中，较早请求在较新请求发起后返回会被守卫拦住。
不能因此概括“旧结果不会覆盖”：还需确认相关写入都走该守卫，以及是否有其他实例、重置或绕行路径。
取消请求是否阻止回调取决于请求实现；不能把调用 `abort()` 本身当作所有后续写入都消失的证据。

## 候选状态与排他边界

```js
// 本片段完整展示了 label 的读写；cache 用于另一块内容。
const cache = { label: '上次的标题' };
const state = { label: '初始标题' };
function applyResponse(response) {
  if (!response.ok) {
    return;
  }
  state.label = response.label;
}
function labelText() { return state.label ?? '无标题'; }
function historyText() { return cache.label; }
```

- `cache.label` 对 `labelText()` **未接入**：它只被 `historyText()` 使用，不能因字段同名归入来源。
- 外部传入的 `response` 对 `labelText()` **已接入**：`applyResponse()` 可以写入 `state.label`；它是否来自网络接口仍需调用方证据。
- 若记录证实本次 `response.ok === false`，该次响应写入被守卫拦截，可在这次调用范围内**排除**。
- 没有响应内容或调用记录时，本次是否写入为**未知**，但守卫与赋值的静态关系仍可确认。

仓库搜索没结果，只能说明在已读范围没有发现链路；动态注入、未提供文件等存在时不能宣称全局不存在。
用户只问 `historyText()` 的来源时，直接解释缓存常量即可，无需展开接口失败、无缓存等无关场景。

## 框架与依赖版本检查

1. 读目标工作区的 `package.json` 或其他 manifest，确认依赖名、声明范围及别名。
2. 根据项目实际使用的锁文件核对解析版本；monorepo 要对准目标包，不能拿根目录任意同名依赖代替。
3. 如结论依赖本机安装行为，核对安装版本与锁文件是否一致。缺失时写明，不把范围如 `^3.4.0` 写成精确运行版本。
4. 外部库的内部行为用匹配版本的官方文档、类型或源码核实；来源应能复查。
5. 无法确认外部行为时，保留本地传参、调用和守卫结论，把未知限制在该边界。

以下是需要核实的方向，不是可直接套用的结论：

- **Vue**：2 与 3 的响应式边界不同；追踪 props、`ref`、`reactive`、`computed` 时检查解构、引用和写入位置。DOM 更新时间与状态赋值时刻不同。
- **React**：闭包捕获的是哪次渲染的值，effect 何时注册与清理，依赖是否改变。Strict Mode 的开发期检查、并发渲染和批处理要结合版本、根配置及环境，不概括成“effect 总执行两次”。
- **状态与请求库**：缓存键、失效、恢复、重试、去重和观察者配置都可能改变来源或时间线。不能仅凭用了某库就推断读缓存。
- **UI 组件库**：受控/非受控参数、表单初始化与重置、关闭时卸载/保留等要对准组件及版本；包装组件可能再次改变行为。
- **SSR / Next.js 等**：确认服务端与客户端边界、请求或路由缓存选项及框架版本。不要从文件名或缺省配置猜有效缓存策略。

## 不同结论应如何表述

- **静态事实**：“根据提供的模板，标题读取 `profile.name ?? '访客'`。其输入是 `profile.name`；字段为空值才使用文案。”
- **条件结论**：“若点击时 `disabled` 为真，处理函数在请求前返回；仅凭函数存在无法确认这次发送过请求。”
- **运行确认**：“这段记录显示 10:02 的点击通过守卫，并在 10:02:01 写入响应 A。它证明这一段状态更新；没有渲染记录时，不能断言页面在同一时刻已更新。”
- **局部确定、外部未知**：“父组件把 `open=false` 传给 `VendorModal` 已可确认；是否卸载内部表单取决于该封装和对应库版本，目前缺少这两部分。”
- **缺顺序**：“A、B 都能写 `name`。若 B 最后写入则使用 B；若 A 最后写入则使用 A。当前没有完成顺序记录，不能选定其中一种。”
- **没有竞争来源**：“按钮文案是该 JSX 中的字符串常量‘保存’。”直接给位置即可，不必补一套候选表。

## 证据不足时继续什么

缺失关键文件时，指出缺口阻塞哪一项结论，例如“缺少响应映射，所以接口字段如何变成 `label` 未知”。
同时继续分析可独立确认的消费者、守卫、局部覆盖与相邻目标。
补充请求应具体到文件或记录，例如“该组件封装的实现与锁文件中的实际依赖版本”，避免泛泛要求整个项目。
只使用已有日志与调试信息；默认不添加埋点、改配置或执行会写入业务状态的操作。
