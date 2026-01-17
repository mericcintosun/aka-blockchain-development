# 8.14 - Mini Sprint: Baştan Sona Pipeline TODO

## Yapılacaklar:

- [ ] Sözleşme yazma
  ```solidity
  // contracts/FullExample.sol
  // Tam fonksiyonel bir sözleşme yaz
  // Örnek: Token veya basit bir dApp
  // Tüm özellikleri implement et
  ```

- [ ] Test yazma
  ```javascript
  // test/FullExample.test.js
  // Tüm fonksiyonlar için test yaz
  // Edge case'leri test et
  // npx hardhat test ile çalıştır
  // Tüm testler geçmeli
  ```

- [ ] Deploy script hazırlama
  ```javascript
  // scripts/deploy-full.js
  // Sözleşmeyi deploy et
  // Constructor parametrelerini ayarla
  // Deployment bilgilerini kaydet
  ```

- [ ] Local network'te test
  ```bash
  // npx hardhat node
  // Başka terminal: npx hardhat run scripts/deploy-full.js --network localhost
  // Sözleşmeyi test et
  // Fonksiyonları çağır
  ```

- [ ] Sepolia'ya deploy
  ```bash
  // .env dosyasını kontrol et
  // npx hardhat run scripts/deploy-full.js --network sepolia
  // Transaction hash'i kaydet
  // Etherscan'de doğrula
  ```

- [ ] Etherscan verification (opsiyonel)
  ```bash
  // npm install --save-dev @nomicfoundation/hardhat-verify
  // hardhat.config.js'e ekle
  // npx hardhat verify --network sepolia CONTRACT_ADDRESS "Constructor args"
  ```

- [ ] pipeline-guide.md oluşturma
  ```markdown
  // Tam Pipeline:
  // 1. Sözleşme yaz (contracts/)
  // 2. Test yaz (test/)
  // 3. Test'leri çalıştır (npx hardhat test)
  // 4. Deploy script hazırla (scripts/)
  // 5. Local'de test et (npx hardhat node)
  // 6. Sepolia'ya deploy et
  // 7. Etherscan'de doğrula
  // 8. Dokümantasyon oluştur
  ```

- [ ] Özet rapor
  ```markdown
  // Ne öğrendiniz?
  // Hangi adımlar zordu?
  // İyileştirilebilecek noktalar?
  // Sonraki adımlar?
  ```
