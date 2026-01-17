# 7.17 - Mini Proje 1: Katılım Listesi TODO

## Yapılacaklar:

- [ ] Sözleşme yapısını planlama
  ```solidity
  // Katılımcı adreslerini saklamak için mapping kullan
  // Toplam katılımcı sayısını tutmak için counter
  // Adres kayıt kontrolü için bool mapping
  ```

- [ ] ParticipationList.sol dosyası oluşturma
  ```solidity
  // SPDX-License-Identifier: MIT
  // pragma solidity ^0.8.0;
  // 
  // contract ParticipationList {
  //     mapping(address => bool) public participants;
  //     address[] public participantList;
  //     uint256 public totalParticipants;
  //     
  //     function register() public {
  //         // Kendi adresini kaydet
  //         // Daha önce kayıtlı mı kontrol et
  //         // Kayıtlı değilse ekle
  //         // Counter'ı artır
  //     }
  //     
  //     function isRegistered(address _address) public view returns (bool) {
  //         // Adres kayıtlı mı kontrol et
  //     }
  //     
  //     function getParticipantCount() public view returns (uint256) {
  //         // Toplam katılımcı sayısını döndür
  //     }
  // }
  ```

- [ ] register() fonksiyonunu yazma
  ```solidity
  // function register() public {
  //     require(!participants[msg.sender], "Already registered");
  //     participants[msg.sender] = true;
  //     participantList.push(msg.sender);
  //     totalParticipants++;
  // }
  ```

- [ ] View fonksiyonlarını yazma
  ```solidity
  // function isRegistered(address _address) public view returns (bool) {
  //     return participants[_address];
  // }
  // 
  // function getParticipantCount() public view returns (uint256) {
  //     return totalParticipants;
  // }
  ```

- [ ] Sözleşmeyi compile ve deploy etme
  ```javascript
  // Remix'te compile et
  // Sepolia'ya deploy et
  // Contract address'i kaydet
  ```

- [ ] Test senaryolarını çalıştırma
  ```javascript
  // test-cases.md dosyasına yaz ve test et:
  // 1. İlk kayıt - başarılı olmalı
  // 2. Aynı adresle tekrar kayıt - hata vermeli
  // 3. Farklı adreslerle kayıt - her biri başarılı olmalı
  // 4. getParticipantCount() - doğru sayıyı döndürmeli
  // 5. isRegistered() - doğru sonuç döndürmeli
  ```
