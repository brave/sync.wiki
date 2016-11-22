# Sync design

## Overview

- Data to sync: bookmarks, history, site settings. User chooses collections to sync.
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
  - Generate Ed25519 keypair and secretbox key from a random seed
  - Export random seed to QR code
  - Import QR code to random seed
  - Request temporary AWS credentials to access a user's S3 sync data
  - Write records (accept a record, encrypt/sign payload, format, write to S3), buffered
  - Read records (query S3, decrypt records) (by polling) and call browser callback
  - (?) Resolve conflicts
  - (?) Delete collections
  - (?) Specify email for recovery


### Web app

- JS, Node
- Heroku
- Create temporary AWS credentials to access user's S3 prefix
- Register device and user
- (? / TODO) Recover via email


## Crypto

The first client generates a 32 byte random seed. This is expanded with HKDF (SHA-512 HMAC) into:

1. Ed25519 signing keypair
2. NaCl secretbox authenticated encryption secret key

The client then sends to the sync server:

1. The Ed25519 public key (32 bytes). The hex encoding of this is the userUUID which uniquely identifies each "persona".

The server sends back to the client:

3. A number deviceID which is 1 for the first client registered for a "persona", 2 for the second client, etc.

The deviceID is stored by the client and used to generate secretbox nonces.

Each sync request is end-to-end encrypted using secretbox by the client. Each request is signed using Ed25519, which the web service verifies for client authentication using the userUUID / public key.

To add a new device, the user has to copy the 32-byte initial random seed to the new device via a QR code or similar. The new device uses the seed to reconstruct all the necessary keys. Then it sends a signed request to the sync server to get a new deviceID.


## Sync data

All sync records now contain a new `id` attribute, set by clients on create.
It's sent with each write and can't be changed.

```
{
  id: uuid // UUID object ID
}
```

### Bookmark

```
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
```

### HistorySite

```
{
  location: string,
  title: string,
  customTitle: string, // User provided title for bookmark; overrides title
  lastAccessedTime: number, // datetime.getTime(), null if folder
  creationTime: number, //creation time of bookmark
  (?) icon: string // URL of the favicon
}
```

### SiteSetting

```
{
  hostPattern: hostPattern,
  zoomLevel: number,
  shieldsUp: boolean,
  adControl: string, // (showBraveAds | blockAds | allowAdsAndTracking)
  cookieControl: string, // (block3rdPartyCookie | allowAllCookies)
  safeBrowsing: boolean,
  noScript: (number|boolean), // true = block scripts, false = allow, 0 = allow once, 1 = allow until restart
  httpsEverywhere: boolean,
  fingerprintingProtection: boolean,
  ledgerPayments: boolean, // False if site should not be paid by the ledger. Defaults to true.
  ledgerPaymentsShown: boolean, // False if site should not be paid by the ledger and should not be shown in the UI. Defaults to true.
}
```


## S3

- We're not storing any object content; keys contain all the data.
- Generally clients will request a temporary AWS secret which authorizes them to GET, PUT and LIST S3 data directly.
- Stored data is serialized with protocol buffers.

### Users

- A user's Sync data is stored in S3 with prefix `/{userId}/`.
- `userId` == user's pubkey matching the client generated private key.
- Users register themselves implicitly by registering their first device (See below).
- Users can delete their Sync account.

### Devices

- Users register devices through the server to ensure deviceIDs are never reused.
- The server finds the next available device ID by S3 Listing prefix `/{userId}/devices/`, then S3 Puts `/{userId}/devices/active/1/{ name: "nickname" }` and returns the deviceID to the client. S3 is only eventually consistent, so the server should cache per-user device IDs.
- To delete devices, the user sends a request to the server which updates the device key from `/{userId}/devices/active/1/{ name: "nickname" }` to `/{userId}/devices/inactive/1/{ name: "nickname" }`.

### Collections

- Browser record collections are stored at `/{userId}/{collection}/` where collection is one of: bookmark, historySite, siteSetting.
- A collection is a write journal with writes (create, update, delete) of records.
- Note the record data is stored in S3 keys which are limited to 1024 UTF-8 characters; so large objects are split into multiple parts.
- Clients will fetch writes directly with S3 LIST `/{userId}/{collection}/?start-after={timestamp}`
- Clients will construct Sync state by replaying all journal writes.
- They'll keep a client-side timestamp of how far they are synced up to, and get updates periodically (15 min?).
- In case of conflict, clients will preserve the last performed action based on records's S3 LastModified dates.

#### Format

`/{ userId == user pubkey }/{ collection }/{ client timestamp }/({ CRC32(full payload) }/{ part })/{ encrypt(serialize([ one or more writes ])) }`
write: `{ action, deviceId, objectId, objectData={key1: value1, ...} }`

- userId: 32 byte, client public key, base64 (hex?) encoded.
- categoryId: 1 byte, maps to collection types e.g. bookmarks
- timestamp: 4 byte
- part: 1 byte
- delimiters: /'s - 5 bytes
- encryption overhead: ~20 bytes
- remaining: 961 bytes
- requests > 961 bytes are split into multiple parts, and `{ CRC32(full payload) }/{ part }/` is added to each part.


## API

- Requests and responses serialized with protocol buffers.
- All requests are signed with the user's private key, and the result is specified as `signedData` in the request query or body.
- Each request should include `signedData`; if the endpoint takes no params (e.g. GET /{userId}/devices) the client should include a signed empty request.


### POST /{userId}/devices/
Register a new device. **Also registers a user** if the userId does not yet exist.

#### Request:
```js
{
  name: string // (Optional) Nickname for device. When missing, server sets name from the client's user agent.
}
```

#### Response:
```js
// 201
{
  deviceId: number,
  name: string
}
```


### GET /{userId}/devices/
List devices. Doesn't show devices with `deleted: true`.

#### Response:
```js
// 200
[
  {
    deviceId: number // 1 byte (max 256 devices)
    name: string // Nickname for device
  },
  // ...
]
```

### DELETE /{userId}/devices/{deviceId}
Delete a device. It sets `deleted: true` and keeps the record, however users won't be able to send writes with that device ID and it won't show up in the device list (GET /devices).


### POST /{userId}/credentials

Returns AWS credential valid for 1 -- 36 hours allowing:

- S3 GetObject, PutObject: /brave-sync/{userId}/bookmarks/*
- S3 GetObject, PutObject: /brave-sync/{userId}/historySite/*
- S3 GetObject, PutObject: /brave-sync/{userId}/siteSettings/*
- S3 GetObject: /brave-sync/{userId}/devices/*

### Response:
```js
// 201
  {
    awsAccessKeyId: string,
    awsSecretAccessKey: string,
    expiresAt: number
  }
```


### POST /{userId}/{collection name}/
Add write(s) to a collection. Might include creates, updates, or deletes.

- Data can be sent in the query string or request body.
- **Requests containing a query string with no body are handled by Fastly**. This is fast but limited to URL size of 4095 bytes (Fastly).
- If body is present, request goes to the web app.
- If both query and request body are present, request goes to the web app. It processes both query and body.
- Collections: `bookmarks`, `historySites`, `siteSettings`

#### Request:
```js
{
  encryptedData: [ // The entire array is encrypted.
    {
      action: string, // "create", "update", "delete"
      deviceId: number, // device doing the write
      objectId: string, // object uuid
      objectData: { // new object attributes, e.g.
        // title: string // e.g. "Cool bookmark"
        // folderObjectId: string
      }
    },
    // ...
  ]
}
```


### DELETE /{userId}/{collection name}
Delete all records in a collection. No undo.

- Collections: `bookmarks`, `historySites`, `siteSettings`


### DELETE /{userId}
Delete a user's Sync account. No undo.
