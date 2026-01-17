# 9.7 - ERC20 Kur + Deploy TODO

## Yapılacaklar:

- [ ] ERC20 standardını araştırma
  ```javascript
  // ERC20 standardı nedir?
  // Hangi fonksiyonlar zorunludur?
  // totalSupply, balanceOf, transfer, approve, allowance
  ```

- [ ] Basit ERC20 token yazma
  ```solidity
  // contracts/MyToken.sol
  // SPDX-License-Identifier: MIT
  // pragma solidity ^0.8.0;
  // 
  // contract MyToken {
  //     string public name;
  //     string public symbol;
  //     uint8 public decimals;
  //     uint256 public totalSupply;
  //     mapping(address => uint256) public balanceOf;
  //     mapping(address => mapping(address => uint256)) public allowance;
  // }
  ```

- [ ] Zorunlu fonksiyonları implement etme
  ```solidity
  // function transfer(address to, uint256 amount) public returns (bool) {
  //     require(balanceOf[msg.sender] >= amount, "Insufficient balance");
  //     balanceOf[msg.sender] -= amount;
  //     balanceOf[to] += amount;
  //     return true;
  // }
  // 
  // function approve(address spender, uint256 amount) public returns (bool) {
  //     allowance[msg.sender][spender] = amount;
  //     return true;
  // }
  // 
  // function transferFrom(address from, address to, uint256 amount) public returns (bool) {
  //     require(allowance[from][msg.sender] >= amount, "Insufficient allowance");
  //     require(balanceOf[from] >= amount, "Insufficient balance");
  //     balanceOf[from] -= amount;
  //     balanceOf[to] += amount;
  //     allowance[from][msg.sender] -= amount;
  //     return true;
  // }
  ```

- [ ] Constructor yazma
  ```solidity
  // constructor(string memory _name, string memory _symbol, uint256 _initialSupply) {
  //     name = _name;
  //     symbol = _symbol;
  //     decimals = 18;
  //     totalSupply = _initialSupply * 10**decimals;
  //     balanceOf[msg.sender] = totalSupply;
  // }
  ```

- [ ] Deploy script yazma
  ```javascript
  // scripts/deploy-token.js
  // const MyToken = await ethers.getContractFactory("MyToken");
  // const myToken = await MyToken.deploy("My Token", "MTK", 1000000);
  // await myToken.deployed();
  // console.log("Token deployed to:", myToken.address);
  ```

- [ ] Token'ı deploy etme
  ```bash
  // npx hardhat run scripts/deploy-token.js --network sepolia
  // Contract address'i kaydet
  ```

- [ ] Transfer demo yapma
  ```javascript
  // Remix veya frontend'den:
  // 1. balanceOf() ile bakiyeyi kontrol et
  // 2. transfer() ile token gönder
  // 3. Tekrar balanceOf() ile kontrol et
  // 4. approve() ve transferFrom() test et
  ```

- [ ] transfer-demo.md oluşturma
  ```markdown
  // Transfer Demo Notları:
  // - İlk balance: ...
  // - Transfer edilen miktar: ...
  // - Son balance: ...
  // - Transaction hash: ...
  // - Etherscan linki: ...
  ```
