# 8.10 - Deploy Script TODO

## Yapılacaklar:

- [ ] Basit bir sözleşme oluşturma
  ```solidity
  // contracts/SimpleStorage.sol
  // SPDX-License-Identifier: MIT
  // pragma solidity ^0.8.0;
  // 
  // contract SimpleStorage {
  //     uint256 public storedData;
  //     
  //     function set(uint256 x) public {
  //         storedData = x;
  //     }
  //     
  //     function get() public view returns (uint256) {
  //         return storedData;
  //     }
  // }
  ```

- [ ] Deploy script yapısını oluşturma
  ```javascript
  // scripts/deploy.js
  // const hre = require("hardhat");
  // 
  // async function main() {
  //     // Deploy logic here
  // }
  // 
  // main()
  //     .then(() => process.exit(0))
  //     .catch((error) => {
  //         console.error(error);
  //         process.exit(1);
  //     });
  ```

- [ ] Deploy fonksiyonunu yazma
  ```javascript
  // async function main() {
  //     const SimpleStorage = await hre.ethers.getContractFactory("SimpleStorage");
  //     const simpleStorage = await SimpleStorage.deploy();
  //     
  //     await simpleStorage.deployed();
  //     
  //     console.log("SimpleStorage deployed to:", simpleStorage.address);
  // }
  ```

- [ ] Network parametrelerini ekleme
  ```javascript
  // const network = hre.network.name;
  // console.log("Deploying to network:", network);
  // 
  // // Network'e göre farklı işlemler yapılabilir
  // if (network === "sepolia") {
  //     console.log("Deploying to Sepolia testnet");
  // }
  ```

- [ ] Deploy bilgilerini kaydetme
  ```javascript
  // const fs = require("fs");
  // const deploymentInfo = {
  //     address: simpleStorage.address,
  //     network: network,
  //     timestamp: new Date().toISOString()
  // };
  // fs.writeFileSync("deployment.json", JSON.stringify(deploymentInfo, null, 2));
  ```

- [ ] Script'i çalıştırma
  ```bash
  // Local network: npx hardhat run scripts/deploy.js
  // Sepolia: npx hardhat run scripts/deploy.js --network sepolia
  // Tek komutla deploy başarılı olmalı
  ```

- [ ] deployment-guide.md oluşturma
  ```markdown
  // Deploy adımları:
  // 1. .env dosyasını kontrol et
  // 2. RPC URL ve private key doğru mu?
  // 3. npm run deploy komutunu çalıştır
  // 4. Transaction hash'i kaydet
  // 5. Etherscan'de doğrula
  ```
