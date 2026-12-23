# 插件清单（2026-12-23 合并版）

总数 **352**：✅ 可用（结构完整）**335** ｜ ❌ 坏的（裸清单无脚本）**17** ｜ 🔧 其中本地修复版 **24**（已含在可用数内）

判定标准：包文件为完整 JSON 且含 `files` 入口脚本 = 可用；包文件只有 manifest、没有脚本文件 = 坏的（上游从未发布脚本，装进 App 会报语法错）。逐包校验表在本机 `~/workspace/idj-merged/final-report.tsv`（含每包大小与 sha256）。

坏的 17 个全部是「本身就没有插件本体」：包文件就是一份 manifest、一行脚本都没有。其中 15 个经分诊不可做（死站/强验证/需服务端密钥等）、2 个待验（本体已备、卡在本台出口）。同类包中 6 个的本体以散装形式在原作者站上找回重打包、32 个已参照 manifest 规格从零制作本体（29 全链可用 + 3 部分可用），均归入可用，名单见仓库 README。

## 🔧 本地修复版（24 个，替换上游原版，全链复测可用）

| 名称 | id | 版本 | 类型 |
|---|---|---|---|
| 4KVM | `com.eric.idj.4kvm` | 1.0.20 | video |
| 黄瓜短剧 | `com.eric.idj.huanggua` | 1.4.14 | shortdrama |
| 野果短剧 | `com.eric.idj.yeguodj` | 0.4.15 | shortdrama |
| 黄瓜短剧 | `com.idj.bundled.huangguaduanju` | 1.0.6 | video |
| 顶级AI色库 | `com.idj.ext.dingjiaseku` | 1.0.1 | video |
| 🔞🆕Go2AV┃工口エロ | `com.idj.ext.go2av` | 1.0.1 | video |
| 狠狠撸 | `com.idj.ext.henhenlu` | 1.0.1 | video |
| 18禁乐园 | `com.idj.ext.jin18` | 1.0.1 | video |
| 新快猫 | `com.idj.ext.km2` | 1.0.1 | video |
| 麻豆 | `com.idj.ext.md` | 1.0.1 | video |
| Tasexy | `com.idj.ext.tasexy` | 1.0.1 | video |
| Utube | `com.idj.ext.utube` | 1.0.1 | video |
| 伊人AV | `com.idj.ext.yiren` | 1.0.1 | video |
| 糖心Fans | `com.idj.ext.zaketxfans` | 1.0.1 | video |
| 123AV | `com.iduanju.hp.av123` | 1.0.1 | video |
| Danbooru | `com.iduanju.hp.danbooru` | 1.0.1 | comic |
| E-Hentai | `com.iduanju.hp.ehentai` | 1.0.1 | comic |
| Gelbooru | `com.iduanju.hp.gelbooru` | 1.0.1 | comic |
| Hanime.tv | `com.iduanju.hp.hanime` | 1.0.1 | video |
| PopkonTV 录播 | `com.iduanju.hp.popkontv-recording` | 1.0.1 | video |
| PopkonTV 短视频 | `com.iduanju.hp.popkontv-shortvideo` | 1.0.1 | shortdrama |
| SOOP | `com.iduanju.hp.soop` | 1.0.2 | video |
| SWAG 短视频 | `com.iduanju.hp.swag-shortvideo` | 1.0.1 | shortdrama |
| XloveCam | `com.iduanju.hp.xlovecam` | 1.0.1 | video |

## ✅ 可用（335 个，含上面 24 个修复版）

| 名称 | id | 版本 | 来源 | 类型 | 成人 |
|---|---|---|---|---|---|
| 4KVM | `com.eric.idj.4kvm` | 1.0.20 | 本地修复 | video |  |
| 足球直播 | `com.eric.idj.footballlive` | 0.9.18 | 源2 Zaka | live |  |
| 黄瓜AI短剧 | `com.eric.idj.hgaihub` | 1.3.21 | 源2 Zaka | shortdrama | 是 |
| 黄瓜短剧 | `com.eric.idj.huanggua` | 1.4.14 | 本地修复 | shortdrama | 是 |
| 黄果短剧 | `com.eric.idj.huangguo` | 1.1.11 | 源2 Zaka | shortdrama | 是 |
| StripChat | `com.eric.idj.stripchat` | 1.0.0 | 源2 Zaka | video | 是 |
| 糖心Vlog | `com.eric.idj.tangxin` | 1.0.0 | 源2 Zaka | video | 是 |
| XVideos | `com.eric.idj.xvideos` | 1.0.13 | 源2 Zaka | video | 是 |
| 野果短剧 | `com.eric.idj.yeguodj` | 0.4.15 | 本地修复 | shortdrama | 是 |
| 911爆料 | `com.idj.911bl` | 1.0.12 | 源1 Alan | video | 是 |
| 2048 AI短剧 | `com.idj.ai2048` | 1.0.0 | 源2 Zaka | video | 是 |
| 51短剧 | `com.idj.bundled.51duanju` | 1.0.10 | 源2 Zaka | video | 是 |
| 57短剧 | `com.idj.bundled.57duanju` | 1.0.11 | 源2 Zaka | video | 是 |
| 6chua | `com.idj.bundled.6chua` | 1.0.1 | 源2 Zaka | video | 是 |
| 91短剧 | `com.idj.bundled.91duanju` | 1.0.10 | 源2 Zaka | video | 是 |
| 91Porn | `com.idj.bundled.91porn` | 1.0.18 | 源1 Alan | video | 是 |
| 爱薇社区 | `com.idj.bundled.avjb` | 1.0.14 | 源2 Zaka | video | 是 |
| AVJOY | `com.idj.bundled.avjoy` | 1.0.13 | 源2 Zaka | video | 是 |
| 海角乱伦 | `com.idj.bundled.bulun` | 1.0.18 | 源2 Zaka | video | 是 |
| 抖阴视频 | `com.idj.bundled.douyinship` | 1.0.12 | 源2 Zaka | video | 是 |
| 短剧巴士 | `com.idj.bundled.duanju84` | 1.0.12 | 源2 Zaka | video | 是 |
| Eporner | `com.idj.bundled.eporner` | 1.1.2 | 源2 Zaka | video | 是 |
| 凤凰短剧 | `com.idj.bundled.fenghuang` | 1.0.12 | 源2 Zaka | video | 是 |
| Hanime1 | `com.idj.bundled.hanime1` | 1.1.5 | 源2 Zaka | video | 是 |
| HoHo | `com.idj.bundled.hohoj` | 1.0.15 | 源2 Zaka | video | 是 |
| HQPorner | `com.idj.bundled.hqporner` | 1.1.3 | 源2 Zaka | video | 是 |
| 黄瓜短剧 | `com.idj.bundled.huangguaduanju` | 1.0.6 | 本地修复 | video | 是 |
| 黄火短剧 | `com.idj.bundled.huanghuo` | 1.0.14 | 源2 Zaka | video | 是 |
| 黄桃短剧 | `com.idj.bundled.huangtao` | 1.0.11 | 源2 Zaka | video | 是 |
| 南瓜影视 | `com.idj.bundled.hudie` | 1.0.12 | 源2 Zaka | video | 是 |
| Jable | `com.idj.bundled.jable` | 1.1.2 | 源2 Zaka | video | 是 |
| JAVHD | `com.idj.bundled.javhd` | 1.0.5 | 源2 Zaka | video | 是 |
| 18comic 禁漫 | `com.idj.bundled.jm18comic` | 1.0.1 | 源1 Alan | comic | 是 |
| Komikindo | `com.idj.bundled.komikindo` | 1.0.1 | 源2 Zaka | comic | 是 |
| 荔枝短剧 | `com.idj.bundled.lizhi` | 1.0.12 | 源2 Zaka | video | 是 |
| Manga18fx | `com.idj.bundled.manga18fx` | 1.1.2 | 源2 Zaka | comic | 是 |
| MissAV | `com.idj.bundled.missav` | 1.1.2 | 源2 Zaka | video | 是 |
| 汽水短剧 | `com.idj.bundled.noyboiwy` | 1.0.20 | 源2 Zaka | video | 是 |
| 糯米短剧 | `com.idj.bundled.nuomi` | 1.0.12 | 源2 Zaka | video | 是 |
| ONE一个 | `com.idj.bundled.one` | 1.0.0 | 源2 Zaka | video | 是 |
| Pornhub | `com.idj.bundled.pornhub` | 1.1.9 | 源2 Zaka | video | 是 |
| 亚洲素人 | `com.idj.bundled.ppp` | 1.0.6 | 源2 Zaka | video | 是 |
| RedTube | `com.idj.bundled.redtube` | 1.1.2 | 源2 Zaka | video | 是 |
| 色花堂 | `com.idj.bundled.seht` | 1.0.15 | 源2 Zaka | video | 是 |
| 深夜短剧 | `com.idj.bundled.shenye` | 1.0.10 | 源2 Zaka | video | 是 |
| 熟妇天堂 | `com.idj.bundled.shufu` | 1.0.12 | 源2 Zaka | video | 是 |
| SSIS1 | `com.idj.bundled.ssis` | 1.0.11 | 源2 Zaka | video | 是 |
| 汤头条 | `com.idj.bundled.tangtoutiao` | 1.0.11 | 源2 Zaka | video | 是 |
| 糖心Vlog | `com.idj.bundled.tangxin` | 1.0.13 | 源2 Zaka | video | 是 |
| 634影视 | `com.idj.bundled.tx634` | 1.1.2 | 源1 Alan | video | 是 |
| 外卖媛AV | `com.idj.bundled.waimaiyuans` | 1.0.11 | 源2 Zaka | video | 是 |
| Whos.tv | `com.idj.bundled.whos` | 1.0.4 | 源2 Zaka | video | 是 |
| WOWXXX | `com.idj.bundled.wowxxx` | 1.2.11 | 源2 Zaka | video | 是 |
| xbook小说 | `com.idj.bundled.xbookcn` | 1.0.11 | 源2 Zaka | novel | 是 |
| 香蕉短剧 | `com.idj.bundled.xiangjiao` | 1.0.14 | 源2 Zaka | video | 是 |
| 恐龙短剧 | `com.idj.bundled.xiaokonglong` | 1.0.14 | 源2 Zaka | video | 是 |
| 小唐短剧 | `com.idj.bundled.xiaotang` | 1.0.12 | 源2 Zaka | video | 是 |
| XNXX | `com.idj.bundled.xnxx` | 1.1.2 | 源2 Zaka | video | 是 |
| 99小说 | `com.idj.bundled.xs99` | 1.0.12 | 源2 Zaka | novel | 是 |
| XVideos | `com.idj.bundled.xvideos` | 1.1.3 | 源2 Zaka | video | 是 |
| YouPorn | `com.idj.bundled.youporn` | 1.1.2 | 源2 Zaka | video | 是 |
| 柚子短剧 | `com.idj.bundled.youzidj` | 2.0.12 | 源2 Zaka | video | 是 |
| ZRF聚合 | `com.idj.bundled.zrfme` | 1.0.16 | 源2 Zaka | video |  |
| 帝果 | `com.idj.dsd-custom` | 1.0.1 | 源2 Zaka | video | 是 |
| 18AV | `com.idj.ext.18av` | 1.0.3 | 源2 Zaka | video | 是 |
| 321AV | `com.idj.ext.321av` | 1.0.1 | 源2 Zaka | video | 是 |
| 51X | `com.idj.ext.51xz` | 1.0.0 | 源2 Zaka | video | 是 |
| 591AV┃亚洲素人 | `com.idj.ext.591av` | 1.0.1 | 源2 Zaka | video | 是 |
| 6789影视 | `com.idj.ext.6789ysw` | 1.0.0 | 源2 Zaka | video |  |
| 👑帝皇影视┃黄色仓库 | `com.idj.ext.69ck` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞🆕69VJ┃xvideos片库 | `com.idj.ext.69vj` | 1.0.0 | 源2 Zaka | video | 是 |
| 91成人短剧 | `com.idj.ext.91crdjai` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| 久久热┃KVS直取384P | `com.idj.ext.99jj` | 1.0.0 | 源2 Zaka | video | 是 |
| ABJAV | `com.idj.ext.abjav` | 1.0.0 | 源2 Zaka | video | 是 |
| 2026短剧AI | `com.idj.ext.ai2026` | 1.0.0 | 源2 Zaka | video | 是 |
| 2048AI | `com.idj.ext.ai2048` | 1.0.1 | 源2 Zaka | video | 是 |
| 4K.AI短剧 | `com.idj.ext.ai4k` | 1.0.0 | 源2 Zaka | video | 是 |
| 爱豆 | `com.idj.ext.aida3` | 1.0.3 | 源2 Zaka | video | 是 |
| AI短剧AV | `com.idj.ext.aidj` | 1.0.0 | 源2 Zaka | video | 是 |
| AI短剧网 | `com.idj.ext.aiduanju` | 1.0.1 | 源2 Zaka | video | 是 |
| 爱果短剧 | `com.idj.ext.aiguo` | 1.0.3 | 源2 Zaka | video | 是 |
| AIHI | `com.idj.ext.aihi` | 1.0.0 | 源2 Zaka | video | 是 |
| AiJav | `com.idj.ext.aijav` | 1.0.0 | 源2 Zaka | video | 是 |
| 新黄果短剧 | `com.idj.ext.aimove` | 1.0.0 | 源2 Zaka | video | 是 |
| AiPorn | `com.idj.ext.aipornx` | 1.0.0 | 源2 Zaka | video | 是 |
| Ai小视频 | `com.idj.ext.aisxpc` | 1.0.0 | 源2 Zaka | video | 是 |
| AI污短剧 | `com.idj.ext.aiwu` | 1.0.0 | 源2 Zaka | video | 是 |
| AI淫航 | `com.idj.ext.aiyinhang` | 1.0.1 | 源2 Zaka | video | 是 |
| 咕咚影院 | `com.idj.ext.anet88` | 1.0.0 | 源2 Zaka | video |  |
| 奥斯卡资源 | `com.idj.ext.aosikazy` | 1.0.0 | 源2 Zaka | video | 是 |
| A色TV | `com.idj.ext.asextv` | 1.0.0 | 源2 Zaka | video | 是 |
| AV大平台 | `com.idj.ext.avbigplat` | 1.0.0 | 源2 Zaka | video | 是 |
| AVHWA | `com.idj.ext.avhwa` | 1.0.0 | 源2 Zaka | video | 是 |
| AV Today | `com.idj.ext.avtoday` | 1.0.0 | 源2 Zaka | video | 是 |
| AV研究院 | `com.idj.ext.avyanjiuyuan` | 1.0.0 | 源2 Zaka | video | 是 |
| 厂长资源 | `com.idj.ext.changzhangzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 超短剧 | `com.idj.ext.chaoduan` | 1.0.15 | 源2 Zaka | video | 是 |
| 潮流AV | `com.idj.ext.chaoliu` | 1.3.7 | 源2 Zaka | video | 是 |
| 橙果短剧 | `com.idj.ext.chengguo` | 1.0.4 | 源2 Zaka | video | 是 |
| 中国X站 | `com.idj.ext.chinax` | 1.0.0 | 源2 Zaka | video | 是 |
| 中国X站精选 | `com.idj.ext.chinaxjx` | 1.0.0 | 源2 Zaka | video | 是 |
| CK伦理资源 | `com.idj.ext.ckzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞中文秘密资源┃国产+有码 | `com.idj.ext.cn` | 1.0.0 | 源2 Zaka | video | 是 |
| 酷愛成人網 | `com.idj.ext.coolinet` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞🆕91成人短剧┃AI合成 | `com.idj.ext.crdj` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| 大地资源 | `com.idj.ext.dadizy` | 1.0.0 | 源2 Zaka | video | 是 |
| 大哥视频 | `com.idj.ext.dage` | 1.0.0 | 源2 Zaka | video | 是 |
| 大奶Ai短剧 | `com.idj.ext.danai` | 1.0.0 | 源2 Zaka | video | 是 |
| 大奶子资源 | `com.idj.ext.danaizizy` | 1.0.0 | 源2 Zaka | video | 是 |
| 天天A片 | `com.idj.ext.dayday` | 1.0.0 | 源2 Zaka | video | 是 |
| 多多短剧 | `com.idj.ext.dddj` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| 低端影视 | `com.idj.ext.ddys` | 1.0.0 | 源2 Zaka | video |  |
| 顶级AI色库 | `com.idj.ext.dingjiaseku` | 1.0.1 | 本地修复 | video | 是 |
| 69短剧 | `com.idj.ext.dj69` | 1.0.0 | 源2 Zaka | video | 是 |
| 短剧窝 | `com.idj.ext.djwo` | 1.0.0 | 源2 Zaka | video | 是 |
| 豆豆资源 | `com.idj.ext.doudouzy` | 1.0.0 | 源2 Zaka | video | 是 |
| DSAV | `com.idj.ext.dsav` | 1.0.6 | 源2 Zaka | video | 是 |
| 帝果 | `com.idj.ext.dsd` | 1.1.3 | 源2 Zaka | video | 是 |
| 短剧合集 | `com.idj.ext.duanjuhe` | 1.0.3 | 源2 Zaka | video |  |
| 短剧one | `com.idj.ext.duanjuone` | 1.0.12 | 源2 Zaka | video | 是 |
| Eporner | `com.idj.ext.eporner` | 1.0.2 | 源2 Zaka | video | 是 |
| Evojav | `com.idj.ext.evojav` | 1.0.11 | 源2 Zaka | video | 是 |
| 番号资源 | `com.idj.ext.fanhaozy` | 1.0.0 | 源2 Zaka | video | 是 |
| 飞快TV | `com.idj.ext.feikuai` | 1.0.0 | 源2 Zaka | video |  |
| 星空影院 | `com.idj.ext.ffv1` | 1.0.0 | 源2 Zaka | video |  |
| AI小视频·ficeforand | `com.idj.ext.ficeforand` | 1.0.0 | 源2 Zaka | video | 是 |
| 妇愁者联盟 | `com.idj.ext.fuchou` | 1.0.0 | 源2 Zaka | video | 是 |
| GetAV┃綜合 | `com.idj.ext.getav` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞🆕Go2AV┃工口エロ | `com.idj.ext.go2av` | 1.0.1 | 本地修复 | video | 是 |
| 高清仓库 | `com.idj.ext.gqck` | 1.0.0 | 源2 Zaka | video | 是 |
| 欲望乐园 | `com.idj.ext.guohnsqj` | 1.0.0 | 源2 Zaka | video | 是 |
| 古装AI | `com.idj.ext.guzhuang` | 1.0.0 | 源2 Zaka | video | 是 |
| Hanime1 | `com.idj.ext.hanime1` | 1.0.4 | 源2 Zaka | video | 是 |
| HBook | `com.idj.ext.hbook` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞黄豆短剧┃AI短剧+漫剧 | `com.idj.ext.hddj` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| H-短剧 | `com.idj.ext.hduanju` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| 嘿嘿资源 | `com.idj.ext.heiheizy` | 1.0.0 | 源2 Zaka | video | 是 |
| 黑料资源 | `com.idj.ext.heiliaozy` | 1.0.0 | 源2 Zaka | video | 是 |
| 黑桃短剧 | `com.idj.ext.heitaoduanju` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| 狠狠撸 | `com.idj.ext.henhenlu` | 1.0.1 | 本地修复 | video | 是 |
| HereXXX | `com.idj.ext.herexxx` | 1.0.0 | 源2 Zaka | video | 是 |
| 黄瓜AI短剧 | `com.idj.ext.hgai` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| 黄果AI短剧 | `com.idj.ext.hgaidj` | 1.0.0 | 源2 Zaka | video | 是 |
| 黄果短剧┃AI成人短剧 | `com.idj.ext.hgdj` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| 黄果短剧视频 | `com.idj.ext.hgdjv` | 1.0.0 | 源2 Zaka | video | 是 |
| HGhub | `com.idj.ext.hghub` | 1.0.0 | 源2 Zaka | video | 是 |
| 黄果短剧HGTV | `com.idj.ext.hgtvim` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| 海角社区┃App版 | `com.idj.ext.hjapp` | 1.0.0 | 源2 Zaka | video | 是 |
| 黑料不打烊 | `com.idj.ext.hl365` | 1.0.0 | 源2 Zaka | video | 是 |
| 河马AV | `com.idj.ext.hmav` | 1.0.1 | 源2 Zaka | video | 是 |
| 红楼资源 | `com.idj.ext.honglouzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 红裸短剧 | `com.idj.ext.hongluo` | 1.0.0 | 源2 Zaka | video | 是 |
| 红牛资源 | `com.idj.ext.hongniuzy` | 1.0.0 | 源2 Zaka | video | 是 |
| HQPorner | `com.idj.ext.hqporner` | 1.0.0 | 源2 Zaka | video | 是 |
| 👑帝皇影视┃黄色仓库② | `com.idj.ext.hsck` | 1.0.0 | 源2 Zaka | video | 是 |
| 黄色仓库资源 | `com.idj.ext.hsckzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞HSTV | `com.idj.ext.hstv` | 1.0.0 | 源2 Zaka | video | 是 |
| 欢爱 | `com.idj.ext.huai` | 1.0.0 | 源2 Zaka | video | 是 |
| 黄瓜资源 | `com.idj.ext.huangguazy` | 1.0.0 | 源2 Zaka | video | 是 |
| 黄果漫剧 | `com.idj.ext.huangguomanju` | 1.0.0 | 源2 Zaka | video | 是 |
| 剧果 | `com.idj.ext.huangju` | 1.0.5 | 源2 Zaka | video | 是 |
| 黄色仓库 | `com.idj.ext.huangsecangku` | 1.0.0 | 源2 Zaka | video | 是 |
| 幻影AI | `com.idj.ext.huanyingai` | 1.0.0 | 源2 Zaka | video | 是 |
| 火速资源 | `com.idj.ext.huosuzy` | 1.0.0 | 源2 Zaka | video | 是 |
| iKun资源 | `com.idj.ext.ikunzy` | 1.0.0 | 源2 Zaka | video | 是 |
| INSAV | `com.idj.ext.insav` | 1.0.0 | 源2 Zaka | video | 是 |
| 爱奇艺影视 | `com.idj.ext.iqiyizy` | 1.0.0 | 源2 Zaka | video | 是 |
| iQQTV | `com.idj.ext.iqqr2` | 1.0.0 | 源2 Zaka | video | 是 |
| Jable | `com.idj.ext.jable` | 1.0.7 | 源2 Zaka | video | 是 |
| 後宮電影院 | `com.idj.ext.jack20` | 1.0.0 | 源2 Zaka | video | 是 |
| AV18.Live | `com.idj.ext.jav188` | 1.0.0 | 源2 Zaka | video | 是 |
| JAV380┃無碼 | `com.idj.ext.jav380` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞🆕JAV777┃新片 | `com.idj.ext.jav777` | 1.0.0 | 源2 Zaka | video | 是 |
| JAVDAY | `com.idj.ext.javday` | 1.0.11 | 源2 Zaka | video | 是 |
| JJavFun | `com.idj.ext.javfun` | 1.0.0 | 源2 Zaka | video | 是 |
| JAVHDTube | `com.idj.ext.javhdtube` | 1.0.0 | 源2 Zaka | video | 是 |
| JAVMAP┃日本AV大全 | `com.idj.ext.javmap` | 1.0.0 | 源2 Zaka | video | 是 |
| JAV目錄大全 | `com.idj.ext.javmenu` | 1.0.0 | 源2 Zaka | video | 是 |
| JAVMIT | `com.idj.ext.javmit` | 1.0.0 | 源2 Zaka | video | 是 |
| Javmix | `com.idj.ext.javmix` | 1.0.3 | 源2 Zaka | video | 是 |
| 🔞JavPlay┃綜合 | `com.idj.ext.javplay` | 1.0.0 | 源2 Zaka | video | 是 |
| JAVSiri | `com.idj.ext.javsiri` | 1.0.0 | 源2 Zaka | video | 是 |
| JavTiful | `com.idj.ext.javtiful` | 1.7.3 | 源2 Zaka | video | 是 |
| 🔞🆕JAVWine┃歐美無碼 | `com.idj.ext.javwine` | 1.0.0 | 源2 Zaka | video | 是 |
| Jav中文 | `com.idj.ext.javzw` | 1.0.0 | 源2 Zaka | video | 是 |
| 18禁乐园 | `com.idj.ext.jin18` | 1.0.1 | 本地修复 | video | 是 |
| 金果短剧 | `com.idj.ext.jinguo` | 1.0.0 | 源2 Zaka | shortdrama | 是 |
| 禁果短剧 | `com.idj.ext.jinguoduanju` | 1.3.3 | 源2 Zaka | video | 是 |
| 极品资源 | `com.idj.ext.jipinzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 九色短剧 | `com.idj.ext.jiuseduanju` | 1.0.0 | 源2 Zaka | video | 是 |
| 吉吉资源 | `com.idj.ext.jjzy` | 1.0.0 | 源2 Zaka | video | 是 |
| jkun资源 | `com.idj.ext.jkunzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 精品98 | `com.idj.ext.jp98zy` | 1.0.0 | 源2 Zaka | video | 是 |
| JPTT禁片天堂 | `com.idj.ext.jptt` | 1.0.0 | 源2 Zaka | video | 是 |
| 巨婴云播 | `com.idj.ext.juyin` | 1.0.0 | 源2 Zaka | video | 是 |
| KanAV | `com.idj.ext.kanav` | 1.0.5 | 源2 Zaka | video | 是 |
| 看裤X | `com.idj.ext.kankux` | 1.0.0 | 源2 Zaka | video | 是 |
| KissJAV | `com.idj.ext.kissjav` | 1.0.3 | 源2 Zaka | video | 是 |
| 新快猫 | `com.idj.ext.km2` | 1.0.1 | 本地修复 | video | 是 |
| 快活影院 | `com.idj.ext.kuaihuo` | 1.0.0 | 源2 Zaka | video | 是 |
| 老色P资源 | `com.idj.ext.laosepzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 乐播资源 | `com.idj.ext.lebozy` | 1.0.0 | 源2 Zaka | video | 是 |
| AI深夜短剧 | `com.idj.ext.licefor` | 1.0.5 | 源2 Zaka | video | 是 |
| 麻豆社 | `com.idj.ext.madou` | 1.0.10 | 源2 Zaka | video | 是 |
| 麻豆 | `com.idj.ext.md` | 1.0.1 | 本地修复 | video | 是 |
| MemoJav | `com.idj.ext.memojav` | 1.0.0 | 源2 Zaka | video | 是 |
| MissAV | `com.idj.ext.missav` | 1.0.3 | 源2 Zaka | video | 是 |
| 魔都资源 | `com.idj.ext.moduzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 魔色365 | `com.idj.ext.mose365` | 1.0.0 | 源2 Zaka | video | 是 |
| 蜜桃视频 | `com.idj.ext.mtav` | 1.0.0 | 源2 Zaka | video | 是 |
| 母子视频 | `com.idj.ext.muzi` | 1.0.0 | 源2 Zaka | video | 是 |
| MythAV | `com.idj.ext.mythav` | 1.0.0 | 源2 Zaka | video | 是 |
| 奶香香资源 | `com.idj.ext.naixxzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 女优库在线 | `com.idj.ext.nvku` | 1.0.0 | 源2 Zaka | video | 是 |
| OKXXX | `com.idj.ext.okxxx` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞一点播 | `com.idj.ext.one` | 1.0.0 | 源2 Zaka | video | 是 |
| PacHub | `com.idj.ext.pachub` | 1.0.0 | 源2 Zaka | video | 是 |
| PANDATV | `com.idj.ext.pandatv` | 1.0.0 | 源2 Zaka | video | 是 |
| 91porna | `com.idj.ext.porna91` | 1.0.0 | 源2 Zaka | video | 是 |
| Porn吃瓜网 | `com.idj.ext.porncgw` | 1.0.0 | 源2 Zaka | video | 是 |
| Pornhub | `com.idj.ext.pornhub` | 1.0.2 | 源2 Zaka | video | 是 |
| PornTube | `com.idj.ext.porntube` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞PTT01┃三级稀缺 | `com.idj.ext.ptt01` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞妻社┃qishe | `com.idj.ext.qishe` | 1.0.0 | 源2 Zaka | video | 是 |
| 妻友社 | `com.idj.ext.qiyoushe` | 1.0.0 | 源2 Zaka | video | 是 |
| 七猫短剧 | `com.idj.ext.qmdj` | 1.0.0 | 源2 Zaka | video | 是 |
| rouAV | `com.idj.ext.rouav` | 1.0.2 | 源2 Zaka | video | 是 |
| 91三级片 | `com.idj.ext.sanjipian` | 1.0.0 | 源2 Zaka | video | 是 |
| 老牛影视 | `com.idj.ext.sc123jf` | 1.0.0 | 源2 Zaka | video |  |
| Senzuri Tube | `com.idj.ext.senzuri` | 1.0.0 | 源2 Zaka | video | 是 |
| 少妇·短剧AV | `com.idj.ext.shaofu` | 1.0.0 | 源2 Zaka | video | 是 |
| 熟女群 | `com.idj.ext.shunvqu` | 1.0.0 | 源2 Zaka | video | 是 |
| 熟女网 | `com.idj.ext.shunvwang` | 1.0.0 | 源2 Zaka | video | 是 |
| 91视频 | `com.idj.ext.sp91` | 1.0.0 | 源2 Zaka | video | 是 |
| ssisJAV | `com.idj.ext.ssis` | 1.0.0 | 源2 Zaka | video | 是 |
| SupJav | `com.idj.ext.supjav` | 1.2.3 | 源2 Zaka | video | 是 |
| SWAG资源合集 | `com.idj.ext.swagr` | 1.0.0 | 源2 Zaka | video | 是 |
| TaiAV | `com.idj.ext.taiav` | 1.0.0 | 源2 Zaka | video | 是 |
| 九色 | `com.idj.ext.tanhua91` | 1.0.0 | 源2 Zaka | video | 是 |
| 探花AV | `com.idj.ext.tanhuavip14` | 1.0.0 | 源2 Zaka | video | 是 |
| 桃花资源 | `com.idj.ext.taohuazy` | 1.0.0 | 源2 Zaka | video | 是 |
| Tasexy | `com.idj.ext.tasexy` | 1.0.1 | 本地修复 | video | 是 |
| 🔞探花短视频┃thdh | `com.idj.ext.thdh` | 1.0.0 | 源2 Zaka | video | 是 |
| thePorny | `com.idj.ext.theporny` | 1.0.0 | 源2 Zaka | video | 是 |
| TokyoMotion | `com.idj.ext.tokyomotion` | 1.0.0 | 源2 Zaka | video | 是 |
| TopJAV | `com.idj.ext.topjav` | 1.0.0 | 源2 Zaka | video | 是 |
| Utube | `com.idj.ext.utube` | 1.0.1 | 本地修复 | video | 是 |
| VJAV | `com.idj.ext.vjav` | 1.0.0 | 源2 Zaka | video | 是 |
| 无水印资源 | `com.idj.ext.wsyzy` | 1.0.0 | 源2 Zaka | video | 是 |
| xHamster | `com.idj.ext.xhamster` | 1.0.0 | 源2 Zaka | video | 是 |
| X红颜 | `com.idj.ext.xhongyan` | 1.0.0 | 源2 Zaka | video | 是 |
| 🔞小黄鸭┃xhy11 | `com.idj.ext.xhy11` | 1.0.1 | 源2 Zaka | video | 是 |
| 仙侠AI短剧 | `com.idj.ext.xianxia` | 1.0.0 | 源2 Zaka | video | 是 |
| 杏吧资源 | `com.idj.ext.xingbazy` | 1.0.0 | 源2 Zaka | video | 是 |
| 星空福利视频 | `com.idj.ext.xingkongfuli` | 1.0.0 | 源2 Zaka | video | 是 |
| 星夜资源站 | `com.idj.ext.xingyezy` | 1.0.0 | 源2 Zaka | video | 是 |
| 香蕉视频 | `com.idj.ext.xj` | 1.0.0 | 源2 Zaka | video | 是 |
| XNXX | `com.idj.ext.xnxx` | 1.0.2 | 源2 Zaka | video | 是 |
| XVideos | `com.idj.ext.xvideos` | 1.0.2 | 源2 Zaka | video | 是 |
| 芽果 | `com.idj.ext.yaguo` | 1.0.0 | 源2 Zaka | video |  |
| 亚洲素人精选 | `com.idj.ext.yazhousuren` | 1.0.0 | 源2 Zaka | video | 是 |
| 野果 | `com.idj.ext.yeguo` | 1.2.3 | 源2 Zaka | video | 是 |
| 夜社短剧 | `com.idj.ext.yesheai` | 1.0.3 | 源2 Zaka | video | 是 |
| YesPorn | `com.idj.ext.yesporn` | 1.0.0 | 源2 Zaka | video | 是 |
| 樱花资源 | `com.idj.ext.yinghuazy` | 1.0.0 | 源2 Zaka | video | 是 |
| 伊人AV | `com.idj.ext.yiren` | 1.0.1 | 本地修复 | video | 是 |
| YouTube | `com.idj.ext.youtube` | 1.0.0 | 源2 Zaka | video |  |
| 玉兔资源 | `com.idj.ext.yutuzy` | 1.0.0 | 源2 Zaka | video | 是 |
| 糖心Fans | `com.idj.ext.zaketxfans` | 1.0.1 | 本地修复 | video | 是 |
| 360资源 | `com.idj.ext.zy360` | 1.0.0 | 源2 Zaka | video | 是 |
| 国产黑料 | `com.idj.guochanheiliao` | 1.0.6 | 源2 Zaka | video | 是 |
| 爱看机器人 | `com.idj.ikanbot` | 1.0.8 | 源2 Zaka | video |  |
| 绿果短剧 | `com.idj.lvguo` | 1.0.0 | 源2 Zaka | video | 是 |
| 漫小肆韓漫 | `com.idj.msxhm` | 1.0.3 | 源2 Zaka | comic | 是 |
| 包子漫画 | `com.iduanju.comic.baozimh` | 1.0.1 | 源1 Alan | comic |  |
| MangaDex | `com.iduanju.comic.mangadex` | 1.0.1 | 源1 Alan | comic |  |
| 红果短剧 | `com.iduanju.hongguo` | 2.0.24 | 源1 Alan | shortdrama |  |
| 123AV | `com.iduanju.hp.av123` | 1.0.1 | 本地修复 | video | 是 |
| CAM4 | `com.iduanju.hp.cam4` | 1.0.1 | 源2 Zaka | video | 是 |
| CamwhoresBay 亚洲录播 | `com.iduanju.hp.camwhoresbay-recording` | 1.0.0 | 源1 Alan | video | 是 |
| CosplayTele | `com.iduanju.hp.cosplaytele` | 1.0.1 | 源1 Alan | comic | 是 |
| Danbooru | `com.iduanju.hp.danbooru` | 1.0.1 | 本地修复 | comic | 是 |
| 91短剧 | `com.iduanju.hp.drama91` | 1.0.0 | 源1 Alan | shortdrama | 是 |
| E-Hentai | `com.iduanju.hp.ehentai` | 1.0.1 | 本地修复 | comic | 是 |
| EroASMR | `com.iduanju.hp.eroasmr` | 1.0.0 | 源1 Alan | video | 是 |
| Fyptt | `com.iduanju.hp.fyptt` | 1.0.0 | 源1 Alan | shortdrama | 是 |
| Gelbooru | `com.iduanju.hp.gelbooru` | 1.0.1 | 本地修复 | comic | 是 |
| Hanime.tv | `com.iduanju.hp.hanime` | 1.0.1 | 本地修复 | video | 是 |
| HentaiHaven | `com.iduanju.hp.hentaihaven` | 1.0.0 | 源1 Alan | video | 是 |
| 黄豆短剧 | `com.iduanju.hp.huangdou` | 1.0.0 | 源1 Alan | shortdrama | 是 |
| Iwara | `com.iduanju.hp.iwara` | 1.0.0 | 源1 Alan | video | 是 |
| iXXX | `com.iduanju.hp.ixxx` | 1.0.0 | 源1 Alan | video | 是 |
| KoreanBJ.club 录播 | `com.iduanju.hp.koreanbj-recording` | 1.0.0 | 源1 Alan | video | 是 |
| nhentai | `com.iduanju.hp.nhentai` | 1.0.0 | 源1 Alan | comic | 是 |
| NudeCosplay | `com.iduanju.hp.nudecosplay` | 1.0.1 | 源1 Alan | comic | 是 |
| PixiBB | `com.iduanju.hp.pixibb` | 1.0.1 | 源1 Alan | comic | 是 |
| PopkonTV 录播 | `com.iduanju.hp.popkontv-recording` | 1.0.1 | 本地修复 | video | 是 |
| PopkonTV 短视频 | `com.iduanju.hp.popkontv-shortvideo` | 1.0.1 | 本地修复 | shortdrama | 是 |
| PornPics | `com.iduanju.hp.pornpics` | 1.0.0 | 源1 Alan | comic | 是 |
| RedGifs | `com.iduanju.hp.redgifs` | 1.0.0 | 源1 Alan | shortdrama | 是 |
| 肉视频 | `com.iduanju.hp.rouvideo` | 1.0.0 | 源1 Alan | video | 是 |
| 肉视频短剧 | `com.iduanju.hp.rouvideo-drama` | 1.0.0 | 源1 Alan | shortdrama | 是 |
| Rule34Video | `com.iduanju.hp.rule34video` | 1.0.0 | 源1 Alan | video | 是 |
| Pornhub Shorties | `com.iduanju.hp.shorties` | 1.0.0 | 源1 Alan | shortdrama | 是 |
| SOOP | `com.iduanju.hp.soop` | 1.0.2 | 本地修复 | video | 是 |
| SOOP 录播 | `com.iduanju.hp.soop-recording` | 1.0.1 | 源2 Zaka | video | 是 |
| SOOP 短视频 | `com.iduanju.hp.soop-shortvideo` | 1.0.1 | 源2 Zaka | shortdrama | 是 |
| SpankBang | `com.iduanju.hp.spankbang` | 1.0.0 | 源1 Alan | video | 是 |
| SupJav | `com.iduanju.hp.supjav` | 1.0.0 | 源1 Alan | video | 是 |
| SWAG 短视频 | `com.iduanju.hp.swag-shortvideo` | 1.0.1 | 本地修复 | shortdrama | 是 |
| Thumbzilla | `com.iduanju.hp.thumbzilla` | 1.0.0 | 源1 Alan | video | 是 |
| Tik.porn | `com.iduanju.hp.tikporn` | 1.0.0 | 源1 Alan | shortdrama | 是 |
| TubeSafari | `com.iduanju.hp.tubesafari` | 1.0.0 | 源1 Alan | video | 是 |
| 绅士漫画 | `com.iduanju.hp.wnacg` | 1.0.0 | 源1 Alan | comic | 是 |
| xHamster | `com.iduanju.hp.xhamster` | 1.0.0 | 源1 Alan | video | 是 |
| XloveCam | `com.iduanju.hp.xlovecam` | 1.0.1 | 本地修复 | video | 是 |
| yande.re | `com.iduanju.hp.yandere` | 1.0.0 | 源1 Alan | comic | 是 |
| 黄果短剧 | `com.iduanju.huangguo` | 1.1.7 | 源1 Alan | shortdrama | 是 |
| 漫蛙漫画 | `com.iduanju.manwa` | 1.0.0 | 源1 Alan | comic | 是 |
| 全平台音乐目录（洛雪伴侣） | `com.iduanju.music.catalog` | 1.0.2 | 源2 Zaka | music |  |
| 酷狗音乐 | `com.iduanju.music.kugou` | 1.0.1 | 源2 Zaka | music |  |
| 网易云音乐 | `com.iduanju.music.netease` | 1.0.1 | 源1 Alan | music |  |
| 汽水音乐 | `com.iduanju.music.qishui` | 1.0.3 | 源2 Zaka | music |  |
| QQ 音乐 | `com.iduanju.music.qq` | 1.0.2 | 源2 Zaka | music |  |
| 番茄小说 | `com.iduanju.novel.fanqie` | 1.0.1 | 源1 Alan | novel |  |
| 九霄中文网 | `com.iduanju.novel.jiuxiao` | 1.0.1 | 源2 Zaka | novel |  |
| 超短剧 | `com.iduanju.shanekids` | 1.0.0 | 源1 Alan | shortdrama | 是 |
| 看剧AI | `com.iduanju.video.kanju` | 1.0.2 | 源1 Alan | video |  |
| 看剧AI · 午夜剧场 | `com.iduanju.video.kanju.adult` | 1.0.3 | 源1 Alan | video | 是 |
| 探花视频 | `com.iduanju.video.thdh` | 1.0.1 | 源1 Alan | video | 是 |
| 短剧剧 | `com.pojiaai.duanjujui` | 1.0.0 | 源1 Alan | shortdrama |  |
| 短剧TV | `com.pojiaai.duanjutv` | 1.0.0 | 源1 Alan | shortdrama |  |
| SUB影视 | `com.pojiaai.subvod` | 1.1.3 | 源1 Alan | shortdrama |  |
| you爱爱小说 | `com.uaa3.novel` | 1.0.0 | 源2 Zaka | novel | 是 |
| MangaDex | `local.iduanju.mangadex` | 1.0.0 | 源2 Zaka | comic |  |

## ❌ 坏的 · 裸清单坏包（17 个，只有清单没有脚本）

| 名称 | id | 版本 | 来源 | 类型 |
|---|---|---|---|---|
| A123 | `com.idj.a123` | 1.0.0 | 源2 Zaka | video |
| AVDB | `com.idj.bundled.avdb` | 1.0.16 | 源2 Zaka | video |
| 草榴社区 | `com.idj.bundled.caoliu` | 1.0.11 | 源2 Zaka | video |
| 多读短剧 | `com.idj.bundled.duodu` | 1.0.10 | 源2 Zaka | video |
| 足球直播 | `com.idj.bundled.footballlive` | 1.0.14 | 源2 Zaka | video |
| 果果短剧 | `com.idj.bundled.guoguo` | 1.0.11 | 源2 Zaka | video |
| 韩小圈 | `com.idj.bundled.hanxiaoquan` | 1.0.12 | 源2 Zaka | video |
| 含羞草 | `com.idj.bundled.hanxiucao` | 1.1.10 | 源2 Zaka | video |
| 51黑料 | `com.idj.bundled.heiliao51` | 1.0.10 | 源2 Zaka | video |
| 红果 | `com.idj.bundled.hongguo` | 1.1.27 | 源2 Zaka | shortdrama |
| 咖啡体育 | `com.idj.bundled.kafeizhibo` | 1.0.17 | 源2 Zaka | video |
| 快感研究所 | `com.idj.bundled.kuaigan` | 1.0.10 | 源2 Zaka | video |
| 喜番短剧 | `com.idj.bundled.xifan` | 1.0.17 | 源2 Zaka | video |
| 西瓜短剧 | `com.idj.bundled.xigua` | 1.0.10 | 源2 Zaka | video |
| 有料视频 | `com.idj.bundled.youliao` | 1.1.10 | 源2 Zaka | video |
| YY短剧 | `com.idj.bundled.yyduanju` | 1.0.10 | 源2 Zaka | video |
| 火龙漫剧 | `com.zaka.qqmanju` | 1.0.14 | 源2 Zaka | shortdrama |
