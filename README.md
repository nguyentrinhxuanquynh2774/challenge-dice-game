# ĐỒ ÁN CHALLENGE 3: DICE GAME

## Introduction

Dự án này là lời giải cho **Challenge 3: Dice Game** thuộc hệ sinh thái **SpeedRunEthereum**.  
Bài tập tập trung vào việc phân tích và khai thác **cơ chế sinh số ngẫu nhiên không an toàn** trong Smart Contract trên blockchain Ethereum.

Challenge này giúp hiểu rõ:
- Tính **deterministic** của blockchain
- Vì sao **randomness on-chain** là vấn đề khó
- Cách kẻ tấn công có thể dự đoán kết quả nếu randomness được thiết kế sai

### Các tính năng đã hoàn thành

- **Phân tích cơ chế random:**  
  Xác định contract sử dụng các giá trị on-chain như `blockhash` và `block.timestamp` để sinh số ngẫu nhiên.

- **Dự đoán kết quả xúc xắc:**  
  Tái tạo chính xác thuật toán random trong frontend hoặc script để tính trước kết quả roll.

- **Luôn roll thắng:**  
  Chỉ gửi transaction khi kết quả dự đoán là số thắng, đảm bảo không thua.

- **Hoàn thành điều kiện challenge:**  
  Đạt đủ số lần thắng liên tiếp theo yêu cầu của Dice Game contract.

---

## Yêu cầu môi trường 

Để chạy dự án, máy tính cần cài đặt:
- **NodeJS** (v16.x hoặc mới hơn)
- **Yarn** (khuyến nghị)
- **Git**
- **Trình duyệt Chrome**
- **Ví MetaMask**

---

## Hướng dẫn chạy 

Mở **3 cửa sổ Terminal riêng biệt** và chạy các lệnh sau theo đúng thứ tự.

### Bước 1: Cài đặt thư viện và chạy Blockchain cục bộ (Hardhat Node)
```bash
yarn install
yarn chain
```
### Bước 3: Triển khai Smart Contract lên Localhost
```bash
yarn deploy
```
### Bước 4: Khởi chạy giao diện người dùng (Frontend)
```bash
yarn start
```
### Bước 5: Truy cập: http://localhost:3000 để tương tác.

## ⚙️ Cấu hình mạng & Triển khai (Deployment)

---

### Môi trường (Local)

- Dự án được cấu hình mặc định chạy trên **Hardhat local blockchain**.
- Cấu hình này nằm trong file `scaffold.config.ts`:

```ts
targetNetworks: [chains.hardhat]

