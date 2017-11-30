# ความสามารถของ Application
* สามาลงชื่อเข้าใช้บริการได้
* สามารถสมัครสมาชิกได้
* สามารถลงชื่อเข้าใช้บริการด้วยบัญชี facebook ได้
* สามารถแก้ไขข้อมูลส่วนตัวได้
* สามารถแสดงประวัติการสุ่มรายการอาหารได้
* สามารถลบประวัติการสุ่มรายการอาหารได้
* สามารถแชร์ประวัติการสุ่มรายการอาหารได้
* สามารถเพิ่มรายการอาหารได้
* สามารถลบรายการอาหารได้
* สามารถเลือกรายการอาหารที่จะสุ่มได้
* สามารถสุ่มรายการอาหารได้

# การออกแบบหน้าจอ หรือ User Interface ในแต่ละหน้าของ Application
### Theme ของ Application จะเป็นโทนขาวเทา เหตุผลคือ จะทำให้ตัวรูปภาพของอาหารดูชัดเจนและสีของรูปภาพจะช่วยทำให้ Application ดูมีสีสันสวยงามมากยิ่งขึ้น
* หน้าลงชื่อเข้าใช้บริการ
* หน้าสมัครสมาชิก
* หน้ากระดานแสดงประวัติส่วนตัวกับแสดงประวัติการสุ่มรายการอาหาร
* หน้าห้องครัว
* หน้าสุ่มรายการอาหาร
* หน้าเลือกรายการอาหารก่อนทำการสุ่ม
* หน้าแก้ไขข้อมูลรายการอาหาร

# APIs ที่ใช้งานประกอบไปด้วย
### URL 
* https://eatalldaydb.firebaseio.com
### GET
#### Ex. User request
##### https://eatalldaydb.firebaseio.com/user/c0bFYZKjDPgDIM3Ku9sywgG3BQ32.json
#### Ex. User response
##### {
    "description": "Eat all day.",
    "email": "test@test.com",
    "facebook": "test facebook",
    "image": "https://upload.wikimedia.org/wikipedia/en/thumb/c/ce/User-info.svg/1024px-User-info.svg.png",
    "name": "test",
    "userId": "c0bFYZKjDPgDIM3Ku9sywgG3BQ32"
}
#### Ex. Food request
##### https://eatalldaydb.firebaseio.com/food/-L-Bn6cpSV66763E_FJy.json
#### Ex. Food response
#### {
    "amount": 1,
    "cost": 40,
    "currency": "บาท",
    "description": "",
    "id": "-L-Bn6cpSV66763E_FJy",
    "image": "https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/menuImages%2F-L-Bn6cpSV66763E_FJy?alt=media&token=aabd31c8-7a65-4bd9-b376-1116795042d0",
    "name": "ส้มตำปูปลาร้า",
    "unit": "จาน",
    "userId": "1647066165345674"
}
#### Ex. History request
##### https://eatalldaydb.firebaseio.com/history/-L-AFzhdbRV0dF_RlzSl.json
#### Ex. History response
##### {
    "amount": 1,
    "cost": 50,
    "currency": "บาท",
    "date": "30/11/2017 11:51 AM",
    "foodImage": "https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/menuImages%2F-L-AFGz18fHPX9lBAKIs?alt=media&token=678d1927-006c-43a1-a379-caa0a2174c21",
    "foodName": "ส้มตำปูปลาร้า.",
    "hisId": "-L-AFzhdbRV0dF_RlzSl",
    "historyName": "เลือกไม่ถูกเลยอะ.",
    "type": "food",
    "unit": "จาน",
    "userId": "1647066165345674"
}
### DELETE
#### Ex. User request
##### https://eatalldaydb.firebaseio.com/user/jg3LhEDBbXXF96QwjAmzUduK11j1.json
#### Ex. User response
##### null
#### Ex. Food request
##### https://eatalldaydb.firebaseio.com/food/-L-Bn6cpSV66763E_FJy.json
#### Ex. Food response
##### null
#### Ex. History request
##### https://eatalldaydb.firebaseio.com/history/-L-AFzhdbRV0dF_RlzSl.json
#### Ex. History response
##### null
### 
# Link ของ VDO สำหรับการนำเสนอผลงาน
# Link ของไฟล์ APK
# ชุดการทดสอบว่าผลการทดสอบเป็นอย่างไรบ้าง ?
### ผลการทดสอบ
#### https://www.picz.in.th/image/db2Ty2



