# การ Scale เพิ่มเครื่อง เพิ่มความจุ เพิ่มความเร็ว  
การ **scale out** หน่วยเก็บข้อมูล สำหรับ**เพิ่มความจุ พร้อมทั้งยังสามารถเพิ่มประสิทธิภาพหรือ ความเร็วในการเข้าถึงข้อมูล**มีวิธีการ ดังนี้
1. Clone sorce code จาก **github**  
2. การเพิ่ม **node** ใหม่เข้าระบบ **BeeStorage**  
3. การ **update** ไฟล์ **beestorage.yml**  
4. การ **config node** ใหม่  
5. การทำให้ **node ใหม่ให้ช่วยกันเก็บข้อมูล**  

**โจทย์** หัวหน้าได้ขอซื้อเครื่องใหม่มา เพราะระบบเก่า เริ่มช้า ความจุใกล้เต็ม โดยเครื่องที่ให้มานั้นได้ทำการกำหนด hostname มาเรียบร้อยแล้ว ชื่อว่า `new_node` และได้ทำการเชื่อมต่อให้อยู่ระบบ **Network เดียวกันกับ BeeStorage** แล้ว โดยหัวหน้าสั่งมาว่า
**"ให้เอาเครื่อง ที่มาใหม่ เพิ่มเข้าไปในระบบ BeeStorage ให้ความจุเพิ่มขึ้น"**

### 1. Clone sorce code จาก github
ทุกเครื่องที่จะทำงานในระบบ BeeStorage จำเป็นต้อง **setup ระบบก่อน** โดยทำการ clone sorce code จาก github และสั่งการทำงานของ **setup_env.sh**
ให้ใช้คำสั่ง
```shell
$ sudo git clone https://github.com/beestorage/beestorage-swarm.git /srv/beestorage-swarm/
```

และใช้คำสั่ง
```shell
$ sudo sh /beestorage/setup_env.sh
```


### 2. การเพิ่ม node ใหม่เข้าระบบ BeeStorage

สำหรับการเพิ่ม node ใหม่เข้าระบบเราจำเป็นต้องใช้คำสั่ง docker swarm join ที่ได้จาการสร้างคีย์โดยคำสั่ง docker swarm init ที่เครื่อง frontend หากจำไม่ได้เราสามารถเรียกดูคำสั่งสำหรับการ join ได้โดยใช้คำสั่ง `$ sudo docker swarm join-token worker ` ที่เครื่อง **frontend**

```shell
$ sudo docker swarm join-token worker
```
```shell
$ sudo docker swarm join-token worker
To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-4o2nlv5aq8fqkr4fv0w1znz8ykivukyi173xeuu8medzya3j0z-0u7e64mjlb67qup7oie7eb1q5 11.0.0.164:2377

```
นำบรรทัดคำสั่ง `sudo docker swarm join --token ...` มาสั่งการทำงานที่เครื่องที่จะเป็น **node ใหม่**

```shell
$ sudo docker swarm join --token SWMTKN-1-4o2nlv5aq8fqkr4fv0w1znz8ykivukyi173xeuu8medzya3j0z-0u7e64mjlb67qup7oie7eb1q5 11.0.0.164:2377
```
```shell
new_node>$ sudo docker swarm join --token SWMTKN-1-4o2nlv5aq8fqkr4fv0w1znz8ykivukyi173xeuu8medzya3j0z-0u7e64mjlb67qup7oie7eb1q5 11.0.0.164:2377
This node joined a swarm as a worker.
```

เพิ่ม **Role ให้กับ new_node** ให้ทำที่เครื่อง frontend

```shell
$ sudo docker node update --label-add mongo.role=data2 new_node
```


### 3. การ update ไฟล์ beestorage.yml
ให้เปิดไฟล์ **beestorage.yml ขึ้นมาด้วย text editer** แล้วแต่สะดวก  
text editer คือ โปรแกรมที่ใช้แก้ไขไฟล์ที่เป็นข้อความ

  - เพิ่มส่วนท้ายไฟล์ตามนี้ ดูตัวอย่างไฟล์ที่แก้เสร็จแล้วได้ใน example\scale_out\compose-swarm-beestorage.yml

  ```yml
  datadb_r2s1:     #เปลี่ยนชื่อจาก datadb_r1s1 เป็น datadb_r2s1
    image: mongo:3.4
    volumes:
      - /srv/beestorage-swarm/database/db:/data/db
    command: mongod --noprealloc --replSet dataGroup2 --shardsvr --port 27020     #แก้ dataGroup1 เป็น dataGroup2
    deploy:
      mode: replicated
      replicas: 1
      placement:
        constraints:
          - node.labels.mongo.role == data2             #แก้ Role data1 เป็น data2
  ```

  - แล้ว **deploy ซ้ำในชื่อ stack เดิม**จะเป็นการ **update swarm** ด้วยคำสั่งด้านล่างนี้

  ```shell
  $ sudo docker stack deploy -c beestorage.yml beestorage
  ```

### 4. การ config node ใหม
ที่เครื่อง **frontend** เข้าไปที่ **shell ของ beestorage_mongo_router** ให้ใช้ `sudo docker ps` ดู Name ก่อนโดยจะขึ้นต้นด้วย **beestorage_mongo_router**

  ```shell
  $ sudo docker exec -it beestorage_mongo_router.1.5li4j9iytbc6qypv63y04j3x1 mongo --host datadb_r2s1 --port 27020
  ```
หลังเชื่อมต่อเข้า shell ของ **mongo_router** แล้ว ให้ใส่คำสั่งด้านล่างลงไป **เพื่อกำหนดค่าให้กับ node ใหม่**

  ```json
  rs.initiate(
  {
    "_id": "dataGroup2",
    "members": [
      {
        "_id": 0,
        "host": "datadb_r2s1:27020",
        "priority": 100
      }
    ]
  }
  )
  ```
  กด Enter จะขึ้นว่า OK  
  และ ตามด้วยคำสั่ง exit ออกจาก shell


### 5. การทำให้ node ใหม่ให้ช่วยกันเก็บข้อมูล
ที่เครื่อง frontend เข้าไปที่ shell ของ beestorage_mongo_router ให้ใช้ `sudo docker ps` ดู Name ก่อน เหมือนข้อ 3

  ```
  $ sudo docker exec -it beestorage_mongo_router.1.5li4j9iytbc6qypv63y04j3x1 mongo --host mongo_router --port 27081
  ```
  ใส่คำสั่งตามนี้ลงไป
  ```
  mongo> use picture
  mongo> sh.addShard( "dataGroup2/datadb_r2s1:27020")
  ```
  กด Enter จะขึ้นว่า OK  
  และ ตามด้วย `exit` ออกจาก shell เสร็จสิ้น้
