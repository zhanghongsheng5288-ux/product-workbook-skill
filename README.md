# 外贸产品整合表 Skill

这是一个 Codex Skill。它把厂家的图册、图片、报价单和回复整理成一份 `.xlsx` 产品整合表，帮助外贸新人学产品、补齐询价资料和核算报价。标准品和定制品走各自的流程。

**最新版 v3.1.0** 新增逐项货代费用、同票比价和独立出口认证页。按柜、按票的费用先算小计，再把选中的方案带入对客报价。

## 安装并试用

1. 打开[最新发布页](https://github.com/zhanghongsheng5288-ux/product-workbook-skill/releases/latest)，下载资产里的 `product-workbook-skill-v3.1.0.zip` 并解压。这个 ZIP 包含完整技能源文件、说明和三个虚构样例。
2. 在 Codex 里打开解压后的文件夹作为项目。项目里的 `.agents/skills/export-product-beginner-workbook/SKILL.md` 是 Skill 入口。
3. 在项目里新开对话，直接发送下面这句话。

   > 用本项目里的 $export-product-beginner-workbook 处理 demo/01-五金铰链.md。请按项目内版本生成并复核 .xlsx 整合表。资料都是虚构的，缺失项按规则标注。

试定制品时，把案例换成 `demo/02-定制纸盒.md`。正式使用时，把自己的厂家资料放进项目并告诉 Codex 文件位置。如果已有同名 Skill，请指定本项目内的 `SKILL.md`。

## 使用流程

1. **学产品。** 用大白话说明用途、选型和采购容易踩的坑。
2. **补资料。** 找出影响询价、报价或交付的关键缺口。
3. **出整合表。** 先试算，再生成并重开复核。货代报价按编号更新报价表。出口认证按 SKU 和目的国查官方要求，给出办理主体和入口。定制品缺厂家价格时保留空白，关键规格变更后旧价失效。

生成的 `.xlsx` 由使用者自行选择软件打开。飞书同步按需使用，需要用户自己的授权。

## 测试与许可

v3.1.0 在 macOS 新开 Codex 会话，用虚构标准品和定制品从头生成整合表，并用 LibreOffice 重算。标准品核对 23 种情况，定制品核对 12 种情况。v3.0.0 的 Windows/WPS 验收结果见[旧版发布记录](https://github.com/zhanghongsheng5288-ux/product-workbook-skill/releases/tag/v3.0.0)。

本项目使用 [MIT 许可证](LICENSE)。
