## Validate source authenticity 

### Open Time Stamps
#### From [Avicenna](https://avicenna.casa/passport/validate)
![ots verification](https://user-images.githubusercontent.com/31220861/58957742-8a393480-87a1-11e9-90cb-09900142a23d.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/58957742-8a393480-87a1-11e9-90cb-09900142a23d.png)

#### From [Open Time Stamps](https://opentimestamps.org/)
![ots verification (1)](https://user-images.githubusercontent.com/31220861/58959433-67108400-87a5-11e9-89dd-5122a7b03285.png)

###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/58959433-67108400-87a5-11e9-89dd-5122a7b03285.png)

### Blockstream Satellite
![satellite verification](https://user-images.githubusercontent.com/31220861/58958347-fff1d000-87a2-11e9-9745-107e05b0904f.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/58958347-fff1d000-87a2-11e9-9745-107e05b0904f.png)

1. The content hash from the Avicenna passport must be the same as the hash inside the data of the decoded smart contract input identified by the transaction hash (represented above with a green arrow).

2. The transaction hash must match the transaction hash in the passport (represented above with a purple arrow). 

3. The transaction date and time from the passport must match with a maximum difference of 1-5 seconds with the transaction (represented above with a brown arrow).

###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/57959801-66e73c00-78fd-11e9-8b68-4feac3d46c2a.png)


## verify signature authenticity 
![message verification](https://user-images.githubusercontent.com/31220861/58957707-71c91a00-87a1-11e9-9dec-41b34e8a83cc.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/58957707-71c91a00-87a1-11e9-9dec-41b34e8a83cc.png)
1. Using [Etherscan](https://etherscan.io/verifySig) verify the same wallet address from **(a) the Passport Emitter section** and **(b) the transaction hash**, match identically to the Avicenna staff page, which can be found in the digital platform (represented in the example from above with the green arrows).

## Validate medical record authenticity
![data integrity](https://user-images.githubusercontent.com/31220861/58957740-89a09e00-87a1-11e9-857e-a756f7955ee9.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/58957740-89a09e00-87a1-11e9-857e-a756f7955ee9.png)
1. Assert that the link from the passport points to `https://ipfs.io/ipfs/` + `<content_hash>`, as displayed above with a brown arrow.

2. Verify that the medical record from the location `https://ipfs.io/ipfs/` + `<content_hash>` is identical to the medical record from the Avicenna passport, as represented above.