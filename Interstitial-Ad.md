# AdZodiac過場全螢幕廣告應用程式介面
我們提供兩種方向種類（width * height）全螢幕廣告，你可以選擇適合的種類在你的應用程式。全螢幕廣告提供全螢幕內容並且通常展現在應用程式的轉場畫面（例如：完成一個任務或者場景、等待新的圖層展現）。為了下載全螢幕廣告，你必須創造一個`AdZodiacInterstitial`實例並且經由回調方法控制與展示廣告。

1. 直立式 （9 * 16）
2. 橫式 （16 * 9）

加入全螢幕廣告於你的應用程式只需要下面幾個步驟：

1. 使用API下載全螢幕廣告 
2. 設定回調方法來處理事件

### 預先準備
在你下載AdZodiac全螢幕廣告之前，你需要先依照[快速入門](./快速入門)內的流程完成創立AdZodiac帳號與**廣告單位識別碼**，並且整合AdZodiac Android API到你的專案。

### 下載過場全螢幕廣告於你的應用程式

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

2. 下載過場全螢幕廣告於你的應用程式

    現在，你必須要創造一個`AdZodiacInterstitial`實例來下載與展示全螢幕廣告。
    為了確保良好的使用者體驗，你需要當`Activity`或`Fragment`被創造的時候預先下載全螢幕廣告內容，並且在良好的時機展示這些已經準備好的廣告內容。
    這些控制的流程可以很簡單地透過`InterstitialAdListener`介面所提供的回調方法實作。
    展示廣告只需要以下幾個簡單的步驟。

    1. 在`Activity`裡的`onCreate()`或`Fragment`裡的`onCreateView()`，使用`Context`以及相對應的**廣告單位識別碼**來創造`AdZodiacInterstitial`物件。

        ```java
        private AdZodiacInterstitial mAdZodiacInterstitial;
        mAdZodiacInterstitial = new AdZodiacInterstitial(getActivity(), adUnitId);
        ```

    2. 為了得到全螢幕廣告生命週期的資訊，你需要實作`InterstitialAdListener`介面並且註冊它。

        ```java
        mAdZodiacInterstitial.setInterstitialAdListener(this);
        ```

    3. 在你的`onCreate()`方法裡，你需要呼叫`load()`來開始快取過場全螢幕廣告。因為這可能需要幾秒鐘的時間來下載廣告內容，因此我們建議你可以在`Activty`或`Fragment`被創造的時候就先快取內容，並且之後再呼叫`show()`來展示它。實務上，你需要提供足夠的時間讓他預載廣告內容。

    4. 當廣告內容預備時，回調方法`InterstitialAdListener#onInterstitialLoaded()`將會被呼叫。接著需要使用`AdZodiacInterstitial.isReady()`來確認廣告內容並且用`AdZodiacInterstitial.show()`來展示全螢幕廣告。

    5. 除此之外，也有許多其他的方法可以用來追蹤使用者與廣告內容之間的互動。舉例來說，當使用者關掉全螢幕廣告時，你可以從`InterstitialAdListener#onInterstitialDismissed()`重新啟動你的應用程式。

    6. 記得在`Activity`裡的`onDestroy()`或`Fragment`裡的`onDestroyView()`呼叫`AdZodiacInterstitial`物件的`destroy()`方法。
    
    範例程式：
    ```java
    public class InterstitialSampleFragment extends Fragment implements AdZodiacInterstitial.InterstitialAdListener{

        private AdZodiacInterstitial mAdZodiacInterstitial;
        private Button mShowButton;

        @Nullable
        @Override
        public View onCreateView(LayoutInflater inflater, @Nullable ViewGroup container, @Nullable Bundle savedInstanceState) {
            super.onCreateView(inflater, container, savedInstanceState);
            final View view = inflater.inflate(R.layout.sample_interstitial_fragment, container, false);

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
                    mAdZodiacInterstitial.setKeywords(parameters);
                    mAdZodiacInterstitial.load();
                }
            });
            mShowButton = (Button) view.findViewById(R.id.interstitial_show_button);
            mShowButton.setEnabled(false);
            mShowButton.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    if(mAdZodiacInterstitial.isReady()) {
                        mAdZodiacInterstitial.show();
                    } else {
                        Toast.makeText(getContext(), "Interstitial Ad is not ready.", Toast.LENGTH_SHORT).show();
                    }
                }
            });

            mAdZodiacInterstitial = new AdZodiacInterstitial(getActivity(), adUnitId);
            mAdZodiacInterstitial.setInterstitialAdListener(this);

            return view;
        }

        @Override
        public void onDestroyView() {
            super.onDestroyView();

            if(mAdZodiacInterstitial != null){
                mAdZodiacInterstitial.destroy();
                mAdZodiacInterstitial = null;
            }
        }

        @Override
        public void onInterstitialLoaded(AdZodiacInterstitial adZodiacInterstitial) {
            // The interstitial ad content has been loaded.
            // Then, you should check if it is ready or not.
            // You can also add your policy to decide how to show ad content.
            mShowButton.setEnabled(true);
            Toast.makeText(getContext(), "Interstitial Ad Loaded.", Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onInterstitialFailed(AdZodiacInterstitial adZodiacInterstitial, AdZodiacError error) {
            // The interstitial ad content has failed to load.
            // Check AdZodiacError for additional information.
            // It is a good place for you to reload ad content if it is a temporary failure.
            Toast.makeText(getContext(), "Interstitial Ad Failed. " + error.toString(), Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onInterstitialShown(AdZodiacInterstitial adZodiacInterstitial) {
            // The interstitial ad content has been shown. Pause / save state accordingly.
            Toast.makeText(getContext(), "Interstitial Ad Shown.", Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onInterstitialClicked(AdZodiacInterstitial adZodiacInterstitial) {
            // The interstitial ad content has been clicked.
            Toast.makeText(getContext(), "Interstitial Ad Clicked.", Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onInterstitialDismissed(AdZodiacInterstitial adZodiacInterstitial) {
            // The interstitial ad content has being dismissed. Resume / load state accordingly.
            // You can try to load more ad content for further displaying.
            Toast.makeText(getContext(), "Interstitial Ad Dismissed.", Toast.LENGTH_SHORT).show();
        }
    }
    ```