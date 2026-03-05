# PressReady Prototype (กดเข้าได้จริง)

โปรเจกต์นี้เป็น **working prototype** ของ PressReady:
- ฟอร์ม Briefing ตาม field ที่คุณกำหนด
- ปุ่ม Generate
- แสดงผลลัพธ์เป็นแท็บ (Likely / Tough / Follow-ups / Stress Tests / Talking Points / Themes)
- Export เป็น JSON

> เวอร์ชันนี้ใช้ **Mock AI** เพื่อให้รันได้ทันทีโดยไม่ต้องมี API Key  
> ถ้าคุณต้องการให้เป็น “AI จริง” (OpenAI/Claude) เราสามารถสลับ /api/generate ได้ภายหลัง

## 1) รันบนเครื่อง (ถ้ามี)
```bash
npm install
npm run dev
```
เปิด http://localhost:3000

## 2) ทำให้เป็น “ลิงก์ prototype” (แนะนำ: Vercel)
วิธีง่ายสุด (ไม่ต้องใช้ terminal):

1) สร้าง GitHub repo ใหม่ (เช่น pressready-prototype)
2) อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้เข้า repo
3) ไปที่ Vercel → New Project → Import Git Repository
4) กด Deploy

เสร็จแล้วคุณจะได้ลิงก์ประมาณ:
https://pressready-prototype.vercel.app

## 3) สลับเป็น AI จริง (Optional)
- เปลี่ยน logic ใน `app/api/generate/route.ts` ให้เรียก OpenAI/Claude
- เก็บ API key เป็น Environment Variable ใน Vercel (Settings → Environment Variables)

หากคุณต้องการ ผมสามารถให้ไฟล์เวอร์ชัน “AI จริง + Question Library Retrieval” ได้เลย
