## 以下描述中app方指的是接入方，SDK指的是开放能力SDK。(该文档针对1.0.29.26-SNAPSHOT+)

## 接入准备



### 1.申请appKey

### 2.请确保targetSdkVersion>=26，在AndroidManifest添加
```groovy
tools:replace="android:allowBackup,android:name,android:label"
如果targetSdkVersion>=28，请添加：android:networkSecurityConfig="@xml/lz_network_security_config"
```
若`android:allowBackup`没有用到可去掉.

### 3.添加SDK依赖的第三方包

Project build.gradle

```groovy
buildscript {
    repositories {
        maven {
            url 'https://maven.google.com/'
            name 'Google'
        }
        maven { url 'http://maven.aliyun.com/nexus/content/groups/public' }
        maven { url 'https://oss.sonatype.org/content/repositories/snapshots/' }
        jcenter()
    }
    dependencies {
        classpath "com.android.tools.build:gradle:4.0.0"
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:1.3.71"
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        maven {
            url 'https://maven.google.com/'
            name 'Google'
        }
        maven { url 'http://maven.aliyun.com/nexus/content/groups/public' }
        maven { url 'https://oss.sonatype.org/content/repositories/snapshots/' }
        jcenter()
    }
}
```

App build.gradle

```groovy

android {
    compileSdkVersion 28

    defaultConfig {
        multiDexEnabled true
        ndk {//只能指定一种架构(目前只支持armeabi-v7a.且这个选择会影响到下面的packagingOptions).
            abiFilters 'armeabi-v7a' 
        }
    }

    packagingOptions {
        exclude 'lib/*/libRSSupport.so'
        exclude 'lib/*/librsjni.so'
        exclude 'META-INF/ktor-io.kotlin_module'
        exclude 'META-INF/proguard/coroutines.pro'
        exclude 'lib/arm64*/*.so'
        exclude 'lib/mips*/*.so'
        exclude 'lib/x86*/*.so'
        exclude 'lib/armeabi/*.so'
        //exclude 'lib/armeabi-v7a/*.so'   //由于上面指定了armeabi-v7a,因此不能排除armeabi-v7a
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

dependencies {
    implementation 'com.lizhifm.sdk.live:lzlive-lib:版本号'
    implementation 'com.android.support:appcompat-v7:28.0.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    implementation "com.squareup.okhttp3:okhttp:3.12.12"
    implementation "com.squareup.okhttp3:logging-interceptor:3.12.12"
    implementation "com.google.code.gson:gson:2.7"
    implementation "android.arch.lifecycle:extensions:1.1.1"
    implementation "android.arch.lifecycle:livedata:1.1.1"
    implementation "org.greenrobot:eventbus:3.1.1"
    implementation "com.trello.rxlifecycle2:rxlifecycle-android:2.0.1"
    implementation "com.android.support:multidex:1.0.2"
    implementation "com.android.support:design:28.0.0"
    implementation "com.github.bumptech.glide:glide:4.9.0"
    annotationProcessor 'com.github.bumptech.glide:compiler:4.9.0'
}
```

若项目使用的androidx,请添加以下库:
```groovy
    implementation "com.android.support:support-annotations:28.0.0"
    annotationProcessor "com.android.support:support-annotations:28.0.0"
```
且appcompat-v7和constraint-layout替换为:
```groovy
    implementation 'androidx.appcompat:appcompat:1.1.0'
    implementation 'androidx.constraintlayout:constraintlayout:1.1.3'
```

### 4、混淆(见附件)

proguardFiles 'xxx.txt(app方原有混淆文件)' , 'proguard-project.txt'[混淆文件](https://github.com/lizhiopensdk/opensdkdocs/blob/master/proguard-project.txt)


**常见集成问题:**

1、compileSdkVersion需大于等于28,否则会报support转androidx相关的冲突问题,如资源报错.

2、lzlive-lib的版本不要直接使用com.lizhifm.sdk.live:lzlive-lib:+,需要找我们要明确的版本.(一般提供的demo里有明确版本).

3、报找不到so库.这个问题需严格按照文档只指定一种cpu架构(armeabi-v7a),且不能排除指定的这个架构的so库.

4、若集成方遇到第三方库冲突,可使用exclude去掉sdk内部对应的库,如下(_**以下非全部第三方**_,如遇到报重复/找不到类的错误,请自行exclude对应的库的group或者屏蔽自身的第三方库,优先建议第二种处理方式):
```groovy
dependencies {
    implementation 'com.android.support:appcompat-v7:26.1.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    implementation('com.lizhifm.sdk.live:lzlive-lib:+') {
        exclude group: 'android.arch.lifecycle'
        exclude group: 'com.android.databinding'
        exclude group: 'com.google.code.gson'
        exclude group: 'com.squareup.okhttp3'
        exclude group: 'com.github.bumptech.glide'
        exclude group: 'com.lizhifm.sdk.lztencent.x5'
    }
    implementation "com.squareup.okhttp3:okhttp:3.12.12"
    implementation "com.squareup.okhttp3:logging-interceptor:3.4.1"
    implementation "com.google.code.gson:gson:2.8.2"
    implementation "android.arch.lifecycle:extensions:1.1.1"
    implementation "android.arch.lifecycle:livedata:1.1.1"
    implementation("com.github.bumptech.glide:glide:4.9.0") {
        exclude group: 'com.android.support'
    }
    annotationProcessor 'com.github.bumptech.glide:compiler:4.9.0'
    implementation 'com.tencent.tbs.tbssdk:sdk:43608'
}
```
**第三方附录:**
目前用到的第三方(_**除谷歌相关库**_)如下:
```
com.squareup.okhttp3:okhttp:3.12.12
com.squareup.okhttp3:logging-interceptor:3.12.12
com.google.code.gson:gson:2.8.2
com.github.bumptech.glide:glide:4.9.0
io.reactivex.rxjava2:rxjava:2.2.8
com.trello.rxlifecycle2:rxlifecycle-android:2.0.1
com.nineoldandroids:library:2.4.0
com.scwang.smartrefresh:SmartRefreshLayout:1.1.0-alpha-29
com.makeramen:roundedimageview:2.2.1
com.meituan.android.walle:library:1.1.6
com.futuremind.recyclerfastscroll:fastscroll:0.2.5
org.greenrobot:eventbus:3.1.1
me.drakeet.multitype:multitype:2.2.1
com.x5dev:chunk-templates:3.5.0
com.facebook.soloader:soloader:0.5.1
com.facebook.rebound:rebound:0.3.8
com.facebook.network.connectionclass:connectionclass:1.0.1
org.slf4j:slf4j-api:1.7.30
com.tencent:mmkv:1.0.19
com.tencent.tbs.tbssdk:sdk:43608
```


## 问题反馈
1. 如果文档描述的错误问题，请将错误码，错误提示信息反馈给我们
2. 反馈时将SDK的版本号、如果是必现的问题将出现问题的路径也反馈下,有log的话将错误的日志截图,或者保存为文档发给我们
