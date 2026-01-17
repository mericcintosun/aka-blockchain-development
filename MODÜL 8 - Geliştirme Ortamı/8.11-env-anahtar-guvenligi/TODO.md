# 8.11 - Env & Anahtar Güvenliği TODO

## Yapılacaklar:

- [ ] dotenv paketini kurma
  ```bash
  // npm install dotenv
  ```

- [ ] .env dosyası oluşturma
  ```env
  // .env
  // PRIVATE_KEY=your_private_key_here
  // SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_API_KEY
  // ETHERSCAN_API_KEY=your_etherscan_api_key
  ```

- [ ] .env.example dosyası oluşturma
  ```env
  // .env.example
  // PRIVATE_KEY=
  // SEPOLIA_RPC_URL=
  // ETHERSCAN_API_KEY=
  ```

- [ ] hardhat.config.js'de .env kullanma
  ```javascript
  // require("dotenv").config();
  // 
  // module.exports = {
  //   networks: {
  //     sepolia: {
  //       url: process.env.SEPOLIA_RPC_URL,
  //       accounts: [process.env.PRIVATE_KEY]
  //     }
  //   }
  // };
  ```

- [ ] .gitignore'da .env kontrolü
  ```gitignore
  // .env dosyasının .gitignore'da olduğundan emin ol
  // .env.example commit edilebilir ama .env asla!
  ```

- [ ] Private key güvenlik checklist'i
  ```javascript
  // env-checklist.md dosyasına yaz:
  // - [ ] .env dosyası .gitignore'da mı?
  // - [ ] .env dosyası asla commit edildi mi? (git log kontrolü)
  // - [ ] Private key test ağı için mi? (mainnet asla!)
  // - [ ] Private key yeterince güçlü mü?
  // - [ ] .env.example dosyası var mı?
  // - [ ] Hardhat config'de process.env kullanılıyor mu?
  // - [ ] Private key başka yerde hardcode edilmiş mi?
  ```

- [ ] Güvenlik best practices
  ```javascript
  // - Private key'i asla kod içine yazma
  // - Test ağı private key'i mainnet'te kullanma
  // - Private key'i paylaşma
  // - .env dosyasını asla commit etme
  // - Her ortam için farklı private key kullan
  ```
