# JMComic Downloader 登录修复版

原作者为 [lanyeeee](https://github.com/lanyeeee)，原项目为 [JMComic Downloader](https://github.com/lanyeeee/jmcomic-downloader)。

他一直没更新，我觉得这个客户端还不错，在这里修复了一下

这是基于 [lanyeeee/jmcomic-downloader v0.18.0](https://github.com/lanyeeee/jmcomic-downloader/releases/tag/v0.18.0) 的**非官方 Windows x64 修复版**。原项目采用 MIT 许可证，保留了原作者版权声明及完整许可证。官方发布包请从上游 Release 获取。

## 为什么要修改

新版登录响应有时把 `uid` 和 `invited_cnt` 返回为 JSON 整数，而 v0.18.0 的客户端要求这两个字段是字符串。部分登录响应还会省略昵称、等级和经验字段。客户端下载并解密响应后会在解析资料时中断，导致登录失败，收藏夹也无法加载。

修复版兼容整数和字符串两种形式，给缺失的昵称、等级和经验字段使用默认值。三个解析回归测试通过，Windows x64 构建成功，并在本机验证了登录和收藏夹。

## 下载

解压仓库中的 `jmcomic-downloader-v0.18.0-unofficial-win-x64.zip`，运行其中的 `jmcomic-downloader.exe`。

可执行文件 SHA-256

`69089ba1298c6cef8fd0e036e6b79843ea71d0fe076fc4fc1f2cd13d3a5d7a24`
