---
title: ACT (Access Control Trie)
id: act
slug: /act
sidebar_label: ACT
description: Documents the Access Control Trie feature for encrypting uploads so only nodes with listed public keys can retrieve content.
---

ACT, or Access Control Trie, is a decentralized permission system built into the Swarm network that allows you to restrict access to uploaded content.

When you upload data to Swarm using ACT, only the original uploader and users with public keys listed in an associated grantee list are able to retrieve and decrypt that data. The grantee list is published separately and cryptographically referenced during upload and download operations.

ACT is ideal for use cases such as the serialized release of content like a podcast or newsletter, where the publisher wishes to limit access to subscribers only.

:::warning
Once a file is uploaded with ACT, any node whose public key is on the ACT grantees list referenced during the upload ***will have permanent access to that file*** as long as the file reference and history reference returned from the upload have been shared with them. 

Updating the grantees list to remove a public key ***will not revoke access*** to the content retroactively.

Likewise, re-uploading the content using the new grantees list will also ***not retroactively revoke access*** to the content.
:::

## Requirements
The use of ACT requires the following:

* A Bee light node running with synced postage batch data. (Running at `http://localhost:1633` by default)
* A valid postage batch ID. [Buy one](./buying-storage.md#purchasing-storage) if needed.
* Public keys of the nodes you want to grant access to.
* The **public key of the publishing node**. This can be obtained using the [`bee.connectivity.getNodeAddresses()` method](./status.md#3-get-node-addresses).

From Bee 2.8.4, the references that ACT returns are 81 bytes (162 hex digits) long: the encrypted reference, a random nonce and a version byte. `bee-js` represents them with the `ActReference` class. See [ACT References](#act-references) below, and [Migrating from v13 to v14](./migrating-to-v14.md#act-references-are-81-bytes) if you are upgrading from an earlier version.

## Create Grantees List

First we create a grantees list with the public keys of anyone we want to grant access to.

#### Example Script:

The example script below performs the following key operations:

1. Initializes a Bee client.
2. Defines a list of grantee public keys.
3. Specifies a valid postage batch ID.
4. Calls `bee.grantee.create()` to create a new grantee list.
5. Logs the resulting `ref` and `historyref`.

```js
import { Bee, PublicKey, BatchId } from '@ethersphere/bee-js';

// Initialize Bee instance
const bee = new Bee('http://localhost:1633');

// Grantee's public key (replace with the actual key(s) of the node(s) you wish to grant access to)
const grantees = [
  new PublicKey('027d0c4759f689ea3dd3eb79222870671c492cb99f3fade275bcbf0ea39cd0ef6e'),
];

// Your postage batch ID (replace with your own valid postage batch ID)
const postageBatchId = new BatchId('0258a225fe8da54cc6537eb8b12fcf6706c7873dbe19b9381d31729aa0405398');

async function createGranteeList() {
  try {
    // Create the grantee list using `bee.grantee.create()` method
    const response = await bee.grantee.create(postageBatchId, grantees);

    // Log the response (ref and history ref)
    console.log('Grantee List Created Successfully:');
    console.log('Reference:', response.ref.toHex());
    console.log('History Reference:', response.historyref.toHex());
  } catch (error) {
    console.error('Error creating grantee list:', error);
  }
}

// Call the function to create the grantee list
createGranteeList();
```

Example output:

```bash
Grantee List Created Successfully:
Reference: 12ac0228f9c33002c4cc8ce27c9fbb66cac652f5715a584a17ecd67bc146e7cc6ce4ed13ed88746329664b4e006d63a77aa0fb33eda4f6cd05d1b29bae698e68a3b04ee7733938d14a3947428641d10110
History Reference: 18d6f58a1d3c8253a5fc47023d49e9011236ead43724e595e898e1b422b77b19
```

The first reference, the 81 byte (162 hex digit) `Grantee List Reference` (`ref`), is an `ActReference`. It is used on its own for reviewing the list contents and updating the list.

The second reference, the 32 byte (64 hex digit) `History Reference` (`historyref`), is a plain `Reference`. It is used for uploading with ACT and is also used along with the first `ref` for creating a new updated grantee list based on the original list referred to by the `ref`.

## Update Grantees List

:::info
Although we refer to this operation as an "update", due to Swarm's immutable nature, the original list is not modified by this operation. Rather, a new list is created with the specified grantee keys added to or removed from the original list. This operation ***DOES NOT*** retroactively add or remove access to content uploaded with the original ACT list.
:::

To update a grantees list, call the `bee.grantee.patch()` method with the following arguments:

* A valid postage batch ID
* The original list’s `ref` and `historyref`
* An object specifying public keys to `add` or `revoke`

```js
bee.grantee.patch(postageBatchId, ref, historyref, {
  add: [grantee1, grantee2],
  revoke: [],
});
```

Calling this method returns the new list’s updated `ref` and `historyref`, which you should use for future updates or access. 

#### Example Script:

The example script below performs the following key steps:

1. Initializes the Bee client and defines two public keys to add as grantees.
2. Provides the existing grantee list’s `ref` and `historyref`, and a valid postage batch ID.
3. Calls `bee.grantee.patch()` to add the new keys to the list.
4. Logs the updated grantee list’s `ref` and `historyref`.

```js
import { Bee, PublicKey, BatchId, Reference, ActReference } from '@ethersphere/bee-js';

// Initialize Bee instance
const bee = new Bee('http://localhost:1633'); 

// Grantee's public key(s) to be added (replace with the actual key)
const grantee1 = new PublicKey('027d0c4759f689ea3dd3eb79222870671c492cb99f3fade275bcbf0ea39cd0ef6e');
const grantee2 = new PublicKey('03636056d1e08f100c5acaf14d10070102de9444c97b2e8215305ab3e97254ede6');

// Grantee list reference and history reference returned from initial list creation
const granteeListRef = new ActReference('12ac0228f9c33002c4cc8ce27c9fbb66cac652f5715a584a17ecd67bc146e7cc6ce4ed13ed88746329664b4e006d63a77aa0fb33eda4f6cd05d1b29bae698e68a3b04ee7733938d14a3947428641d10110')
const granteeHistoryRef = new Reference('18d6f58a1d3c8253a5fc47023d49e9011236ead43724e595e898e1b422b77b19')

// Your postage batch ID (replace with a valid one)
const postageBatchId = new BatchId('0258a225fe8da54cc6537eb8b12fcf6706c7873dbe19b9381d31729aa0405398');

// Function to update the grantee list by adding the new public key
async function updateGranteeList() {
  try {
    // Call bee.grantee.patch() to add the new public keys
    const response = await bee.grantee.patch(postageBatchId, granteeListRef, granteeHistoryRef, {
            add: [grantee1, grantee2], // Add the new grantee
            revoke: [],
    });

    // Log the updated grantee list references
    console.log('Grantee List Updated Successfully:');
    console.log('Updated Reference:', response.ref.toHex());
    console.log('Updated History Reference:', response.historyref.toHex());
  } catch (error) {
    console.error('Error updating grantee list:', error.message);
    if (error.response) {
      // If there's an error, log the full response for more details
      console.error('Response Status:', error.response.status);
      console.error('Response Body:', JSON.stringify(error.response.body, null, 2));
    }
  }
}

// Call the function to update the grantee list
updateGranteeList();
```

Example output:

```bash
Grantee List Updated Successfully:
Updated Reference: bf6720c8437e9d644f24e30c8572ea6fed2e94d821adef061696966ec336a61a322f128c6cc748c501499594dd1531c8a674f5d258683e8df3c266f7c66f9aa4d97480a8dad126d0b8f79247c77f36b910
Updated History Reference: d904f0790acb7edfda6a078176d64ec026b40298bfdbceb82956533e31489fcd
```

## Get Grantees List

In order to view the members of our grantees list we need to use the 81 byte `ref` returned when we create or update a list. We will view both our original list and the updated list based on the original list using the respective `ref` from each list:

:::info
The grantee list is encrypted, and only the owner can view the grantee list, make sure to use the owner node when using the `bee.grantee.get()` method.
:::

#### Example Script:

The example script below performs the following operations:

1. Initializes a Bee client.
2. Defines the 81 byte `ref` of two existing grantee lists, copied from the results of our previous example scripts.
3. Calls `bee.grantee.get()` for each `ref` to retrieve the corresponding grantee list.
4. Logs the status, status text, and list of grantee public keys in compressed hex format.


```js
import { Bee, ActReference } from '@ethersphere/bee-js';

// Initialize Bee instance 
const bee = new Bee('http://localhost:1633');


// Grantee list references (the reference returned from the `bee.grantee.create()` function)
const granteeListRef_01 = new ActReference('12ac0228f9c33002c4cc8ce27c9fbb66cac652f5715a584a17ecd67bc146e7cc6ce4ed13ed88746329664b4e006d63a77aa0fb33eda4f6cd05d1b29bae698e68a3b04ee7733938d14a3947428641d10110');
const granteeListRef_02 = new ActReference('bf6720c8437e9d644f24e30c8572ea6fed2e94d821adef061696966ec336a61a322f128c6cc748c501499594dd1531c8a674f5d258683e8df3c266f7c66f9aa4d97480a8dad126d0b8f79247c77f36b910');

// Function to get the grantee list
async function getGranteeList(granteeListRef) {
  try {
    // Call bee.grantee.get() with the reference
    const result = await bee.grantee.get(granteeListRef);

    // Log the full response
    console.log('Grantee List Retrieved:');
    console.log('Status:', result.status);
    console.log('Status Text:', result.statusText);

    // Log the grantee lists as arrays of their hex string representations 
    console.log('Grantees:', result.grantees.map(grantee => grantee.toCompressedHex()));

  } catch (error) {
    console.error('Error retrieving grantee list:', error);
  }
}

// Call the function to fetch the grantee list
getGranteeList(granteeListRef_01);
getGranteeList(granteeListRef_02);
```

Example output:

```bash
Grantee List Retrieved:
Status: 200
Status Text: OK
Grantees: [
  '027d0c4759f689ea3dd3eb79222870671c492cb99f3fade275bcbf0ea39cd0ef6e'
]
Grantee List Retrieved:
Status: 200
Status Text: OK
Grantees: [
  '027d0c4759f689ea3dd3eb79222870671c492cb99f3fade275bcbf0ea39cd0ef6e',
  '03636056d1e08f100c5acaf14d10070102de9444c97b2e8215305ab3e97254ede6'
]
```

The first list of grantees contains the public key we gave access to when we created the list, while the second contains that key plus the one we added when we created the second list. 

## Upload With ACT

We can upload our content with either of the two lists we created, depending on which set of users we wish to give access to. In the example below, we use both lists.

#### Example Script:

The example script below performs the following operations:

1. Initializes a Bee client.
2. Defines a postage batch ID and two ACT grantee list 32 byte `historyref` hashes returned from the operations in the previous examples.
3. Defines a string to upload as a sample file.
4. Calls `bee.file.upload()` twice with ACT enabled, specifying a `historyRef` each time to enforce access control.
5. Logs the resulting Swarm reference and history reference after each upload.

With `act: true`, `result.reference` is an `ActReference`, and `result.historyAddress` holds the history reference to share with grantees.

:::note
ACT applies to data and file uploads. Bee ignores ACT on `/chunks` and `/soc`, so the `act` and `actHistoryAddress` options are deprecated on `bee.chunk.upload`, SOC writers and `bee.messaging.gsocSend`, and will be removed.
:::

```js
import { Bee, BatchId, Reference } from '@ethersphere/bee-js';

// Initialize Bee instance
const bee = new Bee('http://localhost:1633');

// Your postage batch ID (replace with a valid one)
const postageBatchId = new BatchId('0258a225fe8da54cc6537eb8b12fcf6706c7873dbe19b9381d31729aa0405398');

// Grantee list reference (the reference returned from the `bee.grantee.create()` function)
const historyRef_01 = new Reference('18d6f58a1d3c8253a5fc47023d49e9011236ead43724e595e898e1b422b77b19');
const historyRef_02 = new Reference('d904f0790acb7edfda6a078176d64ec026b40298bfdbceb82956533e31489fcd');

// Sample data to upload
const fileData = 'This is a sample string that will be uploaded securely using ACT.';


async function uploadWithACT(historyRef) {
  try {
    // Upload the string with ACT enabled
    const result = await bee.file.upload(postageBatchId, fileData, 'samplefile.txt', {
        act: true, // Enable ACT for the uploaded data
        actHistoryAddress: historyRef, // Provide the grantee list reference for ACT
      contentType: 'text/plain',
    });

    console.log('File uploaded successfully with ACT:');
    console.log('Reference:', result.reference.toHex());
    console.log('History reference:', result.historyAddress.getOrThrow().toHex());
    console.log('Encryption forced:', result.encryptionForced);
  } catch (error) {
    console.error('Error uploading file with ACT:', error);
  }
}

// Call the function to upload the file with each `historyref`
uploadWithACT(historyRef_01);
uploadWithACT(historyRef_02);
```

Example output:

```bash
File uploaded successfully with ACT:
Reference: 660e4edb1b0c2f0b555965576089bdce0cafb9ddb96b00c123cfb0a58e977a08f907a0c33212d719bc56ccbd0267548297179eeb753acad03ca8ab5289ff04ba22f1ed12f75ead3c137e948804258f2910
History reference: 18d6f58a1d3c8253a5fc47023d49e9011236ead43724e595e898e1b422b77b19
Encryption forced: true
File uploaded successfully with ACT:
Reference: 59bf7d695249ad051c37a2ab989b25c0c05b4aad73d394c58f0bd4f8b8f41806c8955a519f2a8cf1339dc5c8548b98abf4f6f98b6cc9b2395550a3db8f91b958ce877c37bc21a8ca7898da8fc9ad025610
History reference: d904f0790acb7edfda6a078176d64ec026b40298bfdbceb82956533e31489fcd
Encryption forced: true
```

The two references differ even though the content is the same, because Bee seals every ACT reference with a new random nonce. For the same reason, do not use ACT references to detect duplicate uploads. The reference along with the `historyref` and the uploader's public key are required in order to access the content uploaded with ACT.

Bee encrypts every ACT upload, so `encryptionForced` is `true` whenever you did not set `encrypt: true` yourself.

You can choose which `historyref` to share depending on which set of public keys you wish to authorize to download the content.

## Download With ACT

In order to download using ACT, we must pass in the public key from the grantee list creator along with the file reference and history reference returned from the file upload operation:

#### Example Script:

The example script below performs the following operations:

1. Initializes a Bee client.
2. Defines a publisher public key and associated file reference + history references for ACT-protected content using the references returned from the upload operation.
3. Calls `bee.file.download()` with ACT options (`actPublisher` and `actHistoryAddress`) to access protected data.
4. Logs the decoded file content.


```js
import { Bee, ActReference, Reference, PublicKey } from '@ethersphere/bee-js'

// Initialize Bee instance
const bee = new Bee('http://localhost:1633')


// Publisher public key used during upload
const publisherPublicKey = new PublicKey('0295562f9c1013d1db29f7aaa0c997c4bb3f1fc053bd0ed49a3d98584490cc8f96');

// File reference and history reference returned from upload operation
const fileRef_01 = new ActReference('660e4edb1b0c2f0b555965576089bdce0cafb9ddb96b00c123cfb0a58e977a08f907a0c33212d719bc56ccbd0267548297179eeb753acad03ca8ab5289ff04ba22f1ed12f75ead3c137e948804258f2910');
const historyRef_01 = new Reference('18d6f58a1d3c8253a5fc47023d49e9011236ead43724e595e898e1b422b77b19');


// Function to download ACT-protected content
async function downloadWithACT(fileRef, historyRef, publisherPubKey) {
  try {
    const result = await bee.file.download(fileRef, '', {
        actPublisher: publisherPubKey,
        actHistoryAddress: historyRef
    })

    console.log('Content:', result.data.toUtf8())
  } catch (error) {
    console.error(`Error downloading from reference ${fileRef}:`, error)
  }
}

downloadWithACT(
  fileRef_01,
  historyRef_01,
  publisherPublicKey
)
```

Example terminal output:

```bash
Content: This is a sample string that will be uploaded securely using ACT.
```

In the example above, we used the history reference from the file uploaded using the grantees list with only one public key included (`027d0c4759f689ea3dd3eb79222870671c492cb99f3fade275bcbf0ea39cd0ef6e`), so only the node with that public key can retrieve and decrypt it.

If any other node attempts to download this content then a 404 error will be returned.

Without an `actTimestamp` option, the download uses the latest version of the grantee history.

## ACT References

`ActReference` comes from `@ethersphere/core-sdk` and is re-exported by `bee-js`. It extends `Bytes`, not `Reference`: it has no `toCid` method, and it cannot be used where Swarm expects a plain 32 or 64 byte reference, such as a manifest fork or a feed update. It also accepts the legacy 32 and 64 byte ACT references that Bee versions before 2.8.4 return.

The upload methods choose the reference type from the `act` option:

| Options | Result type |
| ------- | ----------- |
| `act: true` | `UploadResult<ActReference>` |
| no `act`, or `act: false` | `UploadResult<Reference>` |
| `act` as a `boolean` variable | `UploadResult<Reference \| ActReference>` |

When `act` is only known at runtime, narrow the reference with `instanceof`:

```ts
import { ActReference } from '@ethersphere/bee-js'

const { reference, historyAddress } = await bee.file.upload(batchId, data, 'notes.txt', { act: shareWithGrantees })

if (reference instanceof ActReference) {
  console.log('Share with grantees:', reference.toHex(), historyAddress.getOrThrow().toHex())
} else {
  console.log('Public reference:', reference.toHex())
}
```

A feed update cannot point to ACT content. Uploading a feed update with `act: true` throws `Feed updates cannot be uploaded with ACT`.

A manifest you build with `MantarayNode` can be saved under ACT. `saveRecursively` with `act: true` uploads the root node with ACT and returns an `ActReference` with its `historyAddress`. The nodes below the root are uploaded encrypted, because an 81 byte reference does not fit in a manifest node. They can only be found through the root, so reading any file of the manifest still requires ACT access to the root. Pass the history address of a grantee list as `actHistoryAddress` to share the manifest with its grantees.

```ts
const node = new MantarayNode()
node.addFork('index.html', indexReference, { 'Content-Type': 'text/html', Filename: 'index.html' })

const { reference, historyAddress } = await node.saveRecursively(bee, batchId, {
  act: true,
  actHistoryAddress: granteeList.historyref,
})

// A grantee, on their own node
const file = await bee.file.download(reference, 'index.html', {
  actPublisher: publisherPublicKey,
  actHistoryAddress: historyAddress.getOrThrow(),
})
```

`MantarayNode.unmarshal` with the same ACT options, followed by `loadRecursively`, reads the whole manifest back. To protect a directory from disk, uploading it with `bee.collection.uploadFromDirectory` and `act: true` is simpler and also returns a single `ActReference`.

A feed manifest can be created with ACT: `bee.feed.createManifest` with `act: true` returns an `ActReference` together with the `historyAddress` that readers need. See [Using Feed Manifests for Fixed References](./soc-and-feeds.md#using-feed-manifests-for-fixed-references).