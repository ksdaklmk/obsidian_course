---
type: moc
tags:
  - index/moc
  - tech/coding
created_date: 2026-06-07
---

# 💻 Coding MOC (Map of Content)

ยินดีต้อนรับสู่สถานีความรู้ด้านคอมพิวเตอร์และการเขียนโปรแกรม 🚀
ที่นี่ใช้สำหรับจัดเก็บไอเดีย เทคนิค ตัวอย่างโค้ด (Snippets) และบันทึกปัญหาที่ได้เรียนรู้จากการทำงาน

---

## 🌐 ภาษาและเทคโนโลยี (Languages & Technologies)
* **Python:** [[Python Programming MOC]] *(ลองสร้างโน้ตนี้เพื่อเก็บความรู้ Python)*
* **JavaScript/TypeScript:** [[JavaScript MOC]]
* **Database & SQL:** [[SQL & Databases MOC]]

---

## 📝 บันทึกความรู้ย่อยที่พบบ่อย (Snippets & Technical Notes)
* [[Git Cheat Sheet]] - คำสั่ง Git ที่ใช้เป็นประจำ
* [[API Integration Best Practices]] - แนวทางการเชื่อมต่อ API ให้ปลอดภัยและรวดเร็ว

---

## 📁 ความเชื่อมโยงกับโปรเจกต์งาน (Active Coding Projects)
ลิงก์ไปยังโปรเจกต์จริงที่ใช้โค้ดเหล่านี้:
* [[Project - Auto Report Generator]] - สคริปต์ดึงข้อมูลจาก Excel มาสรุปผล
* [[Project - Web Scraper for Article Ideas]] - โค้ดดึงข้อมูลบทความจากเว็บ

---

## 💡 ตัวอย่างการจด Snippet โค้ดใน Obsidian
คุณสามารถใช้ Code Block เพื่อเก็บตัวอย่างสคริปต์ได้ เช่น:

```python
# ตัวอย่าง: สคริปต์อ่านไฟล์ Excel ด้วย Pandas
import pandas as pd

def load_data(file_path):
    df = pd.read_excel(file_path)
    print(f"โหลดข้อมูลเรียบร้อยแล้ว: {df.shape[0]} แถว")
    return df
```
*(ลิงก์ที่เกี่ยวข้อง: [[File_Name.xlsx]] - อ้างอิงไฟล์ Excel ตัวอย่างที่ใช้รันโค้ดนี้)*
