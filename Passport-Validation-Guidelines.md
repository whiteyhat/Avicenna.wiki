## Validate source authenticity 

### Open Time Stamps
![OTS verifcication](https://user-images.githubusercontent.com/31220861/58961519-99bc7b80-87a9-11e9-8535-1d631464fedb.png)

###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/58961519-99bc7b80-87a9-11e9-8535-1d631464fedb.png)

1. Download the `.ots` file and the original data (`.pdf` file) from the Avicenna's passport.
2. Go to [https://opentimestamps.org/](https://opentimestamps.org/) and paste first the `.ots` file and then the `.pdf` file.
3. Click on verify

### Blockstream Satellite
![satellite verification](https://user-images.githubusercontent.com/31220861/58958347-fff1d000-87a2-11e9-9745-107e05b0904f.png)
1. Go to Validate Passport from the Avicenna menu bar.
2. Paste the `IPFS HASH`, `SATELLITE UUID` and `AUTH TOKEN`.
3. Click on verify.
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/58958347-fff1d000-87a2-11e9-9745-107e05b0904f.png)

1. The content hash from the Avicenna passport must be the same as the hash inside the data of the decoded smart contract input identified by the transaction hash (represented above with a green arrow).

2. The transaction hash must match the transaction hash in the passport (represented above with a purple arrow). 

3. The transaction date and time from the passport must match with a maximum difference of 1-5 seconds with the transaction (represented above with a brown arrow).

###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/57959801-66e73c00-78fd-11e9-8b68-4feac3d46c2a.png)


## verify signature authenticity 
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/59166331-d0d3b980-8b28-11e9-8429-c68623b1351c.png)
![Untitled Diagram (1)](https://user-images.githubusercontent.com/31220861/59166331-d0d3b980-8b28-11e9-8429-c68623b1351c.png)

1. Go to [https://avicenna.casa/validate](https://avicenna.casa/validate).
2. Copy & Paste the `LIGHTNING PEER ID`, `SIGNATURE` and `MESSAGE` from the Avicenna's passport.
3. Verify the diagnosis authenticity.

## Validate medical record authenticity
![data integrity](https://user-images.githubusercontent.com/31220861/58957740-89a09e00-87a1-11e9-857e-a756f7955ee9.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/58957740-89a09e00-87a1-11e9-857e-a756f7955ee9.png)
1. Assert that the link from the passport points to `https://ipfs.io/ipfs/` + `<content_hash>`, as displayed above with a brown arrow.

2. Verify that the medical record from the location `https://ipfs.io/ipfs/` + `<content_hash>` is identical to the medical record from the Avicenna passport, as represented above.

## Validate Public Key identity
![pubkey form the system](https://user-images.githubusercontent.com/31220861/59068542-a8dc2000-88b4-11e9-8454-d292b7fdf477.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/59068542-a8dc2000-88b4-11e9-8454-d292b7fdf477.png)

1. Go to the [staff](https://avicenna.casa/staff) page.
2. Search for an identical match of the public key form the section `Passport Emitter` from the Avicenna's passport within in the list view of public keys from the [staff](https://avicenna.casa/staff) page.
3. If no public key matches the [staff](https://avicenna.casa/staff) page, then it means the passport has been issued from a public key not registered in an Avicenna's platform. Thus the validation results in a not authentic passport.

