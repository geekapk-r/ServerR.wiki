# Complete Documentation of Project GeekApk __::__ _Backend_

这是 __GeekApk Project__ 后端的完整文档，包含：

额外定义：

+ _通知/Timeline_ 的 __定义__
+ __WebSocket API__
+ __WebHooks__ 支持
+ _身份验证_ 模式

API/数据结构：

+ [Postgres](https://postgresql.org) __表结构、限制和描述__ 文档
+ [JSON](https://json.org) __RESTFul API 对象__ 文档
+ GeekApk __RESTFul API__ 文档
+ 使用 _PostgreSQL_ 语言编写的 __database migration__ 程序
+ [Diesel](https://diesel.rs) [Rust](https://rust-lang.org) __Queryable, Insertable__ 数据结构定义

## 文档和设计标准

+ 应该尽可能符合 _GitHub Styled Markdown_ 语法规范，使用合适的中文文体并合理使用 _斜体_ __粗体__ `代码块` [链接](https://example.org)
+ __粗体__ 在强调对象描述时使用、_斜体_ 在引用对象时使用、 `代码块` 在引用代码时使用、如果有必要，可以给 [资源](https://example.org) 添加链接
+ 不应该有不正确的 __缩进、空格、大小写、全半角符号__，中文字符（非全角标点）和 _数字/英文字符_ 间必须添加空格
> 在合适的地方也可以使用 _Markdown 引用_ 添加额外 __注意事项__

+ 数据库字段的英文单词的 __单复数__ 问题： _数据库表_ 使用 __复数__，_其他_ 则使用 __单数__
+ 有可能为字段添加所存储数据模式描述的，则添加描述，如： `install_url`、`icon_url`、`parent_category`
+ 记录 _创建时间_ 和 _更新时间_ 的字段使用命名 `created_at` 和 `updated_at`
+ _RDBMS_ 对象引用字段使用 _所引用对象单数名称_ 为名称，如 `user`、`app`
+ _PostgreSQL_ 中，非类型声明的关键字 __全大写__，类型声明使用 __PascalCased__，标识符 __全小写__
+ _Postgres_ 中，可能为 `Null` 的字段在 _Rust_ 中表示为 `Option<T>`
+ _PostgreSQL_ 中，__仅__ 描述数据结构，不要设置除 `NOT Null` 外的 [约束](https://www.postgresql.org/docs/9.4/static/ddl-constraints.html)
+ 关于排行所用自动生成字段的问题，必须加 `_num`
+ 仔细检查 `database migration up/down、rust struct` 中字段和表的名称是否对应
+ 在数据结构中合理的增加 __限制__，如 _版本名长度_ 限制
+ ~~其实这个文档是很可爱的 (´・ω・`)~~

## 额外定义

### 哪些是通知

GeekApk 里，_通知_ 作为一种对 _用户_ 的提醒而存在，一般在 __动作执行后__ 直接保存等待用户阅读，GeekApk 中有这些通知：

+ _用户_ 的 _评论_ 被 __回复__ 的通知
+ _用户_ 被 `@` __提到__ 的通知
+ _用户_ 被 _用户_ __跟随__ 的通知
+ _用户_ 的 _评论_ 被 __星标__ 的通知

### Timeline（时间线）

类似 _GitHub_，GeekApk 也会记录每个 _用户_ 的公开活动并允许所有人自由查询，这个特性被称为 __Timeline（时间线）__，GeekApk 中有这些时间线记录：

+ _用户_ __Follow__ 了某个 _用户_
+ _用户_ __Star__ 了某个 _评论_
+ _用户_ __创建了__ 某个 _评论_
+ _用户_ __更新了__ 某个 _评论_
+ _用户_ __发布了__ 某个 _应用_
+ _用户_ __发布了__ 某个 _应用_ 的 _更新_
+ _用户_ __删除了__ 某个 _应用_
+ _用户_ __Star__ 了某个 _应用_

### WebSocket API

_WebSocket_ 为 GeekApk 提供了即时通知推送的特性，除此之外还有查询 __WebSocket 在线__ 和发送 __即时消息__ 的能力

GeekApk 服务会把 _WebSocket_ 服务开在 _2333_ 端口上，要建立连接 _URL_ 使用以下格式：

`wss://api.geekapk.org:2333/:uid/:passhash`

由于推送和送信服务只对 __已登录用户__ 有意义，WebSocket __必须__ 先验证身份才可以连接

~~其实这个是可以有状态机描述的，我不想写，这文档也很明了了~~

#### 发送

+ `o` 以查询 _WebSocket_ 在线人数，服务器会返回一个 __短整数__(SmallInt) 的字符串表示如 `12`、`322`、`0`
+ `o?` + 以分号 `','` 切分的 _UID_ __短整数__ 列表以查询目标用户是否在线，服务器返回以 `'*'` 打头的 `0` 和 `1` 组成的在线状态字符串，其长度等于 _UID 列表_ 的长度，与 UID 列表对应位置的 UID 对应，如 发送 `o?12,32,43,32,43` 接收 `*01010`
+ `uid:message` 以向 _UID_ 发送一条消息，若不在线即收到发送错误

#### 接收

+ 可能是空的字符串，代表 _通知_ 有更新
+ 可能是一个值等于 `ERROR` 的字符，代表发送操作出现错误
+ 可能是一个数字字符串，代表 `o` 的查询结果
+ 可能是一个以 `'*'` 打头的字符串，代表 `o?` 的查询结果
+ 可能是一个包含 `':'` 的字符串，在 `':'` 前的部分为发送者 _UID_，后面的部分为 _消息_

### WebHooks

GeekApk 可以与 _第三方服务_ 进行 __集成__，服务端使用的支持方式就是 _WebHooks_

_WebHooks_ 可以让 GeekApk 服务器在进行某种操作后 __通知__ 外部服务进行相应的处理

GeekApk 目前支持 __3__ 种 _WebHooks_：

+ __replyToMessage__ 在回复指定 _评论_ 时触发
+ __commentApp__ 在回复指定 _应用_ 时触发
+ __newUser__ 在添加一个 _用户_ 时触发

GeekApk 服务器内部使用 _环境变量_ 存储 _WebHooks_ 设置，同时，要应用新 _WebHooks_ 设置需要 __重启服务器__

```ruby
WEBHOOKS='replyToMessage:2333:https://bar.org/bot;commentApp:23:https://geekbot.com/webhook;newUser:https://webhooks.org/bot;'
```

触发时 GeekApk 服务器使用 `POST` 为 _HTTP 方法_，相应 _对象_ 的 _ID_ 为 _POST body_ 请求目标地址

如果请求失败，错误记录只会被打印在服务程序的 _标准错误输出_ 里

### 身份验证和权限管理

GeekApk 使用 __基于角色__ 的权限系统，验证需要的令牌保存在 _cookie_ 里

GeekApk 有以下 __3__ 种角色：

+ __权限汪__ :dog:（确信）
+ __用户__
+ __未登录用户__

无论是 __权限汪__、__用户__ 还是 __未登录用户__ 实体都可以有多个

#### 权限细则

##### 权限汪（独立于用户的概念） < 未登录用户

权限汪不一定需要有一个 _GeekApk 账户_，实际上，权限汪只需要服务器的 __管理令牌__ 就可以验证自己的身份

这也意味着权限汪其实只代表了 GeekApk _管理人员_ 比 _普通用户_ __多__ 的权限，但它没有普通用户所拥有的权限 ~~233~~

+ 权限汪可以创建/删除 _用户_
+ 权限汪可以修改 _用户_ 的 _分发密码_
+ 权限汪可以停用/激活 _用户_
+ 权限汪可以创建/修改/删除 _分类_
+ 权限汪可以删除 _评论_
+ 权限汪可以删除 _应用_

权限汪需要知道服务器根据启动时 `DOGETOK` 环境变量设置的密码并在请求相应 __管理 API__ 时作为 cookie 参数 `doge_token` 填写

##### 用户 < 未登录用户

+ 用户不能创建 _用户_
+ 用户不能创建 _分类_
+ 用户可以 __创建__ 未禁止创建的 _实体_ 和 __修改/删除__ 自己所创建的 _实体_ 或 _notification 记录_
+ 用户可以 __登录 WebSocket 平台__

用户需要使用 _分发密码_ 创建一个自己的 _密码_（内部表示为 `passhash`）

在创建之后，用户也可以使用 _分发密码_（内部表示为 `metapass`）重置自己的密码

WebSocket 验证方式参见上文 _WebSocket API_，请求需要 _验证身份_ 的 API 时，必须携带 `geekapk_uid` 和 `geekapk_passhash` 两个 _cookie_ 来验证自己的身份，服务器 __不会猜测__ 你需要使用的用户身份

##### 未登录用户

除了 __只读访问__ 和 __登录 WebSocket 平台__ 外没有其它限制

## 后端数据结构设计

### GeekApk 包含的 __对象__ 数据设计

| 中文名  |   实体名   |     表名     | __ID__ 名 | 描述
|    -    |    :-:     |     :-:      |    :-:    | -:
|用户     | _user_     | _users_      |     _uid_ | GeekApk 用户帐号
|分类     | _category_ | _categories_ |     _tid_ | GeekApk 应用分类
|应用     | _app_      | _apps_       |     _aid_ | GeekApk 应用
|评论     | _comment_  | _comments_   |     _cid_ | GeekApk 评论

对象的辅助表：

| 中文名   |     实体名     |       表名      | 所属对象 | 描述
|   -      |      :-:       |       :-:       |    :-:   | -:
| 跟随     |                |      follow     |  _用户_  | 用户跟随
| 密码     |                |   \_security    |  _用户_  | 用户密码
| 更新     |     update     |     updates     |  _应用_  | 应用更新
| 星标     |                |      stars      |  _应用_  | 应用星标
| 评论星标 |                |  comment_stars  |  _评论_  | 评论星标
| 时间线   | _timeline_     | _timelines_     |  _用户_  | 时间线记录
| 通知     | _notification_ | _notifications_ |  _用户_  | 通知条目

_用户_ 对象关系：

+ 只能有一个 _密码_
+ 可以有很多个 _应用_
+ 可以有很多条 _评论_
+ 可以有很多条 _跟随_
+ 可以有很多个 _星标_
+ 可以有很多个 _评论星标_
+ 可以有很多条 _时间线_
+ 可以有很多条 _通知_

_分类_ 对象关系：

+ 只能有一个 父 _分类_
+ 可以包含很多个 _应用_

_应用_ 对象关系：

+ 只能有一个创建人 _用户_
+ 只能有一个归属 _分类_
+ 可以有很多条 _评论_
+ 可以有很多条 _更新_
+ 可以有很多条 _星标_

_评论_ 对象关系：

+ 只能有一个创建人 _用户_
+ 只能有一个评论目标 _应用_
+ 只能有一个回复目标 _评论_
+ 可以有很多个 _评论星标_

排行设计：

+ _用户_ 可以按 __创建时间、上线时间、跟随者人数__ 排行
+ _应用_ 可以按 __创建时间、更新时间、星标数、评论数、体积__ 徘行
+ _评论_ 可以按 __创建时间、更新时间、评论星标数、回复数__ 排行

分页设计： __时间线、评论、用户、应用__ 可以设置返回的 __最大条数__

检索设计：

+ _用户_ 可以用 __简单名、用户名、别名、GitHub、自述、开发者自述__ 检索
+ _应用_ 可以用 __应用名、包名、描述__ 检索
+ _评论_ 可以用 __内容__ 检索

> 考虑到清晰度的原因，设计上不会添加 __rate limit__，但实践中有可能在文档规定外添加一定的限制

### 详细数据结构和限制

> `SmallSerial`、`Serial` 本质上不是一个类型，这里为了方便将它作为一个类型，希望大家能理解原意

#### 用户

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
id | `SmallSerial` | | `PRIMARY KEY`
simple_name | `VarChar` | 非空、长度小于 __20__ 个字符、只能包含 `[A-z]`、`[a-z]`、`[0-9]`、`_` | 用户的机器可读名称
avatar_url | `VarChar` | 长度小于 __500__ 字符 | 用户的头像 _URL_
user_name | `VarChar` | 非空、长度小于 __100__ 字符 | 用户名
alias | `VarChar` | 长度小于 __50__ 字符 | 用户别名
github | `VarChar` | 长度小于 __50__ 字符 | _GitHub_ 用户名
bio | `VarChar` | 非空、长度小于 __500__ 字符 | `DEFAULT ''` 用户自我介绍
dev_bio | `VarChar` | 长度小于 __500__ 字符 | 作为开发者的自我介绍
created_at | `TimeStamp` | 非空 | `DEFAULT now()` 用户创建时间
online_at | `TimeStamp` | 非空 | `DEFAULT now()` 用户最近上线时间，由用户手动更新
followers_num | `SmallInt` | 非空 | `DEFAULT 0` 用户的跟随者数目
enabled | `Boolean` | 非空 | `DEFAULT true` 用户是否启用

#### 分类

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
id | `SmallSerial` | | `PRIMARY KEY`
category_name | `VarChar` | 非空 | 分类名，因为只有内部人员操作不加限制
parent_category | `SmallInt` | | 父 _分类_

#### 应用

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
id | `SmallSerial` | | `PRIMARY KEY`
author_user | `SmallInt` | 非空 | 创建者 _UID_
category | `SmallInt` | 非空 | 归属 _TID_
package_name | `VarChar` | 长度小于 __60__ 字符 | 包名
app_name | `VarChar` | 非空、长度小于 __60__ 字符 | 应用名
alias | `VarChar` | 长度小于 __60__ 字符 | 别名
icon_url | `VarChar` | 长度小于 __500__ 字符 | 图标 _URL_
app_description | `VarChar` | 非空、长度小于 __10000__ 字符 | `DEFAULT ''` 应用描述
visualizer | `VarChar` | 长度小于 __20__ 字符 | 应用模型视图
button_text | `VarChar` | 长度小于 __60__ 字符 | _安装卸载按钮_ 文本覆盖
special | `VarChar` | 长度小于 __12__ 字符 | 特殊标识
previews | `VarChar` | 长度小于 __4000__ 字符 | 以 `';'` 切分的预览图 _URL_
app_permissions | `VarChar` | 长度小于 __10000__ 字符 | 以 `'\n'` 切分的权限列表
size | `Integer` | 非空 | `DEFAULT 0` 应用安装包以 __百字节__ 计体积
created_at | `TimeStamp` | 非空 | `DEFAULT now()` 创建时间
updated_at | `TimeStamp` | 非空 | `DEFAULT now()` 更新时间
stars_num | `SmallInt` | 非空 | `DEFAULT 0` 星标数
comments_num | `Integer` | 非空 | `DEFAULT 0` 评论数

#### 评论

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
id | `Serial` | | `PRIMARY KEY`
author_user | `SmallInt` | 非空 | 创建人 _UID_
app | `SmallInt` | 非空 | 评论 _AID_
reply_comment | `Integer` | | 回复 _CID_
content | `VarChar` | 非空、长度小于 __7000__ 字符 | 评论内容
stars_num | `SmallInt` | 非空 | `DEFAULT 0` 星标数
replies_num | `Integer` | 非空 | `DEFAULT 0` 回复数
created_at | `TimeStamp` | 非空 | `DEFAULT now()` 创建时间
updated_at | `TimeStamp` | | 修改时间

#### 跟随

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
user | `SmallInt` | 非空 | 跟随者 _UID_
followed_user | `SmallInt` | 非空 | 被跟随者 _UID_

#### 密码

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
user | `SmallInt` | | `PRIMARY KEY` 目标用户
metapass | `VarChar` | 非空 | 分发密码
passhash | `VarChar` | | __SHA-256__ 密码取样

#### 更新

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
app | `SmallInt` | 非空 | 目标 _AID_
version_name | `VarChar` | 非空，长度小于 __40__ 字符 | 版本名
reversion | `SmallInt` | 非空 | 修订号
install_url | `VarChar` | 非空，长度小于 __500__ 字符 | 安装 _GFC_
updates | `VarChar` | 非空，长度小于 __6000__ 字符 | 更新内容
api_min | `SmallInt` | | 最低 SDK 版本
api_target | `SmallInt` | | 目标 SDK 版本

#### 星标

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
user | `SmallInt` | 非空 | 操作 _用户_
app | `SmallInt` | 非空 | 目标 _应用_

#### 评论星标

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
user | `SmallInt` | 非空 | 操作 _用户_
comment | `Integer` | 非空 | 目标 _评论_

#### 时间线

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
user | `SmallInt` | 非空 | _用户_
created_at | `TimeStamp` | 非空 | `DEFAULT now()` 创建时间
line_type | `SmallInt` | 非空 | 时间线类型
line_data | `Integer` | 非空 | 时间线数据

#### 通知

字段名 | 类型 | 限制 | 注
| - | :-: | :-: | -:
user | `SmallInt` | 非空 | _用户_
created_at | `TimeStamp` | 非空 | `DEFAULT now()` 创建时间
notification_type | `SmallInt` | 非空 | 通知类型
notification_data | `Integer` | 非空 | 通知数据
enabled | `Boolean` | 非空 | `DEFAULT false` 已经阅读

## PostgreSQL

### __用户__ PSQL

```sql
CREATE TABLE users(
    id SmallSerial PRIMARY KEY,
    simple_name VarChar NOT Null,
    avatar_url VarChar,
    user_name VarChar NOT Null,
    alias VarChar,
    github VarChar,
    bio VarChar NOT Null DEFAULT '',
    dev_bio VarChar,
    created_at TimeStamp NOT Null DEFAULT now(),
    online_at TimeStamp NOT Null DEFAULT now(),
    followers_num SmallInt NOT Null DEFAULT 0,
    enabled Boolean NOT Null DEFAULT true
)
```

```sql
DROP TABLE users
```

### __分类__ PSQL

```sql
CREATE TABLE categories(
    id SmallSerial PRIMARY KEY,
    category_name VarChar NOT Null,
    parent_category SmallInt
)
```

```sql
DROP TABLE categories
```

### __应用__ PSQL

```sql
CREATE TABLE apps(
    id SmallSerial PRIMARY KEY,
    author_user SmallInt NOT Null,
    category SmallInt NOT Null,
    package_name VarChar,
    app_name VarChar NOT Null,
    alias VarChar,
    icon_url VarChar,
    app_description VarChar NOT Null DEFAULT '',
    visualizer VarChar,
    button_text VarChar,
    special VarChar,
    previews VarChar,
    app_permissions VarChar,
    size Integer NOT Null DEFAULT 0,
    created_at TimeStamp NOT Null DEFAULT now(),
    updated_at TimeStamp NOT Null DEFAULT now(),
    stars_num SmallInt NOT Null DEFAULT 0,
    comments_num Integer NOT Null DEFAULT 0
)
```

```sql
DROP TABLE apps
```

### __评论__ PSQL

```sql
CREATE TABLE comments(
    id Serial PRIMARY KEY,
    author_user SmallInt NOT Null,
    app SmallInt NOT Null,
    reply_comment Integer,
    content VarChar NOT Null,
    stars_num SmallInt NOT Null DEFAULT 0,
    replies_num Integer NOT Null DEFAULT 0,
    created_at TimeStamp NOT Null DEFAULT now()
    updated_at TimeStamp
)
```

```sql
DROP TABLE comments
```

### __跟随__ PSQL

```sql
CREATE TABLE follow(
    user SmallInt NOT Null,
    followed_user SmallInt NOT Null
)
```

```sql
DROP TABLE follow
```

### __密码__ PSQL

```sql
CREATE TABLE _security(
    user SmallInt PRIMARY KEY,
    metapass VarChar NOT Null,
    passhash VarChar
)
```

```sql
DROP TABLE _security
```

### __更新__ PSQL

```sql
CREATE TABLE updates(
    app SmallInt NOT Null,
    version_name VarChar NOT Null,
    reversion SmallInt NOT Null,
    install_url VarChar NOT Null,
    updates VarChar NOT Null,
    api_min SmallInt,
    api_target SmallInt
)
```

```sql
DROP TABLE updates
```

### __星标__ PSQL

```sql
CREATE TABLE stars(
    user SmallInt NOT Null,
    app SmallInt NOT Null
)
```

```sql
DROP TABLE stars
```

### __评论星标__ PSQL

```sql
CREATE TABLE comment_stars(
    user SmallInt NOT Null,
    comment Integer NOT Null
)
```

```sql
DROP TABLE comment_stars
```

### __时间线__ PSQL

```sql
CREATE TABLE timelines(
    user SmallInt NOT Null,
    created_at TimeStamp NOT Null DEFAULT now(),
    line_type SmallInt NOT Null,
    line_data Integer NOT Null
)
```

```sql
DROP TABLE timelines
```

### __通知__ PSQL

```sql
CREATE TABLE notifications(
    user SmallInt NOT Null,
    created_at TimeStamp NOT Null DEFAULT now(),
    notification_type SmallInt NOT Null,
    notification_data Integer NOT Null,
    enabled Boolean NOT Null DEFAULT false
)
```

```sql
DROP TABLE notifications
```

## 对应的 _Rust_ 结构

### __用户__ 结构

```rust
#[derive(Queryable)]
pub struct User {
    id: i16,
    simple_name: String,
    avatar_url: Option<String>,
    user_name: String,
    alias: Option<String>,
    github: Option<String>,
    bio: String,
    dev_bio: Option<String>,
    created_at: SystemTime,
    online_at SystemTime,
    followers_num: i16,
    enabled: bool
}
```

```rust
#[derive(Insertable)]
#[table_name="users"]
pub struct NewUser<'a> {
    simple_name: String,
    avatar_url: Option<String>,
    user_name: String,
    alias: Option<String>,
    github: Option<String>,
    bio: String,
    dev_bio: Option<String>
}
```

### __分类__ 结构

```rust
#[derive(Queryable)]
pub struct Category {
    id: i16,
    category_name: String,
    parent_category: Option<i16>
}
```

```rust
#[derive(Insertable)]
#[table_name="categories"]
pub struct NewCategory<'a> {
    category_name: String,
    parent_category: Option<i16>
}
```

### __应用__ 结构

```rust
#[derive(Queryable)]
pub struct App {
    id: i16,
    author_user: i16,
    category: i16,
    package_name: Option<String>,
    app_name: String,
    alias: Option<String>,
    icon_url: Option<String>,
    app_description: String,
    visualizer: Option<String>,
    button_text: Option<String>,
    special: Option<String>,
    previews: Option<String>,
    app_permissions: Option<String>,
    size: i32,
    created_at: SystemTime,
    updated_at: SystemTime,
    stars_num: i16,
    comments_num: i32
}
```

```rust
#[derive(Insertable)]
#[table_name="apps"]
pub struct NewApp<'a> {
    author_user: i16,
    category: i16,
    package_name: Option<String>,
    app_name: String,
    alias: Option<String>,
    icon_url: Option<String>,
    app_description: String,
    visualizer: Option<String>,
    button_text: Option<String>,
    special: Option<String>,
    previews: Option<String>,
    app_permissions: Option<String>,
    size: i32
}
```

### __评论__ 结构

```rust
#[derive(Queryable)]
pub struct Comment {
    id: i32,
    author_user: i16,
    app: i16,
    reply_comment: Option<i32>,
    content: String,
    stars_num: i16,
    replies_num: i32,
    created_at: SystemTime,
    updated_at: Option<SystemTime>
}
```

```rust
#[derive(Insertable)]
#[table_name="comments"]
pub struct NewComment<'a> {
    author_user: i16,
    app: i16,
    reply_comment: Option<i32>,
    content: String
}
```

### __跟随__ 结构

```rust
#[derive(Queryable)]
#[table_name="follow"]
pub struct Follow {
    user: i16,
    followed_user: i16
}
```

```rust
#[derive(Insertable)]
#[table_name="follow"]
pub struct NewFollow<'a> {
    user: i16,
    followed_user: i16
}
```

### __密码__ 结构

```rust
#[derive(Queryable)]
#[table_name="_security"]
pub struct Security {
    user: i16,
    metapass: String,
    passhash: Option<String>
}
```

```rust
#[derive(Insertable)]
#[table_name="_security"]
pub struct NewSecurity<'a> {
    user: i16,
    metapass: String,
    passhash: Option<String>
}
```

### __更新__ 结构

```rust
#[derive(Queryable)]
pub struct Update {
    app: i16,
    version: String,
    reversion: i16,
    install_url: String,
    updates: String,
    api_min: Option<i16>,
    api_target: Option<i16>
}
```

```rust
#[derive(Insertable)]
#[table_name="updates"]
pub struct NewUpdate<'a> {
    app: i16,
    version: String,
    reversion: i16,
    install_url: String,
    updates: String,
    api_min: Option<i16>,
    api_target: Option<i16>
}
```

### __星标__ 结构

```rust
#[derive(Queryable)]
pub struct Star {
    user: i16,
    app: i16
}
```

```rust
#[derive(Insertable)]
#[table_name="stars"]
pub struct NewStar<'a> {
    user: i16,
    app: i16
}
```

### __评论星标__ 结构

```rust
#[derive(Queryable)]
pub struct CommentStar {
    user: i16,
    comment: i32
}
```

```rust
#[derive(Insertable)]
#[table_name="comment_stars"]
pub struct NewCommentStar<'a> {
    user: i16,
    comment: i32
}
```

### __时间线__ 结构

```rust
#[derive(Queryable)]
pub struct Timeline {
    user: i16,
    created_at: SystemTime,
    line_type: i16,
    line_data: i32
}
```

```rust
#[derive(Insertable)]
#[table_name="timelines"]
pub struct NewTimeline<'a> {
    user: i16,
    line_type: i16,
    line_data: i32
}
```

### __通知__ 结构

```rust
#[derive(Queryable)]
pub struct Notification {
    user: i16,
    created_at: SystemTime,
    notification_type: i16,
    notification_data: i32,
    enabled: bool
}
```

```rust
#[derive(Insertable)]
#[table_name="notifications"]
pub struct NewNotification<'a> {
    user: i16,
    notification_type: i16,
    notification_data: i32,
}
```

## RESTFul API

如果请求使用数据的长度过长，返回 `413 Payload Too Large`

如果验证失败，返回 `401 Unauthorized`

如果找不到资源，返回 `404 Not Found`

如果请求类型不合适，返回 `415 Unsupported Media Type`

如果内容解析失败，返回 `400 Bad Request`

### 其他 API

> 额外访问 __密码__ 表的内容

#### 主页

`GET /` 返回主页 `web.html`

#### 版本查询

`GET /version` 返回以 `':'` 分割的 API 版本、程序版本

#### Ping

`GET /ping` 返回你的 IP 地址

#### Validate

以 metapass 为 body `POST /validate-metapass/<uid>` 获得验证是否通过（200/非 200）

以 passhash 为 body `POST /validate/<uid>` 获得验证是否通过（200/非 200）

#### 修改密码

以分发密码为 body，`PUT /pass/<uid>` 可以创建/更新用户密码

如果成功，返回 `200 OK`

如果验证失败，返回 `401 Unauthorized`

如果找不到用户，返回 `404 Not Found`

#### WebHooks API

`GET /webhooks` 查询 WebHooks 配置

```json
[
    {
        "type": "replyToMessage",
        "data": 2333,
        "url": "https://bar.org/bot"
    }
]
```

#### Admin API

> 以下 API 都需要 __权限汪__ 访问权限

如果验证失败，返回 `401 Unauthorized`

##### 创建用户

`POST /doge/useradd`

body 包含

```ruby
simple_name: string,
avatar_url: string / null,
user_name: string / null,
alias: string / null,
github: string,
bio: string(optional),
dev_bio: string / null
```

如果返回码为 `201 Created`，body 就应该是以 `':'` 切分的被创建的用户 _UID_ 文本表示和 `metapass`

##### 删除用户

`DELETE /doge/user/<uid>`

如果成功删除，返回 `410 Gone`

如果找不到用户，返回 `404 Not Found`

##### 改变用户停用状态

`PUT /doge/user/<uid>`

如果成功，则返回 `200 OK` 和 Json

例如，

```json
{
    "uid": 213,
    "enabled": true
}
```

如果找不到用户，返回 `404 Not Found`

##### 修改分发密码

以新 metapass 为 body `PUT /doge/user/<uid>/metapass`

如果找不到用户，返回 `404 Not Found`

如果成功，则返回 `200 OK` 和 Json

例如，

```json
{
    "uid": 233,
    "old-metapass": "old",
    "metapass": "new"
}
```

##### 分类管理

###### CREATE

以分类名为 body `POST /doge/category/<parent>`

如果成功，返回 `200 OK` 和已创建 _CID_ 文本表示

###### UPDATE

以新分类名为 body `PUT /doge/category/<tid>`

以新父分类为 body `PUT /doge/category/<tid>/parent`

如果成功，返回 `200 OK` 和 Json

例如，

```json
{
    "tid": 32,
    "name": "实用工具",
    "parent": 3
}
```

###### DELETE

`DELETE /doge/category/<tid>`

如果成功，返回 `410 Gone`

##### 删除评论

`DELETE /doge/comment/<cid>`

如果有子评论，删除评论也会在应用 __0__ 下以被删除所有者身份新建顶级评论 `Replies Deleted from {aid} (reply to {reply_comment})` 并将所有子评论的 `reply_comment` 字段修改为 `该评论 ID` 并且把 `app` 字段修改为 __0__，直接被删除的内容不会保留

`DELETE /doge/comment/<cid>`

如果添加 url 参数 `recursive` 则递归删除所有子评论

如果成功，返回 `410 Gone`

如果没找到评论，返回 `404 Not Found`

##### 删除应用

`DELETE /doge/comment/<cid>`

如果有评论，在应用 __0__ 下以应用发布者身份创建顶级评论 `Comments Deleted from {aid}` 并将所有评论的 `app` 字段修改为 __0__，`reply_comment` 修改为评论的 _cid_

如果添加 url 参数 `recursive` 则递归删除所有评论

如果成功，返回 `410 Gone`

如果没找到评论，返回 `404 Not Found`

### __用户__ API

> 额外访问 __跟随__ 表的内容

`GET /user/<uid>` 可以获取目标用户的 _User JSON_，如果使用 `short` 参数就不传输一些字段（简短 JSON）

`GET /user/all` 可以获得全站用户 _UID_ JSON 列表，参数

+ `max=num` 可以设置最大返回条数
+ `s=ctime` 可以设置以创建时间排行
+ `s=otime` 可以设置以上线时间排行
+ `s=followers` 可以设置以跟随人数徘行
+ `m=asc/dsc` 以设置是 `asc` 正序还是 `dsc` 倒序，默认正序

以关键字为 body `POST /user/search` 以搜索用户，返回用户 _UID_ JSON 列表，参数

+ `mode=sname/name/alias/github/bio/dev_bio` 以 __简单名、用户名、别名、GitHub、自述、开发者自述__ 搜索
+ `max=num` 可以设置最大返回条数
+ `s=ctime` 可以设置以创建时间排行
+ `s=otime` 可以设置以上线时间排行
+ `s=followers` 可以设置以跟随人数徘行
+ `m=asc/dsc` 以设置是 `asc` 正序还是 `dsc` 倒序，默认正序

`GET /user/<uid>/followers` 可以获取目标用户的跟随者 _用户_ UID JSON 列表，默认排行

`GET /user/<uid>/following` 可以获取目标用户的跟随 _用户_ UID JSON 列表，默认排行

`GET /user/<uid>/follow` 返回 follow 状态 `true/false`

`PUT /user/<uid>/follow` 改变 follow 状态，返回新状态 `true/false`

`GET /user/<uid>/online` 可以获取用户上线时间

`GET /user/<uid>/apps` 可以获取用户的应用 _AID_ JSON 列表，以更新时间排行

`GET /user/<uid>/comments` 可以获取用户的评论 _CID_ JSON 列表，以发布时间排行

`GET /user/<uid>/stars` 可以获得用户的星标应用 _AID_ JSON 列表

`GET /user/<uid>/cstars` 可以获得用户的星标评论 _CID_ JSON 列表

`GET /user/<uid>/timeline` 可以获得用户的时间线 JSON 对象列表，参数

+ `max=num` 设置最大返回条数

`GET /user/<uid>/notifications` 可以获得用户的通知 JSON 对象列表，需要验证

+ `all` 参数以返回已阅消息

以 User JSON 为 body `PUT /user/<uid>` 可以更新目标用户除 `id, created_at, followers_num, enabled` 外的信息

`PUT /user/<uid>/online` 可以更新上线时间为当前时间

`DELETE /user/<uid>` 可以删除自己，言论和应用不会删除

### __分类__ API

`GET /category/all` 获取所有分类 JSON 列表

`GET /category/<tid>` 获取这个分类的 JSON 对象

`GET /category/<tid>/parent` 获取这个分类的父分类

`GET /category/<tid>/apps` 获取这个分类的应用 _AID_ JSON 列表，参数

+ `max=num` 条数限制
+ `m=asc/dsc` 以设置是 `asc` 正序还是 `dsc` 倒序，默认正序
+ `s=ctime/updated/star/replies/size` 以 __创建时间、更新时间、星标数、评论数、体积__ 排序

以关键字为 body `POST /category/<tid>/search` 在分类中搜索应用，返回 _AID_ JSON 列表，参数

+ `max=num` 条数限制
+ `s=name/pkg/desc` 检索类型，__应用名、包名、描述__

### __应用__ API

> 额外访问 __星标__ 表的内容

以包含 `author_user, category, package_name(optional), app_name, alias(optional), icon_url(optional), app_description, visualizer(optional), button_text(optional), special(optional), previews(optional), app_permissions(optional), size` 的 App JSON 为 body `POST /app` 创建应用，返回应用 _AID_

`GET /app/all` 获取所有应用 _AID_ JSON 列表，按更新时间排序

`GET /app/<aid>` 获取 App JSON，可选 `short` 参数获取简版对象

`GET /app/<aid>/stars` 获取 star 的用户 _UID_ JSON 列表

`GET /app/<aid>/star` 查询星标状态，返回 `true/false`

`PUT /app/<aid>/stars` 以星标/取消星标应用，返回新状态 `true/false`

`GET /app/<aid>/comments` 获取评论列表，参数

+ `max=num` 条数限制
+ `s=ctime/utime/stars/replies` __创建时间、更新时间、评论星标数、回复数__ 排行

`GET /app/<aid>/updates` 获取更新 JSON 对象列表，以 `reversion` 排行

+ `max=num` 条数限制

以包含 `version_name, reversion, install_url, updates, api_min(optional), api_target(optional)` 的 Update JSON 为 body `POST /app/<aid>/update` 创建更新

以包含 `reply_comment, content` 的 comment JSON `POST /app/<aid>/comment` 创建评论，返回评论 _CID_

以 App JSON 为 body `PUT /app/<aid>` 更新应用的非 `id, author_user, created_at, updated_at, stars_num, comments_num` 字段

以关键字为 body `POST /app/search` 搜索应用，返回 _AID_ JSON 列表，参数

+ `max=num` 条数限制
+ `s=name/pkg/desc` 检索类型，__应用名、包名、描述__

`DELETE /app/<aid>` 以删除应用，评论将被迁移到特殊应用 __0__ 的评论下

### __评论__ API

> 额外访问 __评论星标__ 表的内容

`GET /comment/all` 获取创建时间排行的全站 _CID_ JSON 列表

`GET /comment/<cid>` 获取评论 JSON 对象

以新内容为 body `PUT /comment/<cid>` 更新评论内容

`GET /comment/<cid>/star` 查询星标状态，返回 `true/false`

`PUT /comment/<cid>/star` 以星标/取消星标评论，返回新状态 `true/false`

`GET /comment/<cid>/replies` 获取回复评论的 _CID_ JSON 列表

`GET /comment/<cid>/stars` 获取星标用户 _UID_ JSON 列表

以关键字为 body `POST /comment/search` 搜索评论，返回 _CID_ JSON 列表，参数

+ `max=num` 条数限制

`DELETE /comment/<cid>` 删除评论，子评论会被迁移

### __更新__ API

以 App JSON 为 body `PUT /updates/<aid>/<reversion>` 更新 `version_name, install_url, updates, api_min, api_target`

`DELETE /updates/<aid>/<reversion>` 以删除指定 reversion

`GET /updates/<aid>` 以获得 reversion 数目

### __时间线__ API

`GET /timeline` 获取全站时间线 Timeline JSON 对象列表

+ `max=num` 限制条数

### __通知__ API

`POST /notification/<uid>/<cid>` 新建一个 `@`

`PUT /notification/<uid>/<created>` 更新 `enabled` 状态，返回新状态 `true/false`

`DELETE /notification/<uid>/<created>` 删除目标通知

## RESTFul JSON 对象

### __用户__ JSON

| 字段名 | 类型 | 描述
| - | :-: | -:
id | number | 用户 _UID_
simple_name | string | 用户简名
avatar_url | string / null | 用户头像链接
name | string | 用户名
alias | string / null | 用户别名
github | string / null | github 名
bio | string | 介绍（可省略）
dev_bio | string / null | 开发者介绍（可省略）
created_at | number(datetime) | 创建时间
online_at | number(datetime) | 上线时间
followers_num | number | 跟随人数
enabled | boolean | 启用状态

#### User Examples

```json
{
    "id": 3,
    "simple_name": "rachel030219",
    "avatar_url": "https://avatars1.githubusercontent.com/u/13704467?s=460&v=4",
    "name": "Rachel",
    "alias": null,
    "github": "Rachel030219",
    "bio": "Rachel 坏耶",
    "dev_bio": "Code? Is that edible?",
    "created_at": 1527689792253,
    "online_at": 1527689792253,
    "followers_num": 15,
    "enabled": true
}
```

```json
{
    "id": 233,
    "simple_name": "yuuta",
    "avatar_url": "https://avatars0.githubusercontent.com/u/17158086?s=460&v=4",
    "name": "Yuuta",
    "alias": "Trumeet",
    "github": "Trumeet",
    "bio": "Trumeet 好耶",
    "dev_bio": null,
    "created_at": 1527689792353,
    "online_at": 1527689795253,
    "followers_num": 200,
    "enabled": true
}
```

```json
{
    "id": 234,
    "simple_name": "pandecheng",
    "avatar_url": "https://avatars0.githubusercontent.com/u/26184272?s=460&v=4",
    "name": "pandecheng",
    "alias": null,
    "github": "pandecheng36",
    "bio": "",
    "dev_bio": "女装大佬，图标包高产赛 **，日常修图改图",
    "created_at": 1527689892353,
    "online_at": 1527689995253,
    "followers_num": 200,
    "enabled": false
}
```

~~小潘日常被管理欺负~~

### __分类__ JSON

| 字段名 | 类型 | 描述
| - | :-: | -:
id | number | 分类 _TID_
name | string | 分类名
parent | number | 父分类 _TID_

#### Category Examples

```json
{
    "id": 1,
    "name": "应用",
    "parent": null
}
```

```json
{
    "id": 2,
    "name": "工具",
    "parent": 1
}
```

```json
{
    "id": 3,
    "name": "编辑器",
    "parent": 2
}
```

### __应用__ JSON

| 字段名 | 类型 | 描述
| - | :-: | -:
id | number | 应用 _AID_
author | number | 所有者 _UID_
category | number | 分类 _TID_
package | string / null | 包名
name | string | 应用名
alias | string / null | 别名
icon_url | string / null | 图标链接
desc | string | 描述（可省略）
visual | string / null | 展示器名（可省略）
button | string / null | 按钮文本覆盖（可省略）
special | string / null | 特殊文本
previews | string / null | 预览 url 文本（可省略）
permissons | string / null | 权限（可省略）
size | number | 安装包大小
created_at | number(datetime) | 创建时间
updated_at | number(datetime) | 更新时间
stars_num | number | 星标数目
comments_num | number | 评论数目

#### App Examples

```json
{
    "id": 1,
    "author": 2,
    "category": 3,
    "package": "com.drakeet.purewriter",
    "name": "纯纯写作",
    "alias": "Pure Writer",
    "icon_url": ":coolapk",
    "desc": ":apkpure",
    "visual": null,
    "button": null,
    "special": "永不打折降价",
    "previews": ":coolapk",
    "permissions": ":coolapk",
    "size": 23333,
    "created_at": 0,
    "updated_at": 0,
    "stars_num": 500,
    "comments_num": 100
}
```

```json
{
    "id": 3,
    "author": 233,
    "category": 7,
    "package": "kh.android.dir",
    "name": "Dir",
    "alias": null,
    "icon_url": ":coolapk",
    "desc": ":apkpure",
    "visual": null,
    "button": "获取~/删除 QAQ/Getting...",
    "special": null,
    "previews": ":coolapk",
    "permissions": ":coolapk",
    "size": 23333,
    "created_at": 0,
    "updated_at": 0,
    "stars_num": 500,
    "comments_num": 100
}
```

```json
{
    "id": 5,
    "author": 0,
    "category": 12,
    "package": "org.geekapk.virtual.news.android-pill",
    "name": "Android Pill",
    "alias": "药丸的 Android",
    "icon_url": "https://example.org/favicon.ico",
    "desc": "日常放送一点 :pill: 的 Android 资讯",
    "visual": "news",
    "button": null,
    "special": null,
    "previews": "",
    "permissions": "",
    "size": 0,
    "created_at": 0,
    "updated_at": 0,
    "stars_num": 700,
    "comments_num": 100
}
```

### __评论__ JSON

| 字段名 | 类型 | 描述
| - | :-: | -:
id | number | 评论 _CID_
author | number | 所有者 _UID_
app | number | 所在 _AID_
reply | number / null | 回复给 _CID_ 或不是回复
content | string | 内容
stars_num | number | 星标数目
replies_num | number | 回复数目
created_at | number(datetime) | 创建时间
updated_at | number(datetime) / null | 更新时间或没有更新过

#### Comment Examples

```json
{
    "id": 306,
    "author": 233,
    "app": 1,
    "reply": null,
    "content": "好耶（跑",
    "stars_num": 0,
    "replies_num": 0,
    "created_at": 1527693014709,
    "updated_at": null
}
```

```json
{
    "id": 500,
    "author": 234,
    "app": 5,
    "reply": 451,
    "content": "这个厉害了&em@doge/smile!&",
    "stars_num": 4,
    "replies_num": 0,
    "created_at": 1527693014809,
    "updated_at": null
}
```

```json
{
    "id": 62,
    "author": 3,
    "app": 3,
    "reply": null,
    "content": "&em@emoji/fish!&",
    "stars_num": 0,
    "replies_num": 0,
    "created_at": 1527693113700,
    "updated_at": 1527693113809
}
```

### __更新__ JSON

| 字段名 | 类型 | 描述
| - | :-: | -:
app | number | 更新目标 _AID_
ver | string | 版本名
rev | number | 修订号
install_url | string | 安装链接
updates | string | 更新内容
api_min | number / null | 最低兼容 __Android API__ 版本
api_target | number / null | 目标 __Android API__ 版本

#### Update Examples

```json
{
    "app": 1,
    "ver": "3.0.0",
    "rev": 14,
    "install_url": "coolapk:com.drakeet.purewriter",
    "updates": ":coolapk",
    "api_min": 17,
    "api_target": 24
}
```

### __时间线__ JSON

| 字段名 | 类型 | 描述
| - | :-: | -:
u | number | 用户 _UID_
t | number | 时间线类型
d | number | 数据
c | number(datetime) | 创建日期

#### Timeline Examples

```json
{
    "u": 233,
    "t": 8,
    "d": 1,
    "c": 1527693113809
}
```

### __通知__ JSON

| 字段名 | 类型 | 描述
| - | :-: | -:
user | number | 用户 _UID_
created_at | number(datetime) | 创建时间
type | number | 通知类型
data | number | 数据
enabled | boolean | 是否已阅

#### Notification Examples

```json
{
    "user": 233,
    "created_at": 1527693113809,
    "type": 1,
    "data": 542,
    "enabled": false
}
```
