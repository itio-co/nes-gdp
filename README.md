# NES GDP — ข้อเสนอการออกแบบเกม Never Ending Story

repo นี้เก็บ **GDP (Game Design Proposal)** ของเกม Never Ending Story แยกจาก repo โค้ด
([itio-co/Kido-Game-Hub](https://github.com/itio-co/Kido-Game-Hub)) เพื่อให้กลุ่มคนรีวิวและผู้ใช้ GDP แยกจากทีมโค้ดได้

## GDP คืออะไร

GDP คือข้อเสนอหรือมติด้านการออกแบบเกม (คล้าย ADR แต่เป็นเรื่องดีไซน์) ใช้ตกลงว่าจะเพิ่มหรือเปลี่ยนอะไรในเกม ก่อนลงมือเขียนโค้ด
GDP ต่างจาก `GDD.md` ของแต่ละโมดูล: GDD บอกว่าโมดูลทำอะไรอยู่ตอนนี้ ส่วน GDP เสนอการเปลี่ยนแปลงและบันทึกการตัดสินใจ

## กติกา

- **เลข GDP = เลข PR** GDP-0001 คือ PR #1, GDP-0002 คือ PR #2 ไล่ไปเรื่อยๆ (ใช้เลขสี่หลัก เช่น PR #17 คือ GDP-0017)
- **หนึ่ง GDP ต่อหนึ่ง PR** PR เพิ่มโฟลเดอร์ของ GDP นั้นเพียงอันเดียว
- **แก้ไขคือ commit บน PR เดิม** ไม่เปิด PR ใหม่สำหรับ revision ของ GDP เดิม
- **พูดคุยกันใน comment ของ PR** คอมเมนต์ทีละบรรทัดได้เลย
- **merge หรือ close ตามคำตัดสินของ Sanguansak** ยอมรับ (accept) = merge, ปฏิเสธ (reject) = close
- ห้ามเปิด issue ใน repo นี้ เพื่อไม่ให้เลข PR กับเลข GDP เลื่อนไม่ตรงกัน
- เปลี่ยน `status` เฉพาะเมื่อ Sanguansak สั่งชัดเจนเท่านั้น

## โครงสร้างโฟลเดอร์

```
gdp/
  GDP-NNNN-<slug>/
    GDP-NNNN-<slug>.md     # ตัว proposal (มีไฟล์เดียวต่อโฟลเดอร์)
    <ไฟล์ประกอบ>.md          # เช่น storyboard-case-02.md ใน GDP-0010
```

ไฟล์ประกอบวางคู่กับ proposal ในโฟลเดอร์เดียวกัน ลิงก์ข้าม GDP ใช้ relative link เช่น
`../GDP-0010-the-seventh-drawer/GDP-0010-the-seventh-drawer.md`

## Frontmatter

```yaml
---
id: GDP-0002
title: ชื่อข้อเสนอ
type: minigame              # minigame | event | episode | mode | system
status: proposed            # proposed | accepted | rejected | implemented | superseded
superseded_by:              # GDP-NNNN ต้องใส่เมื่อ status เป็น superseded
modules: [event-core]       # โมดูลที่เกี่ยวข้อง
gdd_modules: []             # GDD ที่ proposal ที่ accepted แล้วจะเปลี่ยน
source_wish_ids: []
target_version: 1.0.0
author: ชื่อผู้เขียน
created: 2026-12-05T14:35:00+07:00
seed_rev: 1                 # เพิ่มทุกครั้งที่แก้เนื้อหาที่ต้อง seed ลงเกม
uses: []                    # GDP ที่ GDP นี้ใช้
used_by: []                 # GDP ที่ใช้ GDP นี้
pr_url: https://github.com/itio-co/nes-gdp/pull/2   # PR ของ GDP นี้ (เลขเท่ากับเลข GDP)
kido_story: https://gitlab.com/itio-io/kido-brain/-/tree/...   # story ใน kido-brain
kido_impl:                  # story สำหรับลงมือทำ (มีเฉพาะ GDP ที่เริ่มทำแล้ว)
---
```

| ฟิลด์ | ความหมาย |
|---|---|
| `pr_url` | PR ของ GDP นี้ใน repo นี้ |
| `kido_story` | story ใน kido-brain ที่เก็บ catalog |
| `kido_impl` | story สำหรับ implement โดยเฉพาะ |
| `seed_rev` | เลข revision สำหรับ seed ลงฐานข้อมูลเกม |
| `type` | ประเภท: minigame, event, episode, mode หรือ system |
| `status` | สถานะ: proposed, accepted, rejected, implemented หรือ superseded |
