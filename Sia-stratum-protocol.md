# Sia stratum mining

revision of this document: R1<br><br>
 
1. Introduction & Concept<br>
2. Specifications (RFC)<br>
3. Contact<br>
 
## Introduction & Concept<br><br>
 
Following block header is used in Sia:<br><br>
 
    BlockHeaderSize is the size, in bytes, of a block header.
	  32 (ParentID) + 8 (Nonce) + 8 (Timestamp) + 32 (MerkleRoot)
  
 
Nonce is splitted into 3 parts: ExtraNonce1, ExtraNonce1, RealNonce

First up to 2 bytes of data is used for ExtraNonce1 in standard stratum
mining protocol. ExtraNonce1 is set for each miner by the pool and no two
miners shall have same ExtraNonce1. Pool makes sure that no two miners
ever perform same work.<br><br>
 
Following X bytes of ExtraNonce1 are up to 2 bytes used
for ExtraNonce2. Size of ExtraNonce2 is defined by the pool (just like in
standard stratum protocol). ExtraNonce2 is an extension for miner's nonce,
because miner may run out of nonce range, thus it can increase
ExtraNonce2 to be able to hash unique work again.<br><br>
 
If pool chooses to use 2 bytes for ExtraNonce1 and 2 bytes for
ExtraNonce2, then block header would look like:<br><br>
 
...<br>
0x29, 0xab, 0x5f, 0x49, // PrevHash<br>
0xf3, 0xe0, 0x01, 0x00, // Nonce<br>
0x00, 0x00, // ExtraNonce1<br>
0x00, 0x00, // ExtraNonce2<br>
0x9a, 0xd6, 0x84, 0x57, 0x00, 0x00, 0x00, 0x00, // Timestamp<br>
0x13, 0x54, 0x8a, 0xf1, ... // Merkleroot<br><br>
 
When pool sends out the job (mining.notify), it should set following
parameters:<br>
params[0] = Job ID.<br>
params[1] = PrevBlock (32 bytes).<br>
params[2] = MerkleRoot (32 bytes).<br>
params[3] = Unused. Set to "".<br>
params[4][] = Unused. Set to [].<br>
params[5] = Unused. Set to "".<br>
params[6] = Unused. Set to "".<br>
params[7] = Timestamp (miner can roll this value as fast as time goes)<br>
params[8] = Clean Jobs.<br><br>
 
Miner generates work for hashing by combining:<br>
PrevBlock (params[1]) + Nonce (selected by miner) + ExtraNonce1 (send by 
the pool at start) + ExtraNonce2 (selected by miner) + Timestamp (params[7]) +
MerkleRoot(params[2])<br><br>
 
## Specifications (RFC)<br><br>
 
Standard stratum protocol is used with adjustments explained in 1.<br><br>
 
Miners should support extranonce.subscribe for optimal performance when
mining on NiceHash.<br><br>
 
## Contact<br><br>
 
www.nicehash.com<br>
info@nicehash.com
