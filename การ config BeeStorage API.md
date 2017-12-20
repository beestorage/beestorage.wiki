# การตั้งค่า BeeStorage API
BeeStorage ได้เลือกใช้ Library **Opensource thumbor** เป็น API เราสามารถตั้งค่าพารามิเตอร์ ได้ในไฟล์ **beestorage.yml** จะอยู่ในส่วนของ **service beestorage**

ข้อมูลการตั้งค่า BeeStorage API ภายในไฟล์ **beestorage.yml**
```yml
services:

  beestorage:
    image: lionants02/thumbormongodocker:1.3
    environment:
      - MONGO_STORAGE_SERVER_HOST=mongo_router  #กำหนดค่า IP mongoDB
      - MONGO_STORAGE_SERVER_PORT=27081         #Port mongoDB
      - MONGO_STORAGE_SERVER_DB=picture         #ชื่อ Database ที่จะใช้เก็บข้อมูลใน mongoDB
      - MONGO_STORAGE_SERVER_COLLECTION=imagefile #collectionใน mongoDB
      - UPLOAD_ENABLED=True                     #เปิดใช้การ Upload
      - UPLOAD_PUT_ALLOWED=True                 #เปิดใช้การ Update
      - UPLOAD_DELETE_ALLOWED=True              #เปิดใช้การ Delete
      - STORAGE_EXPIRATION_SECONDS=2592000      #แคช บน Server กำหนดอายุเป็นวินาที
      - MAX_WIDTH=0         #กำหนดความกว้างสุดของรูปที่ยอมรับ Upload
      - MAX_HEIGHT=0        #กำหนดความสูงสุดของรูปที่ยอมรับ Upload
      - UPLOAD_MAX_SIZE=0   #กำหนดขนาดสูงสุดที่จะยอมรับ Upload
      - MAX_AGE=0           #อายุแคชในเครื่อง client
```

คำอธิบาย ชื่อพารามิเตอร์

| ชื่อพารามิเตอร์     | ค่าปกติ     | ความหมาย     |
| :-------------: | :-------------: | :------------- |
| MONGO_STORAGE_SERVER_HOST | mongo_router | กำหนดค่า IP mongoDB |
| MONGO_STORAGE_SERVER_PORT | 27081 | Port mongoDB |
| MONGO_STORAGE_SERVER_DB | picture | ชื่อ Database ที่จะใช้เก็บข้อมูลใน mongoDB |
| MONGO_STORAGE_SERVER_COLLECTION | imagefile | collectionใน mongoDB |
| UPLOAD_ENABLED | True | เปิดใช้การ Upload |
| UPLOAD_PUT_ALLOWED | True | เปิดใช้การ Update |
| UPLOAD_DELETE_ALLOWED | True | เปิดใช้การ Delete |
| STORAGE_EXPIRATION_SECONDS | 2592000 | แคช บน Server กำหนดอายุเป็นวินาที |
| MAX_WIDTH | 0 | กำหนดความกว้างสุดของรูปที่ยอมรับ Upload |
| MAX_HEIGHT | 0 | กำหนดความสูงสุดของรูปที่ยอมรับ Upload |
| UPLOAD_MAX_SIZE | 0 | กำหนดขนาดสูงสุดที่จะยอมรับ Upload |
| MAX_AGE | 0 | อายุแคชในเครื่อง client |
