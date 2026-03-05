# Functional Requirements: ระบบซื้อประกันพรบ.รถยนต์ CMI

## สารบัญ
0. [หน้าจอ Login - Active Directory Authentication (FN-000)](#0-หนาจอ-login---active-directory-authentication-fn-000)
1. [หน้าจอหลัก - Key Detail CMI (FN-001)](#1-หนาจอหลก---key-detail-cmi-fn-001)
2. [Modal: Search Agent (FN-002)](#2-modal-search-agent-fn-002)
3. [Modal: Search Client (FN-003)](#3-modal-search-client-fn-003)
4. [Modal: Search Car (FN-004)](#4-modal-search-car-fn-004)
5. [Button: Calculate Premium (FN-005)](#5-button-calculate-premium-fn-005)
6. [Button: Issue Policy (FN-006)](#6-button-issue-policy-fn-006)
7. [Button: Draft Policy (FN-007)](#7-button-draft-policy-fn-007)
8. [Modal: Long Name (FN-008)](#8-modal-long-name-fn-008)
9. [Button: Clear Data (FN-009)](#9-button-clear-data-fn-009)
10. [Modal: QR (FN-010)](#10-modal-qr-fn-010)
11. [Modal: Add Client - Company (FN-011)](#11-modal-add-client---company-fn-011)
12. [Modal: Add Client - Individual (FN-012)](#12-modal-add-client---individual-fn-012)
13. [Validation Rules](#13-validation-rules)

---

## 0. หน้าจอ Login - Active Directory Authentication (FN-000)

### 0.1 ข้อมูลการเข้าสู่ระบบ

#### FR-000-001: User AD (Active Directory Username)
- **Type**: Freetext
- **Max Length**: 50
- **Essential**: Required
- **Description**: ชื่อผู้ใช้งาน Active Directory ของ MSIG
- **Service**: Call Service loginAPI
- **มีผลต่อการคำนวณเบี้ย**: ไม่
- **Validation**:
  - ต้องกรอกข้อมูล (Required)
  - ความยาวไม่เกิน 50 ตัวอักษร
  - ต้องเป็น Username ที่มีอยู่ใน Active Directory ของ MSIG
  - รูปแบบ: ตัวอักษรภาษาอังกฤษและตัวเลข (Alphanumeric)

#### FR-000-002: Password
- **Type**: Password
- **Max Length**: 100
- **Essential**: Required
- **Description**: รหัสผ่าน Active Directory
- **Service**: Call Service loginAPI
- **มีผลต่อการคำนวณเบี้ย**: ไม่
- **Validation**:
  - ต้องกรอกข้อมูล (Required)
  - ความยาวไม่เกิน 100 ตัวอักษร
  - แสดงผลเป็นสัญลักษณ์ (*) เพื่อความปลอดภัย
  - ต้องตรงกับรหัสผ่านใน Active Directory ของ MSIG

#### FR-000-003: Button Login
- **Type**: Button
- **Essential**: Required
- **Description**: ปุ่มสำหรับเข้าสู่ระบบ
- **Service**: Call Service loginAPI
- **Validation**:
  - ต้องกรอก User AD และ Password ครบถ้วนก่อนคลิก
  - เรียก API loginAPI เพื่อ Verify กับ Active Directory ของ MSIG
  - หาก Authentication สำเร็จ: นำผู้ใช้เข้าสู่หน้าจอหลัก (FN-001)
  - หาก Authentication ล้มเหลว: แสดงข้อความ "ชื่อผู้ใช้งานหรือรหัสผ่านไม่ถูกต้อง"
  - นับจำนวนครั้งที่ Login ไม่สำเร็จ
  - หาก Login ไม่สำเร็จ 5 ครั้งติดต่อกัน: ล็อกบัญชีชั่วคราว 15 นาที
  - บันทึก Login Attempt ทั้งหมดใน Audit Log (IP Address, Timestamp, Status)

#### FR-000-004: Language Selection
- **Type**: Dropdown
- **Essential**: Optional
- **Description**: เลือกภาษาในการแสดงผล
- **มีผลต่อการคำนวณเบี้ย**: ไม่
- **Validation**:
  - ตัวเลือก: ภาษาไทย / English
  - Default: ภาษาไทย
  - เปลี่ยนภาษาทั้งหมดในระบบตามที่เลือก

#### FR-000-005: Error Handling
- **Type**: System Function
- **Description**: จัดการข้อผิดพลาดในการเข้าสู่ระบบ
- **Validation**:
  - แสดงข้อความแจ้งเตือนภายใน 500 มิลลิวินาที
  - หาก User AD หรือ Password ว่าง: แสดง "กรุณากรอกชื่อผู้ใช้งานและรหัสผ่าน"
  - หาก Authentication ล้มเหลว: แสดง "ชื่อผู้ใช้งานหรือรหัสผ่านไม่ถูกต้อง"
  - หาก Account ถูกล็อก: แสดง "บัญชีของคุณถูกล็อกชั่วคราว กรุณาลองใหม่ในอีก X นาที"
  - หากเชื่อมต่อ Active Directory ไม่ได้: แสดง "ไม่สามารถเชื่อมต่อกับระบบได้ กรุณาลองใหม่อีกครั้ง"
  - Response Time: ภายใน 3 วินาที

---

## 1. หน้าจอหลัก - Key Detail CMI (FN-001)

### 1.1 ข้อมูลพื้นฐาน

#### FR-001: เลขที่ใบคำขอ
- **Type**: Int
- **Max Length**: 8
- **Essential**: Required
- **Description**: ระบบ Default
- **มีผลต่อการคำนวณเบี้ย**: ไม่
- **Validation**:
  - ต้องเป็นตัวเลขเท่านั้น
  - ความยาวไม่เกิน 8 หลัก
  - ระบบสร้างอัตโนมัติ (Auto-generate)

#### FR-002: Combine VMI
- **Type**: Check Box
- **Essential**: Optional
- **มีผลต่อการคำนวณเบี้ย**: ไม่
- **Validation**:
  - สามารถเลือกหรือไม่เลือกได้

#### FR-003: Class CMI Long Period (CLP)
- **Type**: Check Box
- **Essential**: Optional
- **มีผลต่อการคำนวณเบี้ย**: ไม่
- **Validation**:
  - สามารถเลือกหรือไม่เลือกได้
  - เมื่อเลือก: ระยะเวลาคุ้มครองจะเปลี่ยนตามแผน CLP

#### FR-004: รหัสตัวแทน
- **Type**: Freetext
- **Max Length**: 8
- **Essential**: Required
- **Description**: กรอกรหัสตัวแทน หรือกดค้นหา
- **Modal**: FN-002 (Search Agent)
- **Service**: Call Service searchAgent
- **มีผลต่อการคำนวณเบี้ย**: ไม่
- **Validation**:
  - ต้องกรอกข้อมูล (Required)
  - ความยาวไม่เกิน 8 ตัวอักษร
  - ต้องเป็นรหัสตัวแทนที่มีอยู่ในระบบ
  - สามารถค้นหาจาก Modal FN-002

#### FR-005: ผู้เอาประกันภัย
- **Type**: Freetext
- **Max Length**: 8
- **Essential**: Required
- **Description**: กรอกรหัสตัวแทน หรือกดค้นหา
- **Modal**: FN-003 (Search Client)
- **Service**: Call Service searchClient
- **มีผลต่อการคำนวณเบี้ย**: ไม่
- **Validation**:
  - ต้องกรอกข้อมูล (Required)
  - ความยาวไม่เกิน 8 ตัวอักษร
  - ต้องเป็นรหัสลูกค้าที่มีอยู่ในระบบ
  - สามารถค้นหาจาก Modal FN-003
  - หากไม่มีในระบบ สามารถสร้างใหม่ผ่าน FN-011 หรือ FN-012

### 1.2 วันที่และระยะเวลาคุ้มครอง

#### FR-006: วันที่เริ่มคุ้มครอง
- **Type**: Date Picker
- **Essential**: Required
- **Description**: Default วันปัจจุบัน สามารถกรอกเองได้
- **มีผลต่อการคำนวณเบี้ย**: Yes
- **Validation**:
  - ต้องเลือกวันที่ (Required)
  - Default: วันที่ปัจจุบัน
  - สามารถเลือกวันที่ในอนาคตได้
  - ไม่สามารถเลือกวันที่ย้อนหลังได้
  - Format: DD/MM/YYYY
  - ต้องเป็นวันที่ที่ถูกต้อง

#### FR-007: วันสิ้นสุดความคุ้มครอง
- **Type**: Date Picker
- **Essential**: Required
- **Description**: Default วันปัจจุบัน บวกไป 1 ปี สามารถกรอกเองได้
- **มีผลต่อการคำนวณเบี้ย**: Yes
- **Validation**:
  - ต้องเลือกวันที่ (Required)
  - Default: วันที่เริ่มคุ้มครอง + 1 ปี
  - ต้องมากกว่าวันที่เริ่มคุ้มครอง
  - ระยะเวลาคุ้มครองต้องไม่เกิน 3 ปี
  - Format: DD/MM/YYYY
  - คำนวณระยะเวลาคุ้มครองอัตโนมัติ

#### FR-008: วันที่รับเงินจากลูกค้า
- **Type**: Date Picker
- **Essential**: Optional
- **มีผลต่อการคำนวณเบี้ย**: ไม่
- **Validation**:
  - สามารถเว้นว่างได้ (Optional)
  - หากกรอก: ต้องเป็นวันที่ที่ถูกต้อง
  - Format: DD/MM/YYYY
  - ไม่สามารถเลือกวันที่ในอนาคตได้

### 1.3 ข้อมูลรถยนต์

#### FR-009: ประเภทรถ
- **Type**: Dropdown
- **Essential**: Required
- **Description**: Non BEV and BEV ข้อมูลใน Dropdown แตกต่างกัน
- **Service**: Call Service carType
- **มีผลต่อการคำนวณเบี้ย**: Yes
- **Validation**:
  - ต้องเลือก (Required)
  - ตัวเลือก: Non BEV / BEV
  - เมื่อเลือก BEV: แสดงฟิลด์เพิ่มเติมสำหรับรถไฟฟ้า
  - มีผลต่ออัตราเบี้ยประกันภัย

#### FR-010: ลักษณะการใช้รถยนต์
- **Type**: Dropdown
- **Essential**: Required
- **มีผลต่อการคำนวณเบี้ย**: Yes
- **Validation**:
  - ต้องเลือก (Required)
  - ตัวเลือก: ส่วนบุคคล / รับจ้าง / อื่นๆ
  - มีผลต่ออัตราเบี้ยประกันภัย

#### FR-011: ชื่อรถยนต์ / รุ่น
- **Type**: Dropdown
- **Essential**: Required
