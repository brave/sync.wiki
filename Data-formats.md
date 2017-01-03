Brave browser clients ([browser-laptop](https://github.com/brave/browser-laptop), [android](https://github.com/brave/browser-android-tabs) and [iOS](https://github.com/brave/browser-ios)) implement browsing data in slightly different ways. This page aims to document them to make it easier to understand.

Please note this page's last updated date because formats may have changed since then.

## [sync](https://github.com/brave/sync)

- Latest version: [api.proto SyncRecord](https://github.com/brave/sync/blob/staging/lib/api.proto#L29)
- This version: 2017-01-03

```proto
message SyncRecord {
  enum Action {
    CREATE = 0;
    UPDATE = 1;
    DELETE = 2;
  }
  message Site {
    string location = 1;
    string title = 2;
    string customTitle = 3;
    uint64 lastAccessedTime = 4;
    uint64 creationTime = 5;
  }
  message Bookmark {
    Site site = 1;
    bool isFolder = 2;
    uint32 folderId = 3;
    uint32 parentFolderId = 4;
  }
  message SiteSetting {
    string hostPattern = 1;
    int32 zoomLevel = 2;
    bool shieldsUp = 3;
    enum AdControl {
      SHOW_BRAVE_ADS = 0;
      BLOCK_ADS = 1;
      ALLOW_ADS_AND_TRACKING = 2;
    }
    enum CookieControl {
      BLOCK_THIRD_PARTY_COOKIE = 0;
      ALLOW_ALL_COOKIES = 1;
    }
    AdControl adControl = 4;
    CookieControl cookieControl = 5;
    bool safeBrowsing = 6;
    bool noScript = 7;
    bool httpsEverywhere = 8;
    bool fingerprintingProtection = 9;
    bool ledgerPayments = 10;
    bool ledgerPaymentsShown = 11;
  }
  message Device {
    string name = 1;
  }
  Action action = 1;
  bytes deviceId = 2;
  bytes objectId = 3;
  oneof objectData {
    Bookmark bookmark = 4;
    Site historySite = 5;
    SiteSetting siteSetting = 6;
    Device device = 7;
  }
}
```

## [browser-laptop](https://github.com/brave/browser-laptop)

- Latest version: https://github.com/brave/browser-laptop/blob/master/docs/state.md
- This version: 2017-01-03

```json
sites: [{
  location: string,
  title: string,
  customTitle: string, // User provided title for bookmark; overrides title
  tags: [string], // empty, 'bookmark', 'bookmark-folder', 'pinned', or 'reader'
  favicon: string, // URL of the favicon
  themeColor: string, // css compatible color string
  lastAccessedTime: number, // datetime.getTime()
  creationTime: number, //creation time of bookmark
  partitionNumber: number, // Optionally specifies a specific session
  folderId: number, // Set for bookmark folders only
  parentFolderId: number // Set for bookmarks and bookmark folders only
}],
siteSettings: {
  [hostPattern]: {
    zoomLevel: number,
    mediaPermission: boolean,
    geolocationPermission: boolean,
    notificationsPermission: boolean,
    midiSysexPermission: boolean,
    pointerLockPermission: boolean,
    fullscreenPermission: boolean,
    openExternalPermission: boolean,
    protocolRegistrationPermission: boolean,
    savePasswords: boolean, // Only false or undefined/null
    shieldsUp: boolean,
    adControl: string, // (showBraveAds | blockAds | allowAdsAndTracking)
    cookieControl: string, // (block3rdPartyCookie | allowAllCookies)
    safeBrowsing: boolean,
    noScript: (number|boolean), // true = block scripts, false = allow, 0 = allow once, 1 = allow until restart
    httpsEverywhere: boolean,
    fingerprintingProtection: boolean,
    flash: (number|boolean), // approval expiration time if allowed, false if never allow
    widevine: (number|boolean), // false = block widevine, 0 = allow once, 1 = allow always
    ledgerPayments: boolean, // False if site should not be paid by the ledger. Defaults to true.
    ledgerPaymentsShown: boolean, // False if site should not be paid by the ledger and should not be shown in the UI. Defaults to true.
    runInsecureContent: boolean // Allow active mixed content
  }
},
```
