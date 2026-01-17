# 8.12 - Test Yazma 101 TODO

## Yapılacaklar:

- [ ] Test framework'ü anlama
  ```javascript
  // Hardhat Mocha ve Chai kullanır
  // describe() - test suite
  // it() - test case
  // beforeEach() - her test öncesi
  ```

- [ ] Test dosyası yapısını oluşturma
  ```javascript
  // test/SimpleStorage.test.js
  // const { expect } = require("chai");
  // const { ethers } = require("hardhat");
  // 
  // describe("SimpleStorage", function () {
  //     // Test cases here
  // });
  ```

- [ ] İlk test case: Deploy
  ```javascript
  // it("Should deploy successfully", async function () {
  //     const SimpleStorage = await ethers.getContractFactory("SimpleStorage");
  //     const simpleStorage = await SimpleStorage.deploy();
  //     await simpleStorage.deployed();
  //     
  //     expect(simpleStorage.address).to.not.equal(0);
  // });
  ```

- [ ] İkinci test case: set() ve get()
  ```javascript
  // it("Should set and get value", async function () {
  //     const SimpleStorage = await ethers.getContractFactory("SimpleStorage");
  //     const simpleStorage = await SimpleStorage.deploy();
  //     await simpleStorage.deployed();
  //     
  //     await simpleStorage.set(42);
  //     const value = await simpleStorage.get();
  //     
  //     expect(value).to.equal(42);
  // });
  ```

- [ ] Üçüncü test case: Farklı kullanıcılar
  ```javascript
  // it("Should work with different accounts", async function () {
  //     const [owner, addr1] = await ethers.getSigners();
  //     
  //     const SimpleStorage = await ethers.getContractFactory("SimpleStorage");
  //     const simpleStorage = await SimpleStorage.deploy();
  //     await simpleStorage.deployed();
  //     
  //     await simpleStorage.connect(addr1).set(100);
  //     const value = await simpleStorage.get();
  //     
  //     expect(value).to.equal(100);
  // });
  ```

- [ ] Test'leri çalıştırma
  ```bash
  // npx hardhat test
  // Tüm testler geçmeli
  // Coverage için: npx hardhat coverage
  ```

- [ ] test-cases.md oluşturma
  ```markdown
  // Test Senaryoları:
  // 1. Deploy başarılı mı?
  // 2. set() ve get() doğru çalışıyor mu?
  // 3. Farklı kullanıcılar işlem yapabiliyor mu?
  // 4. Edge case'ler test edildi mi?
  ```
