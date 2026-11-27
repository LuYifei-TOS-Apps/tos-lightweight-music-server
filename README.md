# Lightweight Music Server for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. On a trusted network, open Lightweight Music Server from the desktop or visit `http://<NAS IP>:19253`. Create the initial administrator account and sign in.

1. In the app's TOS data directory, copy music files into `data/music`. Docker Manager shows this directory as the source mounted at `/music`. Give the service read access to the files and their parent directories.
2. Open **Administration → Libraries**, add a library, and use `/music` as its root directory.
3. Open **Administration → Scanner** and select **Scan now**. Open **Tracks** to browse and play the scanned music.

The `data/lms` directory holds the catalog, users, settings and caches. Stop the service before backing up this directory and your music. Keep a separate copy of the music before uninstalling with **Delete data**.

[Upstream documentation](https://github.com/epoupon/lms/blob/v3.82.0/INSTALL.md) · [OpenSubsonic clients](https://github.com/epoupon/lms/blob/v3.82.0/SUBSONIC.md) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在已安装 Docker Engine 的 TOS 7 上选择对应 NAS 架构的安装包。在可信网络中从 TOS 桌面打开 Lightweight Music Server，或访问 `http://<NAS IP>:19253`。首次打开时创建管理员并登录。

1. 将音乐复制到 TOS 应用数据目录的 `data/music`。在 Docker 管理器中，该目录挂载到 `/music`。请为服务保留音乐文件和上级目录的读取权限。
2. 打开 **Administration → Libraries**，添加音乐库，将根目录设为 `/music`。
3. 在 **Administration → Scanner** 中选择 **Scan now**。扫描完成后可在 **Tracks** 中浏览和播放音乐。

`data/lms` 保存曲库索引、账号、设置和缓存。请停止服务后备份该目录及音乐文件。选择删除数据卸载前，请将音乐另存一份。

[上游使用文档](https://github.com/epoupon/lms/blob/v3.82.0/INSTALL.md) · [隐私政策](PRIVACY.md)
