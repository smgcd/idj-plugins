# idj-plugins（自用合并订阅源）

i短剧（iDuanJu）插件订阅源：由两个上游源去重合并而成，插件包全部自托管，不再依赖上游站点存活。

**订阅地址**：`https://smgcd.github.io/idj-plugins/subscription.json`

在 App 里「我的 → 插件管理 → 添加订阅地址」粘贴上面地址即可。

**插件清单（哪个好哪个坏，逐个标注）**：[PLUGINS.md](PLUGINS.md)

## 合并说明（2026-12-23）

- 上游源 1：`https://my-name-is-alan.github.io/idj-plugins/subscription.json`（74 个）
- 上游源 2：`https://idjsrc.web.zaka.live/subscription.json`（348 个）
- 按插件 id 去重：重合 70 个，同 id 取高版本（红果短剧取源 1 的 2.0.24，其余重合多取源 2 的较新版本）
- 合并后共 **352** 个插件：结构完整可运行 **337** 个、裸清单坏包 **15** 个（见下）
- 逐包校验：包内 manifest 的 id / 版本与本订阅条目全部一致，无错位

## 本地修复版（24 个，替换上游原版）

以下插件已于 2026-12-23 修复并全链复测可用，版本均已升版，本仓库收录的是修复版：

- `com.eric.idj.4kvm` 1.0.20
- `com.eric.idj.huanggua` 1.4.14
- `com.eric.idj.yeguodj` 0.4.15
- `com.idj.bundled.huangguaduanju` 1.0.6
- `com.idj.ext.dingjiaseku` 1.0.1
- `com.idj.ext.go2av` 1.0.1
- `com.idj.ext.henhenlu` 1.0.2
- `com.idj.ext.jin18` 1.0.1
- `com.idj.ext.km2` 1.0.1
- `com.idj.ext.md` 1.0.1
- `com.idj.ext.tasexy` 1.0.1
- `com.idj.ext.utube` 1.0.1
- `com.idj.ext.yiren` 1.0.1
- `com.idj.ext.zaketxfans` 1.0.1
- `com.iduanju.hp.av123` 1.0.2
- `com.iduanju.hp.danbooru` 1.0.2
- `com.iduanju.hp.ehentai` 1.0.2
- `com.iduanju.hp.gelbooru` 1.0.2
- `com.iduanju.hp.hanime` 1.0.2
- `com.iduanju.hp.popkontv-recording` 1.0.2
- `com.iduanju.hp.popkontv-shortvideo` 1.0.2
- `com.iduanju.hp.soop` 1.0.2
- `com.iduanju.hp.swag-shortvideo` 1.0.2
- `com.iduanju.hp.xlovecam` 1.0.2

## 散装本体找回重打包（6 个）

以下 6 个在订阅包里只有 manifest，但原作者在 Zaka 站上以散装形式（manifest.json + main.js 分开）发布了本体，已找回并按标准包格式重打包（作者原版脚本，未改代码，语法校验通过）：

- `com.eric.idj.tangxin` 糖心Vlog 1.0.0
- `com.eric.idj.footballlive` 足球直播 0.9.18
- `com.eric.idj.hgaihub` 黄瓜AI短剧 1.3.21
- `com.eric.idj.huangguo` 黄果短剧 1.1.11
- `com.eric.idj.stripchat` StripChat 1.0.0
- `com.eric.idj.xvideos` XVideos 1.0.13

## CF 手动验证兜底轮（2 个）

- A123 `com.idj.a123` 1.0.1：本体从零制作，manifest 已补 cloudflare 权限、integrity 已按新源码重算。执行台全链实测可用（该站 CF 按出口间歇触发，执行台两次直连均 200）；真机若被拦，点「去验证」手动过一次兜底，效果待真机确认。
- 西瓜短剧 `com.idj.bundled.xigua` 1.0.11：本体从零制作（接口图谱对齐站方 Web 端实现），integrity 已重算。执行台被 CF 全程拦截、本体只过了离线逻辑单测，**整体待真机**：装上后点「去验证」手动过验，再看首页/详情/播放；其中游客登录端点为候选试探式实现，若详情报权限错需回炉。

## 裸清单坏包（只有清单、没有脚本，装上也用不了）

以下包在上游就只有 manifest、没有入口脚本（从未发布），按「全收」原则原样保留，仅在此点名：

- `com.idj.bundled.avdb` 1.0.16
- `com.idj.bundled.caoliu` 1.0.11
- `com.idj.bundled.duodu` 1.0.10
- `com.idj.bundled.footballlive` 1.0.14
- `com.idj.bundled.guoguo` 1.0.11
- `com.idj.bundled.hanxiaoquan` 1.0.12
- `com.idj.bundled.hanxiucao` 1.1.10
- `com.idj.bundled.heiliao51` 1.0.10
- `com.idj.bundled.hongguo` 1.1.27
- `com.idj.bundled.kafeizhibo` 1.0.17
- `com.idj.bundled.kuaigan` 1.0.10
- `com.idj.bundled.xifan` 1.0.17
- `com.idj.bundled.youliao` 1.1.10
- `com.idj.bundled.yyduanju` 1.0.10
- `com.zaka.qqmanju` 1.0.14

## 注意

- 各插件包内 manifest 的 `update.url` 仍指向原作者地址，在 App 内对单个插件点「更新」可能会被原版覆盖；订阅级更新以本仓库为准。
- 插件版权归原作者，本仓库仅作个人自用备份与合并。

## 2026-12-30 全盘排查处置

对订阅内 338 个插件做了全盘排查（机械校验 + 逐个源码深审），处置如下：

- **integrity 修复 33 个**：包内哈希与文件内容不一致，按现文件重算，全部升版。
- **权限补 4 个**：dj69、jav380 补子域通配；avjoy 补迁址新域 huangguo04.net；xiaotang 补现行主域 xiaobingduanju.com。
- **henhenlu**：删除指向第三方仓库的 update.url（不受控外部更新通道）。
- **红线摘除 5 个**：dsd-custom（VIP 绕行）、huai（自动注册刷奖励）、hgdjv（写死设备 ID + 伪造签名）、hjapp（自动注册 + 写死协议密钥）、hghub（复刻加密授权协议）。包文件留仓归档，不再上架。
- 处置后订阅内共 **333** 个插件。

## 2026-12-30 全盘排查处置批 2（断链重修）

- 断链重修 6 个：seht（搜索改走站方 /tag/ 路径 + 封面 CDN 权限）、xiangjiao（theaterCards 按字段名重写解析 + 封面 CDN 权限）、avhwa（整站迁址 kissjav.li）、aidj（详情改 og 元数据；该站此板块内容已变图集，detail 如实返回图集信息、play 显式报错，不再伪造集数）、yiren（年龄门公开表单流程 + playback-data 直链重建）、18av（解包站方公开脚本读通取流机制后重写 detail/play、清推广文案）。
- 深审误判死亡复活 5 个：guochanheiliao（修两处造假：取不到流改显式报错、空列表不再伪造条目）、tasexy（按现站结构重写卡片解析 + 补封面域权限）、sc123jf / shaofu / tokyomotion 验链完好无改动。
- 坐实死亡摘除 2 个：51xz（域名被劫持）、nvku（唯一镜像失效）；包文件仍留仓归档。dage 站点维护中（500），暂留观察。
- 机械补修：字符串形 integrity 全仓复核发现 10 个对不上（多为本地修复版改码未重算），已全部重算升版。
- 订阅总数 333 → 331。
- 重复插件二选一：jinguo 与 jinguoduanju 同为金果短剧服务的双插件，按用户决定留 jinguo（shortdrama 类型正确、源码可读、权限干净），jinguoduanju 摘除（包留仓归档）。订阅 331 → 330。

## 2026-12-30 全盘排查处置批 3（MINOR 家族批修）

- 失败伪装成空结果（统一改显式报错）：MacCMS 资源站模板 7 个、insav/javmit/javzw/jin18/kankux/md/memojav/mose365 的 detail、kafeizhibo、eric.xvideos、guohnsqj、xingkongfuli、hl365、jm18comic、hqporner 等。
- 静默给错东西（逐个断掉造假路径，桩回放新旧对照）：duanjujui 播错集、duanjutv 伪造集数、subvod 首页冒充分类、missav 猜测流、shenye 拿播放页冒充 mp4、hgtvim 拿 /play/ 页冒充 HLS、guochanheiliao 造集兜底。
- 分页：xnxx/xvideos/taiav/xianxia/one/duanjutv/4kvm/kugou 的 hasMore 与翻页参数按实证或同构依据修正。
- 写死分类：asextv/avyanjiuyuan 改动态补分类、vjav 改实时接口拉取（失败回退快照）。
- PROMO 清理：dsd、ppp、ai2048 的 desc 推广文案清除（连同批 2 的 18av，共 4 个清完）。
- 权限与 CDN 对齐：huanghuo（分片 CDN rgwwmg.cn + 分类/搜索封面补提取 + .bnc 加密封面描述披露）、ixxx、koreanbj-recording、lizhi（封面域补充；加密封面解密密钥不在任何公开材料内，无法离线修复，描述已如实更正）。
- iqqr2 主站迁址 iqqcj.com 已跟进。javmenu 分页形态、91porn 分类、fuchou/hmav 封面为待验项，已在排查台账留痕。
