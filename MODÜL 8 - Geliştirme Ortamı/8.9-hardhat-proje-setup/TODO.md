# 8.9 - Hardhat Proje Setup TODO

## Yapılacaklar:

- [ ] Yeni proje klasörü oluşturma
  ```bash
  // mkdir my-hardhat-project
  // cd my-hardhat-project
  // npm init -y
  ```

- [ ] Hardhat kurulumu
  ```bash
  // npm install --save-dev hardhat
  // npx hardhat init
  // JavaScript projesi seç
  ```

- [ ] Proje yapısını oluşturma
  ```bash
  // contracts/ klasörü - Solidity sözleşmeleri
  // scripts/ klasörü - Deploy ve utility scriptleri
  // test/ klasörü - Test dosyaları
  // hardhat.config.js - Hardhat konfigürasyonu
  ```

- [ ] hardhat.config.js dosyasını düzenleme
  ```javascript
  // require("@nomicfoundation/hardhat-toolbox");
  // 
  // module.exports = {
  //   solidity: "0.8.19",
  //   networks: {
  //     hardhat: {},
  //     sepolia: {
  //       url: "YOUR_RPC_URL",
  //       accounts: ["YOUR_PRIVATE_KEY"]
  //     }
  //   }
  // };
  ```

- [ ] package.json'ı kontrol etme
  ```json
  // {
  //   "scripts": {
  //     "compile": "hardhat compile",
  //     "test": "hardhat test",
  //     "deploy": "hardhat run scripts/deploy.js"
  //   }
  // }
  ```

- [ ] .gitignore dosyası oluşturma
  ```gitignore
  // node_modules/
  // .env
  // cache/
  // artifacts/
  // coverage/
  // coverage.json
  ```

- [ ] İlk compile testi
  ```bash
  // npx hardhat compile
  // Başarılı olmalı
  ```

- [ ] Hardhat network'ü test etme
  ```bash
  // npx hardhat node
  // Başka terminalde: npx hardhat run scripts/deploy.js --network localhost
  ```
