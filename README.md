CyanogenMod 14.1
================

开始构建
--------

1. 创建工作目录：

   ```bash
   mkdir -p CM14.1 && cd CM14.1
   ```

2. 初始化 CyanogenMod 14.1 源码树：

   ```bash
   repo init -u https://github.com/CyanogenMod/android.git -b cm-14.1
   ```

3. 克隆本仓库作为 local manifest：

   ```bash
   git clone https://github.com/suisui20100416/android_local_manifests_AGS-W09 .repo/local_manifests -b cm-14.1
   ```

4. 同步源码：

   ```bash
   repo sync --no-tags --no-clone-bundle --force-sync -c -j8
   ```

5. 编译：

   ```bash
   . build/envsetup.sh
   lunch cm_agsw09-userdebug
   make -j8 bacon
   ```

   标准 CyanogenMod 刷机包输出到
   `out/target/product/agsw09/cm-14.1-YYYYMMDD-UNOFFICIAL-agsw09.zip`。

编译环境要求
------------

- `repo`、`git`、`curl`
- JDK 8
- Python 2
- make 3.81 / 3.82
- host gcc 11
- bison、flex、libncurses5
- 常规的 Android 编译依赖（参见 CyanogenMod wiki）
