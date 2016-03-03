
### Mobvista SDK M
### V7.2.3

The "M" version of MobvistaSDK.

##SDK功能简介

* 1.native接入形式，即通过sdk的接口获取数据并且由开发者自行选择如何显示广告
* 2.聚合FaceBook广告功能,Google广告
* 3.取消动态加载,适配低端机,超快的加载速度

##接入前的准备

* 1.导入以下几个jar到项目libs中

```
   google-play-services-1.0.1.jar`
   mobvista_appwall.jar `
   mobvista_common.jar`
   mobvista_native.jar`
```

* 2.配置sdk所需相关权限，如下： Under the main manifest tag, add the following permissions:
```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
* 3.配置sdk服务service，如下：
And in application tag, add the following service:'
```xml
    <!-- MobvistaSDK *begin* -->
    <service android:name="com.mobvista.msdk.shell.MVService" >
            <intent-filter>
                <action android:name="com.mobvista.msdk.download.action" />
            </intent-filter>
    </service>
    <!-- MobvistaSDK *end* -->
```
* 4.配置sdk activity，如下：
```xml
  <!-- 如果墙需要集成沉浸式 请加一个theme-->
        <activity
            android:name="com.mobvista.msdk.shell.MVActivity"
            android:theme="@style/AppTheme2"
            android:configChanges="keyboard|orientation"
            android:screenOrientation="portrait" >
   </activity>
```
   * 并且在res-创建一个values-v19文件夹,创建styles.xml,内容如下
      ` <style name="AppTheme2" parent="AppBaseTheme">
        <item name="android:windowNoTitle">true</item>
        <item name="android:windowTranslucentStatus">true</item>
        <item name="android:windowTranslucentNavigation">true</item>
         </style>`

* 5.请把mobvista的res文件拷贝到自己的项目中
## FaceBook聚合功能特殊说明
**FaceBook 需要 安卓API版本在 9 或者 9以上**

## SDK的初始化
* 1.建议开发者在Application中初始化sdk，即调用
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,String> map = sdk.getMVConfigurationMap(String appId,String appKey)
    sdk.init(map, Application application);
```


## Native数据接口接入方法
###预加载，开发者可以在前一个页面调用预加载，这样在需要用广告的页面可以快速获取广告
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,Object> preloadMap = new HashMap<String,Object>();
    preloadMap.put(MobVistaConstans.PROPERTIES_LAYOUT_TYPE, MobVistaConstans.LAYOUT_NATIVE);//广告样式
    preloadMap.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");//fbid
    preloadMap.put(MobVistaConstans.PROPERTIES_UNIT_ID, "12");//unit
    preloadMap.put(MobVistaConstans.PROPERTIES_AD_NUM, 2);//请求条数，不设默认为1
    sdk.preload(preloadMap);
```
###加载
1.确保sdk已经初始化   
2.初始化
```java
     MvNativeHandler nativeHandle = new MvNativeHandler(properties, this);
     //如果需要facebookPlacementId作用于当次请求，可以设置如下参数替换全局facebookPlacementId，如果不设置则用初始化的          facebookPlacementId
     Map<String,Object> properties = MvNativeHandler.getNativeProperties("12");
     properties.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");
     properties.put(MobVistaConstans.PROPERTIES_AD_NUM, 1);//请求广告条数，不设默认为1
     nativeHandle = new MvNativeHandler(properties, this);
```
3.添加回调，通过MvNativeHandler.setAdListener(NativeAdListener)和MvNativeHandler.setTrackingListener(NativeTrackingListener)设置请求回调  
4.通过MvNativeHandler的load方法加载数据   
5. 通过registerView(View view)注册广告显示的view到sdk，后续会在这个view点击的时候直接跳转广告展示  
6. 在Activity的ondestroy方法中，通过MvNativeHandler的release()方法释放MvNativeHandler
    
Sample：
```java
 //STEP1: Initialization the SDK
  MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
  Map<String,String> map = sdk.getMVConfigurationMap("19343", "7c22942b749fe6a6e361b675e96b3ee9");
  sdk.init(map, this);
 //STEP2: new nativeController
  Map<String,Object> properties = MvNativeHandler.getNativeProperties("12");
  properties.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");
  nativeHandle = new MvNativeHandler(properties, this);

  nativeHandle.setAdListener(new NativeAdListener() {
			
			@Override
			public void onAdLoaded(List<Campaign> campaigns) {
				Log.e("", "onAdLoaded");
			}
			
			@Override
			public void onAdLoadError(String message) {
				Log.e("", "onAdLoadError");
			}
			
			@Override
			public void onAdClick(Campaign campaign) {
				Log.e("", "onAdClick");
			}
		});
  nativeHandle.setTrackingListener(new NativeTrackingListener() {
			
			@Override
			public void onStartRedirection(Campaign campaign, String url) {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onRedirectionFailed(Campaign campaign, String url) {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onFinishRedirection(Campaign campaign, String url) {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onDownloadStart(Campaign campaign) {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onDownloadFinish(Campaign campaign) {
				// TODO Auto-generated method stub
				
			}
		});
 //STEP3: Load native ad
 nativeHandle.load();
 //STEP4: when UI is ready, register your view to SDK and Let SDK to handle the tracking.
nativeHandle.registerView(btn2click,campaign);
 //STEP5: release the nativeController
 nativeAd.release();
```

## Appwall墙接入方法
### 预加载,开发者可以在前一个页面调用预加载，这样在需要用广告的页面可以快速获取广告
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,Object> preloadMap = new HashMap<String,Object>();
    preloadMap.put(MobVistaConstans.PROPERTIES_LAYOUT_TYPE, MobVistaConstans.LAYOUT_APPWALL);
    preloadMap.put(MobVistaConstans.PROPERTIES_UNIT_ID, "24");
    sdk.preload(preloadMap);
```
###加载
1.确保sdk已经初始化   
2.初始化入口图片
2.1完全通过线上下载入口图片方式，开发者需要传入一个viewGroup用来显示入口
```java
       Map<String,Object> properties = MvWallHandler.getWallProperties("24");
       mvHandler = new MvWallHandler(properties, this, viewGroup);
       mvHandler.load();
```
2.2开发者自己传入入口图片，此方式需要开发者自己传入一个入口的布局，如下:
布局xml
```xml
<RelativeLayout  xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/rlayout"
    android:layout_width="50dp"
    android:layout_height="50dp"
    android:layout_alignParentRight="true" >

    <!-- 入口点击图标 -->

    <ImageView
        android:id="@+id/imageview"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_alignParentBottom="true"
        android:layout_alignParentLeft="true"
        android:layout_marginRight="5dp"
        android:scaleType="fitXY"
        android:src="@drawable/entry" />

    <!-- 新广告提示布局 -->

    <RelativeLayout
        android:id="@+id/newtip_area"
        android:layout_width="9dp"
        android:layout_height="9dp"
        android:layout_alignParentRight="true"
        android:gravity="right" >

        <ImageView
            android:id="@+id/newtip_iv"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:layout_alignParentRight="true"
            android:scaleType="fitCenter"
            android:src="@drawable/new_tip" />
    </RelativeLayout>

</RelativeLayout>
```
集成代码
```java
       Map<String,Object> properties = MvWallHandler.getWallProperties("24");
       mvHandler = new MvWallHandler(properties, this, viewGroup);
       //customer entry layout begin
	View view = getLayoutInflater().inflate(R.layout.customer_entry, null);
	view.findViewById(R.id.imageview).setTag(MobVistaConstans.WALL_ENTRY_ID_IMAGEVIEW_IMAGE);
        view.findViewById(R.id.newtip_area).setTag(MobVistaConstans.WALL_ENTRY_ID_VIEWGROUP_NEWTIP);
	mvHandler.setHandlerCustomerLayout(view);
       //customer entry layout end
       mvHandler.load();
```
###自定义墙内logo和title背景，开发者可传入bitmap来自定义墙内标题logo和背景
```java
       Map<String,Object> properties = MvWallHandler.getWallProperties("24");
       //customer title and logo
       Bitmap bitmap = BitmapFactory.decodeResource(getResources(), R.drawable.ic_launcher);
       properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_LOGO, bitmap);
       Bitmap titleBitmap = BitmapFactory.decodeResource(getResources(), R.drawable.customer_bg);
       properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_BACKGROUND, titleBitmap);
       //沉浸式集成方式,传入3个颜色
	properties.put(MobVistaConstans.PROPERTIES_WALL_STATUS_COLOR, R.color.mobvista_green);
	properties.put(MobVistaConstans.PROPERTIES_WALL_NAVIGATION_COLOR,  R.color.mobvista_green); 
	properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_BACKGROUND_COLOR, R.color.mobvista_green);
       mvHandler = new MvWallHandler(properties, this, nat);
       mvHandler.load();
```
**Entity Detail: Campaign**
```java

    private String id;

    private String appName;       //app name of this Campaign

    private String appDesc;       //app description

    private String iconUrl;       //icon url

    private String imageUrl;      //image url
	
    public String adCall;        //the string to show in the clickbutton


```

## 混淆sdk
建议开发者在混淆代码的时候添加如下代码到混淆规则中： 

```
-keepattributes Signature 
-keepattributes *Annotation*
-keep class com.mobvista.** {*; } 
-keep interface com.mobvista.** {*; } 
-keep class android.support.v4.** { *; }
-dontwarn com.mobvista.**
-keep class **.R$* {
	public static final int mobvista*;
}
```