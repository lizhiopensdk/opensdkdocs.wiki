## 以下描述中app方指的是接入方，SDK指的是开放能力SDK。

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
        ndk {//只能指定一种架构(这里使用armeabi-v7a,也可以用其他的,但必须只能用一种.且这个选择会影响到下面的packagingOptions).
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
    implementation 'com.lizhifm.sdk.live:lzlive-lib:+'
}
```

若项目使用的androidx,请添加以下库:
```groovy
    implementation "com.android.support:support-annotations:28.0.0"
    annotationProcessor "com.android.support:support-annotations:28.0.0"
```

### 4、混淆(见附件)

proguardFiles 'xxx.txt(app方原有混淆文件)' , 'proguard-project.txt'[混淆文件](https://github.com/lizhiopensdk/opensdkdocs/blob/master/proguard-project.txt)


**常见集成问题:**

1、compileSdkVersion需大于等于28,否则会报support转androidx相关的冲突问题,如资源报错.

2、lzlive-lib的版本不要直接使用com.lizhifm.sdk.live:lzlive-lib:+,需要找我们要明确的版本.(一般提供的demo里有明确版本).

3、报找不到so库.这个问题需严格按照文档只指定一种cpu架构,且不能排除指定的这个架构的so库.

4、若集成方遇到第三方库冲突,可使用exclude去掉sdk内部对应的库,如下(_**以下非全部第三方**_,如遇到报重复/找不到类的错误,请自行exclude对应的库的group或者屏蔽自身的第三方库,优先建议第二种处理方式):
```groovy
dependencies {
    implementation 'com.android.support:appcompat-v7:26.1.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    implementation('com.lizhifm.sdk.live:lzlive-lib:+') {
        exclude group: 'com.android.support', module: 'appcompat-v7'
        exclude group: 'com.android.support', module: 'constraint-layout'
        exclude group: 'com.android.support', module: 'design'
        exclude group: 'android.arch.lifecycle'
        exclude group: 'com.android.databinding'
        exclude group: 'com.google.code.gson'
        exclude group: 'com.squareup.okhttp3'
        exclude group: 'com.github.bumptech.glide'
        exclude group: 'com.nineoldandroids'
    }
    annotationProcessor 'com.github.bumptech.glide:compiler:4.9.0'
    //noinspection GradleCompatible
    implementation "com.android.support:design:28.0.0"
    implementation "com.squareup.okhttp3:okhttp:3.12.12"
    implementation "com.squareup.okhttp3:logging-interceptor:3.4.1"
    implementation "com.google.code.gson:gson:2.8.2"
    implementation "android.arch.lifecycle:extensions:1.1.1"
    implementation "android.arch.lifecycle:livedata:1.1.1"
    implementation "io.reactivex.rxjava2:rxjava:2.2.8"
    implementation 'com.nineoldandroids:library:2.4.0'
    implementation("com.github.bumptech.glide:glide:4.9.0") {
        exclude group: 'com.android.support'
    }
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
com.scwang.smartrefresh:SmartRefreshHeader:1.1.0-alpha-29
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

## 接口描述：SDK以单例的形式对外开发( LzLiveClient.getDefault() )

### 1、初始化接口
#### 接口签名 
 ```java
    public void init(Application application, boolean needMinRoom, boolean needUserDothing, String appKey)
 ```
#### 接口说明：
        此接口用户初始化SDK
#### 参数说明：

|字段名      | 类型       | 描述                                       |
| -------- | ---------- | ---------------------------------------- |
| application   | Application |        应用的context           |
| needMinRoom  | boolean    |        是否需要最小化房间功能（true：需要， false：不需要），该功能开启之后将会在用户退出房间时弹出最小化选项，用户选择最小化之后，房间界面将退出，但是声音流仍然保持                       |
| needUserDothing | boolean      | 是否需要用户关注主播动态数据（true：需要， false：不需要），该功能开启之后，在用户登陆的情况下，用户刷新直播流LzLiveClient#requestLiveFlow时，会同时返回用户关注主播的直播间的状态    |
| appKey   | String      | 平台颁发的appKey，此appKey为对接秘钥，请勿外泄    |

#### 参考代码：
 ```java
    LzLiveClient.getDefault().init(this, false, false, "");
 ```

### 2、注册回调监听
#### 接口签名 
 ```java
    public void registerCallBack(LzLiveCallback lzLiveCallback)
 ```
#### 接口说明：
        注册回调监听
#### 参数说明：
|字段名      | 类型       | 描述                                       |
| -------- | ---------- | ---------------------------------------- |
| lzLiveCallback   | LzLiveCallback |     SDK回调通知App方执行操作           |

 ```java
    public interface LzLiveCallback {

        /**
         * 需要app方登陆
         * @param needClientInfo true：需要app方提供个人资料， false：不需要提供个人资料
         */
        void onNeedLogin(boolean needClientInfo);

        /**
         * 需要用户提供已经绑定的手机号
         * @return 已绑定的手机号
         */
        String onNeedBindPhone();

        /**
         * 开启最小化功能之后返回的房间状态
         *
         * @param isMinimized; //是否最小化
         * @param liveState    直播状态 -2：封禁 -1：直播结束 0：预告 1：直播中 
         * @param avatarUrl    主播头像 null：缺省
         */
        void onRoomState(boolean isMinimized, long liveId, int liveState, String avatarUrl);

        /**
         * sdk内部错误以及提示信息
         * @param error 错误码  0x06:帐号已注册 0x07:名称不符合规范 0x08:性别不符合规定 0x09:头像数据不符合规范 0x10:名称已被注册
         * @param msg 提示信息
         */
        void onError(int error, String msg);

   }
 ```

#### 参考代码：
 ```java
    LzLiveClient.getDefault().registerCallBack(new LzLiveCallback() {
            @Override
            public void onNeedLogin(boolean needClientInfo) {
                Log.e(TAG, "onNeedLogin needClientInfo : " + needClientInfo);
                NeedLoginEvent event = new NeedLoginEvent();
                event.needClientInfo = needClientInfo;
                EventBus.getDefault().post(event);

            }

            @Override
            public String onNeedBindPhone() {
                Log.e(TAG, "onNeedLogin onNeedBindPhone ");
                /**
                 * 用户绑定手机号需要app方提前准备好，以便此接口回调时能够及时拿到，
                 * 如果没有，SDK将调起内部的绑定流程
                 */
                NeedBindPhoneEvent event = new NeedBindPhoneEvent();
                EventBus.getDefault().post(event);
                if (!TextUtils.isEmpty(ShareUtil.get(ShareUtil.PHONE_NUM, ""))) {
                    return ShareUtil.get(ShareUtil.PHONE_NUM, "");
                }
                return null;
            }

            @Override
            public void onRoomState(boolean isMinimized, long liveId, int liveState, String avatarUrl) {
                Log.d(TAG,String.format("isMinimized=%b, liveId=%d, liveState=%d, avatarUrl=%s", isMinimized, liveId, liveState, avatarUrl));
                RoomStateChangeEvent event = new RoomStateChangeEvent();
                event.isMinimized = isMinimized;
                event.liveId = liveId;
                event.liveState = liveState;
                event.avatarUrl = avatarUrl;
                EventBus.getDefault().post(event);
            }

            @Override
            public void onError(int error, String msg) {
                Log.e(TAG, "onError error : " + error + " msg : " + msg);
                Toast.makeText(getApplicationContext(), "sdk注册失败 ： " + msg, Toast.LENGTH_SHORT).show();
            }
        });
 ```


### 3、请求直播流
#### 接口签名 
 ```java
   public void requestLiveFlow(String openId, String exId, int freshType, LiveFlowCallback liveFlowCallback)
 ```
#### 接口说明：
        请求特定标签的直播流数据
#### 参数说明：
|字段名      | 类型       | 描述                                       |
| -------- | ---------- | ---------------------------------------- |
| openId   | String |  app方提供的唯一标识用户的id，sdk用来作为用户的唯一标识，限制36位；如果是游客模式请传LzLiveSession.DEFAULT_OPENID；    |
| exId   | String |  直播流的类型标签，详见下面说明    |
| freshType   | int32 |  刷新方式 1：数据刷新 2：下一页刷新（每页数据10条）；这里注意只有刷新方式选择为1，并且用户已经登录的时候，并且needUserDothing为true的时候，才会返回用户关注主播动态数据 |
| liveFlowCallback   | LiveFlowCallback | 刷新数据返回回调  |

##### exId包含标签说明：
| 标签名      | exId       | 内容                                       |
| -------- | ---------- | ---------------------------------------- |
| 热门   | 0@type |        热门                          |
| 音乐     | 1025@type       | 音乐                                      |
| 二次元 | 1027@type      | 二次元                                     |
| 情感   | 1026@type      | 情感                          |
| 脱口秀   | 1029@type      | 脱口秀       |
| 助眠      | 1036@type     | 助眠   |
| 声音恋人   | 1048@type     | 声音恋人                                    |
| 有声书   | 1049@type    | 有声书                                    |

##### LiveFlowCallback返回结构说明：
  ```java
    public interface LiveFlowCallback {
        public static final int CODE_SUCCESS = 0;
        /**
         * 请求直播卡片错误
         */
        public static final int CODE_LIVECARDS_ERR = 1;
        /**
         * 请求主播动态错误
         */
        public static final int CODE_DOTHING_ERR = 2;
        void onLiveFlow(FlowInfo flowInfo, int error, String msg);
     }

   public class FlowInfo {
        /**
         * 分类标签
         */
        public String exId;
        /**
         * 用户关注主播动态数据
         */
        public List<UserDoingThingInfo> userDoingThings = new ArrayList<>();
        /**
         * 直播流卡片数据
         */
        public List<LiveCardInfo> liveCards = new ArrayList<>();
        /**
         * 是否最后一页
         */
        public  boolean mIsLastPage = false;
   }

   public class LiveCardInfo {

        /**
         * 直播liveId
         */
        public long liveId;
        /**
         * 直播间标题
         */
        public String title;
        /**
         * 主播名
         */
        public String subtitle;
        /**
         * 直播流标签
         */
        public String badge;
        /**
         * 节目标签
         */
        public String tag;
        /**
         * 进入此直播间总人数
         */
        public int listeners;
        /**
         * 直播封面
         */
        public String image;

        /**
         * 开始时间，单位毫秒
         */
        public long startTime;

        /**
         * 直播状态 0：预告 1：直播中 2：未直播
         */
        public int state;
    }

   public class UserDoingThingInfo {
        /**
         * 直播间标题
         */
        public String title;
        /**
         * 直播间状态描述
         */
        public String subtitle;
        /**
         * 直播封面
         */
        public String cover;
        /**
         * 直播间json信息：包含直播liveId，直播间状态 {"liveId":"5124150259127814710","extraData":{"userId":2700182847481698860},"type":1000}
         */
        public String action;
   }
  ```

#### 参考代码：
 ```java
    LzLiveClient.getDefault().requestLiveFlow(LoginActivity.openId, exId, freshType, new LiveFlowCallback() {
            @Override
            public void onLiveFlow(FlowInfo flowInfo, int error, String msg) {
                Log.e(TAG, "flowInfo.liveCards.size() : " + flowInfo.liveCards.size() + " exId " + exId + " exName : " + mSelectFlowName + " freshType : " + freshType);
                for (LiveCardInfo info : flowInfo.liveCards) {
                    mEtInputLiveId.setText("" + info.liveId);
                    mRefreshLiveEdit.setText("" + info.liveId);
                    Log.e(TAG, "LiveCardInfo info.liveId : " + info.liveId + " info.state : " + info.state + " info.listeners : " + info.listeners
                            + " info.title : " + info.title + " info.subtitle : " + info.subtitle
                            + " info.startTime : " + info.startTime + " info.tag : " + info.tag);
                    Log.e(TAG, "LiveCardInfo info.image : " + info.image);
                    Log.e(TAG, "\n \n");
                }

                for (UserDoingThingInfo info : flowInfo.userDoingThings) {
                    Log.e(TAG, "UserDoingThingInfo info.title : " + info.title + " info.subtitle : " + info.subtitle + " info.action : " + info.action);
                    Log.e(TAG, "\n \n");
                }

                Log.e(TAG, " flowInfo.exId : " + flowInfo.exId);
                Log.e(TAG, " flowInfo.mIsLastPage : " + flowInfo.mIsLastPage);
            }
        });
 ```

### 4、刷新直播流房间的状态
#### 接口签名 
 ```java
    public void requestSyncLiveStatus(String openId, List<Long> lives, LiveDynamicIndoCallback callback)
 ```
#### 接口说明：
        刷新直播流房间的状态
#### 参数说明：

|字段名      | 类型       | 描述                                       |
| -------- | ---------- | ---------------------------------------- |
| openId   | String | app方提供的唯一标识用户的id，sdk用来作为用户的唯一标识，限制36位； 如果是游客模式请传LzLiveSession.DEFAULT_OPENID；   |
| lives  | List<Long>    |        想要刷新的直播间的lievId集合   |
| needUserDothing | boolean      | 是否需要用户关注主播动态数据（true：需要， false：不需要），该功能开启之后，在用户登陆的情况下，用户刷新直播流LzLiveClient#requestLiveFlow时，会同时返回用户关注主播的直播间的状态    |
| callback   | LiveDynamicIndoCallback      | 数据返回的回调  |

##### LiveDynamicIndoCallback返回结构说明：
  ```java
    public interface LiveDynamicIndoCallback {
        void onSyncLiveStatus(List<LiveDynamicInfo> infos);
    }

   public class LiveDynamicInfo {
        /**
         * 直播间liveId
         */
        public long liveId;
        /**
         * 进入此直播间总人数
         */
        public int listeners;
        /**
         * 直播状态 0：预告 1：直播中 2：未直播
         */
        public int state;
   }

  ```

#### 参考代码：
 ```java
    List<Long> lives = new ArrayList<>();
        lives.add(liveId);
        LzLiveClient.getDefault().requestSyncLiveStatus(LoginActivity.openId, lives, new LiveDynamicIndoCallback() {
            @Override
            public void onSyncLiveStatus(List<LiveDynamicInfo> infos) {
                Log.e(TAG, "infos size : " + infos.size());
                for (LiveDynamicInfo info : infos) {
                    Log.e(TAG, "LiveDynamicInfo info.liveId : " + info.liveId + " info.state : " + info.state + " info.listeners : " + info.listeners);
                }
            }
        });
 ```

###  5、进入直播间
#### 接口签名 
 ```java
    public void enterRoom(String openId, Activity context, long liveId)
 ```
#### 接口说明：
        进入直播间接口
#### 参数说明：

|字段名      | 类型       | 描述                                       |
| -------- | ---------- | ---------------------------------------- |
| openId   | String | app方提供的唯一标识用户的id，sdk用来作为用户的唯一标识，限制36位；如果是游客模式请传LzLiveSession.DEFAULT_OPENID；  |
| context  | Context    | 跳转到直播间Activity需要的Context   |
| liveId | long  | 想要跳转的直播间liveId  |

#### 参考代码：
 ```java
    LzLiveClient.getDefault().enterRoom(LoginActivity.openId, MainActivity.this, liveId);
 ```

###  6、登陆注册
#### 接口签名 
 ```java
    public void login(String openId, LzLiveClientInfo clientInfo)
 ```
#### 接口说明：
        登陆注册场景：用户在sdk内产生需要登陆的操作时（如关注、送礼、评论），sdk会通过回调的形式通知app方通过此接口登陆或者注册，登陆/注册完成之后需要调用此接口完成sdk的登陆/注册
#### 参数说明：

|字段名      | 类型       | 描述                                       |
| -------- | ---------- | ---------------------------------------- |
| openId   | String | app方提供的唯一标识用户的id，sdk用来作为用户的唯一标识，限制36位  |
| clientInfo  | LzLiveClientInfo    | 用户个人信息，注册的时候才要用到  |

##### LzLiveClientInfo结构说明：
  ```java
    public class LzLiveClientInfo {

        /**
         * 用户昵称，限制30个字符
         */
        public String nickName;
        /**
         * 用户头像
         */
        public String avatarUrl;
        /**
         * 用户性别 0：男 1：女 2：未知
         */
        public int gender;
        /**
         * 生日（时间戳，毫秒）
         */
        public long birthday;
        /**
         * 其他信息，后期需要扩展的时候使用
         */
        public String extra;
    }

  ```
#### 参考代码：
 ```java
   LzLiveClientInfo.Builder builder = LzLiveClientInfo.Builder.newBuilder();
                    builder.avatarUrl("https://ss1.bdstatic.com/70cFvXSh_Q1YnxGkpoWK1HF6hhy/it/u=1629672413,2077090730&fm=26&gp=0.jpg")
                            .birthday(10000).gender(LoginActivity.gender).nickName(LoginActivity.nickName);
                    LzLiveClient.getDefault().login(LoginActivity.openId, builder.build());
 ```

###  7、退出登录
#### 接口签名 
 ```java
    public void logout(String openId)
 ```
#### 接口说明：
        用户在app方退出登录，或者被抢登的时候，需要调用此接口通知sdk用户已经退出登录
#### 参数说明：

|字段名      | 类型       | 描述                                       |
| -------- | ---------- | ---------------------------------------- |
| openId   | String | app方提供的唯一标识用户的id，sdk用来作为用户的唯一标识，限制36位；如果是游客模式请传LzLiveSession.DEFAULT_OPENID；  |

#### 参考代码：
 ```java
    logout(mOpenId);
 ```

## 示例代码，示例只是说明作用，不可直接运行，示例中主要是对LzLiveClient#login的"登陆注册场景2"以及绑定手机号流程作了说明，其余接口较为直接，需要的时候调用即可，实例中使用到了EventBus；
  ```java
    public class LzLiveApplication extends Application {

    private static final String TAG = LogTag.TAG;
    @Override
    public void onCreate() {
        super.onCreate();
        ShareUtil.init(this);
        LzLiveClient.getDefault().init(this, false, false);
        LzLiveClient.getDefault().registerCallBack(new LzLiveCallback() {
            @Override
            public void onNeedLogin(boolean needClientInfo) {
                Log.e(TAG, "onNeedLogin needClientInfo : " + needClientInfo);
                NeedLoginEvent event = new NeedLoginEvent();
                event.needClientInfo = needClientInfo;
                EventBus.getDefault().post(event);

            }

            @Override
            public String onNeedBindPhone() {
                Log.e(TAG, "onNeedLogin onNeedBindPhone ");
                /**
                 * 用户绑定手机号需要app方提前准备好，以便此接口回调时能够及时拿到，
                 * 如果没有，SDK将调起内部的绑定流程
                 */
                if (!TextUtils.isEmpty(ShareUtil.get(ShareUtil.PHONE_NUM, ""))) {
                    return ShareUtil.get(ShareUtil.PHONE_NUM, "");
                }
                return null;
            }

            @Override
            public void onRoomState(boolean isMinimized, long liveId, int liveState, String avatarUrl) {
                //直播间最小化的状态返回
                Log.d(TAG,String.format("isMinimized=%b, liveId=%d, liveState=%d, avatarUrl=%s", isMinimized, liveId, liveState, avatarUrl));
                RoomStateChangeEvent event = new RoomStateChangeEvent();
                event.isMinimized = isMinimized;
                event.liveId = liveId;
                event.liveState = liveState;
                event.avatarUrl = avatarUrl;
                EventBus.getDefault().post(event);
            }

            @Override
            public void onError(int error, String msg) {
                Log.e(TAG, "onError error : " + error + " msg : " + msg);
                Toast.makeText(getApplicationContext(), "sdk注册失败 ： " + msg, Toast.LENGTH_SHORT).show();
            }
        });
     }
   }

   @Subscribe(threadMode = ThreadMode.MAIN)
    public void onNeedLoginEvent(NeedLoginEvent event) {
        /**
         * 如果用户之前未在SDK内注册，则此时needClientInfo为true，app方需要根据自己的登录状态给SDK传递用户信息与openId
         * 如果用户之前已经在SDK注册，则此时needClientInfo为false，app方需要根据自己的登录状态给SDK传递openId
         */
        if (event.needClientInfo) {

            if (LoginActivity.loginOrRegister == LoginActivity.TYPE_LOGIN) {
                /**
                 * app内用户已经登录，则传用户信息给SDK
                 */
                LzLiveClientInfo.Builder builder = LzLiveClientInfo.Builder.newBuilder();
                builder.avatarUrl("https://ss1.bdstatic.com/70cFvXSh_Q1YnxGkpoWK1HF6hhy/it/u=1629672413,2077090730&fm=26&gp=0.jpg")
                        .birthday(10000).gender(LoginActivity.gender).nickName(LoginActivity.nickName);
                LzLiveClient.getDefault().login(LoginActivity.openId, builder.build());
            } else {
                /**
                 * 用户未注册/登录，则跳转到登录页面去登录/注册，登录/注册完成后，调用LzLiveClient#login注册SDK
                 */
                LoginActivity.gotoLogin(MainActivity.this, LoginActivity.INDEX_PAGE, true);
            }
        } else {
            if (LoginActivity.loginOrRegister == LoginActivity.TYPE_LOGIN) {
                /**
                 * app内用户已经登录，则使用openId登录SDK
                 */
                LzLiveClient.getDefault().login(LoginActivity.openId, null);
            } else {
                /**
                 * app内用户未登录，则跳转到登录页面登录，登录完成后，调用LzLiveClient#login登录SDK
                 */
                LoginActivity.gotoLogin(MainActivity.this, LoginActivity.INDEX_PAGE, true);
            }
        }
    }

    @Subscribe(threadMode = ThreadMode.MAIN)
    public void onRoomStateChangeEvent(RoomStateChangeEvent event) {
        mCurrLiveId = event.liveId;
        if (event.isMinimized && (event.liveState == 0 || event.liveState == 1)) {
            mIvBall.setVisibility(View.VISIBLE);
            Glide.with(MainActivity.this).load(event.avatarUrl).into(mIvBall);
        } else {
            mIvBall.setVisibility(View.GONE);
        }
    }

  ```

## 服务端:充值回调
1. 接入方准备: 充值回调地址 提供到荔枝
2. 回调方式 post  表单提交  
    回调参数:  
   openId: 对应接入方注册openId  
   orderId: 订单id  
   amount: 充值RMB金额 /单位分  
   finishTime: 完成时间 yyyyMMdd HH:mm:ss  
   sign: 签名  
3. 注意事项  
   返回http状态码 200 表示成功 ,其他表示失败  
   回调失败默认重试3次, 间隔5秒  

## 问题反馈
1. 如果文档描述的错误问题，请将错误码，错误提示信息反馈给我们
2. 反馈时将SDK的版本号、如果是必现的问题将出现问题的路径也反馈下,有log的话将错误的日志截图,或者保存为文档发给我们
