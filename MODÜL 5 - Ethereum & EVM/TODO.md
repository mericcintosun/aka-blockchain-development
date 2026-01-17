# MODÜL 5 - TODO Listesi

## 5.11 - Sepolia Kurulum + Faucet + İlk TX

### Yapılacaklar:
- [ ] MetaMask kurulumu ve Sepolia test ağı ekleme
  ```javascript
  // MetaMask'ı tarayıcıya ekle
  // Ayarlar > Ağlar > Ağ Ekle
  // Sepolia test ağı bilgilerini gir
  ```

- [ ] Sepolia faucet'ten test ETH alma
  ```javascript
  // https://sepoliafaucet.com/ veya https://faucet.quicknode.com/ethereum/sepolia
  // Cüzdan adresini gir ve ETH talep et
  // Transaction hash'i kaydet
  ```

- [ ] İlk transaction gönderme
  ```javascript
  // MetaMask'ta "Gönder" butonuna tıkla
  // Alıcı adresi gir (kendi adresin veya başka bir adres)
  // Miktar gir (örn: 0.001 ETH)
  // Transaction'ı onayla
  ```

- [ ] Transaction hash ile kanıt oluşturma
  ```javascript
  // transaction-proof.md dosyasına yaz:
  // - Transaction hash
  // - Gönderen adres
  // - Alıcı adres
  // - Miktar
  // - Gas ücreti
  // - Etherscan linki
  ```

## 5.12 - Gas/EIP-1559 Okuma

### Yapılacaklar:
- [ ] Gas kavramını araştırma ve not alma
  ```javascript
  // Gas nedir?
  // Gas limit nedir?
  // Gas price nedir?
  // EIP-1559 nedir?
  // notes.md dosyasına yaz
  ```

- [ ] EIP-1559 fee yapısını anlama
  ```javascript
  // Base fee nedir?
  // Priority fee (tip) nedir?
  // Max fee per gas nedir?
  // Max priority fee per gas nedir?
  // notes.md dosyasına yaz
  ```

- [ ] 3 farklı zamanda transaction gönderme
  ```javascript
  // Transaction 1: Sabah (düşük trafik)
  // Transaction 2: Öğle (orta trafik)
  // Transaction 3: Akşam (yüksek trafik)
  // Her transaction için gas bilgilerini kaydet
  ```

- [ ] Gas ücretlerini karşılaştırma
  ```javascript
  // gas-comparison.md dosyasına yaz:
  // - Her transaction'ın hash'i
  // - Base fee
  // - Priority fee
  // - Total fee (ETH cinsinden)
  // - Karşılaştırma ve analiz
  ```
