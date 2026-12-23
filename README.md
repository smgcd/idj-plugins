# idj-plugins（自用合并订阅源）

i短剧（iDuanJu）插件订阅源：由两个上游源去重合并而成，插件包全部自托管，不再依赖上游站点存活。

**订阅地址**：`https://smgcd.github.io/idj-plugins/subscription.json`

在 App 里「我的 → 插件管理 → 添加订阅地址」粘贴上面地址即可。

**插件清单（哪个好哪个坏，逐个标注）**：[PLUGINS.md](PLUGINS.md)

## 合并说明（2026-12-23）

- 上游源 1：`https://my-name-is-alan.github.io/idj-plugins/subscription.json`（74 个）
- 上游源 2：`https://idjsrc.web.zaka.live/subscription.json`（348 个）
- 按插件 id 去重：重合 70 个，同 id 取高版本（红果短剧取源 1 的 2.0.24，其余重合多取源 2 的较新版本）
- 合并后共 **352** 个插件：结构完整可运行 **303** 个、裸清单坏包 **49** 个（见下）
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

## 裸清单坏包（只有清单、没有脚本，装上也用不了）

以下包在上游就只有 manifest、没有入口脚本（从未发布），按「全收」原则原样保留，仅在此点名：

- `com.idj.a123` 1.0.0
- `com.idj.bundled.avdb` 1.0.16
- `com.idj.bundled.avjb` 1.0.13
- `com.idj.bundled.avjoy` 1.0.12
- `com.idj.bundled.bulun` 1.0.17
- `com.idj.bundled.caoliu` 1.0.11
- `com.idj.bundled.douyinship` 1.0.11
- `com.idj.bundled.duanju84` 1.0.11
- `com.idj.bundled.duodu` 1.0.10
- `com.idj.bundled.fenghuang` 1.0.11
- `com.idj.bundled.footballlive` 1.0.14
- `com.idj.bundled.guoguo` 1.0.11
- `com.idj.bundled.hanxiaoquan` 1.0.12
- `com.idj.bundled.hanxiucao` 1.1.10
- `com.idj.bundled.heiliao51` 1.0.10
- `com.idj.bundled.hohoj` 1.0.14
- `com.idj.bundled.hongguo` 1.1.27
- `com.idj.bundled.huanghuo` 1.0.13
- `com.idj.bundled.huangtao` 1.0.10
- `com.idj.bundled.hudie` 1.0.11
- `com.idj.bundled.kafeizhibo` 1.0.17
- `com.idj.bundled.kuaigan` 1.0.10
- `com.idj.bundled.lizhi` 1.0.11
- `com.idj.bundled.noyboiwy` 1.0.19
- `com.idj.bundled.nuomi` 1.0.11
- `com.idj.bundled.seht` 1.0.14
- `com.idj.bundled.shufu` 1.0.11
- `com.idj.bundled.ssis` 1.0.10
- `com.idj.bundled.tangtoutiao` 1.0.10
- `com.idj.bundled.tangxin` 1.0.12
- `com.idj.bundled.waimaiyuans` 1.0.10
- `com.idj.bundled.wowxxx` 1.2.10
- `com.idj.bundled.xbookcn` 1.0.10
- `com.idj.bundled.xiangjiao` 1.0.13
- `com.idj.bundled.xiaokonglong` 1.0.13
- `com.idj.bundled.xiaotang` 1.0.11
- `com.idj.bundled.xifan` 1.0.17
- `com.idj.bundled.xigua` 1.0.10
- `com.idj.bundled.xs99` 1.0.11
- `com.idj.bundled.youliao` 1.1.10
- `com.idj.bundled.youzidj` 2.0.11
- `com.idj.bundled.yyduanju` 1.0.10
- `com.idj.bundled.zrfme` 1.0.15
- `com.idj.dsd-custom` 1.0.0
- `com.idj.ext.chaoduan` 1.0.14
- `com.idj.ext.duanjuone` 1.0.11
- `com.idj.ext.javday` 1.0.10
- `com.idj.ikanbot` 1.0.7
- `com.zaka.qqmanju` 1.0.14

## 注意

- 各插件包内 manifest 的 `update.url` 仍指向原作者地址，在 App 内对单个插件点「更新」可能会被原版覆盖；订阅级更新以本仓库为准。
- 插件版权归原作者，本仓库仅作个人自用备份与合并。
