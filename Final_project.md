# ความสามารถของ Application
1. สามาลงชื่อเข้าใช้บริการได้
2. สามารถสมัครสมาชิกได้
3. สามารถลงชื่อเข้าใช้บริการด้วยบัญชี facebook ได้
4. สามารถแก้ไขข้อมูลส่วนตัวได้
5. สามารถแสดงประวัติการสุ่มรายการอาหารได้
6. สามารถลบประวัติการสุ่มรายการอาหารได้
7. สามารถแชร์ประวัติการสุ่มรายการอาหารได้
8. สามารถเพิ่มรายการอาหารได้
9. สามารถลบรายการอาหารได้
10. สามารถเลือกรายการอาหารที่จะสุ่มได้
11. สามารถสุ่มรายการอาหารได้

# การออกแบบหน้าจอ หรือ User Interface ในแต่ละหน้าของ Application
### Theme ของ Application จะเป็นโทนขาวเทา เหตุผลคือ จะทำให้ตัวรูปภาพของอาหารดูชัดเจนและสีของรูปภาพจะช่วยทำให้ Application ดูมีสีสันสวยงามมากยิ่งขึ้น
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/24271043_1669059539813003_1402347416_o.png?alt=media&token=1003cfa7-cb57-4a9b-b912-d2086e68980b" width="40%">
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/24251254_1669040913148199_752730506_o.png?alt=media&token=3cbe738e-c526-4e3d-83c1-d78047ef9414" width="40%">
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/24251187_1669040919814865_1792852445_o.png?alt=media&token=43174ea9-96c2-4105-8b32-189aa02ceba6" width="40%">
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/24251137_1669040776481546_1044617004_o.png?alt=media&token=15a9e1d0-22aa-4bc6-8184-b75335a815fe" width="40%">
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/24251045_1669040903148200_1838101849_o%20-%20Copy.png?alt=media&token=36fc2487-a415-474c-af9a-5ed455dd2167" width="40%">
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/24271459_1669040883148202_1458620174_o.png?alt=media&token=fbb0cb98-03e1-42a8-8410-cfdbee6200cb" width="40%">
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/24321996_1669040876481536_2057682209_o.png?alt=media&token=5e7894d4-d74d-4724-9507-56e88532093f" width="40%">
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/24250873_1669040833148207_2004273796_o%20-%20Copy.png?alt=media&token=05357c2f-be8d-4f54-aa53-c9711bc044f3" width="40%">
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/24281546_1669040829814874_1990668072_o.png?alt=media&token=47a8afcf-d93c-4673-8bb5-1a3f025af382" width="40%">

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
### Facebook Login API
* ใช้ในการ Login ด้วย Facebook Account และดึงข้อมูลของ User

            loginButton.registerCallback(mCallbackManager, new FacebookCallback<LoginResult>() {
            @Override
            public void onSuccess(LoginResult loginResult) {
                connectionWithFacebook();
            }

            @Override
            public void onCancel() {
                Toast.makeText(SignInActivity.this, "onCancel", Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onError(FacebookException exception) {
                LoginManager.getInstance().logOut();
                Toast.makeText(SignInActivity.this, String.valueOf(exception), Toast.LENGTH_SHORT).show();

            }
        });
### ผลการทดสอบ
<img src="https://firebasestorage.googleapis.com/v0/b/eatalldaydb.appspot.com/o/testing%20result%20v4.PNG?alt=media&token=a842d107-8f1e-4887-b36b-5d5ed468c524">

### Play Store 
* https://play.google.com/store/apps/details?id=com.tiwipabmin.eatallday&hl=en

# Link ของ VDO สำหรับการนำเสนอผลงาน
## https://www.youtube.com/watch?v=cG95q8CRdhY&t=27s
# Link ของไฟล์ APK
## https://github.com/tiwipabmin/final_project_android/releases/download/eatAllDay_v1.0/eatAllDay_v1.0.apk
# ชุดการทดสอบว่าผลการทดสอบเป็นอย่างไรบ้าง ?



