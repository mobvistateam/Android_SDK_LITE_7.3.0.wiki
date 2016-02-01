
### Mobvista SDK M
### V7.3.0

The "M" version of MobvistaSDK.

##In This Version:

* 1.Native ads. The M-SDK gives you access to an ad's individiual assets so you can lay them out the way you want to
* 2.Integrated with Facebook Audience Network ads and Google Native Ads
* 3.Canceled Dynamic loading;low-end phones compatible;fast loading
* 4.Individual downlaod.jar thus the SDK size is smaller (downlaod.jar is not mandatory for downloading. However, the user experience will be better with this downlaod.jar)

##Preparation

* 1.Import the jar packages below to the libs of your project

```
   mobvista_appwall.jar`
   mobvista_common.jar`
   mobvista_native.jar`
   mobvista_download.jar(optional)`
```

* 2.Under the main manifest tag, add the following permissions:
```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
* 3.And in application tag, add the following service:
```xml
    <!-- MobvistaSDK *begin* -->
    <service android:name="com.mobvista.msdk.shell.MVService" >
            <intent-filter>
                <action android:name="com.mobvista.msdk.download.action" />
            </intent-filter>
    </service>
    <!-- MobvistaSDK *end* -->
```
* 4.Sign up sdk activity:
```xml
   <activity
          android:name="com.mobvista.msdk.shell.MVActivity"
          android:configChanges="keyboard|orientation"
          android:screenOrientation="portrait" >
   </activity>
```
* 5. Please copy the res assets of mobvista to your project

## Notes For Third Party SDK Integration

**The Android API version shoule be 9 or above to use Facebook SDK**  
*[Get Facebook SDK](https://developers.facebook.com/docs/android?locale=en_US)*  
*[Get MyTarget SDK](https://target.my.com/partners/help/sdk/download)*

## SDK Initialization
* Initialize SDK in Application is highly recommended:
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,String> map = sdk.getMVConfigurationMap(String appId,String appKey)
    sdk.init(map, Application application);
```


## Native Ads Integration
###Pre-load, which can be called in previous activities, will get the ads data ahead of time, thus the loading of ads will be fast.
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,Object> preloadMap = new HashMap<String,Object>();
    preloadMap.put(MobVistaConstans.PROPERTIES_LAYOUT_TYPE, MobVistaConstans.LAYOUT_NATIVE);//ads layout
    preloadMap.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");//fbid  
    preloadMap.put(MobVistaConstans.ID_MY_TARGET_AD_UNITID, "6590");//MyTarget id
    preloadMap.put(MobVistaConstans.PROPERTIES_UNIT_ID, "12");//unit
    preloadMap.put(MobVistaConstans.PROPERTIES_AD_NUM, 2);//ads number，default is 1
    sdk.preload(preloadMap);
```
###Loading
1. Make sure the SDK has already been initialized   
2. Initialization MvNativeHandler 
```java
     MvNativeHandler nativeHandle = new MvNativeHandler(properties, this);
     //If facebookPlacementId is needed for current ad request,use the parameter below instead of the global parameter"facebookPlacementId";If not, use the initialized "facebookPlacementId"
     Map<String,Object> properties = MvNativeHandler.getNativeProperties("12");
     properties.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");  
     properties.put(MobVistaConstans.ID_MY_TARGET_AD_UNITID, "6590");//MyTarget ID
     properties.put(MobVistaConstans.PROPERTIES_AD_NUM, 1);//ads number，default is 1
     nativeHandle = new MvNativeHandler(properties, this);
```  
3. Dynamic Template(Optional)  
`nativeHandle.addTemplate(new Template(MobVistaConstans.TEMPLATE_BIG_IMG, 1))`;
`nativeHandle.addTemplate(new Template(MobVistaConstans.TEMPLATE_MULTIPLE_IMG, 1))`;  
the number`1` is `ad_num`，which can be customized  
`MobVistaConstans.TEMPLATE_BIG_IMG` is template with big image(1200*627)，`MobVistaConstans.TEMPLATE_MULTIPLE_IMG` is template with multi icons(icons of ads)；
This parameter shows the capability of the ad unit and ad unit can support both templates.You can use the parameter `template`in `NativeAdListener``onAdLoaded(List<Campaign> campaigns, int template)` to know which template has been chosen if you support both of the templates.  
4. Adding callback through `MvNativeHandler.setAdListener(NativeAdListener)`and `MvNativeHandler.setTrackingListener(NativeTrackingListener)`
5. Call `load` method of `MvNativeHandler` to load data 
6. Sign up the ad view to SDK through `registerView(View view)` and the ad will show when the view been clicked  
7. With `ondestroy` method of the Activity,call `release()` method of `MvNativeHandler`to release `MvNativeHandler`
    
Sample：
```java
 //STEP1: Initialization the SDK
  MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
  Map<String,String> map = sdk.getMVConfigurationMap("19343", "7c22942b749fe6a6e361b675e96b3ee9");
  sdk.init(map, this);
 //STEP2: new nativeController
  Map<String,Object> properties = MvNativeHandler.getNativeProperties("12");
  properties.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");  
  properties.put(MobVistaConstans.ID_MY_TARGET_AD_UNITID, "6590");//If MyTarget has been integrated，please use the slotId of MyTarget
  nativeHandle = new MvNativeHandler(properties, this);
  nativeHandle.addTemplate(new Template(MobVistaConstans.TEMPLATE_BIG_IMG, 1));//if the ad unit support TEMPLATE_BIG_IMG
  nativeHandle.addTemplate(new Template(MobVistaConstans.TEMPLATE_MULTIPLE_IMG, 1));// if the ad unit support TEMPLATE_MULTIPLE_IMG
  nativeHandle.setAdListener(new NativeAdListener() {
			
			@Override
			public void onAdLoaded(List<Campaign> campaigns,int template) {
                if(template == MobVistaConstans.TEMPLATE_BIG_IMG){
                      //TEMPLATE_BIG_IMG
                 }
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
                       
                        //callback to get downloading process
                        @Override
			public void onDownloadProgress(int progress) {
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

## Appwall Integration
### Pre-load, which can be called in previous activities, will get the ads data ahead of time, thus the loading of ads will be fast.
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,Object> preloadMap = new HashMap<String,Object>();
    preloadMap.put(MobVistaConstans.PROPERTIES_LAYOUT_TYPE, MobVistaConstans.LAYOUT_APPWALL);
    preloadMap.put(MobVistaConstans.PROPERTIES_UNIT_ID, "24");
    sdk.preload(preloadMap);
```
###Loading
1. Make sure the SDK has already been initialized   
2. Initializting entrance image of AppWall
2. 1 Get the entrance image online, you should send a viewGroup to show the entrance
```java
       Map<String,Object> properties = MvWallHandler.getWallProperties("24");
       mvHandler = new MvWallHandler(properties, this, viewGroup);
       mvHandler.load();
```
2. 2 You have to send a layout of the entrance if you want to use your own entrance image:
Layout xml

```xml
<RelativeLayout  xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/rlayout"
    android:layout_width="50dp"
    android:layout_height="50dp"
    android:layout_alignParentRight="true" >

    <!-- entrance image -->

    <ImageView
        android:id="@+id/imageview"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_alignParentBottom="true"
        android:layout_alignParentLeft="true"
        android:layout_marginRight="5dp"
        android:scaleType="fitXY"
        android:src="@drawable/entry" />

    <!-- new ads alert layout -->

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
Code For Integration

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
###Customize logo and the background of title bar by sending bitmap
```java
       Map<String,Object> properties = MvWallHandler.getWallProperties("24");
       //customer title and logo
       Bitmap bitmap = BitmapFactory.decodeResource(getResources(), R.drawable.ic_launcher);
       properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_LOGO, bitmap);
       Bitmap titleBitmap = BitmapFactory.decodeResource(getResources(), R.drawable.customer_bg);
       properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_BACKGROUND, titleBitmap);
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

## Obfuscation
Highly Recommended 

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