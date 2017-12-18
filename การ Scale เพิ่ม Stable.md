# การ Scale เพิ่มความ stable ของระบบ

#### เป็นการ เพิ่มเครื่องเข้าไปเป็นเครื่องเก็บข้อมูลสำรองในกรณีเครื่องหลักเกิดปัญหา หรือ Downtime เครื่องสำรองก็จะตื่นขึ้นมาทำงานแทน เราจะแบ่ง ขั้นตอนออกเป็นข้อๆ ดังนี้
**1. Clone sorce code จาก github**  
**2. การเพิ่ม node ใหม่เข้าระบบ BeeStorage**  
**3. การ update ไฟล์ beestorage.yml**  
**4. การ config node ใหม่**  

>>**โจทย์ ต้องการเพิ่มเครื่องให้เป็นเครื่อง backup โดยให้มี ข้อมูลเหมือนกับเครื่อง data1 ถ้าเกิด data1 เดี๊ยง ให้ตัวใหม่นี้ขึ้นมาทำงานแทน**  

---

### 1. Clone sorce code จาก github
#### ทุกเครื่องที่จะทำงานในระบบ BeeStorage จำเป็นต้อง setup ระบบก่อน โดยทำการ clone sorce code จาก github และสั่งการทำงานของ setup_env.sh
ให้ใช้คำสั่ง
```shell
$ sudo git clone https://github.com/beestorage/beestorage-swarm.git /srv/beestorage-swarm/
```

```shell
$ sudo git clone https://github.com/beestorage/beestorage-swarm.git /srv/beestorage-swarm/
Cloning into '/srv/beestorage-swarm'...
remote: Counting objects: 660, done.
remote: Compressing objects: 100% (111/111), done.
remote: Total 660 (delta 90), reused 106 (delta 46), pack-reused 500
Receiving objects: 100% (660/660), 185.03 KiB | 0 bytes/s, done.
Resolving deltas: 100% (388/388), done.
Checking connectivity... done.

```
และใช้คำสั่ง
```shell
$ sudo sh /beestorage/setup_env.sh
```
```shell
$ sudo sh /beestorage/setup_env.sh
Create directory envalopment....
Finish create directory envalopment....
```

---
### 2. การเพิ่ม node ใหม่เข้าระบบ BeeStorage

**สำหรับการเพิ่ม node ใหม่เข้าระบบเราจำเป็นต้องใช้คำสั่ง `$ sudo docker swarm join ...` ที่ได้จาการ `$ sudo docker swarm init` ที่เครื่อง frontend หากจำไม่ได้เราสามารถเรียกดูคำสั่งสำหรับการ join ได้โดยใช้คำสั่ง `$ sudo docker swarm join-token worker ` ที่เครื่อง frontend**

```shell
$ sudo docker swarm join-token worker
```
```shell
$ sudo docker swarm join-token worker
To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-4o2nlv5aq8fqkr4fv0w1znz8ykivukyi173xeuu8medzya3j0z-0u7e64mjlb67qup7oie7eb1q5 11.0.0.164:2377

```
**นำบรรทัดคำสั่ง `sudo docker swarm join --token ...` มาสั่งการทำงานที่เครื่องที่จะเป็น node ใหม่**

```shell
$ sudo docker swarm join --token SWMTKN-1-4o2nlv5aq8fqkr4fv0w1znz8ykivukyi173xeuu8medzya3j0z-0u7e64mjlb67qup7oie7eb1q5 11.0.0.164:2377
```
```shell
new_node>$ sudo docker swarm join --token SWMTKN-1-4o2nlv5aq8fqkr4fv0w1znz8ykivukyi173xeuu8medzya3j0z-0u7e64mjlb67qup7oie7eb1q5 11.0.0.164:2377
This node joined a swarm as a worker.
```

**เพิ่ม Role ให้กับ new_node ให้ทำที่เครื่อง frontend**

```shell
$ sudo docker node update --label-add mongo.role=data2 new_node
```

---
### 3. การ update ไฟล์ beestorage.yml
ให้เปิดไฟล์ beestorage.yml ขึ้นมาด้วย text editer แล้วแต่สะดวก  
text editer คือ โปรแกรมที่ใช้แก้ไขไฟล์ที่เป็นข้อความ

  - เพิ่มส่วนท้ายไฟล์ตามนี้ ดูตัวอย่างไฟล์ที่แก้เสร็จแล้วได้ใน `example\scale_out\compose-swarm-beestorage.yml`

  ```yml
  datadb_r2s1:     #เปลี่ยนชื่อจาก datadb_r1s1 เป็น datadb_r2s1
    image: mongo:3.4
    volumes:
      - /srv/beestorage-swarm/database/db:/data/db
    command: mongod --noprealloc --replSet dataGroup1 --shardsvr --port 27020     #ใช้ dataGroup1 เหมือนเดิมคร๊าบ
    deploy:
      mode: replicated
      replicas: 1
      placement:
        constraints:
          - node.labels.mongo.role == data2r2             #แก้ Role data1 เป็น data2r2
  ```

  - แล้ว deploy ซ้ำในชื่อ stack เดิมจะเป็นการ update swarm ด้วยคำสั่งด้านล่างนี้
  ```shell
  $ sudo docker stack deploy -c beestorage.yml beestorage
  ```
  ---


### 4. การ config node ใหม่

**ที่เครื่อง manager node เข้าไปที่ shell ของ beestorage_mongo_router ให้ใช้ `sudo docker ps` ดู Name ก่อนโดยจะขึ้นต้นด้วย beestorage_mongo_router**

  ```shell
  $ sudo docker exec -it beestorage_mongo_router.1.5li4j9iytbc6qypv63y04j3x1 mongo --host datadb_r2s1 --port 27020
  ```

คัดลอกข้อมูลตามนี้ลงไป ลองสังเกตุว่า priority: 80 จะกำหนดค่าให้ต่ำลง เพื่อเป็น Replica หรือ ตัวสำรองในกรณีตัวหลักที่ priority: 100 Downtime ตัว priority: 80 จะขึ้นมาทำงานแทน อัตโนมัติ
  ```json
  rs.add(
  {
    "_id": "dataGroup1",
    "members": [
      {
        "_id": 0,
        "host": "datadb_r2s1:27020",
        "priority": 80
      }
    ]
  }
  )
  ```
  กด Enter จะขึ้นว่า OK
  และ ตามด้วย `exit` ออกจาก shell  เสร็จสิ้้น
