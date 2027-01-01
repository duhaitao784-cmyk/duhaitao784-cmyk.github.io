# 文章浏览量备份

备份时间（北京时间） 2027-01-02 03:52:44

| 文章 | 累计浏览量 | 历史基数 | 最近一次原始读数 | 已确认重置次数 | 状态 |
| --- | ---: | ---: | ---: | ---: | --- |
| [国内如何订阅 ChatGPT Plus？招商银行万事达卡 + Google Play 订阅教程](https://duhaitao784-cmyk.github.io/post/3.html) | 5 | 0 | 5 | 0 | 正常 |
| [写在第一篇：把想明白的事记下来](https://duhaitao784-cmyk.github.io/post/1.html) | 2 | 0 | 2 | 0 | 正常 |
| [如何在 Claude Code 中接入 DeepSeek？Windows、Linux、macOS 完整配置教程](https://duhaitao784-cmyk.github.io/post/5.html) | 4 | 0 | 4 | 0 | 正常 |
| [Windows 开了系统代理，为什么 Codex 还要重连 5 次？](https://duhaitao784-cmyk.github.io/post/4.html) | 6 | 0 | 6 | 0 | 正常 |
| [VMware 虚拟机 CentOS 7 配置静态 IP 教程](https://duhaitao784-cmyk.github.io/post/6.html) | 6 | 0 | 6 | 0 | 正常 |

## 如何使用

- 每天北京时间 03:17 计划备份。打开 GitHub Actions 的 Back up article views 可手动运行。
- [views.json](views.json) 按文章编号保存累计浏览量。查看该文件的 History 可以取回以前的版本。
- 当 Abacus 读数比上次确认的原始值低时，脚本会间隔 20 秒复查两次。连续三次都偏低且期间没有再次下降，才按重置处理。
- 确认重置后，历史基数 offset 更新为上次已保存的累计值。博客用历史基数加上本轮读数，读数异常时保留已备份的累计值。
- 例如已备份 100 次，清零后新增 3 次，累计为 103 次。重复备份不会重复相加，脚本也不会写入 Abacus。
- 只能恢复到最后一次有效备份。两次检查之间发生过清零且读数已追平旧值时无法识别，持续偏低的异常读数也可能被误判。
