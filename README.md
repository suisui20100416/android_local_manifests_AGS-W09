TWRP 3.1.1（AGS-W09）
=====================

TWRP 构建专用的独立 repo manifest
只包含构建 TWRP recovery 所需的仓库

开始构建
--------

1. 创建工作目录：

   ```bash
   mkdir -p TWRP && cd TWRP
   ```

2. 初始化源码树：

   ```bash
   repo init -u https://github.com/suisui20100416/android_local_manifests_AGS-W09 -b develop/twrp-7.1
   ```

3. 同步：

   ```bash
   repo sync --no-tags --no-clone-bundle --force-sync -c -j8
   ```

4. 编译 TWRP：

   ```bash
   . build/envsetup.sh
   lunch cm_agsw09-userdebug
   make -j8 recoveryimage
   ```

   产物：`out/target/product/agsw09/recovery.img`

编译环境要求
------------

- `repo`、`git`、`curl`
- JDK 8
- Python 2
- make 3.81 / 3.82
- host gcc 11
- libncurses5
