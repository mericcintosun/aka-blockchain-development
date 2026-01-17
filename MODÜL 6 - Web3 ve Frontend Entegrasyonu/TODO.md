# MODÜL 6 - TODO Listesi

## Web3 Kütüphanesi Kurulumu

### Yapılacaklar:
- [ ] Ethers.js veya Web3.js kurulumu
  ```javascript
  // npm install ethers
  // veya
  // npm install web3
  // package.json dosyasına ekle
  ```

- [ ] Provider bağlantısı kurma
  ```javascript
  // const { ethers } = require('ethers');
  // const provider = new ethers.providers.JsonRpcProvider('RPC_URL');
  // veya MetaMask provider kullan
  ```

- [ ] İlk bağlantı testi
  ```javascript
  // provider.getBlockNumber() ile son block numarasını al
  // console.log ile test et
  ```

## MetaMask Entegrasyonu

### Yapılacaklar:
- [ ] MetaMask provider'ı algılama
  ```javascript
  // window.ethereum kontrolü yap
  // if (typeof window.ethereum !== 'undefined') { ... }
  ```

- [ ] Kullanıcıyı bağlama (connect wallet)
  ```javascript
  // await window.ethereum.request({ method: 'eth_requestAccounts' });
  // Kullanıcı adresini al ve göster
  ```

- [ ] Network kontrolü
  ```javascript
  // const chainId = await window.ethereum.request({ method: 'eth_chainId' });
  // Sepolia test ağı kontrolü yap (chainId: 0xaa36a7)
  ```

- [ ] Network değişikliğini dinleme
  ```javascript
  // window.ethereum.on('chainChanged', (chainId) => { ... });
  // Network değiştiğinde sayfayı yenile veya uyarı göster
  ```

## Frontend'den Transaction Gönderme

### Yapılacaklar:
- [ ] Basit bir HTML sayfası oluşturma
  ```html
  // index.html dosyası oluştur
  // Connect Wallet butonu ekle
  // Send Transaction butonu ekle
  ```

- [ ] Transaction gönderme fonksiyonu
  ```javascript
  // const signer = provider.getSigner();
  // const tx = await signer.sendTransaction({
  //   to: 'ALICI_ADRES',
  //   value: ethers.utils.parseEther('0.001')
  // });
  // await tx.wait();
  ```

- [ ] Transaction durumunu takip etme
  ```javascript
  // tx.hash ile transaction hash'i al
  // tx.wait() ile onaylanmayı bekle
  // console.log ile durumu göster
  ```

- [ ] Hata yönetimi
  ```javascript
  // try-catch bloğu kullan
  // Kullanıcıya anlaşılır hata mesajları göster
  // MetaMask reddetme durumunu handle et
  ```

## Event Dinleme

### Yapılacaklar:
- [ ] Contract instance oluşturma
  ```javascript
  // const contract = new ethers.Contract(ADDRESS, ABI, provider);
  // veya signer ile
  ```

- [ ] Event filter oluşturma
  ```javascript
  // const filter = contract.filters.EventName(param1, param2);
  // Event'i filtrele
  ```

- [ ] Event dinleme
  ```javascript
  // contract.on('EventName', (param1, param2, event) => {
  //   console.log('Event received:', param1, param2);
  // });
  ```

- [ ] Geçmiş event'leri okuma
  ```javascript
  // const events = await contract.queryFilter(filter, fromBlock, toBlock);
  // Geçmiş event'leri listele
  ```

## Mini Proje: Basit Wallet Interface

### Yapılacaklar:
- [ ] HTML/CSS ile basit arayüz
  ```html
  // index.html
  // - Connect Wallet butonu
  // - Cüzdan adresi gösterimi
  // - Balance gösterimi
  // - Send ETH formu
  ```

- [ ] JavaScript ile fonksiyonellik
  ```javascript
  // app.js dosyası oluştur
  // - connectWallet() fonksiyonu
  // - getBalance() fonksiyonu
  // - sendTransaction() fonksiyonu
  ```

- [ ] Balance güncelleme
  ```javascript
  // setInterval ile periyodik balance kontrolü
  // veya transaction sonrası manuel güncelleme
  ```

- [ ] Transaction geçmişi (opsiyonel)
  ```javascript
  // Etherscan API kullanarak transaction geçmişini göster
  // veya contract event'lerini listele
  ```

## Test ve Debugging

### Yapılacaklar:
- [ ] Console.log ile debugging
  ```javascript
  // Her adımda console.log ekle
  // Transaction hash'leri kaydet
  // Error mesajlarını logla
  ```

- [ ] Sepolia test ağında test etme
  ```javascript
  // Tüm fonksiyonları Sepolia'da test et
  // Test ETH kullan
  // Transaction'ları Etherscan'de kontrol et
  ```

- [ ] Hata senaryolarını test etme
  ```javascript
  // Yetersiz balance durumu
  // Yanlış network durumu
  // Kullanıcı reddetme durumu
  // Her durumu test et ve handle et
  ```
