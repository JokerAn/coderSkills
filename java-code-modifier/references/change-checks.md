# Java 修改专项检查

只读取与当前症状或改动相关的小节。这些是排查与核对的线索，命中关键词不等于存在缺陷。

## MyBatis 与 SQL 查询

- **Mapper 到 XML 对应**：按「Mapper 接口全限定名 → XML `namespace` → 方法名 → `<select/update/insert/delete id="...">`」定位。同时核对查询列别名与 `resultMap` / `resultType` 映射，字段改名或加列后检查是否命中 `<sql id="Base_Column_List">`。
- **复用查询先核口径**：复用现有查询前确认四个要素——查哪张表、隐含了哪些状态/删除标志过滤、关联键取自哪个业务身份（如主单号 vs 履约单号、买家 PIN vs 操作人 PIN）、排序与条数上限。
- **排除条件与 `LIMIT` 顺序**：先区分两种口径——要求“排除本单后取最新 N 条”时，排除条件必须写在 SQL `WHERE`（或内存截断前），不能先 `LIMIT N` 再在 Java 里 `filter`，否则含本单时会少返回一条；若已确认“沿用现有查询上限后再局部筛候选记录”，允许在调用处过滤，此时返回条数可能小于 N，共享读方法保持原语义。
- **动态 SQL OGNL 陷阱**：MyBatis 中对数值类型（`Integer` / `Long`）写 `<if test="status != null and status != ''">` 时，`status == 0` 在 OGNL 下会被当作 `''` 而跳过条件。数值判空只写 `!= null`，不要顺手加 `!= ''`。
- **`IN` 空集合与大集合**：`<foreach collection="ids" ...>` 传入空列表会拼出 `IN ()` 报错，必须在查库前短路返回空结果；若上游列表可能很大，确认是否需要分批或已有分批工具。
- **`#{}` 与 `${}`**：普通参数值一律用 `#{}`；遇到动态表名/排序列使用 `${}` 时，确认上游已是固定白名单值，不接受外部透传输入。

## 多层追踪与 Spring 注入

- **穿透纯透传层**：遇到 `Controller / JSF Impl → Service → Manager → DAO / Mapper` 只做转发的层直接穿过去，把注意力放在真正做校验、分流、查库、调 RPC 和 DTO 组装的位置。
- **多实现类与代理**：按接口找不到实际逻辑时，核对所有实现类上的 `@Primary`、`@Qualifier`、Bean 名称、策略 `Map<String, XxxService>` 或配置开关，确认运行期到底注入了哪一个实现。
- **对象拷贝与同名字段**：使用 `BeanUtils.copyProperties`、MapStruct 或 Builder 拷贝时，确认字段名和类型是否完全一致（例如 `String` 与 `Long` 不会拷贝、`Boolean` 的 `isXxx` 命名差异），以及同名字段在不同 DTO 里是否代表不同业务含义。
- **找不到定义的方法/字段**：检查父类、`@Data`/`@Getter`/`@Builder` 等 Lombok 注解、默认接口方法、二方包（jar）中的父类或 DTO 定义；看不到二方包实现时只据签名判断，不脑补内部逻辑。

## Spring 事务、代理与异常边界

- **异常回滚规则**：`@Transactional` 默认仅对 `RuntimeException` 和 `Error` 回滚；若方法抛出受检异常（`Exception` 子类）且需要回滚，需显式配置 `rollbackFor = Exception.class`。
- **吞异常破坏回滚**：在 `@Transactional` 方法或被其调用的子方法内 `try/catch` 吞掉异常，会导致外层事务照常提交；若内部标注 `REQUIRED` 的子方法抛异常被外层捕获，Spring 已标记 `rollback-only`，最终提交会抛出 `UnexpectedRollbackException`。
- **同类自调用绕过代理**：类内直接调用 `this.otherMethod()` 不经过 Spring AOP 代理，目标方法上的 `@Transactional`、`@Async`、`@Cacheable`、自定义切面均不会生效。
- **事务内外部调用**：避免在未提交的数据库事务里新增同步 RPC 或发送 MQ 消息——既拉长锁表时间，也会出现下游读不到未提交数据、或主事务回滚但消息已发出的问题。

## RPC、外部调用与配置边界

- **优先复用已有读接口**：补字段或查关联记录时，先查同模块和同业务现成 RPC/查询方法；确需新增 RPC 调用，先核对调用方是否已有可用数据、单次调用还是循环内调用（避免 N+1 远程调用）。
- **核对返回外壳与失败语义**：读清楚 RPC 返回结构（如 `Result<T>` 的 `isSuccess()`、`code`、`data`），区分“调用失败”“查询无记录（返回空列表或 `null`）”与“字段缺失”；不要把上游报错静默吞成空列表掩盖故障。
- **超时与重试（`timeout` / `retries`）**：
  - 不顺手改已有 RPC 配置；确需新增或调整时，结合调用方链路总耗时预算、已有同级接口配置或实测耗时定值，不拍脑袋写数字。
  - 非幂等的写接口禁止随意开启重试（`retries > 0`）。
- **配置与序列化兼容**：动态配置（如 DUCC / Nacos / `@Value`）核对读取方式、热更新行为以及未配置、空串、空列表的缺值语义，不把示例值硬编码当默认值；改写 DTO 或换用已有 DTO 时，核对 `@JsonProperty` / FastJSON `@JSONField`、日期格式、枚举序列化结果（枚举名 / 编码 / 中文名）及 `serialVersionUID`。

## 写链路、幂等与并发

- **条件更新代替先查后改**：状态流转写成 `UPDATE ... SET status = #{to} WHERE id = #{id} AND status = #{from}`，按影响行数区分“成功”与“状态已变/重复请求”；不要先 `select` 判状态再无条件 `update`，并发下会互相覆盖。已有 `version` 乐观锁字段时沿用它。
- **影响行数为 0 的语义**：先查清是“记录不存在”“已被处理（幂等命中）”还是“状态冲突”，按现有接口约定返回成功、业务失败或抛异常，不一律静默成功或一律报错。
- **MQ 与回调默认至少一次投递**：消费逻辑必须能承受重复消息，幂等依据优先用业务单号 + 唯一索引、条件更新或项目已有的去重表/组件；消费失败是否重试看现有返回值或异常约定，不吞异常导致消息被确认丢弃。
- **扣减与累加**：库存、额度、次数类改动用 `SET x = x - #{n} WHERE x >= #{n}` 这类原子更新，不在 Java 里读出、计算、写回。
- **锁与事务顺序**：分布式锁要包住整个事务（先加锁、事务提交后再释放），锁在事务内释放会让其他请求读到未提交前的旧数据；锁超时要大于事务预期耗时。沿用项目已有锁组件和 key 规则。
- **批量写入**：大批量 `UPDATE` / `INSERT` 确认是否已有分批工具与单批上限，避免长事务和锁范围过大。

## Java 空值、数值与集合语义

- **空值处理放对层**：上游已校验（`@NotNull` / `@NotBlank` / 网关校验）或数据库 `NOT NULL` 字段不层层重复判空；可空契约只在决定行为的那一层处理一次。把 `null` 静默转成 `0`、`""` 或空集合必须有明确契约依据。
- **包装类型比较与拆箱**：
  - `Integer` / `Long` 等包装类用 `Objects.equals(a, b)` 比较值，不用 `==`（超出 `-128..127` 缓存范围会返回 `false`）。
  - 包装类参与算术运算或赋值给基本类型（`int` / `long` / `boolean`）时，为 `null` 会直接 NPE。
- **`BigDecimal` 语义**：判等用 `a.compareTo(b) == 0` 而不是 `a.equals(b)`（`new BigDecimal("1.0").equals(new BigDecimal("1.00"))` 为 `false`）；构造优先用 `BigDecimal.valueOf(...)` 或字符串构造，避免 `new BigDecimal(double)` 精度误差；除法必须指定精度和舍入模式。
- **集合不可变与陷阱**：
  - `Arrays.asList(...)`、`Collections.emptyList()`、`Collections.singletonList(...)`、`List.of(...)` 返回的集合不支持 `add`/`remove`，直接修改会抛 `UnsupportedOperationException`。
  - `Collectors.toMap(k, v)` 在键重复时抛 `IllegalStateException`，在 `v` 为 `null` 时抛 `NullPointerException`；只有在存在重复键可能时才显式提供 merge 函数，且确定保留前者还是后者。
  - `subList` 返回原列表视图，修改原列表结构会触发 `ConcurrentModificationException`。
- **并发与日期**：`SimpleDateFormat` 非线程安全，不作为静态共享字段；`java.time`（`LocalDateTime` / `DateTimeFormatter`）线程安全。方法内局部集合默认用 `ArrayList` / `HashMap`，不无故使用 `ConcurrentHashMap`。

## 交付示例

- **局部小改**：说明改动的文件、行号与行为变化，已核对 diff 及影响范围；未跑测试时说明原因。
- **读接口补字段**：说明数据直接来自组装处已有对象或复用哪个已有读方法、未触动写链路或公共契约；若部分历史记录缺数据，列出边界。
- **查询修复（如排除本单后取 N 条）**：说明过滤为何移到 `LIMIT` / 截断之前、如何覆盖多维度上限，并列出实际执行的单测或未运行项。
- **写链路 / 消费逻辑修复**：说明前置状态条件、影响行数为 0 时的返回语义和幂等依据（哪个唯一键或状态），以及重复请求/重复消息下的实际表现；未做并发实测时如实说明。
- **口径/数据源未定阻塞**：说明已查明的现有读方法、哪些记录缺数据或哪条口径（如关联键归属、某类状态是否计入）决定是否需要扩范围，停在扩大范围前请用户确认。
