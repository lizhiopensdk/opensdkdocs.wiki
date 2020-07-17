## 1，sdk总体流程图
![总流程](https://github.com/lizhiopensdk/opensdkdocs/blob/master/%E5%BC%80%E6%94%BE%E8%83%BD%E5%8A%9Bsdk%E6%B5%81%E7%A8%8B%E5%9B%BE.jpg)

## 2,登陆流程图
![登陆流程](https://github.com/lizhiopensdk/opensdkdocs/blob/master/%E8%83%BD%E5%8A%9B%E5%BC%80%E6%94%BE-%E7%99%BB%E5%BD%95%E6%B5%81%E7%A8%8B.jpg)
## 3，接入准备
### Android端：

#### 1.申请appKey

#### 2.请确保targetSdkVersion>=26

#### 3.添加SDK依赖的第三方包

#### 4，添加混淆文件

### 服务端：

#### 1，接入方准备: 充值回调地址 提供到荔枝

## 4，sdk接口
### 1、初始化接口 LzLiveClient#init(Application application, boolean needMinRoom, boolean needUserDothing, String appKey)


### 2、注册回调监听 LzLiveClient#registerCallBack(LzLiveCallback lzLiveCallback)


### 3、请求直播流 LzLiveClient#requestLiveFlow(String openId, String exId, int freshType, LiveFlowCallback liveFlowCallback)


### 4、刷新直播流房间的状态 LzLiveClient#requestSyncLiveStatus(String openId, List lives, LiveDynamicIndoCallback callback)


### 5、进入直播间(不会导致context泄露) LzLiveClient#enterRoom(String openId, Activity context, long liveId)


### 6、登陆注册 LzLiveClient#login(String openId, LzLiveClientInfo clientInfo)：用户在sdk内产生需要登陆的操作时（如关注、送礼、评论），sdk会通过回调的形式通知app方通过此接口登陆/注册,app登陆/注册完成之后，需要调用sdk的登陆/注册