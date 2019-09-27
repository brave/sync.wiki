**NB: this wiki is currently undergoing a thorough review. please check back often to see when this notice disappears!**

## Terminology

- *Browser object*: Browser-specific representation of an object (differs between platforms).

- *Sync object*: Platform-independent representation of an object
(cf., [Data formats](https://github.com/brave/sync/wiki/formats)),
encoded as JSON.

- *SyncRecord*: An action (create, update, or delete) and an associated sync object.

- *objectId*: The primary key for an object, encoded as a UUID, shared across platforms.
Prior to uploading a created object, the client library assigns the objectId.

# Processing

## Initial Sychronization

1. The user creates (or joins) a "Sync Group", which causes the browser to generate (or import) a symmetric key seed.

    The browser *may* allow the user to choose collections to sync. (As of this writing, all collections are sync'd.)

2. The browser uploads new SyncRecords, with the client library assigning each an objectId.

3. The Browser retrieves all existing SyncRecords.

## Retrieving SyncRecords

1. The browser periodically requests any SyncRecords created since a given timestamp.

    The timestamp, if present, indicates the most recent SyncRecord received by the client.

    Optionally, the browser may also specify the maximum number of records to return.
    (On mobile platforms, no more than 300 records are retrieved at a time.)

2. If no records are returned, processing completes; otherwise:

3. The browser identifies and preserves the most recent timestamp in the record set.

4. The browser presents the record set to the synchronization library, along with the browser object store.

5. The synchronization library harmonizes the SyncRecords based on the browser object store.
resolves any conflicts, e.g.,

    - converting an update record for a non-existent browser object to a creation record;
    - combining multiple update records to a single update record for a browser object; or,
    - removal of deletion records for a non-existent browser object.

6. The browser than applies the resulting SyncRecords to its browser object store.

7. The browser repeats this procedure using the timestamp value identified in Step 3.

## Updating SyncRecords

...


Note that the Android client retries updates if it does not receive a timely response.
The other clients do not.

## Conflict Resolution

This might happen:

1. Device 1 changes a bookmark.
2. Device 2 gets new SyncRecords then asks Sync lib for resolution.
3. Device 2 changes the same bookmark, before resolution finishes. This generates an Update SyncRecord.
4. Resolution finishes and overwrites the bookmark, resulting in a bad state.
5. Device 2 gets new records, including its own bookmark Update SyncRecord from step 3.
6. Device 2 applies the bookmark Update and state is good again.

Therefore, browser clients should attempt to apply all SyncRecords, even their own deviceId SyncRecords.

We can optimize this by skipping Sync lib IPC resolution when subsequent batches of SyncRecords have the browser's own deviceId.
