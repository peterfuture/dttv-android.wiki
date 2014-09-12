### # 1 安装sdk ndk
### # 2 生成交叉编译链
### # $ANDROID_NDK/build/tools/make-standalone-toolchain.sh --platform=android-14 --install-dir=/opt/toolchains/android-ndk-r8d-android-14-arm-linux-androideabi-4.6/

### # 3 设置环境变量：
### # export ANDROID_SDK=/PATH/TO/adt_x64/sdk
### # export ANDROID_NDK=/PATH/TO/android-ndk-r9
### # export ANDROID_TOOL_CHAIN=/opt/toolchains/android-ndk-r8d-android-14-arm-linux-androideabi-4.6/
### # export ANDROID_TOOL_CHAIN_BIN=/opt/toolchains/android-ndk-r8d-android-14-arm-linux-androideabi-4.6/bin/
### # export PATH=$PATH:$ANDROID_TOOL_CHAIN_BIN
### # export PATH=$PATH:$ANDROID_NDK

### # 4 下载并编译aosp代码树
### # 5 设置aosp环境变量
### # export AOSP_TREE = /PATH/TO/AOSP
### # export AOSP_OUT = $(AOSP_TREE)/out/target/product/platform/

### # 5 编译dttv-android
### # 5.1 JNI 
### # cd dttv/jni & ndk-build (refer to readme under jni)
### # 5.2 build apk with eclipse

### # 6 Help
### # APK: shihuaxian001@126.com
### # DTPLAYER: peter_future@outlook.com