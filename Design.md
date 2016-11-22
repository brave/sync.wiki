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
  - Write records (accept a record, encrypt/sign payload, format payload, send to server), buffered up to Fastly URL limit (4095 bytes) ~ 20 records
  - Read records (query S3, decrypt records), by polling and calling browser callback
  - (?) Resolve conflicts
  - (?) Delete collections
  - (?) Specify email for recovery

### Web: CDN gateway

- Fastly
- Log client writes to S3
- Writes limited to 4095 bytes (Fastly URL limit), ~20 records
- Bulk writes (e.g. first run sync) go direct to web app.

### Web: S3 raw write log processor

- Triggered by S3 writes
- AWS Lambda JS script or queues (pending testing)
- Verify request signatures
- Write to S3 keys

### Web app

- JS, Node
- Heroku
- Receive big writes and create S3 raw write logs for the S3 raw write log processor
- Register device and user
- Delete sync data collection (e.g. all bookmarks)
- Delete user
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

### Raw logs

- Writes come from clients and are written as "raw logs".
- A "raw log" record is a server timestamp + http request (method, url, body).
- A web service async reads raw logs, and commits writes to per-collection write journals.

```js
{
  "t": // number, server's UNIX timestamp in msecs when request started
  "url": // string, full URL, base64 URL-safe encoded
  "method": // string, HTTP method
  "body": // string, HTTP request body
  "responseCode": // number, HTTP response code sent to the client (for diagnostics)
}
```

#### Fastly log config (Service > Logging > S3 endpoint > Log format)

Fastly Log format version 2.
```js
{"t":"%{time.start.msec}V","url":"%{digest.base64url(req.url)}V","method":"%{req.request}V","body":null,"responseCode":%>s}
```


#### S3 log file (via Fastly)

- Filename: `2016-11-19T09:13:00.000-Nrpod4xPsAFyP0sAAAAA.log`
- Filename time string quantizes to the log batch interval. Min interval is 1 second.
- Files contain one or more records. Each record is an HTTP request.
- No request bodies!
- Example: ```<134>2016-11-19T09:13:07Z cache-sea1923 brave-sync-raw-staging[204817]: {"t":"1479546780938","url":"Lzc5OWMxN2NhYzVmYzUxZWZlNDJiNDUxZTY1YzNlNzlhNzE2MTQxNzFhOTIyNDM3ZWI2NjgwYzY3MTI4YWM3MjBmMTBhZjdhMzI3ZDUzNjYyM2Q5ZWZmODdkODBhMDcyM2YxMTAzZDc0Yzk0OGY3ZjhiNTEwNmE4NTk4MWEyMjBjLzAvdGVzdDNcPUxVTFo2OVwmbGlrZVw9dHVydGxlczk5JTIwTE9MPUhBWCIiOmRlZWVzdTM=","method":"GET","body":null,"responseCode":200}```

#### S3 log file (via Web app)

- Only difference vs Fastly is the `"body"` is set to the request body.


### Collection write journals

- Each key contains one or more writes (create, update, delete) of records (e.g. bookmark, historySite, siteSetting).
- We're not storing any object content; the keys contain all the data.
- Note S3 keys are limited to 1024 UTF-8 characters, so large objects are split into multiple parts.
- Clients will fetch writes directly with S3 LIST /{userId}/{collection}/?start-after={timestamp}
- Clients will construct Sync state by replaying all journal writes, and keeping locally a timestamp of the last write.

`/{ userId == user pubkey }/{ collection }/{ timestamp }/({ CRC32(full payload) }/{ part })/{ encrypt(compress([ one or more writes ])) }`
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
