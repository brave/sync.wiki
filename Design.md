# Sync design

## Overview

- Data to sync: bookmarks, history, tabs, cookies?, site settings. User chooses collections to sync.
- Data encrypted client-side with a single keypair, generated on first run of Sync in a browser client.
- Server verifies Ed25519 signature over the request in order to authenticate clients.
- Clients periodically send writes to our web service.
- Web service async writes to S3.
- Clients get reads directly from S3.
- To add new devices, copy the private encryption key seed to the new device.
- Clients resolve conflicts.

## Architecture

### Client library

- JS
- To be shared among browser-laptop/Electron, iOS, Android apps.
- Runs in an extension background page and webviews respectively.
- Methods to:
  - Initialize with an existing private key
  - Generate encryption key pair
  - Export private key to human friendly key
  - Import human key to legit key
  - Write records (accept a record, encrypt with library, format payload, send to server), buffered up to Fastly URL limit (4095 bytes) ~ 20 records
  - Read records (query S3, decrypt records), by polling and calling browser callback
  - (?) Resolve conflicts
  - (?) Delete collections
  - (?) Specify email for recovery

### Web: CDN gateway

- Fastly
- Log client writes to S3
- Writes limited to 4095 bytes (Fastly URL limit), ~20 records
- Bulk writes (e.g. first run sync) go direct to web app.

### Web: Write log processor

- Triggered by S3 writes
- AWS Lambda JS script
- Verify request signatures
- Unbatch
- Write to S3 keys
- Delete collections

### Web app

- JS, Node
- Heroku
- Receive big writes (first run sync) and write S3 logs for the Write log processor
- (?) Email recovery

## Protocol

### Crypto

The first client generates a 32 byte random seed. This is expanded with HKDF (SHA-512 HMAC) into:

1. Ed25519 signing keypair
2. NaCl secretbox authenticated encryption secret key

The client then sends to the sync server:

1. The Ed25519 public key (32 bytes). The hex encoding of this is the userUUID which uniquely identifies each "persona".

The server sends back to the client:

3. A number deviceID which is 1 for the first client registered for a "persona", 2 for the second client, etc.

The deviceID is stored by the client and used to generate secretbox nonces.

Each sync request is end-to-end encrypted using secretbox by the client. Each request is signed using Ed25519, which AWS verifies for client authentication using the userUUID / public key.

To add a new device, the user has to copy the 32-byte initial random seed to the new device via a QR code or similar. The new device uses the seed to reconstruct all the necessary keys. Then it sends a signed request to the sync server to get a new deviceID.

### Records

All records contain:

{
  uuid: uuid
  lastModifiedTime: number, timestamp in ms
}

#### Bookmark

{
	location: string,
	title: string,
	customTitle: string, // User provided title for bookmark; overrides title
	favicon: string, // URL of the favicon (?) Do we need this
	lastAccessedTime: number, // datetime.getTime(), null if folder
	creationTime: number, //creation time of bookmark
	isFolder: boolean,
	folderId: number,
	parentFolderId: number
}

#### HistorySite

{
  location: string,
  title: string,
  customTitle: string, // User provided title for bookmark; overrides title
  lastAccessedTime: number, // datetime.getTime(), null if folder
  creationTime: number, //creation time of bookmark
  (?) icon: string // URL of the favicon
}

#### Frame

(?) Is syncing frames for open tabs enough to sync tabs?

{
	location: "https://duckduckgo.com/?q=json+browser&t=brave&ia=web",
	title: string,
  pinnedLocation: string,
  history: array, // navigation history
	(?) icon": string, // favicon URL
	(?) partitionNumber": number,
	(?) key": number,
	(?) provisionalLocation: "https://duckduckgo.com/?q=json+browser&t=brave&ia=web"
}

#### Site setting

{
  hostPattern: hostPattern,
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

#### Cookie

{?}

### S3 key format

Note keys are limited to 1024 UTF-8 characters. We aren't storing any object content, so data will be fetched with LIST only.

Each key represents a change, i.e. "Added a record", "Modified a record", "Deleted a record".

The collection of a user's keys comprises their Sync journal. New devices will read the entire journal and reconstruct the current Sync state.

`/{ userUuid }/{ categoryId }/{ timestamp }/{ part }/{ encrypt(compress({ objectUuid, updateAction, deviceId, objectData={key1: value1, ..} })) }`

- userUuid: 32 byte ID (client public key)
- categoryId: 1 byte, maps to collection types e.g. bookmarks
- timestamp: 4 byte
- part: 1 byte
- delimiters: /'s - 5 bytes
- encryption overhead: ~20 bytes
- remaining: 961 bytes

### API

todo

### Log format

