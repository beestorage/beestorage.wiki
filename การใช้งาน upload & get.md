[![thumbor logo](https://thumbor.readthedocs.io/en/latest/_images/logo-thumbor.png)][thumbor-url]

# วิธีการเขียนโปรแกรมเชื่อมต่อ

การเชื่อมต่อ ในส่วนของการ อัพโหลดรูปขึ้นระบบ และ การดึงรูปภาพไปใช้งาน เราได้ใช้ระบบในการเชื่อมต่อ สำหรับนักพัฒนาด้วย [**thumbor**][thumbor-url] มี [**Library support หลายภาษา**][thumbor-library-url] และ การใช้งาน ยังสะดวกมากอีกด้วย  

## การอัพโหลด อัพเดท ลบ รูป (Upload, Putting, Update, Delete)
กระบวนการทั้งหมดสำหรับการ อัพโหลด อัพเดท ลบ เราใช้ api ของตัว thumbor ช่วยในการจัดการให้ โดยสามารถใช้งานผ่าน [**Library**][thumbor-library-url] หรือ จะแบบ [**Hard code**][thumbor-upload-url] ก็ได้

### การอัพโหลดรูป

การอัพโหลด ใช้วิธีการ post รูปไปที่ `/image`
แล้วระบบ BeeStorage จะ return `Location` ใน HTTP header กลับมา เราจำเป็นต้องใช้ค่าใน `Location` สำหรับการ **ดึงรูป แก้ไขรูป หรือ ลบรูป**

[**อ่านเพิ่มเติม จากเอกสารของ thumbor**][thumbor-upload-url]


### ทดสอบการใช้ช้งานผ่าน curl และ wget

- ทดสอบ upload รูปผ่าน curl ด้วยคำสั่ง

  ```shell
  curl -i -H "Content-Type: image/jpeg" -XPOST http://11.0.0.164:9000/image --data-binary "@/mnt/img.jpg"                                               HTTP/1.1 100 (Continue)

  HTTP/1.1 201 Created
  Date: Thu, 07 Dec 2017 04:39:18 GMT
  Content-Length: 0
  Content-Type: text/html; charset=UTF-8
  Location: /image/c4ba387492864969b1e46591698cbc1b/image.jpg
  Server: TornadoServer/4.5.2
  ```

- สามารถทดสอบ download ด้วย wget

  ```shell
  wget http://11.0.0.164:9000/image/c4ba387492864969b1e46591698cbc1b -O testdownload.jpg
  --2017-12-07 11:40:11--  http://11.0.0.164:9000/image/c4ba387492864969b1e46591698cbc1b
  Connecting to 11.0.0.164:9000... connected.
  HTTP request sent, awaiting response... 200 OK
  Length: 265284 (259K) [image/jpeg]
  Saving to: ‘testdownload.jpg’

  testdownload.jpg                             100%[==============================================================================================>] 259.07K  --.-KB/s    in 0.004s

  2017-12-07 11:40:11 (69.0 MB/s) - ‘testdownload.jpg’ saved [265284/265284]
  ```

## [การใช้งานด้วย Library][thumbor-library-url]

Ref: **thumbor: https://thumbor.readthedocs.io**

[postman-url]: https://www.getpostman.com/
[thumbor-url]: https://thumbor.readthedocs.io
[thumbor-filter-url]: https://thumbor.readthedocs.io/en/latest/filters.html
[thumbor-library-url]: https://thumbor.readthedocs.io/en/latest/libraries.html?highlight=library
[thumbor-upload-url]: https://thumbor.readthedocs.io/en/latest/how_to_upload_images.html?highlight=upload
