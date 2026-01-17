# 7.18 - Mini Proje 2: Oylama TODO

## Yapılacaklar:

- [ ] Sözleşme yapısını planlama
  ```solidity
  // Aday yapısı: struct Candidate { name, voteCount }
  // Adayları saklamak için array
  // Her adresin oy verip vermediğini kontrol için mapping
  // Sadece owner aday ekleyebilir
  ```

- [ ] Voting.sol dosyası oluşturma
  ```solidity
  // SPDX-License-Identifier: MIT
  // pragma solidity ^0.8.0;
  // 
  // contract Voting {
  //     struct Candidate {
  //         string name;
  //         uint256 voteCount;
  //     }
  //     
  //     Candidate[] public candidates;
  //     mapping(address => bool) public hasVoted;
  //     address public owner;
  //     
  //     constructor() {
  //         owner = msg.sender;
  //     }
  // }
  ```

- [ ] addCandidate() fonksiyonunu yazma
  ```solidity
  // modifier onlyOwner() {
  //     require(msg.sender == owner, "Not owner");
  //     _;
  // }
  // 
  // function addCandidate(string memory _name) public onlyOwner {
  //     candidates.push(Candidate(_name, 0));
  // }
  ```

- [ ] vote() fonksiyonunu yazma
  ```solidity
  // function vote(uint256 _candidateIndex) public {
  //     require(!hasVoted[msg.sender], "Already voted");
  //     require(_candidateIndex < candidates.length, "Invalid candidate");
  //     hasVoted[msg.sender] = true;
  //     candidates[_candidateIndex].voteCount++;
  // }
  ```

- [ ] View fonksiyonlarını yazma
  ```solidity
  // function getCandidateCount() public view returns (uint256) {
  //     return candidates.length;
  // }
  // 
  // function getCandidate(uint256 _index) public view returns (string memory, uint256) {
  //     require(_index < candidates.length, "Invalid index");
  //     return (candidates[_index].name, candidates[_index].voteCount);
  // }
  // 
  // function getWinner() public view returns (string memory) {
  //     // En çok oy alan adayı bul ve döndür
  // }
  ```

- [ ] getWinner() fonksiyonunu implement etme
  ```solidity
  // function getWinner() public view returns (string memory) {
  //     uint256 maxVotes = 0;
  //     uint256 winnerIndex = 0;
  //     for (uint256 i = 0; i < candidates.length; i++) {
  //         if (candidates[i].voteCount > maxVotes) {
  //             maxVotes = candidates[i].voteCount;
  //             winnerIndex = i;
  //         }
  //     }
  //     return candidates[winnerIndex].name;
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
  // 1. Owner olarak aday ekle - başarılı olmalı
  // 2. Owner olmayan aday eklemeye çalış - hata vermeli
  // 3. Oy ver - başarılı olmalı
  // 4. Aynı adresle tekrar oy ver - hata vermeli
  // 5. Geçersiz aday index'i ile oy ver - hata vermeli
  // 6. getCandidate() - doğru bilgileri döndürmeli
  // 7. getWinner() - en çok oy alan adayı döndürmeli
  ```
