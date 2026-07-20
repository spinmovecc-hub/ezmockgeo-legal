# Privacy Policy / 隱私權政策

**Effective date / 生效日期:** July 20, 2026 / 2026 年 7 月 20 日

---

## English

### 1. Introduction
This Privacy Policy describes how **EzMockGeo** ("the App", "we", "us") handles information when you use our Android application. We are committed to collecting as little data as possible and being transparent about what we do collect. By using the App, you agree to the practices described below.

### 2. Information We Collect

**Device location (real GPS).** The App reads your device's real location *only on your device* to center the map on your current position. Your real GPS location is **not transmitted, stored, or shared** by us.

**Mock location coordinates.** The coordinates you choose to simulate are applied **locally on your device** to provide a mock location to other apps. Your saved routes, recent points, and preferences are stored **only on your device** and are removed when you uninstall the App.

**Address search.** When you search for an address, the lookup is performed by your device's **built-in Android geocoder** (a Google Play Services system feature). We do not receive your search text.

**Premium route planning and place suggestions.** When you use premium features that require map data — real-road route planning, path shapes, elevation, or place-name autocomplete — the coordinates or place text you provide are sent through **our backend proxy** to the **Google Maps Platform**, and the result is returned to you. We use this only to fulfil your request and to count usage against your plan's quota; we do not build a profile from it.

**Data processed by our backend (Supabase).** To operate subscriptions, quotas, anti-abuse protection, and expiry notifications, our backend processes the following pseudonymous data:

- **An anonymous device account ID** automatically created for your device (used to authorise requests to our backend).
- **A pseudonymous device identifier** — a one-way **SHA-256 hash** derived from your Android device ID. It is used to enforce free-tier quotas and prevent abuse. We cannot reverse it to identify your device.
- **A push notification token** (Firebase Cloud Messaging), so we can notify your device when a subscription expires (see Section 5).
- **Your Google Play purchase token and subscription status**, used to verify and maintain your entitlement. Payment details are handled entirely by Google; we never see them.
- **A Google Play Integrity attestation**, used to confirm the request comes from a genuine, untampered app and device (anti-abuse).
- **Usage counts** for metered map features, to enforce daily quotas.

**Optional Google account linking.** If you choose **Google Account Linking** after a successful Google Play subscription, Google and Supabase provide us with your **email address, display name, Google profile identifiers, profile-picture URL, and basic profile metadata** for authentication. Supabase Auth retains the authentication identity and its provider metadata until the account is deleted. After the Play subscription is successfully linked, our separate member table stores only your Supabase user ID, email address, and display name. We use this information to manage your member account and let the same linked subscription unlock the plugin version and other devices. We do not sell this information or use it for advertising. Merely choosing a Google account for Google Drive backup is a separate feature and does not create an EzMockGeo member account.

**Problem reports.** If you submit a report through the in-App "Feedback" form, we receive the **message you write** plus **diagnostic information** shown to you before sending (app version, device model, Android version, language, subscription status, and install source). **The form does not collect any contact information (email or phone).** Because we have no way to reply, reports are used only to diagnose and improve the App.

### 3. Third-Party Services

The App uses the following third-party services, which may process data governed by their own privacy policies:

- **Google Maps Platform** — real-road routing, elevation, and place autocomplete for premium features — https://policies.google.com/privacy
- **Google AdMob** — advertising (banner, interstitial, app-open). AdMob may collect advertising ID, approximate location (IP-based), device information, and ad-interaction events — https://policies.google.com/technologies/ads
- **Google Play Billing** — subscription payments, handled entirely by Google; we never see your payment details — https://policies.google.com/privacy
- **Google Play Integrity API** — verifies the app/device is genuine to prevent abuse — https://policies.google.com/privacy
- **Firebase Cloud Messaging** — delivers subscription-expiry push notifications — https://firebase.google.com/support/privacy
- **Supabase** — our authentication, backend hosting, and database provider (processes the backend and optional account-linking data listed in Section 2) — https://supabase.com/privacy
- **User Messaging Platform (UMP)** — consent management for advertising

### 4. Advertising
The App displays ads via Google AdMob in the free tier. AdMob may use your advertising ID and IP-based approximate location to serve personalized ads. You can opt out of personalized advertising in your device's settings: **Settings → Google → Ads → Reset / Delete advertising ID**.

### 5. Push Notifications
The App registers a Firebase Cloud Messaging token so we can promptly notify your device — and stop an active mock-location session — when your subscription ends. The token is stored against your anonymous device account ID and is not used for marketing.

### 6. Subscriptions
A paid subscription (**EzMockGeo Premium**) removes ads and unlocks premium features such as real-road route planning, path shapes, additional route waypoints, the administrative-district coordinate library, and data backup / restore. Subscriptions are processed by Google Play Billing. Subscription management, cancellation, and refunds are handled through your Google Play account.

Google account linking is optional. Linking does not change who bills or manages your subscription; it only associates the current Play subscription entitlement with your EzMockGeo member account so the plugin version and other devices can verify it.

### 7. Children's Privacy
The App is not directed to children under 13. We do not knowingly collect personal information from children under 13.

### 8. Data Retention
We keep the pseudonymous data in Section 2 only for as long as needed to operate subscriptions, quotas, anti-abuse protection, and expiry notifications. Quota counters reset on their period. If you link a Google account, we keep the member record (Supabase user ID, email address, and display name) until you delete the member account or request deletion. Google Play purchase-token and subscription-state records may remain in pseudonymous form while the subscription is active and afterward where reasonably needed for payment disputes, accounting, fraud prevention, and compliance with applicable law; they are no longer linked to your deleted Google identity. A completed deletion handoff record, containing only pseudonymous IDs and a one-way secret hash, may be retained briefly for safe retry and routine cleanup. Locally stored data (saved routes, recent searches, preferences) stays only on your device and is removed when you uninstall the App or clear its data.

### 9. Your Rights
You may:
- Revoke location permission at any time via Android Settings
- Reset your advertising ID via Android Settings
- Cancel your subscription via Google Play
- Uninstall the App to remove all locally stored data
- Delete a linked member account in the App under **Google Account Linking → Delete Google member account**
- Request deletion outside the App by following the steps at **https://spinmovecc-hub.github.io/ezmockgeo-legal/delete-account.html**

Deleting the EzMockGeo member account removes the Google profile information held by us and revokes plugin access. It does **not** cancel your Google Play subscription. Subscription cancellation remains available through Google Play.

### 10. Changes
We may update this Privacy Policy from time to time. Material changes will be announced through the App or this URL, and the effective date above will be updated. Your continued use of the App after changes means you accept the updated Policy.

### 11. Contact
For questions about this Privacy Policy, contact: **spinmove.cc+ezmockgeo@gmail.com**

---

## 繁體中文

### 1. 簡介
本隱私權政策說明 **EzMockGeo**(以下稱「本應用程式」、「我們」)在您使用本 Android 應用程式時如何處理您的資訊。我們致力於盡量少收集資料,並對所收集的內容保持透明。使用本應用程式即代表您同意以下做法。

### 2. 我們收集的資訊

**裝置位置(真實 GPS)。** 本應用程式**僅在您的裝置本機**讀取裝置真實位置,用以將地圖置中於目前位置。您的真實 GPS 位置我們**不會傳輸、儲存或分享**。

**模擬位置座標。** 您所選擇要模擬的座標**僅在裝置本機套用**,用以對其他應用程式提供模擬位置。您儲存的路線、最近點位與偏好設定**僅儲存於您的裝置**,並於您解除安裝本應用程式時一併移除。

**地址搜尋。** 當您搜尋地址時,查詢由您裝置的**內建 Android 地理編碼器**(Google Play 服務的系統功能)處理,我們**不會收到您的搜尋文字**。

**訂閱版路徑規劃與地點建議。** 當您使用需要地圖資料的訂閱功能——真實道路路徑規劃、路徑形狀、海拔或地點名稱自動完成——您提供的座標或地點文字會經由**我們的後端代理**傳送至 **Google Maps Platform**,並將結果回傳給您。我們僅用於完成您的請求並計入您方案的用量配額,不會據此建立任何個人剖析檔。

**由我方後端(Supabase)處理的資料。** 為了運作訂閱、配額、防濫用機制與到期通知,我方後端會處理以下假名化資料:

- **一組匿名的裝置帳號 ID**,為您的裝置自動建立(用於授權向我方後端發出的請求)。
- **一組假名化的裝置識別碼**——由您的 Android 裝置 ID 經**單向 SHA-256 雜湊**而來,用於落實免費方案配額與防止濫用。我們無法反推此值來辨識您的裝置。
- **一組推播通知 token**(Firebase Cloud Messaging),使我們能在訂閱到期時通知您的裝置(見第 5 節)。
- **您的 Google Play 購買憑證與訂閱狀態**,用於驗證並維護您的權益。付款細節完全由 Google 處理,我們絕不會看到。
- **一組 Google Play Integrity 驗證**,用以確認請求來自真實、未經竄改的應用程式與裝置(防濫用)。
- **計量地圖功能的用量計數**,用以落實每日配額。

**選用的 Google 帳號綁定。** 當您在成功訂閱 Google Play 後選擇「Google 帳號綁定」,Google 與 Supabase 會提供您的**電子郵件地址、顯示名稱、Google 個人資料識別資訊、個人頭像網址與基本個人資料中繼資料**,用於驗證身分。Supabase Auth 會保留驗證身分及其 provider 中繼資料,直到帳戶被刪除。Play 訂閱成功綁定後,我方另外建立的會員資料表僅儲存 Supabase user ID、電子郵件地址與顯示名稱。這些資料用於管理會員帳戶,並讓同一筆已綁定訂閱可在 plugin 版本與其他裝置驗證權益。我們不會出售這些資訊,也不會將其用於廣告。僅因 Google Drive 備份而選擇 Google 帳號屬於另一項功能,不會建立 EzMockGeo 會員帳戶。

**問題回報。** 若您透過 App 內「問題回報」表單送出回報,我們會收到您**填寫的訊息**,以及送出前已在畫面上明示的**診斷資訊**(App 版本、裝置型號、Android 版本、語言、訂閱狀態與安裝來源)。**此表單不收集任何聯絡方式(電子郵件或電話)。** 由於我們無從回覆,回報僅用於診斷與改善本應用程式。

### 3. 第三方服務

本應用程式使用以下第三方服務,其資料處理行為受各自隱私權政策規範:

- **Google Maps Platform** — 訂閱功能的真實道路路徑規劃、海拔與地點自動完成 — https://policies.google.com/privacy
- **Google AdMob** — 廣告(橫幅、插頁式、開屏)。AdMob 可能蒐集廣告 ID、約略位置(基於 IP)、裝置資訊與廣告互動事件 — https://policies.google.com/technologies/ads
- **Google Play Billing** — 訂閱付款,完全由 Google 處理;我們不會看到您的付款細節 — https://policies.google.com/privacy
- **Google Play Integrity API** — 驗證應用程式/裝置為真實,以防止濫用 — https://policies.google.com/privacy
- **Firebase Cloud Messaging** — 傳送訂閱到期推播通知 — https://firebase.google.com/support/privacy
- **Supabase** — 我方身分驗證、後端代管與資料庫服務供應商(處理第 2 節所列後端資料與選用帳號綁定資料) — https://supabase.com/privacy
- **User Messaging Platform (UMP)** — 廣告同意管理

### 4. 廣告
本應用程式於免費版顯示 Google AdMob 廣告。AdMob 可能使用您的廣告 ID 與基於 IP 的約略位置以投放個人化廣告。您可以在裝置設定中關閉個人化廣告:**設定 → Google → 廣告 → 重設 / 刪除廣告 ID**。

### 5. 推播通知
本應用程式會註冊一組 Firebase Cloud Messaging token,以便在您的訂閱結束時即時通知您的裝置,並停止進行中的模擬定位工作。此 token 對應您的匿名裝置帳號 ID 儲存,不用於行銷。

### 6. 訂閱
付費訂閱(**EzMockGeo Premium**)可移除廣告,並解鎖訂閱功能,例如真實道路路徑規劃、路徑形狀、額外路線中繼點、行政區座標庫,以及資料備份 / 還原。訂閱由 Google Play Billing 處理。訂閱管理、取消與退款皆透過您的 Google Play 帳號辦理。

Google 帳號綁定為選用功能。綁定不會改變訂閱的計費或管理單位,僅將當期 Play 訂閱權益連結至 EzMockGeo 會員帳戶,讓 plugin 版本與其他裝置可以驗證權益。

### 7. 兒童隱私
本應用程式並非針對 13 歲以下兒童設計。我們不會主動蒐集 13 歲以下兒童的個人資訊。

### 8. 資料保留
我們僅在運作訂閱、配額、防濫用機制與到期通知所需的期間內,保留第 2 節所述之假名化資料。配額計數會於其週期重設。若您綁定 Google 帳號,會員紀錄(Supabase user ID、電子郵件地址與顯示名稱)會保留至您刪除會員帳戶或提出刪除要求為止。Google Play purchase token 與訂閱狀態紀錄可能在訂閱有效期間保留,並於其後基於付款爭議、會計、防詐與適用法律要求所需的期間繼續以假名化形式保留;會員刪除後不再連結至已刪除的 Google 身分。已完成的刪除交接紀錄僅含假名化 ID 與單向 secret 雜湊,可能短暫保留供安全重試與例行清理。本機儲存的資料(儲存的路線、最近搜尋、偏好設定)僅存於您的裝置,並於您解除安裝或清除 App 資料時移除。

### 9. 您的權利
您可以:
- 隨時透過 Android 設定撤回位置權限
- 透過 Android 設定重設廣告 ID
- 透過 Google Play 取消訂閱
- 解除安裝本應用程式以移除所有本機儲存的資料
- 在 App 內前往**Google 帳號綁定 → 刪除 Google 會員帳戶**,刪除已綁定會員帳戶
- 依照 **https://spinmovecc-hub.github.io/ezmockgeo-legal/delete-account.html** 的步驟,在 App 外提出刪除要求

刪除 EzMockGeo 會員帳戶會移除我方持有的 Google 基本個人資料,並撤銷 plugin 權益。這**不會取消**您的 Google Play 訂閱;訂閱取消仍須透過 Google Play 辦理。

### 10. 變更
我們可能不時更新本隱私權政策。重大變更將透過本應用程式或本網址公告,並更新上方生效日期。您在變更後繼續使用本應用程式即代表您接受更新後的政策。

### 11. 聯絡方式
如對本隱私權政策有任何疑問,請聯絡:**spinmove.cc+ezmockgeo@gmail.com**
