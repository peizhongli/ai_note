# React 中 ref 存回调与 useCallback 的原理与取舍

本文围绕一段常见写法展开：用 `useRef` 保存父组件传入的回调函数，绕过闭包过期和缓存击穿问题。讲清楚它和 `useCallback` 的区别、React 官方的设计思路、什么场景该用哪一种，以及容易踩的坑。

## 一、结论速览

- `useCallback` 是 React 官方默认思路：依赖不变则函数引用稳定，依赖变化则生成新函数，引用变化本身就是明确的更新信号。
- ref 存回调（latest ref 模式）是兜底方案：ref 对象本身永远不变，只在每次渲染刷新 `.current` 为最新值，用于"延迟执行、且不想让它破坏上层缓存"的回调。
- 二者互补，不是谁替代谁；ref 写法跳出了 React 的快照闭包心智，官方不优先推荐，更不能到处滥用。

## 二、代码场景：pinToTopApiRef 写法

```tsx
const pinToTopApiRef = useRef(pinToTopApi);
pinToTopApiRef.current = pinToTopApi;

// 点击时才调用，内部读取最新的 API
<PinToTopField
  api={() =>
    pinToTopApiRef.current?.({
      taskId: record.id,
      rootId: record.rootId,
      userId: userInfo.id,
      type: record.pinFlag === 1 ? 0 : 1,
      dataSource: 'pin',
    })
  }
  active={record.pinFlag === 1}
/>
```

这是经典的"稳定回调捕获"写法：把传入的函数存到 ref，ref 对象本身地址不变，只有 `.current` 会实时更新为最新的 `pinToTopApi`。

## 三、不这样做会出什么问题

### 1. 直接在闭包里用 props 函数：引用变化击穿缓存

父组件每次渲染，如果生成一个全新匿名函数传给子组件，`pinToTopApi` 的引用就会变。一旦引用变化：这一列的 render 函数引用变、`columns` 数组变、`useMemo` 缓存失效，最终导致表格全量重渲染，筛选、排序、滚动位置都可能丢失。

如果把 `pinToTopApi` 加到 `useMemo(columns)` 的依赖里，代价就是父组件函数一换，整个 `columns` 重建；如果不加依赖，又会闭包捕获到旧版本。这是一个两难。

### 2. 闭包陷阱：调用到过期的旧函数

如果父组件传入的函数内部依赖父组件的 state，直接在 render 回调里捕获它，闭包会锁住第一次渲染时的旧版本函数。后续调用时拿到的是过期版本，参数不对、状态不对，接口调用异常。

用 ref 方案后，不管什么时候执行 `pinToTopApiRef.current`，永远拿到最新传入的那一个，不会被闭包锁住。

### 3. 为什么必须写两行：初始化 + 每次渲染覆盖 current

```tsx
const pinToTopApiRef = useRef(pinToTopApi); // 挂载时只执行一次，赋初始值
pinToTopApiRef.current = pinToTopApi;      // 每一轮渲染都刷新 current
```

- `useRef(初始值)` 只在组件 mount 时执行一次，后续重渲染不会重新赋值。
- 所以必须在渲染体里同步写 `ref.current = pinToTopApi`，保证每次渲染 ref 里存的都是最新 props。
- ref 对象本身地址不变，因此不会影响任何依赖数组。

## 四、React 官方的默认思路：useCallback

React 的心智模型是：props / state 是快照，每一次渲染都有独立的闭包环境。

```tsx
const fn = useCallback(() => {
  console.log(count);
}, [count]);
```

- 依赖不变，函数引用不变；依赖变了，生成新函数。
- 在这个范式下，传给子组件、放进依赖数组的函数，引用变化是明确信号：函数逻辑变了，依赖它的地方应该更新。
- 如果上层都老老实实包 `useCallback`、把依赖写清楚，那 ref 这一段完全不需要写，直接用即可，不会有闭包过期。

也就是说，React 本来的设计预期就是大家用 `useCallback`。

## 五、为什么还会出现 ref 兜底写法

### 痛点 A：依赖太多，useCallback 很难写、很难稳定

像 `pinToTopApi` 这样的回调，内部要用到一堆父组件 state、store、变量。用 `useCallback` 就要把所有依赖塞进依赖数组，任意一个变量变，函数引用就变。放到表格场景里，代价就是缓存被击穿、表格频繁重渲染。

而真正想要的目标是：`columns` 结构尽量不变（避免重渲染），但点击时回调内部能拿到最新的 state。这个目标 `useCallback` 做不到——它把函数引用和依赖绑在一起，一荣俱荣一损俱损。

### 痛点 B：有些回调不需要因为自己的变化触发渲染更新

| 回调类型 | 执行时机 | 适合方案 |
| --- | --- | --- |
| 影响视图渲染的回调 | 渲染阶段就要执行，渲染结果直接根据返回值展示内容。 | `useCallback`，引用变了就更新。 |
| 延迟执行的回调 | 点击、请求、弹窗确认等，未来某个时机才调用，渲染时不执行。 | ref 方案：不在乎引用变不变，只在乎调用时拿到最新值。 |

置顶 API 就是第二类：`columns` 渲染时不会执行它，只有用户点击图标那一刻才执行。对这类"晚点才跑"的函数，可以把"引用稳定"和"拿到最新值"拆开。

## 六、官方对 latest ref 模式的态度

- 官方没有禁止，文档里也提到过这个模式，称为 ref 缓存回调 / latest ref pattern（最新值 ref 模式）。
- 但官方不优先推荐：它跳出了快照闭包的默认心智，可读性变差，容易被滥用——什么函数都塞 ref，依赖数组乱写，最后闭包问题到处藏，出问题很难排查。
- React 没有内置一个"永远拿最新版本回调"的 hook：内置这个 API 会破坏最核心的心智模型——每一次渲染是独立快照。很多人会下意识绕过依赖、忽略 state 变化，写出静默 bug，把闭包规则彻底搞乱。
- 当初的 `useEvent` RFC 正是想解决这个需求：回调内部总能读到最新 state，自身引用永远稳定、不用写依赖。但这个 API 最终没有按原样上线，顾虑也在于此。

## 七、两种方案取舍对比

| 维度 | `useCallback` | latest ref（当前写法） |
| --- | --- | --- |
| 优点 | 符合 React 原生范式，好理解，TS 友好，不容易踩隐性坑。 | `columns` 可以稳定缓存，不会因这个回调刷新表格；点击时永远拿到最新函数。 |
| 缺点 | 内部依赖一变，函数引用就变，会击穿 `useMemo` 缓存，触发频繁重渲染。 | 写法别扭，脱离快照心智，属于绕过 React 更新机制的技巧，新人很难看懂。 |
| 适用 | 渲染阶段就要执行、需要随引用更新的回调。 | 用户交互才延迟执行，且不想让它的变化破坏上层缓存的回调。 |

## 八、选择口诀

- 回调渲染阶段就要执行（render 里直接调用、计算用）：老老实实 `useCallback`，不要用 ref。
- 回调只有用户交互才延迟执行（click、submit、请求），并且不想让它的变化破坏上层缓存（比如 `columns` 的 `useMemo`）：才适合用 ref 写法。

套回表格场景：`pinToTopApi` 是典型的第二类，所以这个写法虽然怪，但选它是有理由的，不是写歪了。

## 九、一个容易混淆的坑：数据不要套 ref 方案

同样的两行写法，如果对象是参与 memo 计算的数据，而不是延迟执行的回调，就不适用。例如 `extraColumns`：它是生成 `columns` 时直接参与计算的数据源，不是回调。

```tsx
const extraColumnsRef = useRef(extraColumns);
extraColumnsRef.current = extraColumns;
```

`useMemo` 执行时读取 `extraColumnsRef.current`，虽然能读到最新值，但违背了 `useMemo` 的设计思想，容易出现时序问题。这种字段优先直接放进依赖数组；只有"延迟读取的回调"才适合用 ref 保存。

## 十、可复用的通用封装

如果团队里多次用到这个模式，可以抽成一个通用 `useLatest` hook，不用每次手写两行：

```tsx
function useLatest<T>(val: T) {
  const ref = useRef(val);
  ref.current = val;
  return ref;
}
```
