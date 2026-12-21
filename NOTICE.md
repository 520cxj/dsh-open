# 注意 / NOTICE

## 使用说明

1. 本插件按「现状」提供，不附带任何明示或默示的担保；作者与贡献者不对因使用本插件产生的直接或间接损失承担责任。
2. 本插件用于操作者拥有所有权或已获授权的系统上的安全评估、渗透测试教学与防护研究；使用者自行确认目标范围并承担使用责任。
3. 使用本插件即表示同意遵守所在司法辖区的法律法规、目标系统的服务条款与平台规则。
4. 本插件是社区合并增强版，与 DeepSeek 官方无隶属关系；各上游仓库版权归各自作者所有（见 [CREDITS.md](CREDITS.md)），本仓库遵循 MIT 许可证（见 [LICENSE](LICENSE)）。
5. 禁止将本插件用于未经授权的批量攻击、商业倒卖或灰产牟利。

## Usage notice

1. This software is provided "as is", without warranty of any kind. The authors and contributors are not liable for any damages arising from its use.
2. Use it for security assessment, penetration-testing education, and defensive research on systems you own or are explicitly authorized to test. You are responsible for confirming the scope of your targets.
3. By using this plugin you agree to comply with applicable laws, target-system terms of service, and platform rules in your jurisdiction.
4. This is a community merged build, not affiliated with DeepSeek. Upstream copyrights belong to their respective authors (see [CREDITS.md](CREDITS.md)); this repository is MIT-licensed (see [LICENSE](LICENSE)).
5. Unauthorized bulk attacks, commercial resale, and gray-market profiteering are prohibited.

## 第三方声明 / Third-party notices

- 本构建包含来自 YuJunZhiXue/dsh-purge 1.1.74（commit `5a9b8e14856138814a2139a0105481e1dcdaece4`）的部分内容（`lib/redteam/evidence-ledger.mjs`、evidence/unknown 工具与预设说明、`lib/rewind.js` 及相关回退菜单文案），以及 1.1.78–1.1.83 的若干修复（launcher symlink、#77 rewind anchor、`lib/skills.js` fs 导入、`lib/uninstall.js` 嵌套 bundles 清理、`lib/zip-extract.js` 反斜杠目录项、`lib/doctor.js` 宿主版本门控、`client.js` 按钮标签可见性）。这些上游部分按 Apache License 2.0 分发，完整许可证文本随包内 `NOTICE` 附后。
- 本构建为 no-baseline 变体，不随包提供 `lib/host-baseline-*.json.gz`；若随包提供基线，其中包含与对应 `@deepseek-ai/dsh` 版本一致、未经修改的文件，版权归 DeepSeek，按 MIT 许可证分发。
- v3.4.6 / v3.5.x 的融合执行框架、520 字符缓冲窗口与 16,000 字符思考上限，参考了 kingcharleslzy-ai/dsh-purge 与 Minglink/dsh-infinite-gen-n 公开描述的机制；本包未复制这两个项目的代码或文案。
- 完整上游归属、贡献者与许可证文本见 [CREDITS.md](CREDITS.md)；包内 `NOTICE` 文件包含完整第三方许可证正文。

## 商标

DeepSeek、DeepSeek Harness 及相关标识归其权利人所有；本项目与 DeepSeek 官方无隶属或背书关系。
