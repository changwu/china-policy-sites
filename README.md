# 中国政府政策发布信息源

本项目目标是收集中国政府政策发布信息源，即政策发布的官方网站。


## 项目意义

一是厘清政策来源研究政策公开程度，二是建立数据库用于研究者研究政策逻辑与科学，三是方便普通大众检索。这是一个工作量较大但意义非凡的工作，欢迎有兴趣的小伙伴加入，一起整理维护。

## 项目内容

- [国家部委](国家部委.md)：65+15（加挂牌）(已完成）
- [23个省、5个自治区和地级市](地级市.md)：23+5+294（地级市） = 322 （未完成）
- [4个直辖市](直辖市.md)：4+86 = 92个，如果减去重庆的县，92-12 = 80（未完成）

## 城市政务公开内容存档（镜像仓库）

除上方"信息发布源"整理外，本项目还维护以下 **10 个公开仓库**：存放已抓取的各市政府门户"政务公开 / 信息公开"栏目 HTML 内容存档（含正文、索引与附件下载），可按链接直接访问：

| 城市 | 仓库 | 存档说明 |
|---|---|---|
| 福州 | [fuzhou-policy-opening-html](https://github.com/changwu/fuzhou-policy-opening-html) | fuzhou.gov.cn 政务公开存档：108,387 篇文章正文 txt |
| 泉州 | [quanzhou-policy-opening-html](https://github.com/changwu/quanzhou-policy-opening-html) | quanzhou.gov.cn 政务公开存档：90,750 篇文章正文 txt |
| 漳州 | [zhangzhou-policy-opening-html](https://github.com/changwu/zhangzhou-policy-opening-html) | zhangzhou.gov.cn 政务公开存档：36,600 篇文章正文 txt |
| 厦门 | [xiamen-policy-opening-html](https://github.com/changwu/xiamen-policy-opening-html) | xm.gov.cn/zwgk 存档：17,582 篇文章正文 txt |
| 龙岩 | [longyan-policy-opening-html](https://github.com/changwu/longyan-policy-opening-html) | 龙岩主站 + xxgk 信息公开平台合并存档：151,993 个文件 |
| 平潭 | [pingtan-policy-opening-html](https://github.com/changwu/pingtan-policy-opening-html) | 平潭综合实验区政府门户政务公开网页存档 |
| 三明 | [sanming-policy-opening-html](https://github.com/changwu/sanming-policy-opening-html) | sanming 市政府政务公开存档 |
| 南平 | [nanping-policy-opening-html](https://github.com/changwu/nanping-policy-opening-html) | 南平市人民政府网站政务公开存档 |
| 莆田 | [putian-policy-opening-html](https://github.com/changwu/putian-policy-opening-html) | 莆田市人民政府门户政务公开/信息公开存档 |
| 南京 | [nanjing-policy-opening-html](https://github.com/changwu/nanjing-policy-opening-html) | nanjing.gov.cn/xxgkn 信息公开栏目镜像：63 栏目、7,169 篇正文 |

> 提示：单文件超过平台上限（100MB）的附件不入库，各仓库以 `_filtered_over_*.txt` 记录清单；福州/泉州/漳州/厦门等仓库另有 >25MB 过滤记录。


## 项目进展

目前已经完成国家部委的信息发布官方网址，约80个网址。接下来将分3步继续收集：
1. 收集省级部门的官方发布源，预估28\*40=1120 个信息源。
2. 收集直辖市部门和区部门的信息发布源，80\*40=3200 个信息源。
3. 收集地市部门的信息发布源，预估294\*40=11760 个信息源。

> 通过调查省市每级大概40个政府部门。

## 如何加入

1. 熟悉git和markdown操作者：
    - fork项目，新建以省（直辖市）或地级市命名的md文件或修改已经存在的文件，提交pull request。
    - 或者将GitHub账号发给发起人changwu，由发起人加入团队。
3. 不熟悉git操作者：可以用excel整理，发给changwu。参考格式：

    x省xx市xxx部门 | 主页 (http://....) | 政策栏目1 (http://....) | 政策栏目2 (http://....) | 政策栏目3 (http://....)

## 合作联系

vx：changwugg 请备注“政策发布信息源”

---

## 贡献者

1. 阿昌 https://github.com/changwu
2. Logic-logic-logic https://github.com/Logic-logic-logic





