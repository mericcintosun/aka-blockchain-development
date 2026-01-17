# 7.16 - Remix Kurulum + Hello Contract TODO

## Yapılacaklar:

- [ ] Remix IDE'ye erişim
  ```javascript
  // https://remix.ethereum.org/ adresine git
  // Tarayıcıda aç
  ```

- [ ] Yeni Solidity dosyası oluşturma
  ```solidity
  // Solidity dosyası oluştur: HelloWorld.sol
  // File Explorer'da contracts klasörüne sağ tıkla
  // New File > HelloWorld.sol
  ```

- [ ] İlk sözleşme yazma
  ```solidity
  // SPDX-License-Identifier: MIT
  // pragma solidity ^0.8.0;
  // 
  // contract HelloWorld {
  //     string public message;
  //     
  //     constructor() {
  //         message = "Hello, World!";
  //     }
  //     
  //     function setMessage(string memory _message) public {
  //         message = _message;
  //     }
  //     
  //     function getMessage() public view returns (string memory) {
  //         return message;
  //     }
  // }
  ```

- [ ] Sözleşmeyi compile etme
  ```javascript
  // Solidity Compiler sekmesine git
  // Compiler versiyonunu seç (0.8.0+)
  // "Compile HelloWorld.sol" butonuna tıkla
  // Hata varsa düzelt
  ```

- [ ] Test ağına deploy etme
  ```javascript
  // Deploy & Run Transactions sekmesine git
  // Environment: Injected Provider - MetaMask seç
  // MetaMask'ta Sepolia test ağına bağlan
  // Contract: HelloWorld seç
  // "Deploy" butonuna tıkla
  // Transaction'ı MetaMask'ta onayla
  ```

- [ ] Sözleşme fonksiyonlarını test etme
  ```javascript
  // Deployed Contracts bölümünde HelloWorld'ü aç
  // getMessage() fonksiyonunu çağır
  // Sonucu kontrol et: "Hello, World!"
  // setMessage("Yeni mesaj") fonksiyonunu çağır
  // Tekrar getMessage() çağır ve değişikliği kontrol et
  ```

- [ ] Deployment bilgilerini kaydetme
  ```javascript
  // deployment-info.md dosyasına yaz:
  // - Contract address
  // - Transaction hash
  // - Network (Sepolia)
  // - Etherscan linki
  ```
