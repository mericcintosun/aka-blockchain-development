# 9.9 - NFT Sözleşmesi – Temel TODO

## Yapılacaklar:

- [ ] ERC721 standardını araştırma
  ```javascript
  // ERC721 nedir?
  // NFT (Non-Fungible Token) standardı
  // Her token benzersizdir
  // ownerOf, balanceOf, transferFrom, approve
  ```

- [ ] Basit NFT sözleşmesi yazma
  ```solidity
  // contracts/BasicNFT.sol
  // SPDX-License-Identifier: MIT
  // pragma solidity ^0.8.0;
  // 
  // import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
  // 
  // contract BasicNFT is ERC721 {
  //     uint256 private _tokenIdCounter;
  //     
  //     constructor() ERC721("Basic NFT", "BNFT") {}
  // }
  ```

- [ ] Mint fonksiyonu ekleme
  ```solidity
  // function mint(address to) public {
  //     uint256 tokenId = _tokenIdCounter;
  //     _tokenIdCounter++;
  //     _safeMint(to, tokenId);
  // }
  ```

- [ ] Token URI ekleme
  ```solidity
  // mapping(uint256 => string) private _tokenURIs;
  // 
  // function tokenURI(uint256 tokenId) public view override returns (string memory) {
  //     require(_exists(tokenId), "Token does not exist");
  //     return _tokenURIs[tokenId];
  // }
  // 
  // function setTokenURI(uint256 tokenId, string memory _tokenURI) public {
  //     require(_exists(tokenId), "Token does not exist");
  //     _tokenURIs[tokenId] = _tokenURI;
  // }
  ```

- [ ] Metadata yapısını anlama
  ```json
  // metadata-example.json
  // {
  //     "name": "My NFT #1",
  //     "description": "This is my first NFT",
  //     "image": "https://example.com/image.png",
  //     "attributes": [
  //         {"trait_type": "Color", "value": "Blue"}
  //     ]
  // }
  ```

- [ ] Sözleşmeyi compile ve deploy etme
  ```bash
  // npx hardhat compile
  // npx hardhat run scripts/deploy-nft.js --network sepolia
  ```

- [ ] Mint testi
  ```javascript
  // Remix veya script ile:
  // 1. mint() fonksiyonunu çağır
  // 2. ownerOf() ile sahibini kontrol et
  // 3. balanceOf() ile bakiyeyi kontrol et
  // 4. tokenURI() ile metadata'yı kontrol et
  ```
