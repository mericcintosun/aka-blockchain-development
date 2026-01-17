# 9.11 - Sertifika NFT Mini Proje TODO

## Yapılacaklar:

- [ ] Sertifika NFT yapısını planlama
  ```solidity
  // struct Certificate {
  //     string studentName;
  //     string courseName;
  //     uint256 issueDate;
  //     string certificateId;
  // }
  // 
  // mapping(uint256 => Certificate) public certificates;
  ```

- [ ] CertificateNFT.sol oluşturma
  ```solidity
  // contracts/CertificateNFT.sol
  // SPDX-License-Identifier: MIT
  // pragma solidity ^0.8.0;
  // 
  // import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
  // import "@openzeppelin/contracts/access/Ownable.sol";
  // 
  // contract CertificateNFT is ERC721, Ownable {
  //     struct Certificate {
  //         string studentName;
  //         string courseName;
  //         uint256 issueDate;
  //         string certificateId;
  //     }
  //     
  //     mapping(uint256 => Certificate) public certificates;
  //     uint256 private _tokenIdCounter;
  //     
  //     constructor() ERC721("Certificate NFT", "CERT") Ownable() {}
  // }
  ```

- [ ] Mint fonksiyonu yazma
  ```solidity
  // function mintCertificate(
  //     address to,
  //     string memory studentName,
  //     string memory courseName,
  //     string memory certificateId
  // ) public onlyOwner {
  //     uint256 tokenId = _tokenIdCounter;
  //     _tokenIdCounter++;
  //     
  //     certificates[tokenId] = Certificate({
  //         studentName: studentName,
  //         courseName: courseName,
  //         issueDate: block.timestamp,
  //         certificateId: certificateId
  //     });
  //     
  //     _safeMint(to, tokenId);
  // }
  ```

- [ ] View fonksiyonları
  ```solidity
  // function getCertificate(uint256 tokenId) public view returns (
  //     string memory,
  //     string memory,
  //     uint256,
  //     string memory
  // ) {
  //     require(_exists(tokenId), "Token does not exist");
  //     Certificate memory cert = certificates[tokenId];
  //     return (cert.studentName, cert.courseName, cert.issueDate, cert.certificateId);
  // }
  ```

- [ ] Transfer kısıtlaması (opsiyonel)
  ```solidity
  // function _beforeTokenTransfer(...) internal override {
  //     // Sertifikalar transfer edilemez
  //     require(false, "Certificates are non-transferable");
  // }
  // veya
  // Transfer'e izin ver ama sadece owner'a
  ```

- [ ] Metadata template oluşturma
  ```json
  // metadata-template.json
  // {
  //     "name": "{{courseName}} Certificate",
  //     "description": "Certificate for {{studentName}}",
  //     "image": "https://example.com/certificate.png",
  //     "attributes": [
  //         {"trait_type": "Student", "value": "{{studentName}}"},
  //         {"trait_type": "Course", "value": "{{courseName}}"},
  //         {"trait_type": "Issue Date", "value": "{{issueDate}}"},
  //         {"trait_type": "Certificate ID", "value": "{{certificateId}}"}
  //     ]
  // }
  ```

- [ ] Deploy ve test
  ```bash
  // npx hardhat compile
  // npx hardhat run scripts/deploy-certificate.js --network sepolia
  // Mint bir sertifika
  // getCertificate() ile bilgileri kontrol et
  ```

- [ ] project-documentation.md oluşturma
  ```markdown
  // Sertifika NFT Projesi
  // - Amaç: Blockchain üzerinde sertifika verme
  // - Özellikler: Mint, görüntüleme, doğrulama
  // - Kullanım: Owner sertifika mint eder
  // - Gelecek iyileştirmeler: ...
  ```
