Welcome to the Assignment-1 wiki!
## ติดตั้ง Jenkins
### 1. หน้าแรกติดตั้งโปรแกรมกด Next
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/1.png" width="500"><br>
### 2. เลือก Directory สำหรับติดตั้งโปรแกรม
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/2.png" width="500"><br>
### 3. เลือก Service as local or domain user แล้วใส่ account กับ password ของเครื่องคอมพิวเตอร์<br> แล้วกด "Test Credentials"
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/3.png" width="500"><br>
### 4. กรณีที่กดแล้วไม่ผ่านให้ไปที่ Local Security Policy
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/4.png" width="500"><br>
### 5. เลือก Local Policies -> User Rights Assignment -> Log on as a service -> Add User or Group <br>  -> พิม Username ของเครื่องคอมพิวเตอร์แล้วกด Check Names -> OK  
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/5.png" width="500"><br>
### 6. เมื่อใส่ถูกต้องจะขึ้นดังภาพจากนั้นกด Next
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/6.png" width="500"><br>
### 7. ใส่ Port ที่ต้องการรัน Jenkins แล้วกด Next
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/7.png" width="500"><br>
### 8. เลือก Path ไว้สำหรับติดตั้ง JAVA-jre แล้วกด Next
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/8.png" width="500"><br>
### 9. กด Next
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/9.png" width="500"><br>
### 10. กด Install
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/10.png" width="500"><br>
### 11. รอโปรแกรมทำการติดตั้ง
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/11.png" width="500"><br>
### 12. กด Finish
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/12.png" width="500"><br>
### 13. เข้าไปอ่านไฟล์ initialAdminPassword ตาม Path ตัวสีแดงดังภาพ แล้ว copy รหัสด้านในไฟล์นั้น<br>ใส่ในช่อง Adminstrator password แล้วกด Continue
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/13.png" width="500"><br>
### 14. เลือก Install suggested plugins
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/14.png" width="500"><br>
### 15. รอจนเสร็จ
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/15.png" width="500"><br>
### 16. สามารถเริ่มการใช้งาน Jenkins ได้โดยกด Start using Jenkins
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/16.png" width="500"><br><br><br>

## Pull-Code ดึงไฟล์จาก github เข้า Jenkins
### 1. สร้าง Item จากเมนู "New Item" ด้านซ้าย แล้วกรอกชื่อ Item ตามต้องการ จากนั้นเลือก Freestyle project
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/17.png" width="500"><br>
### 2. ในส่วนของ Source Code Management ติ๊กเลือก Git แล้วกรอก URL ของ Repository ที่ต้องการดึงไฟล์ <br> จากนั้นกำหนด Branch เป็น main แล้ว Save
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/18.png" width="500"><br>
### 3. กด Build Now เพื่อเริ่มรัน Item จากการตั้งค่าก่อนหน้า
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/19.png" width="500"><br>
### 4. สามารถดูไฟล์ที่ดึงมาได้ที่เมนู Workspace
<img src="https://github.com/thanawat4115/Assignment-1/blob/main/image_jenkins/21.png" width="500"><br>