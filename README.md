# idj-plugins（自用合并订阅源）

i短剧（iDuanJu）插件订阅源：由两个上游源去重合并而成，插件包全部自托管，不再依赖上游站点存活。

**订阅地址**：`https://smgcd.github.io/idj-plugins/subscription.json`

在 App 里「我的 → 插件管理 → 添加订阅地址」粘贴上面地址即可。

**插件清单（哪个好哪个坏，逐个标注）**：[PLUGINS.md](PLUGINS.md)

## 合并说明（2026-12-23）

- 上游源 1：`https://my-name-is-alan.github.io/idj-plugins/subscription.json`（74 个）
- 上游源 2：`https://idjsrc.web.zaka.live/subscription.json`（348 个）
- 按插件 id 去重：重合 70 个，同 id 取高版本（红果短剧取源 1 的 2.0.24，其余重合多取源 2 的较新版本）
- 合并后共 **352** 个插件：结构完整可运行 **335** 个、裸清单坏包 **17** 个（见下）
- 逐包校验：包内 manifest 的 id / 版本与本订阅条目全部一致，无错位

## 本地修复版（24 个，替换上游原版）

以下插件已于 2026-12-23 修复并全链复测可用，版本均已升版，本仓库收录的是修复版：

- `com.eric.idj.4kvm` 1.0.20
- `com.eric.idj.huanggua` 1.4.14
- `com.eric.idj.yeguodj` 0.4.15
- `com.idj.bundled.huangguaduanju` 1.0.6
- `com.idj.ext.dingjiaseku` 1.0.1
- `com.idj.ext.go2av` 1.0.1
- `com.idj.ext.henhenlu` 1.0.1
- `com.idj.ext.jin18` 1.0.1
- `com.idj.ext.km2` 1.0.1
- `com.idj.ext.md` 1.0.1
- `com.idj.ext.tasexy` 1.0.1
- `com.idj.ext.utube` 1.0.1
- `com.idj.ext.yiren` 1.0.1
- `com.idj.ext.zaketxfans` 1.0.1
- `com.iduanju.hp.av123` 1.0.1
- `com.iduanju.hp.danbooru` 1.0.1
- `com.iduanju.hp.ehentai` 1.0.1
- `com.iduanju.hp.gelbooru` 1.0.1
- `com.iduanju.hp.hanime` 1.0.1
- `com.iduanju.hp.popkontv-recording` 1.0.1
- `com.iduanju.hp.popkontv-shortvideo` 1.0.1
- `com.iduanju.hp.soop` 1.0.2
- `com.iduanju.hp.swag-shortvideo` 1.0.1
- `com.iduanju.hp.xlovecam` 1.0.1

## 散装本体找回重打包（6 个）

以下 6 个在订阅包里只有 manifest，但原作者在 Zaka 站上以散装形式（manifest.json + main.js 分开）发布了本体，已找回并按标准包格式重打包（作者原版脚本，未改代码，语法校验通过）：

- `com.eric.idj.tangxin` 糖心Vlog 1.0.0
- `com.eric.idj.footballlive` 足球直播 0.9.18
- `com.eric.idj.hgaihub` 黄瓜AI短剧 1.3.21
- `com.eric.idj.huangguo` 黄果短剧 1.1.11
- `com.eric.idj.stripchat` StripChat 1.0.0
- `com.eric.idj.xvideos` XVideos 1.0.13

## 裸包从零制作（32 个，参照原 manifest 规格重写本体）

以下插件原包只有 manifest、全网无本体，已按 manifest 的规格（域名/能力/站点结构描述）参照同家族插件从零制作本体，在执行台全链复测。版本均在原版基础上 +0.0.1。

### 全链可用（29 个）

- 爱薇社区 `com.idj.bundled.avjb` 1.0.14
- AVJOY `com.idj.bundled.avjoy` 1.0.13
- 海角乱伦 `com.idj.bundled.bulun` 1.0.18
- 抖阴视频 `com.idj.bundled.douyinship` 1.0.12
- 凤凰短剧 `com.idj.bundled.fenghuang` 1.0.12
- HoHo `com.idj.bundled.hohoj` 1.0.15
- 黄火短剧 `com.idj.bundled.huanghuo` 1.0.14
- 黄桃短剧 `com.idj.bundled.huangtao` 1.0.11
- 南瓜影视 `com.idj.bundled.hudie` 1.0.12
- 荔枝短剧 `com.idj.bundled.lizhi` 1.0.12
- 糯米短剧 `com.idj.bundled.nuomi` 1.0.12
- 色花堂 `com.idj.bundled.seht` 1.0.15
- 熟妇天堂 `com.idj.bundled.shufu` 1.0.12
- SSIS1 `com.idj.bundled.ssis` 1.0.11
- 汤头条 `com.idj.bundled.tangtoutiao` 1.0.11
- 糖心Vlog `com.idj.bundled.tangxin` 1.0.13
- 外卖媛AV `com.idj.bundled.waimaiyuans` 1.0.11
- WOWXXX `com.idj.bundled.wowxxx` 1.2.11
- xbook小说 `com.idj.bundled.xbookcn` 1.0.11
- 香蕉短剧 `com.idj.bundled.xiangjiao` 1.0.14
- 恐龙短剧 `com.idj.bundled.xiaokonglong` 1.0.14
- 小唐短剧 `com.idj.bundled.xiaotang` 1.0.12
- 99小说 `com.idj.bundled.xs99` 1.0.12
- ZRF聚合 `com.idj.bundled.zrfme` 1.0.16
- 帝果 `com.idj.dsd-custom` 1.0.1
- 超短剧 `com.idj.ext.chaoduan` 1.0.15
- 短剧one `com.idj.ext.duanjuone` 1.0.12
- JAVDAY `com.idj.ext.javday` 1.0.11
- 爱看机器人 `com.idj.ikanbot` 1.0.8

### 部分可用（3 个，本体已做，播放环被站点侧门槛挡住）

- 短剧巴士 `com.idj.bundled.duanju84` 1.0.12：五步全通，流 CDN 只认中国 IP，待中国 IP 复验
- 汽水短剧 `com.idj.bundled.noyboiwy` 1.0.20：列表/详情全通，播放需登录态 Cookie + SDK 签名
- 柚子短剧 `com.idj.bundled.youzidj` 2.0.12：列表/详情全通，播放有凭证门（403）

注意事项：avjoy 站点已迁新域名（不在原 manifest 权限内，App 安装时需点批准）；lizhi / huanghuo / noyboiwy 的封面是站方加密图且原作者解密资产已不存在，包里用原图 URL 占位，App 内封面可能显示异常，播放不受影响。另有 2 个待验（足球直播 bundled 版、咖啡体育：本体已备、卡在本台出口连通性，未打包，仍按裸包保留）与 15 个不可做（死站/强验证/需服务端密钥等，逐个证据见本机 repair49/TRIAGE.md），仍在下方裸坏包名单中。

## 裸清单坏包（只有清单、没有脚本，装上也用不了）

以下包在上游就只有 manifest、没有入口脚本（从未发布），按「全收」原则原样保留，仅在此点名：

- `com.idj.a123` 1.0.0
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
- `com.idj.bundled.xigua` 1.0.10
- `com.idj.bundled.youliao` 1.1.10
- `com.idj.bundled.yyduanju` 1.0.10
- `com.zaka.qqmanju` 1.0.14

## 注意

- 各插件包内 manifest 的 `update.url` 仍指向原作者地址，在 App 内对单个插件点「更新」可能会被原版覆盖；订阅级更新以本仓库为准。
- 插件版权归原作者，本仓库仅作个人自用备份与合并。
