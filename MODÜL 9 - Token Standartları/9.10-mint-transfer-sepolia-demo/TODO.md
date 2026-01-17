# 9.10 - Mint/Transfer Sepolia Demo TODO

## Yapılacaklar:

- [ ] NFT sözleşmesini Sepolia'ya deploy etme
  ```bash
  // npx hardhat run scripts/deploy-nft.js --network sepolia
  // Contract address'i kaydet
  // Etherscan'de doğrula
  ```

- [ ] Mint script yazma
  ```javascript
  // scripts/mint-nft.js
  // const nft = await ethers.getContractAt("BasicNFT", CONTRACT_ADDRESS);
  // const tx = await nft.mint(RECIPIENT_ADDRESS);
  // await tx.wait();
  // console.log("NFT minted! Token ID:", ...);
  ```

- [ ] NFT mint etme
  ```bash
  // npx hardhat run scripts/mint-nft.js --network sepolia
  // Transaction hash'i kaydet
  // Etherscan'de kontrol et
  ```

- [ ] Transfer script yazma
  ```javascript
  // scripts/transfer-nft.js
  // const nft = await ethers.getContractAt("BasicNFT", CONTRACT_ADDRESS);
  // const tx = await nft.transferFrom(FROM_ADDRESS, TO_ADDRESS, TOKEN_ID);
  // await tx.wait();
  // console.log("NFT transferred!");
  ```

- [ ] NFT transfer etme
  ```bash
  // npx hardhat run scripts/transfer-nft.js --network sepolia
  // Transaction hash'i kaydet
  // ownerOf() ile yeni sahibini kontrol et
  ```

- [ ] OpenSea veya benzeri platformda görüntüleme
  ```javascript
  // OpenSea Testnet: https://testnets.opensea.io/
  // Contract address'i ara
  // NFT'leri görüntüle
  // Metadata doğru görünüyor mu?
  ```

- [ ] sepolia-demo.md oluşturma
  ```markdown
  // Sepolia Demo Notları:
  // - Contract Address: ...
  // - Mint Transaction: ...
  // - Transfer Transaction: ...
  // - OpenSea Link: ...
  // - Token ID'ler: ...
  ```
