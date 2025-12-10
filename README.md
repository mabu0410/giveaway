# Giveaway & Connect - Landing Page

Landing page cho nền tảng kết nối sẻ chia GIVEAWAY & CONNECT.

## 🚀 Deploy lên Vercel

### Cách 1: Deploy bằng Vercel CLI (Khuyến nghị)

1. **Cài đặt Vercel CLI** (nếu chưa có):
   ```bash
   npm install -g vercel
   ```

2. **Đăng nhập Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy**:
   ```bash
   vercel
   ```
   
   Lần đầu tiên, Vercel sẽ hỏi một số câu hỏi:
   - Set up and deploy? → **Y**
   - Which scope? → Chọn tài khoản của bạn
   - Link to existing project? → **N** (lần đầu)
   - Project name? → Nhập tên project (ví dụ: `giveaway-connect`)
   - Directory? → **.** (thư mục hiện tại)
   - Override settings? → **N**

4. **Deploy production**:
   ```bash
   vercel --prod
   ```

### Cách 2: Deploy qua GitHub

1. **Tạo repository trên GitHub**:
   - Tạo repo mới trên GitHub
   - Push code lên GitHub:
     ```bash
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git remote add origin <your-github-repo-url>
     git push -u origin main
     ```

2. **Kết nối với Vercel**:
   - Truy cập [vercel.com](https://vercel.com)
   - Đăng nhập bằng GitHub
   - Click "Add New Project"
   - Import repository vừa tạo
   - Vercel sẽ tự động detect và deploy

### Cách 3: Deploy trực tiếp (Drag & Drop)

1. Truy cập [vercel.com](https://vercel.com)
2. Đăng nhập
3. Click "Add New Project"
4. Chọn "Deploy" → "Browse"
5. Chọn thư mục `Web_LandingPage`
6. Click "Deploy"

## 📁 Cấu trúc Project

```
Web_LandingPage/
├── index.html          # Trang chủ
├── styles.css          # Styles
├── script.js           # JavaScript
├── logo.jpg            # Logo
├── logo.svg            # Logo SVG
├── Look Deep Into Nature.mp4  # Video giới thiệu
├── vercel.json         # Cấu hình Vercel
└── README.md           # File này
```

## 🌐 Sau khi deploy

Website sẽ có URL dạng: `https://your-project-name.vercel.app`

Bạn có thể:
- Thêm custom domain trong Vercel dashboard
- Cấu hình environment variables nếu cần
- Xem logs và analytics

## 📝 Lưu ý

- Video file `Look Deep Into Nature.mp4` khá lớn, có thể mất thời gian upload
- Vercel có giới hạn file size, nếu video quá lớn (>100MB), nên upload lên CDN khác (như Cloudinary, AWS S3) và link vào
- Đảm bảo tất cả assets (images, videos) đều trong thư mục project

