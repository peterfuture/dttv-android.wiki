PC： UBUNTU1404
Android: 4.4

1 下载安装[android studio](https://developer.android.com/studio/index.html)
2 利用android studio下载安装sdk和ndk
3 设置环境变量：
**_ANDROID_NDK=/home/Your_name/usr/android/Android_Sdk/ndk-bundle_**
4 利用NDK生成交叉编译链
命令： $ANDROID_NDK/build/tools/make-standalone-toolchain.sh --platform=android-19 --arch=arm --install-dir=/opt/toolchains/android-ndk-r11c-android-19-arm32-linux-androideabi-4.9

**_ANDROID_TOOL_CHAIN=/opt/toolchains/android-ndk-r11c-android-19-arm32-linux-androideabi-4.9_**
**_ANDROID_TOOL_CHAIN_BIN=/opt/toolchains/android-ndk-r11c-android-19-arm32-linux-androideabi-4.9/bin_**
**_ANDROID_SYSROOT=$ANDROID_NDK/platforms/android-19/arch-arm_**
**_export ANDROID_NDK_**
**_export ANDROID_TOOL_CHAIN_**
**_export ANDROID_TOOL_CHAIN_BIN_**
**_export PATH=$PATH:$ANDROID_TOOL_CHAIN_BIN_**
**_export PATH=$PATH:$ANDROID_NDK_**
**_export PATH=$PATH:$ANDROID_SYSROOT_**

5 测试交叉编译链
user_name:~$ arm-linux-androideabi-gcc
arm-linux-androideabi-gcc: fatal error: no input files
compilation terminated.

表示交叉编译器安装成功
