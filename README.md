# I AM LANNA — Recruitment Site

หน้าเว็บรับสมัครงานของแบรนด์ **I AM LANNA** (เสื้อผ้าผู้หญิงสไตล์ล้านนาประยุกต์ระดับพรีเมียม)
เปิดรับ 2 ตำแหน่งสำหรับ Premium LIVE Studio:

1. **Live Streamer / Live Host** — ผู้ดำเนินรายการไลฟ์สด นำเสนอและรีวิวเสื้อผ้าหน้ากล้อง
2. **Studio General Manager / Supervisor** — บริหารความเรียบร้อยของสตูดิโอ ดูแลระบบเทคนิค และประสานงาน

## Tech

- Static single-page site — `index.html` (Tailwind CSS via CDN, Google Fonts, FontAwesome)
- รูปภาพ `.webp` ใน [`images/`](images/) (เพิ่มประสิทธิภาพการโหลด)
- ออกแบบ print/PDF (A4) มาในตัว — กด `Cmd/Ctrl + P` เพื่อบันทึกเป็น PDF
- Google Analytics 4 (gtag.js)

## Deploy

โฮสต์บน **Vercel** → https://iamlanna-site.vercel.app

```bash
vercel deploy --prod
```

## โครงสร้าง

```
.
├── index.html        # ทั้งหน้าเว็บ (มาร์กอัป + สไตล์ + สคริปต์)
└── images/           # รูปสตูดิโอและไลฟ์ (.webp)
```
