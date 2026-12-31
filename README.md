# someos

ระบบปฏิบัติการบน Linux ที่สร้างจาก source code ทีละโปรแกรม สำหรับ PC แบบ x86-64 ที่เปิดเครื่องด้วย UEFI

## ดาวน์โหลด

ไฟล์ทั้งหมดอยู่ในหน้า [Releases](https://github.com/soinso/someos/releases)

| Release | ข้างในมี |
| --- | --- |
| `v` ตามด้วยเลขรุ่น | ตัวระบบ (`system.img`), ลายเซ็นสำหรับตรวจ (`release.toml` และ `release.sig`), เครื่องมือที่ลงเพิ่มได้ (`.tool`) และวิธีสร้าง (`recipes.tar.xz`) |
| `sources` | source code ของโปรแกรมจากผู้เขียนรายอื่นทุกตัวที่อยู่ในระบบและในเครื่องมือ |

เครื่องที่มี someos อยู่แล้วจะดาวน์โหลดและตรวจไฟล์ให้เอง

```sh
some update check
some update install
some tool install git
```

## วิธีสร้าง

ใน `recipes.tar.xz` มี 3 folder

1. `recipes` บอกที่มา รุ่น และ checksum ของ source แต่ละตัว (`sources.toml`) กับขั้นตอนการสร้าง ซึ่งทำตามลำดับ `cross`, `temp`, `setup`, `base` และ `extra`
2. `patches` คือส่วนที่แก้จากต้นฉบับ
3. `kernel` คือการตั้งค่าของ Linux

ขั้นตอนของแต่ละโปรแกรม (`steps`) เป็นคำสั่ง bash ที่ทำใน folder ของ source หลังแก้ด้วย patch แล้ว ระหว่างนั้นไม่มี network ให้ใช้ ตัวแปรที่ใช้ในขั้นตอนมีดังนี้

| ตัวแปร | ความหมาย |
| --- | --- |
| `$OUT` | folder ที่เก็บผลลัพธ์ |
| `$SRC` | folder ที่เก็บ source ทั้งหมด |
| `$V` | รุ่นของโปรแกรม |
| `$JOBS` | จำนวนงานที่ทำพร้อมกัน |
| `$ROOT` | ระบบที่สร้างไปแล้ว ใช้ใน `cross` และ `temp` ส่วนขั้นหลังจากนั้นทำอยู่ข้างในระบบนี้ |
| `$TOOLS` | compiler ตัวแรก ใช้ใน `cross` และ `temp` |
| `$TARGET` | `x86_64-someos-linux-gnu` ใช้ใน `cross` และ `temp` |
| `$CFLAGS` | `-O2 -pipe -fhardened -Wno-hardened` หรือ `-O2 -pipe` ใน `setup` และโปรแกรมที่มี `plain = true` |

library ที่โปรแกรมภาษา Rust และ Go ใช้อยู่ใน release `sources` เช่นกัน ในไฟล์ที่มี `crates` หรือ `vendor` ในชื่อ

## เงื่อนไขการใช้

โปรแกรมแต่ละตัวเป็นของผู้เขียนโปรแกรมนั้น และใช้ได้ตามเงื่อนไขที่อยู่ใน source code ของมัน วิธีสร้างและ patch ใช้เงื่อนไขเดียวกับโปรแกรมที่เกี่ยวข้อง
