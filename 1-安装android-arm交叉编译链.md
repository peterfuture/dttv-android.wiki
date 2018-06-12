## 安装环境
* 平台：ubuntu1404
* Android: 4.4

## 安装步骤

1 下载安装[android studio](https://developer.android.com/studio/index.html)

2 利用android studio下载安装sdk和ndk

3 设置环境变量：ANDROID_NDK=/path/to/usr/android/Android_Sdk/ndk-bundle

4 利用NDK生成交叉编译链 - 32bit
### Android NDK, Revision 14b (March 2017)

命令： $ANDROID_NDK/build/tools/make_standalone_toolchain.py --api=19 --arch=arm --install-dir=/opt/toolchains/android-ndk-r11c-android-19-arm32-linux-androideabi-4.9 --force

设置环境变量
* ANDROID_TOOL_CHAIN=/opt/toolchains/android-ndk-r11c-android-19-arm32-linux-androideabi-4.9
* ANDROID_TOOL_CHAIN_BIN=/opt/toolchains/android-ndk-r11c-android-19-arm32-linux-androideabi-4.9/bin
* ANDROID_SYSROOT=$ANDROID_NDK/platforms/android-19/arch-arm
* export ANDROID_NDK
* export ANDROID_TOOL_CHAIN
* export ANDROID_TOOL_CHAIN_BIN
* export PATH=$PATH:$ANDROID_TOOL_CHAIN_BIN
* export PATH=$PATH:$ANDROID_NDK
* export PATH=$PATH:$ANDROID_SYSROOT

5 利用NDK生成交叉编译链 - 64bit
### Android NDK, Revision 14b (March 2017)

sudo $ANDROID_NDK/build/tools/make_standalone_toolchain.py --api=24 --arch=arm64 --install-dir=/opt/toolchains/android-ndk-r11c-android-24-arm64-linux-androideabi-4.9 --force

设置环境变量
* ANDROID_TOOL_CHAIN_64=/opt/toolchains/android-ndk-r11c-android-24-arm64-linux-androideabi-4.9
* ANDROID_TOOL_CHAIN_BIN_64=/opt/toolchains/android-ndk-r11c-android-24-arm64-linux-androideabi-4.9/bin
* ANDROID_SYSROOT_64=$ANDROID_NDK/platforms/android-24/arch-arm
* export ANDROID_NDK_64
* export ANDROID_TOOL_CHAIN_64
* export ANDROID_TOOL_CHAIN_BIN_64
* export PATH=$PATH:$ANDROID_TOOL_CHAIN_BIN_64
* export PATH=$PATH:$ANDROID_NDK
* export PATH=$PATH:$ANDROID_SYSROOT_64

6 测试交叉编译链

`user_name:~$ arm-linux-androideabi-gcc`

`arm-linux-androideabi-gcc: fatal error: no input files`

`compilation terminated.`

表示交叉编译器安装成功