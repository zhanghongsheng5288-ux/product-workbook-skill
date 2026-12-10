# 外贸产品整合表 Skill

这是一个 Codex Skill。它把厂家的图册、图片、报价单和回复整理成一份 `.xlsx` 产品整合表，帮助外贸新人学产品、补齐询价资料和核算报价。标准品和定制品走各自的流程。

**最新版 v3.1.2** 修复了定制品只询厂价时漏建报价公式的问题。填入确认的厂价和货代费用后，四种报价可按各自条件更新。沿用 v3.1.1 的分轮学习方式。

## 安装并试用

1. 打开[最新发布页](https://github.com/zhanghongsheng5288-ux/product-workbook-skill/releases/latest)，下载发布附件里名为 `product-workbook-skill-v版本号.zip` 的安装包并解压。安装包包含完整 Skill 源文件、说明和三个虚构样例。
2. 在 Codex 里打开解压后的文件夹作为项目。项目里的 `.agents/skills/export-product-beginner-workbook/SKILL.md` 是 Skill 入口。
3. 在项目里新开对话，直接发送下面这句话。

   > 用本项目里的 $export-product-beginner-workbook 看一下 demo/01-五金铰链.md，带我学这个产品。

试定制品时，把案例换成 `demo/02-定制纸盒.md`。正式使用时，把自己的厂家资料放进项目并告诉 Codex 文件位置。如果已有同名 Skill，请指定本项目内的 `SKILL.md`。

## 使用流程

1. **学产品。** 用大白话讲用途、选型、价格差异和采购避坑，项目状态记下已经讲过的点和下一点。
2. **补资料。** 找出影响询价、报价或交付的关键缺口。选择厂家问题时，整理成可直接转发的问句。
3. **出整合表。** 先试算，再生成并重开复核。逐项货代费用按所选方案带入报价表。出口认证按 SKU 和目的国核对，说明办理主体和入口。定制品缺厂家价格时金额留空，关键规格变更后旧价失效。

生成的 `.xlsx` 由使用者自行选择软件打开。飞书同步按需使用，需要用户自己的授权。

## 测试与许可

v3.1.2 在 macOS 用 Codex 和 LibreOffice 复测定制纸盒，核对了 14 个报价场景，包括费用缺失、货代报价过期、重复编号、目的地不符和空运下的 DDP。

v3.1.1 在 macOS 用新开的 Codex 命令行对话检查了学习顺序和厂家问题交付。五金铰链与定制纸盒均生成整合表，并用 LibreOffice 复核费用联动和旧价失效。

v3.1.0 的标准品核对了 23 种情况，定制品核对了 12 种情况。v3.0.0 的 Windows/WPS 验收结果见[旧版发布记录](https://github.com/zhanghongsheng5288-ux/product-workbook-skill/releases/tag/v3.0.0)。

本项目使用 [MIT 许可证](LICENSE)。
