# Sử dụng Node.js 20 phiên bản Alpine để giảm dung lượng image
# Haihs: undici cần Node 22.19 trở lên - start
# đóng code cũ
# FROM node:20-alpine
FROM node:22-alpine
# Haihs: undici cần Node 22.19 trở lên - end

# Cài đặt các thư viện cần thiết cho Prisma (openssl)
RUN apk add --no-cache openssl

# Thiết lập thư mục làm việc trong container
WORKDIR /app

# Sao chép file định nghĩa dependencies
COPY package*.json ./

# Cài đặt các dependencies (chỉ các dependency cần thiết cho production)
# Haihs: cần Prisma CLI trong image để tạo bảng - start
# đóng code cũ
# RUN npm install --production
RUN npm ci --legacy-peer-deps
# Haihs: cần Prisma CLI trong image để tạo bảng - end

# Sao chép thư mục prisma và generate Prisma Client
COPY prisma ./prisma
RUN npx prisma generate

# Sao chép toàn bộ mã nguồn vào container
COPY . .

# Mở cổng 3000 (cổng mặc định của ứng dụng backend)
EXPOSE 3000

# Lệnh chạy ứng dụng khi container khởi động
CMD ["npm", "start"]
