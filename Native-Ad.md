# AdZodiac靜態原生廣告應用程式介面(客製化訊息流)

此文件描述如何把靜態原生廣告整合進你的應用程式，相較於其他原生廣告整合文件需要特定的`View`類別，此篇所介紹的類別可以讓你整合進任意客製化的訊息流。靜態原生廣告讓你可以透過跟訊息流一致的設計版樣呈現給使用者來為你的應用程式獲得收益。使用本篇所介紹的類別，AdZodiac自動會幫你處理圖片的快取機制與收益追蹤，這樣你就可以專注在如何呈現廣告這個議題上。

加入靜態原生廣告於你的應用程式只需要下面幾個步驟：

1. 定義你的`ViewBinder`來創造廣告內容的圖層`View`
2. 創立`AdZodiacStreamPlacer`來維護下載的原生廣告
3. 將剛創立的`AdZodiacStreamPlacer`放進自己的原始訊息流(如下面的`CustomPagerAdapter`)
4. 使用API下載靜態原生廣告

### 預先準備
在你下載AdZodiac靜態原生廣告之前，你需要先依照[快速入門](./快速入門)內的流程完成創立AdZodiac帳號與**廣告單位識別碼**，並且整合AdZodiac Android API到你的專案。

### 下載靜態原生廣告於你的應用程式

1. 檢查你的安卓應用程式的Manifest

    需要更新你的`AndroidManifest.xml`裡的 **Permission** 和 **Activity** 來整合AdZodiac應用程式介面進你的應用程式。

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
    <meta-data android:name="com.droi.sdk.application_id" 
            android:value="hlqvmbzhd36DxTYnACQUOYDPl2NZ30D4lQBfV2IZ" />
    ```
2. 定義你的`ViewBinder`並註冊到`AdZodiacStreamAdPlacer`

    AdZodiac的廣告渲染器將會使用你的`ViewBinder`來渲染你的廣告內容，你必須在Activity `onCreate()` 或者Fragment `onCreateView()`定義它。

    ```java
    // set up AdZodiacStreamAdPlacer
    mStreamAdPlacer = new AdZodiacStreamAdPlacer(getActivity());
    ViewBinder viewBinder = new ViewBinder.Builder(R.layout.native_ad_list_item)
            .titleId(R.id.native_title)
            .textId(R.id.native_text)
            .mainImageId(R.id.native_main_image)
            .iconImageId(R.id.native_icon_image)
            .callToActionId(R.id.native_cta)
            .starRatingId(R.id.native_star)
            .privacyInformationIconImageId(R.id.native_privacy_information_icon_image)
            .build();

    AdZodiacStaticNativeAdRenderer renderer = new AdZodiacStaticNativeAdRenderer(viewBinder);
    mStreamAdPlacer.registerAdRenderer(renderer);

    // set up your original custom adapter and wrap AdZodiacStreamAdPlacer
    mPagerAdapter = new CustomPagerAdapter(getChildFragmentManager(), mStreamAdPlacer);

    // bind your custom adapter to your View
    mViewPager.setAdapter(mPagerAdapter);
    ```

    在你的`native_ad_list_item.xml`:

    ```xml
    <RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:fresco="http://schemas.android.com/apk/res-auto"
    android:id="@+id/native_outer_view"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:background="@android:color/white"
    android:clickable="true">
        <com.facebook.drawee.view.SimpleDraweeView android:id="@+id/native_icon_image"
            android:layout_width="64dp"
            android:layout_height="wrap_content"
            android:background="@null"
            android:layout_alignParentLeft="true"
            android:layout_alignParentTop="true"
            android:layout_marginTop="10dp"
            android:layout_marginLeft="10dp"
            android:contentDescription="@string/native_icon_image"
            />

        <TextView android:id="@+id/native_title"
            android:layout_width="match_parent"
            android:layout_marginLeft="84dp"
            android:layout_marginTop="32dp"
            android:layout_height="wrap_content"
            android:layout_alignParentTop="true"
            android:layout_alignParentLeft="true"
            android:textColor="@android:color/darker_gray"
            android:textStyle="bold"
            android:textSize="@dimen/native_ad_title_size"/>

        <TextView android:id="@+id/native_text"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_below="@+id/native_icon_image"
            android:layout_alignParentLeft="true"
            android:layout_marginLeft="10dp"
            android:layout_marginTop="10dp"
            android:textColor="@android:color/darker_gray"
            android:maxLines="2"/>

        <com.adzodiac.nativeads.MediaLayout
            android:id="@+id/native_main_video"
            android:gravity="center"
            android:scaleType="centerCrop"
            android:layout_width="match_parent"
            android:layout_height="wrap_content" />

        <com.facebook.drawee.view.SimpleDraweeView android:id="@+id/native_main_image"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="@null"
            android:layout_marginTop="10dp"
            android:layout_marginLeft="10dp"
            android:layout_marginRight="10dp"
            android:layout_below="@+id/native_text"
            android:layout_alignParentLeft="true"
            android:contentDescription="@string/native_main_image"
            />

        <RatingBar
            android:id="@+id/native_star"
            style="@style/Widget.AppCompat.RatingBar.Small"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="15dp"
            android:layout_marginLeft="20dp"
            android:layout_below="@+id/native_main_image"
            android:isIndicator="true"
            android:maxHeight="16dp"
            android:minHeight="16dp"
            android:numStars="5"
            android:rating="0" />

        <Button
            android:id="@+id/native_cta"
            android:layout_width="wrap_content"
            android:layout_height="35dp"
            android:text="@string/learn_more"
            android:textColor="@android:color/black"
            android:textStyle="bold"
            android:layout_marginRight="10dp"
            android:layout_marginTop="10dp"
            android:layout_below="@+id/native_main_image"
            android:textSize="12sp"
            android:layout_alignParentRight="true"
            android:clickable="true"
            android:paddingBottom="10dp" />

        <com.facebook.drawee.view.SimpleDraweeView
            android:id="@+id/native_privacy_information_icon_image"
            android:layout_width="40dp"
            android:layout_height="40dp"
            android:padding="10dp"
            android:layout_alignParentRight="true"
            android:layout_alignParentEnd="true"
            android:layout_alignParentTop="true"
            android:contentDescription="@string/native_privacy_information_icon_image"
            />

    </RelativeLayout>
    ```

3. 下載靜態原生廣告於你的應用程式

    ```java
    String adUnitId = "YOUR_STATIC_NATIVE_AD_UNIT_ID";
    mStreamAdPlacer.loadAds(adUnitId);
    ```

4. (選擇性)添加其他渲染器

    若你使用打開Facebook, Google, Flurry廣告網路來源，那麼你就要額外註冊以下的渲染器：
    ```java
    FacebookAdRenderer facebookAdRenderer = new FacebookAdRenderer(viewBinder);
    GooglePlayServicesAdRenderer googlePlayServicesAdRenderer = new GooglePlayServicesAdRenderer(viewBinder);
    FlurryViewBinder flurryViewBinder = new FlurryViewBinder.Builder(viewBinder)
            .videoViewId(R.id.native_main_video)
            .build();
    FlurryNativeAdRenderer flurryNativeAdRenderer = new FlurryNativeAdRenderer(flurryViewBinder);

    mAdZodiacSingleNative.registerAdRenderer(facebookAdRenderer);
    mAdZodiacSingleNative.registerAdRenderer(googlePlayServicesAdRenderer);
    mAdZodiacSingleNative.registerAdRenderer(flurryNativeAdRenderer);
    ```

5. 設定調回方式來通知原始訊息流Adapter資料已經發生變化

    需要實作`AdZodiacNativeAdLoadedListener`介面所提供的兩個回調方法來追蹤廣告被下載與被刪除狀態，在此兩個方法裡面需要通知原始訊息流的Adapter資料集已經發生改變。

    ```java
    mStreamAdPlacer.setAdLoadedListener(this);

    // implements AdZodiacNativeAdLoadedListener
    @Override
    public void onAdLoaded(int position) {
        mViewPager.invalidate();
        mPagerAdapter.notifyDataSetChanged();
    }

    // implements AdZodiacNativeAdLoadedListener
    @Override
    public void onAdRemoved(int position) {
        mViewPager.invalidate();
        mPagerAdapter.notifyDataSetChanged();
    }
    ```

6. 在你原始的Adapter裡面取得廣告

    `AdZodiacStreamAdPlacer`提供一個方法`isAd(int position)`檢查此位置是否為廣告所佔領，你可以用此方法來判斷需要從`AdZodiacStreamAdPlacer`取得廣告或者從自己的訊息流裡面取得訊息。

    ```java
    @Override
    public Fragment getItem(final int i) {
        mStreamAdPlacer.placeAdsInRange(i - 5, i + 5);
        if (mStreamAdPlacer.isAd(i)) {
            return AdFragment.newInstance(i);
        }
        return ContentFragment.newInstance(mStreamAdPlacer.getOriginalPosition(i));
    }
    ```

    而在AdFragment裡要取得廣告的圖層只需要使用方法`getAdView(int position, View convertView, ViewGroup parent)`，此方法所包含的參數描述如下：

    * `int position`：廣告所在的位置，可以用上面的`isAd(int position)`檢查此位置是否為廣告所佔領。
    * `View convertView`：若有的話，可以被重新利用的舊圖層，如同每次的`Adapter#getView()`。注意，你必須要檢查此圖層是否為non-null且為適當可被重新利用的類別（可以用`AdZodiacStreamAdPlacer#getAdViewType()`檢查，若為0代表為原始訊息流，其餘數值代表你所註冊的不同廣告渲染器，如步驟4的順序註冊渲染器的話，數值為[facebookAdRenderer, 1], [googlePlayServicesAdRenderer, 2], [flurryNativeAdRenderer, 3], [marketplace, 4]，適當地重新利用舊圖層可讓你的應用程式省下可觀的記憶體，惟可重新利用的圖層需要`getAdViewType()`的數值一樣才可），若此參數為null，則會重新創造圖層。
    * `ViewGroup parent`：此圖層會被鑲嵌上去的父類別。


    ```java
    @Override
    public View onCreateView(final LayoutInflater inflater, final ViewGroup container,
                                final Bundle savedInstanceState) {
        if (mAdPlacer != null) {
            int position = getArguments().getInt(ARG_AD_POSITION);
            mAdPlacer.placeAdsInRange(position - 5, position + 5);
            return mAdPlacer.getAdView(position, null, container);
        }

        return null;
    }
    ```

7. 記得在`Activity`裡的`onDestroy()`或`Fragment`裡的`onDestroyView()`呼叫`AdZodiacStreamAdPlacer`物件的`destroy()`方法。

範例程式：

```java
public class NativeViewPagerFragment extends Fragment implements AdZodiacNativeAdLoadedListener{

    private ViewPager mViewPager;
    private CustomPagerAdapter mPagerAdapter;
    private AdZodiacStreamAdPlacer mStreamAdPlacer;

    @Nullable
    @Override
    public View onCreateView(LayoutInflater inflater, @Nullable ViewGroup container, @Nullable Bundle savedInstanceState) {
        super.onCreateView(inflater, container, savedInstanceState);
        final View view = inflater.inflate(R.layout.sample_view_pager_fragment, container, false);
        AdZodiacSample adZodiacSample = AdZodiacSample.fromBundle(getArguments());

        final String adUnitId = adZodiacSample.getAdUnitId();
        final DetailFragmentViewHolder views = DetailFragmentViewHolder.fromView(view);
        views.mAdUnitIdView.setText(adUnitId);
        views.mDescription.setText(adZodiacSample.getDescription());

        views.mLoadAdButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                KeywordParameters parameters = new KeywordParameters.Builder()
                        .setRankingMethod((KeywordParameters.RankMethods) views.mRankingMethodSpinner.getSelectedItem())
                        .setAge((KeywordParameters.Age) views.mAgeSpinner.getSelectedItem())
                        .setAppCategory((KeywordParameters.AppCategories) views.mCategorySpinner.getSelectedItem())
                        .setTime((KeywordParameters.Time) views.mTimeSpinner.getSelectedItem())
                        .setGender((KeywordParameters.Gender) views.mGenderSpinner.getSelectedItem())
                        .build();
                if(mStreamAdPlacer != null){
                    mStreamAdPlacer.loadAds(adUnitId, parameters);
                }
            }
        });

        mViewPager = (ViewPager) view.findViewById(R.id.gallery_pager);
        mStreamAdPlacer = new AdZodiacStreamAdPlacer(getActivity());

        ViewBinder viewBinder = new ViewBinder.Builder(R.layout.native_ad_list_item)
                .titleId(R.id.native_title)
                .textId(R.id.native_text)
                .mainImageId(R.id.native_main_image)
                .iconImageId(R.id.native_icon_image)
                .callToActionId(R.id.native_cta)
                .starRatingId(R.id.native_star)
                .privacyInformationIconImageId(R.id.native_privacy_information_icon_image)
                .build();

        AdZodiacStaticNativeAdRenderer renderer = new AdZodiacStaticNativeAdRenderer(viewBinder);

        /* Optional */
        FacebookAdRenderer facebookAdRenderer = new FacebookAdRenderer(viewBinder);
        GooglePlayServicesAdRenderer googlePlayServicesAdRenderer = new GooglePlayServicesAdRenderer(viewBinder);
        FlurryViewBinder flurryViewBinder = new FlurryViewBinder.Builder(viewBinder)
                .videoViewId(R.id.native_main_video)
                .build();
        FlurryNativeAdRenderer flurryNativeAdRenderer = new FlurryNativeAdRenderer(flurryViewBinder);

        mStreamAdPlacer.registerAdRenderer(facebookAdRenderer);
        mStreamAdPlacer.registerAdRenderer(googlePlayServicesAdRenderer);
        mStreamAdPlacer.registerAdRenderer(flurryNativeAdRenderer);
        /* Optional */

        mStreamAdPlacer.registerAdRenderer(renderer);
        mStreamAdPlacer.setAdLoadedListener(this);

        mPagerAdapter = new CustomPagerAdapter(getChildFragmentManager(), mStreamAdPlacer);
        mViewPager.setAdapter(mPagerAdapter);
        mStreamAdPlacer.loadAds(adUnitId);

        return view;
    }

    @Override
    public void onDestroyView() {
        mStreamAdPlacer.destroy();
        super.onDestroyView();
    }

    @Override
    public void onAdLoaded(int position) {
        mViewPager.invalidate();
        mPagerAdapter.notifyDataSetChanged();
    }

    @Override
    public void onAdRemoved(int position) {
        mViewPager.invalidate();
        mPagerAdapter.notifyDataSetChanged();
    }

    private static class CustomPagerAdapter extends FragmentStatePagerAdapter {
        private static final int ITEM_COUNT = 30;
        private AdZodiacStreamAdPlacer mStreamAdPlacer;

        public CustomPagerAdapter(final FragmentManager fragmentManager,
                                  AdZodiacStreamAdPlacer streamAdPlacer) {
            super(fragmentManager);
            this.mStreamAdPlacer = streamAdPlacer;
            mStreamAdPlacer.setItemCount(ITEM_COUNT);
        }

        @Override
        public int getItemPosition(final Object object) {
            // This forces all items to be recreated when invalidate() is called on the ViewPager.
            return POSITION_NONE;
        }

        @Override
        public Fragment getItem(final int i) {
            mStreamAdPlacer.placeAdsInRange(i - 5, i + 5);
            if (mStreamAdPlacer.isAd(i)) {
                return AdFragment.newInstance(i);
            }
            return ContentFragment.newInstance(mStreamAdPlacer.getOriginalPosition(i));
        }

        @Override
        public int getCount() {
            return mStreamAdPlacer.getAdjustedCount(ITEM_COUNT);
        }

        @Override
        public CharSequence getPageTitle(final int position) {
            if (mStreamAdPlacer.isAd(position)) {
                return "Advertisement";
            }
            return "Content Item " + mStreamAdPlacer.getOriginalPosition(position);
        }

    }

    public static class ContentFragment extends Fragment {
        /**
         * The fragment argument representing the section number for this
         * fragment.
         */
        private static final String ARG_SECTION_NUMBER = "section_number";

        public static ContentFragment newInstance(int sectionNumber) {
            ContentFragment fragment = new ContentFragment();
            Bundle args = new Bundle();
            args.putInt(ARG_SECTION_NUMBER, sectionNumber);
            fragment.setArguments(args);
            return fragment;
        }

        @Override
        public View onCreateView(final LayoutInflater inflater, final ViewGroup container,
                                 final Bundle savedInstanceState) {
            // Inflate the view.
            View rootView = inflater.inflate(R.layout.native_view_pager_item, container, false);
            int contentNumber = getArguments().getInt(ARG_SECTION_NUMBER);
            TextView textView = (TextView) rootView.findViewById(R.id.native_gallery_content_text);
            textView.setText("Content Item " + contentNumber);
            return rootView;
        }
    }

    public static class AdFragment extends Fragment {
        private static final String ARG_AD_POSITION = "ad_position";
        private AdZodiacStreamAdPlacer mAdPlacer;

        public static AdFragment newInstance(int adPosition) {
            AdFragment fragment = new AdFragment();
            Bundle bundle = new Bundle();
            bundle.putInt(ARG_AD_POSITION, adPosition);
            fragment.setArguments(bundle);
            return fragment;
        }

        @Override
        public void onAttach(final Activity activity) {
            mAdPlacer = ((NativeViewPagerFragment) getParentFragment()).getAdPlacer();
            super.onAttach(activity);
        }

        @Override
        public View onCreateView(final LayoutInflater inflater, final ViewGroup container,
                                 final Bundle savedInstanceState) {
            if (mAdPlacer != null) {
                int position = getArguments().getInt(ARG_AD_POSITION);
                mAdPlacer.placeAdsInRange(position - 5, position + 5);
                return mAdPlacer.getAdView(position, null, container);
            }

            return null;
        }
    }

    public AdZodiacStreamAdPlacer getAdPlacer(){
        return mStreamAdPlacer;
    }
}
```