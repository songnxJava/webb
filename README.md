# Yite 手机桥（android-bridge）

APK 工程：用 MediaProjection + 无障碍服务 + 本机文件 API 代替 adb。

- 详细的安装、授权、GitHub 在线打包步骤见仓库外那份《手机桥-使用说明.md》；
- 电脑端默认仍是 adb 模式，只有 `data/bridge.json` 里 `mode` 改成 `native` 才会走这个 App；
- 本工程不引入任何第三方依赖，HTTP 服务用原生 ServerSocket 实现。

接口速查（都要带 `?t=<口令>`）：

- `GET /ping` 探活
- `GET /frame?w=540&q=60` 取一帧 JPEG（投屏）
- `GET /size` 屏幕尺寸
- `GET /read?path=&off=&len=` 读文件一段
- `POST /sh` `{"cmd":"ls -la /sdcard/Download/"}` 迷你 shell
- `POST /input` `{"type":"tap","x":..,"y":..}`（也支持 double/long/swipe/text/paste/back/home/recents）
