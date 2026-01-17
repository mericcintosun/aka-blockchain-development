# 8.13 - Debugging: Revert Okuma TODO

## Yapılacaklar:

- [ ] Revert mesajları ile sözleşme yazma
  ```solidity
  // contracts/DebugExample.sol
  // function withdraw(uint256 amount) public {
  //     require(balance >= amount, "Insufficient balance");
  //     require(amount > 0, "Amount must be greater than 0");
  //     balance -= amount;
  // }
  ```

- [ ] require() kullanımı
  ```solidity
  // require(condition, "Error message");
  // Condition false ise transaction revert olur
  // Error message görüntülenir
  ```

- [ ] assert() kullanımı
  ```solidity
  // assert(condition);
  // Internal error için kullanılır
  // Gas'ın tamamı tüketilir (require'den farklı)
  ```

- [ ] Custom error kullanımı
  ```solidity
  // error InsufficientBalance(uint256 requested, uint256 available);
  // 
  // function withdraw(uint256 amount) public {
  //     if (balance < amount) {
  //         revert InsufficientBalance(amount, balance);
  //     }
  // }
  ```

- [ ] Hata senaryolarını test etme
  ```javascript
  // it("Should revert with insufficient balance", async function () {
  //     await expect(
  //         contract.withdraw(1000)
  //     ).to.be.revertedWith("Insufficient balance");
  // });
  ```

- [ ] Console.log ile debugging
  ```solidity
  // import "hardhat/console.sol";
  // 
  // function test() public {
  //     console.log("Value:", value);
  //     console.log("Address:", msg.sender);
  // }
  ```

- [ ] Hardhat console kullanımı
  ```bash
  // npx hardhat console
  // const Contract = await ethers.getContractFactory("ContractName");
  // const contract = await Contract.deploy();
  // await contract.functionName();
  ```

- [ ] debugging-guide.md oluşturma
  ```markdown
  // Debugging Teknikleri:
  // 1. require() ile açıklayıcı hata mesajları
  // 2. console.log ile değerleri yazdır
  // 3. Hardhat console ile interaktif test
  // 4. Etherscan'de failed transaction'ları incele
  // 5. Test'lerde expect().to.be.revertedWith() kullan
  ```
