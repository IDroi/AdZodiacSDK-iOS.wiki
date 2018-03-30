# 快速入門
這篇文件在於協助你整合AdZodiac廣告平台應用程式介面於你的安卓應用程式。
若你遇到任何問題或困難，請寄信至[daniel.hsieh@droi.com](mailto:daniel.hiseh@droi.com)。

以下為基本整合 AdZodiac API 步驟：

1. 申請AdZodiac帳號與廣告單位識別碼
2. 下載AdZodiac Android API
3. 更新你的應用程式Manifest
4. 整合AdZodiac API至你的應用程式

### 申請AdZodiac帳號與廣告單位識別碼

（敬請期待...）

### 下載AdZodiac Android API
`Android Studio`使用`Gradle`來建構Android應用程式，`Gradle`可以直接使用`Maven`套件，我們建議直接使用此方式安裝`AdZodiac Android SDK`，避免手動下載與更新上的不便。你只需要更新`Project`的`build.gradle`與`app`的`build.gradle`，並且添加`AdZodiac Android SDK`相關的`libraries`即可：

相關的`libraries`：

- Android 4.1 (API version 16) 或者更新版
- [DroiBaaS-SDK-Android Core Library](https://github.com/DroiBaaS/DroiBaaS-SDK-Android/tree/master/com/droi/sdk/Core) (Core.jar - 放在 github)
- Facebook Ad Library, r4 (audience-network-sdk.jar - 放在 jcenter)
- Flurry Ad Library, r6 (ads.jar - 放在 jcenter)
- Google Play Service Library, r10 (play-services-ads.jar - 放在 jcenter)
- Fresco Library

在`Project`的`build.gradle`裡更新如下：

```gradle
buildscript {
    repositories {
        jcenter()
        google()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.0.0'
        classpath 'com.google.gms:google-services:3.1.1'
        
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        jcenter()
        maven { url "https://maven.google.com" }
    }
}
```

在`app`的`build.gradle`裡更新如下：

```gradle
repositories {
    jcenter()
    maven {
        url "https://github.com/DroiBaaS/DroiBaaS-SDK-Android/raw/master/"
    }
    maven {
        url "https://github.com/IDroi/AdZodiac/raw/master/"
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])

    compile 'com.idroi:adzodiac:+'
    compile 'com.droi.sdk:Core:+'
    compile 'com.squareup.okhttp3:okhttp:3.8.0'
    compile 'com.flurry.android:ads:6.4.2'
    compile 'com.facebook.android:audience-network-sdk:4.+'
    compile 'com.google.android.gms:play-services-base:10.2.1'
    compile 'com.google.android.gms:play-services-ads:10.2.1'

    compile 'com.facebook.fresco:fresco:1.4.0'
    compile 'com.facebook.fresco:animated-gif:1.4.0'
    compile 'com.facebook.fresco:animated-webp:1.4.0'
    compile 'com.facebook.fresco:webpsupport:1.4.0'
}
```

### 更新你的應用程式Manifest
在`AndroidManifest.xml`裡添加以下的宣告在**Permissions**和**Activity**。

宣告下列的`uses-permission`標籤：
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```

宣告下列的`activity`標籤於你的`<application>`：
```xml

<activity android:name="com.flurry.android.FlurryFullscreenTakeoverActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>

<activity android:name="com.google.android.gms.ads.AdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>

<activity android:name="com.facebook.ads.AudienceNetworkActivity" android:configChanges="keyboardHidden|orientation|screenSize" />

<activity android:name="com.adzodiac.common.AdZodiacBrowser" android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity android:name="com.adzodiac.mobileads.AdZodiacActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity android:name="com.adzodiac.mobileads.MraidActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity android:name="com.adzodiac.mobileads.MraidVideoPlayerActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity android:name="com.adzodiac.mobileads.RewardedMraidActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>

<meta-data android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />
<!--當開發者已經有使用卓易BaaS服務時可以不用填下列應用程式識別碼-->
<meta-data android:name="com.droi.sdk.application_id" 
        android:value="hlqvmbzhC6LuapuYJPwEVziIUxMql1MAlQDblHgI" />
```

### 加入Fresco的初始化在應用程式的開始

AdZodiac目前使用[Fresco](http://frescolib.org/) 來達成圖片的內存管理，開發者可以依據自己的應用需求調整內存使用量規範的設定檔，以下列出常用的設定範例，若需要有進階的要求可以直接參考Fresco的[官方網站文件](http://frescolib.org/docs/configure-image-pipeline.html)。

```java

MemoryCacheParams mBitmapCacheParams = new MemoryCacheParams(
            10 * ByteConstants.MB,  // The maximum size of the cache, in bytes.
            Integer.MAX_VALUE,      // The maximum number of items that can live in the cache.
            3 * ByteConstants.MB,   // The eviction queue is an area of memory that stores items ready for eviction but have not yet been deleted. This is the maximum size of that queue in bytes.
            Integer.MAX_VALUE,      // The maximum number of entries in the eviction queue.
            ByteConstants.MB        // The maximum size of a single cache entry. 
            );

protected void onCreate(Bundle savedInstanceState){

    Supplier<MemoryCacheParams> mSupplierMemoryCacheParams = new Supplier<MemoryCacheParams>() {
            @Override
            public MemoryCacheParams get() {
                return mBitmapCacheParams;
            }
    };

    DiskCacheConfig diskCacheConfig = DiskCacheConfig.newBuilder(this)
            .setMaxCacheSize(100 * ByteConstants.MB)                    // This is the default maximum size of the cache.
            .setMaxCacheSizeOnLowDiskSpace(30 * ByteConstants.MB)       // This is the maximum size of the cache that is used when the device is low on disk space.
            .setMaxCacheSizeOnVeryLowDiskSpace(10 * ByteConstants.MB)   // This is the maximum size of the cache when the device is extremely low on disk space.
            .build();

    ImagePipelineConfig config = ImagePipelineConfig.newBuilder(this)
            .setBitmapMemoryCacheParamsSupplier(mSupplierMemoryCacheParams)
            .setMainDiskCacheConfig(diskCacheConfig)
            .setDownsampleEnabled(true)
            .setBitmapsConfig(Bitmap.Config.RGB_565)
            .build();

    Fresco.initialize(getApplicationContext(), config);
}
```

### 混淆規則
若你的應用程式需要進行混淆，請在混淆規則的文件中加入以下的內容：
```
-keepattributes *Annotation*, Exceptions, InnerClasses, Signature, EnclosingMethod

-dontwarn com.droi.sdk.**
-dontwarn okio.**
-keep class com.droi.sdk.** { *; }
-keep interface com.droi.sdk.** { *; }
-keep class com.tyd.aidlservice.internal.** { *; }
-keep interface com.tyd.aidlservice.internal.** { *; }
-keep class * extends com.droi.sdk.core.DroiObject { @com.droi.sdk.core.DroiExpose *; @com.droi.sdk.core.DroiReference *;}
-keep class * extends com.droi.sdk.core.DroiUser { @com.droi.sdk.core.DroiExpose *; @com.droi.sdk.core.DroiReference *;}

# Keep public classes and methods.
-keepclassmembers class com.adzodiac.** { public *; }
-keep public class com.adzodiac.**
-keep public class android.webkit.JavascriptInterface {}
-dontwarn com.adzodiac.**

# Explicitly keep any custom event classes in any package.
-keep class * extends com.adzodiac.mobileads.CustomEventBanner {}
-keep class * extends com.adzodiac.mobileads.CustomEventInterstitial {}
-keep class * extends com.adzodiac.nativeads.CustomEventNative {}
-keep class * extends com.adzodiac.nativeads.CustomEventRewardedAd {}

# Keep methods that are accessed via reflection
-keepclassmembers class ** { @com.adzodiac.common.util.ReflectionTarget *; }

# Support for Android Advertiser ID.
-keep class com.google.android.gms.common.GooglePlayServicesUtil {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info {*;}

# Support for Google Play Services
# http://developer.android.com/google/play-services/setup.html
-keep class * extends java.util.ListResourceBundle {
    protected Object[][] getContents();
}

-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
    public static final *** NULL;
}

-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
    @com.google.android.gms.common.annotation.KeepName *;
}

-keepnames class * implements android.os.Parcelable {
    public static final ** CREATOR;
}

# Required to preserve the Flurry SDK
-keep class com.flurry.** { *; }
-dontwarn com.flurry.**
-keepclasseswithmembers class * {
   public <init>(android.content.Context, android.util.AttributeSet, int);
}

# Preserve Facebook Audience Network Ads classes
-keep class com.facebook.** { *; }
-dontwarn com.facebook.**

# Preserve Google Ads classes
-keep class com.google.android.gms.** { *; }
-dontwarn com.google.android.gms.**

-keep class com.google.android.exoplayer.**
-dontwarn com.google.android.exoplayer.**
```

### 恭喜
你已經完成整合AdZodiac應用程式介面於你的應用程式的設定。現在，你可以開始藉由下列所提供的API在你的應用程式裡展示廣告來獲取收益。

* [橫幅廣告](./橫幅廣告)  
* [過場全螢幕廣告](./過場全螢幕廣告)
* [靜態原生廣告（單個）](./靜態原生廣告（單個）)
* [靜態原生廣告（結合Adapter使用，例如ListView, GridView）](./靜態原生廣告（結合Adapter使用，例如ListView或GridView）)
* [靜態原生廣告（配合RecyclerView）](./靜態原生廣告（配合RecyclerView）)
* [靜態原生廣告（客製化訊息流）](./靜態原生廣告（客製化訊息流）)
* [推薦列表廣告](./推薦列表廣告)

對於每個廣告類型，你可以選擇性地在下載廣告時使用特定的關鍵字，這將有助於你瞄準你的廣告客戶族群。

* [關鍵字參數](./關鍵字參數)
* [AdZodiac廣告要求設定](./AdZodiac廣告要求設定)

範例程式下載：
* [AdZodiac廣告平台範例程式](http://gitlab.droi.com/daniel.hsieh/client-side-android-sdk-sample-code/repository/archive.zip?ref=master)
