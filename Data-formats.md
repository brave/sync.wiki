# [Sync](https://github.com/brave/sync)

NB: **Always** verify that the information recorded below reflects the latest commit to the relevant file!

Latest version of
[api.proto SyncRecord](https://github.com/brave/sync/blob/staging/lib/api.proto#L34),
as of 2019-05-14.

Note that there are platform-specific limitations:

- [Android](#android): `Bookmark.hideInToolbar` and `Bookmark.metaInfo` are ignored
- [iOS](#ios): only `Bookmark` and `Device` are synchronized
- [Laptop](#laptop): none known


```proto
message MetaInfo {
  optional string key = 1;
  optional string value = 2;
}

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
    string favicon = 6;
  }
  message Bookmark {
    Site site = 1;
    bool isFolder = 2;
    bytes parentFolderObjectId = 3;
    bytes previousObjectId = 4; // unused
    bytes nextObjectId = 5; // unused
    repeated string fields = 6;
    bool hideInToolbar = 7;
    string order = 8;
    repeated MetaInfo metaInfo= 9;
  }
  message SiteSetting {
    string hostPattern = 1;
    float zoomLevel = 2;
    bool shieldsUp = 3;
    enum AdControl {
      SHOW_BRAVE_ADS = 0;
      BLOCK_ADS = 1;
      ALLOW_ADS_AND_TRACKING = 2;
    }
    enum CookieControl {
      BLOCK_THIRD_PARTY_COOKIE = 0;
      ALLOW_ALL_COOKIES = 1;
      BLOCK_ALL_COOKIES = 2;
    }
    AdControl adControl = 4;
    CookieControl cookieControl = 5;
    bool safeBrowsing = 6;
    bool noScript = 7;
    bool httpsEverywhere = 8;
    bool fingerprintingProtection = 9;
    bool ledgerPayments = 10;
    bool ledgerPaymentsShown = 11;
    repeated string fields = 12;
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

# [Laptop](https://github.com/brave/brave-browser)

Latest version of
[state.md](https://github.com/brave/browser-laptop/blob/master/docs/state.md),
as of 2017-01-03.

```js
sites: [{
  location: string,
  title: string, // <title> of a page. This should not be used for folders.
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
}
```

# [Android](https://github.com/brave/browser-android-tabs)

- Latest version of
[bookmark_node.h](https://github.com/brave/browser-android-tabs/blob/master/components/bookmarks/browser/bookmark_node.h#L154),
as of 2018-10-18.

```
  // The unique identifier for this node.
  int64_t id_;

  // The URL of this node. BookmarkModel maintains maps off this URL, so changes
  // to the URL must be done through the BookmarkModel.
  GURL url_;

  // The type of this node. See enum above.
  Type type_;

  // Date of when this node was created.
  base::Time date_added_;

  // Date of the last modification. Only used for folders.
  base::Time date_folder_modified_;

  // The favicon of this node.
  gfx::Image favicon_;

  // The type of favicon currently loaded.
  favicon_base::IconType favicon_type_;

  // The URL of the node's favicon.
  GURL icon_url_;

  // The loading state of the favicon.
  FaviconState favicon_state_;

  // If not base::CancelableTaskTracker::kBadTaskId, it indicates
  // we're loading the
  // favicon and the task is tracked by CancelabelTaskTracker.
  base::CancelableTaskTracker::TaskId favicon_load_task_id_;

  // A map that stores arbitrary meta information about the node.
  std::unique_ptr<MetaInfoMap> meta_info_map_;

  // The sync transaction version. Defaults to kInvalidSyncTransactionVersion.
  int64_t sync_transaction_version_;
```

# [iOS](https://github.com/brave/brave-ios)

Latest version of
[SyncRecord.swift](https://github.com/brave/brave-ios/blob/master/Data/sync/SyncRecord.swift)
as of 2019-03-05:

```swift
/* Bookmark */
var objectId: [Int]?
var deviceId: [Int]?
var action: Int?
var objectData: SyncObjectDataType?
var isFavorite: Bool = false
var isFolder: Bool? = false
var parentFolderObjectId: [Int]?
var syncOrder: String?
var customTitle: String?
var title: String?
var favicon: String?
var location: String?
var creationTime: Int?
var lastAccessedTime: Int?

/* Device */
var objectId: [Int]?
var deviceId: [Int]?
var action: Int?
var objectData: SyncObjectDataType?
var name: String?
```
