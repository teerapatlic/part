# ข้อสอบปลายภาคเรียน
วิชา: การเขียนโปรแกรมและระบบฐานข้อมูลสำหรับโรงงานอัจฉริยะ  
ระยะเวลา: 16 ชั่วโมง | คะแนนเต็ม: 100 คะแนน

## คำชี้แจง
1) ข้อสอบแบ่งออกเป็น 4 ส่วน โปรดทำทุกส่วนให้ครบถ้วน  
2) อนุญาตให้ใช้คอมพิวเตอร์และโปรแกรม Database Client (เช่น DBeaver, pgAdmin) และ Text Editor/IDE (เช่น VS Code)  
3) ห้ามใช้อินเทอร์เน็ต ยกเว้นการเข้าถึงเอกสารประกอบการสอนที่อาจารย์อนุญาต  
4) ให้ตั้งค่า Timezone เครื่องเป็น Asia/Bangkok และระบุเวลาเป็นรูปแบบ ISO 8601  
5) ให้ส่งไฟล์คำตอบเป็นโครงสร้างโฟลเดอร์ดังนี้
   - /answers/section1.md — คำตอบอัตนัยสั้น
   - /answers/section2/er_diagram.(png|pdf|drawio) + er_notes.md — ERD และคำอธิบาย
   - /answers/section3.sql — คำสั่ง SQL ทั้งหมดในส่วนที่ 3 (เรียงตามข้อ)
   - /answers/section4/flask_server.py และ /answers/section4/esp32.py — โค้ดที่เติม TODO แล้ว
6) ให้ตรวจสอบว่า SQL และโค้ดสามารถรันได้จริงในสภาพแวดล้อมที่กำหนด (PostgreSQL 13+; Python 3.10+; MicroPython บน ESP32)
7) เขียนคำตอบด้วยภาษาที่กระชับ ชัดเจน และตรวจตัวสะกดก่อนส่ง

---

## ส่วนที่ 1: ความเข้าใจหลักการและแนวคิด (20 คะแนน)
รูปแบบ: อัตนัยตอบสั้น (ข้อย่อยละ ~3–5 บรรทัด)

1. (5 คะแนน) จากภาพสถาปัตยกรรม Smart Factory Data Pipeline (ESP32 → Python Server → Database) อธิบายบทบาทและหน้าที่ของแต่ละส่วนประกอบอย่างสังเขป
2. (5 คะแนน) เหตุผลที่ต้องมีตาราง sensor_logs แยกต่างหาก แทนการเพิ่มคอลัมน์ temperature, humidity ลงในตาราง machines โดยตรง อธิบายลักษณะข้อมูลและผลของการออกแบบ
3. (5 คะแนน) อธิบายความแตกต่างของ INNER JOIN และ LEFT JOIN พร้อมยกตัวอย่างสถานการณ์ในโรงงานที่เหมาะกับการใช้ LEFT JOIN
4. (5 คะแนน) ในสคริปต์ Python ที่ใช้ Flask, JSON และ HTTP POST มีบทบาทสำคัญอย่างไรในการรับข้อมูลจาก ESP32

---

## ส่วนที่ 2: การออกแบบฐานข้อมูล (20 คะแนน)
รูปแบบ: โจทย์สถานการณ์และออกแบบ E-R Diagram

### โจทย์สถานการณ์
โรงงานต้องการติดตาม “การจัดการวัตถุดิบ (Raw Materials)” และ “ซัพพลายเออร์ (Suppliers)” โดยมีข้อกำหนด:
- จัดเก็บข้อมูลซัพพลายเออร์: รหัส, ชื่อบริษัท, ข้อมูลติดต่อ
- จัดเก็บข้อมูลวัตถุดิบ: รหัส, ชื่อวัตถุดิบ, หน่วยนับ (กิโลกรัม/ชิ้น/ลิตร ฯลฯ)
- ความสัมพันธ์: ซัพพลายเออร์ 1 รายส่งวัตถุดิบได้หลายชนิด และวัตถุดิบ 1 ชนิดมีซัพพลายเออร์ได้หลายราย (M:N)
- ต้องมี “บันทึกการรับวัตถุดิบ (Receiving Logs)” ระบุ: ใครส่งอะไร ปริมาณเท่าใด วันที่และเวลาใด

### งานที่ต้องส่ง
- วาด E-R Diagram ที่สมบูรณ์ พร้อมระบุ Entities, Attributes, Primary Keys, Foreign Keys และ Cardinality ชัดเจน
- อนุญาตให้เสนอข้อสมมติ (assumptions) เพิ่มเติม โดยต้องจดบันทึกใน er_notes.md

> หมายเหตุ: หากต้องการ คุณสามารถแนบ DDL ที่ออกแบบเองใน er_notes.md เพื่อแสดงความเข้าใจเชิงปฏิบัติ (ไม่บังคับ แต่ได้คะแนนเสริม)

---

## ส่วนที่ 3: การจัดการและวิเคราะห์ข้อมูลด้วย SQL (30 คะแนน)
รูปแบบ: ปฏิบัติการเขียน SQL จากสคีมาที่กำหนด

### สคีมาที่ใช้ในการทดสอบ (ให้รันสร้างก่อนทำข้อ)
```sql
-- สร้างตาราง
CREATE TABLE IF NOT EXISTS machines (
  machine_id   INT PRIMARY KEY,
  machine_name TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS shifts (
  shift_id   INT PRIMARY KEY,
  shift_name TEXT NOT NULL  -- เช่น 'เช้า', 'บ่าย', 'ดึก'
);

CREATE TABLE IF NOT EXISTS production_events (
  event_id               INT PRIMARY KEY,
  machine_id_fk          INT NOT NULL REFERENCES machines(machine_id),
  shift_id_fk            INT NOT NULL REFERENCES shifts(shift_id),
  start_time             TIMESTAMP NOT NULL,
  end_time               TIMESTAMP NOT NULL,
  ideal_cycle_time_sec   NUMERIC(10,2) NOT NULL,
  parts_produced         INT NOT NULL
);

-- ข้อมูลตัวอย่างขั้นต่ำ
INSERT INTO machines (machine_id, machine_name) VALUES
  (1, 'CNC-01'), (2, 'CNC-02'), (3, 'Press-01'), (4, 'Lathe-01')
ON CONFLICT DO NOTHING;

INSERT INTO shifts (shift_id, shift_name) VALUES
  (1, 'เช้า'), (2, 'บ่าย'), (3, 'ดึก')
ON CONFLICT DO NOTHING;

INSERT INTO production_events (event_id, machine_id_fk, shift_id_fk, start_time, end_time, ideal_cycle_time_sec, parts_produced) VALUES
  (501, 1, 1, '2025-08-25 08:00:00', '2025-08-25 10:00:00', 2.50, 950),
  (502, 1, 2, '2025-08-25 14:00:00', '2025-08-25 16:00:00', 2.40, 1020),
  (503, 2, 1, '2025-08-25 09:00:00', '2025-08-25 11:00:00', 3.00, 600),
  (504, 2, 3, '2025-08-25 22:00:00', '2025-08-26 00:00:00', 3.10, 610),
  (505, 3, 2, '2025-08-25 15:00:00', '2025-08-25 18:00:00', 1.80, 1200),
  (506, 3, 3, '2025-08-26 00:30:00', '2025-08-26 03:30:00', 1.75, 1180),
  (507, 4, 1, '2025-08-25 07:30:00', '2025-08-25 09:30:00', 2.90, 700),
  (508, 4, 2, '2025-08-25 13:00:00', '2025-08-25 15:00:00', 2.85, 720)
ON CONFLICT DO NOTHING;
```

### ภารกิจ
1) (DML - 5 คะแนน) พบข้อผิดพลาด: event_id = 501 บันทึก parts_produced เป็น 950 แต่ค่าที่ถูกต้องคือ 985 เขียนคำสั่ง UPDATE เพื่อแก้ไข  
2) (JOIN - 10 คะแนน) สร้างรายงานแสดง “ชื่อเครื่องจักร, ชื่อกะการทำงาน, parts_produced” ของทุกเหตุการณ์การผลิต  
3) (GROUP BY / SUM - 10 คะแนน) แสดง “ชื่อเครื่องจักร, ผลรวมชิ้นงาน (parts_produced)” ของแต่ละเครื่องจักร  
4) (ท้าทาย - 5 คะแนน) หา “กะการทำงาน” ที่มี “ค่าเฉลี่ยจำนวนชิ้นงานต่อเหตุการณ์” สูงที่สุด (ผลลัพธ์ 1 แถว)

> ให้เขียนทุกคำตอบลงไฟล์ /answers/section3.sql ตามลำดับข้อ

---

## ส่วนที่ 4: การวิเคราะห์โค้ดและระบบเชิงบูรณาการ (30 คะแนน)

### 4.1 Python Flask Server
ให้พิจารณาโค้ดต่อไปนี้ และเติมคำสั่ง SQL ในส่วน TODO
```python
from flask import Flask, request, jsonify
import psycopg2

app = Flask(__name__)

@app.route('/api/vibration', methods=['POST'])
def log_vibration_data():
    data = request.get_json(force=True)
    machine_id = data['machine_id']
    vibration_level = data['vibration']

    conn = None
    try:
        conn = psycopg2.connect(  # TODO: เติมพารามิเตอร์การเชื่อมต่อ
            host='127.0.0.1', port=5432, dbname='smart_factory',
            user='exam_user', password='exam_password'
        )
        cur = conn.cursor()
        # TODO (ภารกิจ 4.1.1): เขียน SQL INSERT เพื่อบันทึก machine_id, metric_type='vibration', metric_value=vibration_level
        # ตัวอย่าง: sql = "INSERT INTO sensor_logs (machine_id_fk, metric_type, metric_value) VALUES (%s, %s, %s);"
        # cur.execute(sql, (machine_id, 'vibration', vibration_level))

        conn.commit()
        cur.close()
        return jsonify({"status": "success"}), 201
    except Exception as e:
        return jsonify({"status": "error", "message": str(e)}), 500
    finally:
        if conn is not None:
            conn.close()
```

> สมมติให้มีตาราง sensor_logs(machine_id_fk INT, metric_type TEXT, metric_value NUMERIC, created_at TIMESTAMP DEFAULT NOW())

### 4.2 MicroPython (ESP32)
เติมโค้ดในส่วน TODO ให้ payload เป็น JSON ถูกต้อง และส่งไปยัง Flask Server
```python
import network, urequests, ujson, time, random

SERVER_URL = "http://192.168.1.100:5000/api/vibration"
MACHINE_ID = 3

# สมมติว่าเชื่อมต่อ Wi‑Fi เรียบร้อยแล้ว

while True:
    vibration_value = random.uniform(1.0, 5.0)

    # TODO (ภารกิจ 4.2.1): สร้าง payload_dict และ json_payload
    # payload_dict = { ... }
    # json_payload = ujson.dumps(payload_dict)

    try:
        res = urequests.post(SERVER_URL, data=json_payload, headers={'Content-Type': 'application/json'})
        print("Server Response:", res.text)
        res.close()
    except Exception as e:
        print("Error sending data:", e)

    time.sleep(10)
```

### 4.3 คำถามอธิบาย (ยังคงเดิม)
1) (10 คะแนน) เติม SQL ใน 4.1 ให้สมบูรณ์  
2) (10 คะแนน) เติม payload_dict และ json_payload ใน 4.2 ให้สมบูรณ์  
3) (10 คะแนน) หาก ESP32 ส่งสำเร็จ แต่ฐานข้อมูลไม่พบข้อมูลใหม่ อธิบายสาเหตุที่เป็นไปได้ในฝั่ง Server และแนวทางตรวจสอบอย่างน้อย 2 แนวทาง

---

