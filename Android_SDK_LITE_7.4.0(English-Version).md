
### Mobvista SDK M
### V7.4.0

The "M" version of MobvistaSDK.

##In This Version:

* 1.Native ads. The M-SDK gives you access to an ad's individiual assets so you can lay them out the way you want to
* 2.Integrated with Facebook Audience Network ads and Google Native Ads
* 3.Canceled Dynamic loading;low-end phones compatible;fast loading
* 4.Individual downlaod.jar thus the SDK size is smaller (downlaod.jar is not mandatory for downloading. However, the user experience will be better with this downlaod.jar)
* 5.native Advertising Description: there is a long description of the situation, the developer can be designed according to their own UI to do the appropriate truncation
* 6.native Area of advertising: it is recommended to make the entire ad display area as possible (the purpose is to make it easier for users to click).
* 7.If the developer has its own advertising processing logic, such as the timing of the load time interval, or have their own server configuration, and hope that the developer can be informed in advance


##Preparation

* 1.Import the jar packages below to the libs of your project

```
   mobvista_appwall.jar`
   mobvista_common.jar`
   mobvista_native.jar`
   mobvista_native_ex.jar(Carousel controls)`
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
*  1.Initialize SDK in Application is highly recommended:
```java
     MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,String> map = sdk.getMVConfigurationMap(String appId,String appKey)
    //If it is a gradle package, modify the applicationId, please enter the value of package in the AndroidManifest.xml in the PACKAGE_NAME_MANIFEST
    map.put(MobVistaConstans.PACKAGE_NAME_MANIFEST, "com.mobvista.mobvistademo");
    sdk.init(map, Application application);
```


## Native Ads Integration
###### pre loaded, developers can on top of a page called pre loaded, so you can use the advertising pages in need quick access to advertising
Note: in the 7.4.0 version of the server to add to the number of requests for control, if you do not support multi template, the developer in the background to set the number of pre loaded advertising can be.
If you support multiple templates, the developer needs to be introduced into the info native message (multiple template functions only for the API mobvista ad source) when the integration is integrated.
Note: in the 7.4.0 version to add the function of the pre loaded image, there are 2 switches, you can set the preload and load, the same parameter name (key)

```java
   MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,Object> preloadMap = new HashMap<String,Object>();
    preloadMap.put(MobVistaConstans.PROPERTIES_LAYOUT_TYPE, MobVistaConstans.LAYOUT_NATIVE);//Advertising style
    preloadMap.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");//fbid 
    preloadMap.put(MobVistaConstans.ID_MY_TARGET_AD_UNITID, "6590");//MyTarget id
    preloadMap.put(MobVistaConstans.PREIMAGE,true);//Set to true for pre loading pictures
    preloadMap.put(MobVistaConstans.PROPERTIES_UNIT_ID, "12");//unitId
    List<Template> list = new ArrayList<Template>();//To support multiple templates that need to be added
    list.add(new Template(MobVistaConstans.TEMPLATE_BIG_IMG, 1));//Support big template, each access to 1
    list.add(new Template(MobVistaConstans.TEMPLATE_MULTIPLE_IMG, 1));//Support multi template, each time for 1
    String nativeInfo =  MvNativeHandler.getTemplateString(list);//Incoming native_info parameter
    preloadMap.put(MobVistaConstans.NATIVE_INFO, nativeInfo);
    //Request the ad category, a total of 2 categories: app and game, not a necessary item
    preloadMap.put(MobVistaConstans.PROPERTIES_API_REUQEST_CATEGORY,
				MobVistaConstans.API_REUQEST_CATEGORY_APP);
  //preloadMap.put(MobVistaConstans.PROPERTIES_API_REUQEST_CATEGORY,
  //				MobVistaConstans.API_REUQEST_CATEGORY_GAME)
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
8. MvNativeHandler The concept and control request frame add advertisement carousel
      Set the carousel frames properties.put(MobVistaConstans.PROPERTIES_AD_FRAME_NUM, 3)
      call MvNativeHandler.loadFrame() method
      stay NativeAdListener interface in onAdFramesLoaded Acquisition method loadFrame result。
9.adopt campaign.loadIconUrlAsyncWithBlock and loadImageUrlAsyncWithBlock Callback method loadSuccess(Drawable drawable) obtain Drawble。
    Due to the loading picture is an asynchronous behavior, we can not do the picture after the request must be campaign.getIconDrawable and campaign.getBigDrawable There must be data.

Sample：
```java
 //STEP1: Initialization the SDK
  MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
  Map<String,String> map = sdk.getMVConfigurationMap("19343", "7c22942b749fe6a6e361b675e96b3ee9");
  sdk.init(map, this);
 //STEP2: new nativeController
  Map<String,Object> properties = MvNativeHandler.getNativeProperties("12");
  properties.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");  
  properties.put(MobVistaConstans.ID_MY_TARGET_AD_UNITID, "6590");//If integrated with mytarget, please add unitId mytarget
  properties.put(MobVistaConstans.PROPERTIES_AD_FRAME_NUM, 3);//Carousel frames
  properties.put(MobVistaConstans.PREIMAGE,true);//Set to true for pre loading pictures
  //Request the ad category, a total of 2 categories: app and game, not a necessary item
  preloadMap.put(MobVistaConstans.PROPERTIES_API_REUQEST_CATEGORY,
				MobVistaConstans.API_REUQEST_CATEGORY_APP);
 //preloadMap.put(MobVistaConstans.PROPERTIES_API_REUQEST_CATEGORY,
 //				MobVistaConstans.API_REUQEST_CATEGORY_GAME)
  nativeHandle = new MvNativeHandler(properties, this);
  nativeHandle.addTemplate(new Template(MobVistaConstans.TEMPLATE_BIG_IMG, 1));//The ad bit supports big template
  nativeHandle.addTemplate(new Template(MobVistaConstans.TEMPLATE_MULTIPLE_IMG, 1));// The advertising support multi template
  nativeHandle.setAdListener(new NativeAdListener() {
			
			@Override
			public void onAdLoaded(List<Campaign> campaigns,int template) {
                if(template == MobVistaConstans.TEMPLATE_BIG_IMG){
                      //Larger image template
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
                        //call loadFrame Method after the callback method
                        @Override
			public void onAdFramesLoaded(final List<Frame> list) {
                               //Carousel controls
                               MVNativeRollView.setData(list,context,"unitId",new MVNativewRollViewGetView(){
                               @Override
				public View getView(Frame frame, int position) {  
                                RelativeLayout view = (RelativeLayout) LayoutInflater
											.from(NativeActivity.this).inflate(
													R.layout.rolling_bigpic,
													null);
                                //In this method, the view of each frame is constructed and returned. 
                                return view;
                                }
                            })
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
                       
                        //The callback is used to show the download progress
                        @Override
			public void onDownloadProgress(int progress) {
				// TODO Auto-generated method stub
				
			}
		});
 //STEP3: Load native ad
 nativeHandle.load();
 //If you use carousel controls
 nvtiveHandle.loadFrame();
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
     // Set wall Title Logo
    Bitmap customLogo = BitmapFactory.decodeResource(getResources(),
                R.drawable.ic_launcher);
    properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_LOGO, customLogo);
    // Set wall Title Background image
    Bitmap customTitleBg = BitmapFactory.decodeResource(getResources(),
                R.drawable.customer_bg);
    properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_BACKGROUND,
                customTitleBg);
    // Set the main background color of the wall
    properties.put(MobVistaConstans.PROPERTIES_WALL_MAIN_BACKGROUND_ID,
                R.color.main_background);

    // Set the background color of the wall Tab
    properties.put(MobVistaConstans.PROPERTIES_WALL_TAB_BACKGROUND_ID,
                R.color.main_background);

    // Set the color of the wall Tab indicator
    properties.put(MobVistaConstans.PROPERTIES_WALL_TAB_INDICATE_LINE_BACKGROUND_ID,
                R.color.main_background);

    // Set wall advertising Button CTA style
    properties.put(MobVistaConstans.PROPERTIES_WALL_BUTTON_BACKGROUND_ID,
                R.drawable.mobvista_shape_btn);
    // Set wall Loadding dialog box style
    properties.put(MobVistaConstans.PROPERTIES_WALL_LOAD_ID,
                R.layout.mobvista_wall_click_loading1);
    // Set wall interface immersion status bar color
    properties.put(MobVistaConstans.PROPERTIES_WALL_STATUS_COLOR,
                R.color.mobvista_green);
    // Set the color of the wall interface navigation bar
    properties.put(MobVistaConstans.PROPERTIES_WALL_NAVIGATION_COLOR,
                R.color.mobvista_green);
    // Set wall Title background color
    properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_BACKGROUND_COLOR,
                R.color.mobvista_green);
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
    
    public int type;            //Used to distinguish between types of advertising sources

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