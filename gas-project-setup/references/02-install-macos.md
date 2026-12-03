# ขั้นที่ 2 ติดตั้งโปรแกรมบน macOS

เส้นทางนี้เป็นเส้นทางรอง ผู้เขียนสกิลทดสอบเส้นทาง Windows เป็นหลัก ถ้าผลที่เห็นต่างจากที่บอก ให้ยึดข้อความบนหน้าจอและตรวจเอกสารของแต่ละโปรแกรม

## 2.1 เปิด Terminal

กด Command + Space พิมพ์ Terminal แล้วกด Enter

## 2.2 ติดตั้ง Homebrew (ตัวจัดการโปรแกรม)

หากพิมพ์ `brew --version` แล้วเห็นเลขเวอร์ชัน ให้ข้ามไป หากไม่มี ให้ทำตามคำสั่งติดตั้งที่หน้า brew.sh (คัดลอกคำสั่งจากหน้าเว็บทางการเท่านั้น) แล้วปิดและเปิด Terminal ใหม่

## 2.3 ติดตั้งโปรแกรม

```bash
brew install node git gh
brew install --cask visual-studio-code
npm install -g @google/clasp
```

หาก brew ติดตั้ง Node.js รุ่นที่ต่ำกว่า 22 ให้ตรวจรุ่น LTS ที่ nodejs.org และใช้ตัวติดตั้งทางการแทน

## 2.4 ตรวจสอบเวอร์ชัน

```bash
node -v
npm -v
git --version
gh --version
clasp --version
```

ผลที่ควรเห็น: ทุกคำสั่งแสดงเลขเวอร์ชัน และ node -v ขึ้นต้นด้วย v22 หรือสูงกว่า

ขั้นที่ 3 เป็นต้นไปใช้คำสั่งเดียวกับ Windows ต่างกันที่เส้นทางโฟลเดอร์ เช่น ใช้ `mkdir -p ~/dev` และ `cd ~/dev` แทน `C:\dev` และสร้าง .gitignore ด้วยคำสั่ง

```bash
printf '.clasprc.json\nnode_modules/\n.env\n*.log\n' > .gitignore
```
