# 9.8 - OpenZeppelin Kullanımı TODO

## Yapılacaklar:

- [ ] OpenZeppelin kurulumu
  ```bash
  // npm install @openzeppelin/contracts
  ```

- [ ] OpenZeppelin ERC20 kullanma
  ```solidity
  // contracts/OpenZeppelinToken.sol
  // SPDX-License-Identifier: MIT
  // pragma solidity ^0.8.0;
  // 
  // import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
  // 
  // contract OpenZeppelinToken is ERC20 {
  //     constructor() ERC20("My Token", "MTK") {
  //         _mint(msg.sender, 1000000 * 10**decimals());
  //     }
  // }
  ```

- [ ] Access control ekleme
  ```solidity
  // import "@openzeppelin/contracts/access/Ownable.sol";
  // 
  // contract OpenZeppelinToken is ERC20, Ownable {
  //     constructor() ERC20("My Token", "MTK") Ownable() {
  //         _mint(msg.sender, 1000000 * 10**decimals());
  //     }
  //     
  //     function mint(address to, uint256 amount) public onlyOwner {
  //         _mint(to, amount);
  //     }
  // }
  ```

- [ ] Pausable özelliği ekleme
  ```solidity
  // import "@openzeppelin/contracts/security/Pausable.sol";
  // 
  // contract OpenZeppelinToken is ERC20, Ownable, Pausable {
  //     function pause() public onlyOwner {
  //         _pause();
  //     }
  //     
  //     function unpause() public onlyOwner {
  //         _unpause();
  //     }
  //     
  //     function _beforeTokenTransfer(...) internal override whenNotPaused {
  //         super._beforeTokenTransfer(...);
  //     }
  // }
  ```

- [ ] Sözleşmeyi compile etme
  ```bash
  // npx hardhat compile
  // Hata varsa OpenZeppelin versiyonunu kontrol et
  ```

- [ ] Deploy ve test
  ```bash
  // npx hardhat run scripts/deploy.js --network sepolia
  // OpenZeppelin fonksiyonlarını test et
  ```

- [ ] OpenZeppelin dokümantasyonunu inceleme
  ```javascript
  // https://docs.openzeppelin.com/contracts
  // Hangi kontratlar mevcut?
  // Hangi özellikler var?
  // Best practices neler?
  ```
