# BeeStorage ฝากรูปง่ายสุดใน 3 โลก   
### สำหรับนักพัฒนา.  
![Alt text](https://image.ibb.co/kyzdOR/Swarm.png "BeeStorage infa")  
สร้างขึ้นมาเพื่อตอบโจทย์สำหรับ นักพัฒนา  
- **BeeStorage** ได้เลือก **[thumbor][thumbor-url]** เป็น front end มีความสามารถในการ **[process filter][thumbor-filter-url]** ผ่านการเรียก function ใน **[URL][thumbor-filter-url]** ได้ในตัว และยังมี **[library support หลายภาษา][thumbor-library-url]**  
- ใช้ **[nginx][nginx-url]** ที่มีความยืดหยุ่นในการจัดการระบบแคช   
- ระบบการจัดเก็บไฟล์ หลังบ้านเป็น **[mongodb GridFS][mongo-gridfs-url]** ที่มีความสามารถเด่นเรื่องการ **สเกล** และความคง **ทนต่อระบบล่มได้สูง**
สามารถ เพิ่มขนาดเพิ่มเครื่อง เวลาระบบโต ภายหลังได้
- ระบบทั้งหมดอยู่บน **Docker Swarm** ติดตั้งจัดการได้ง่ายเพียงไม่กี่บรรทัด
---
### ความต้องการของระบบ
**BeeStorage** พัฒนาให้สามารถ **deploy บน Docker Swarm** ซึ่งสามารถจัดการได้ง่ายเพียงไม่กี่บรรทัด ก็สามารถใช้ระบบของเราได้แล้ว เครื่องที่[ติดตั้ง **docker**][docker-install-url] อยู่แล้วก็เพียง[ติดตั้ง **swarm**][docker-swarm-url] เพิ่มเข้าไป หรือ ใช้ผ่าน **[Docker Machine][docker-machine-url]** ได้เหมือนกัน

---
### การติดตั้งและใช้งาน
1. Clone source code จาก Github
2. สั่ง Deploy ผ่าน `$ sudo docker stack deploy......`
3. ทดสอบใช้งาน
---
#### 1. Clone source code จาก Github
Clone source code ด้วยคำสั่ง
```
$ sudo git clone https://github.com/beestorage/beestorage-swarm.git /mnt/
```
---
#### 2. สั่ง Deploy ผ่าน `$ sudo docker stack deploy......`
การ deploy beestorage จำเป็นต้องใช้ Swarm overlay network 2 ตัวคือ  
* thumborapi เพิ่มโดยใช้คำสั่ง
  ```
  $ sudo docker network create --attachable -d overlay thumborapi
  ```
* mongoIMG เพิ่มโดยใช้คำสั่ง
  ```
  $ sudo docker network create --attachable -d overlay mongoIMG
  ```
ตรวจสอบได้โดยใช้คำสั่ง `$ sudo docker network ls`
```
$ sudo docker network ls
NETWORK ID         NAME                DRIVER           SCOPE
9244fa98d963       bridge              bridge           local
6a58b889446c       docker_gwbridge     bridge           local
4c6a631c6f1f       host                host             local
zvdpwcbkiuwu       ingress             overlay          swarm
mqvo332xtwxo       mongoIMG            overlay          swarm
874a55835152       none                null             local
itm1618bzv22       thumborapi          overlay          swarm
```

ในที่นี้ จำเป็นต้องใช้ swarm 2 เครื่อง ที่กำหนด role ไว้ดังนี้
```
$ docker node update --label-add mongo.role=router1 prod-mongos-1
$ docker node update --label-add mongo.role=shard1n1 prod-mongos-2
```
รูปแบบคำสั่งคือ `docker node update --label-add mongo.role="ชื่อ Role จะผูกกับที่ config ใน composefile" "ชื่อ hostname ของเครื่อง node"`
</br>
#### Deploy ระบบลง Docker Swarm ด้วยคำสั่ง

```
$ sudo docker stack deploy -c /mnt/beestorage-swarm/docker-swarm-dbmongo-compose.yml mongoimg
$ sudo docker stack deploy -c /mnt/beestorage-swarm/docker-swarm-Front-compose.yml thumapi
```

สามารถลองตรวจสอบโดยใช้คำสั่ง
```
$ sudo docker stack ls
NAME                SERVICES
mongoimg            3
thumapi             2

$ sudo docker service ls
ID                  NAME                MODE                REPLICAS            IMAGE                               PORTS
oijp4elmjx81        mongoimg_config1    replicated          1/1                 mongo:3.4
lksk31wk7fil        mongoimg_router1    replicated          1/1                 mongo:3.4                           *:27081->27081/tcp
jticxshfdu3o        mongoimg_shard1n1   replicated          1/1                 mongo:3.4                           *:8001->27020/tcp
7d8vpsjkal61        thumapi_nginx       replicated          1/1                 nginx:latest                        *:8123->80/tcp
gayzp6np1kha        thumapi_thumbor1    replicated          2/2                 lionants02/thumbormongodocker:1.3   *:8000->8000/tcp
```
---
#### ตั้งค่าการกระจายตัวของข้อมูล mongo db
ต่อมาเราจะมาตั้งค่าให้ mongo กันครับ จะมี 2 ส่วนคือ
1. ตั้งค่า configdb
2. ทำให้ mongo สเกลได้ครับ หรือก็คือกระบวนการ[**การกระจายข้อมูลต่อ(Shard)**][mongo-shard-url]


[thumbor-url]: https://thumbor.readthedocs.io
[thumbor-filter-url]: https://thumbor.readthedocs.io/en/latest/filters.html
[thumbor-library-url]: https://thumbor.readthedocs.io/en/latest/libraries.html?highlight=library
[mongo-gridfs-url]: https://docs.mongodb.com/manual/core/gridfs/#when-to-use-gridfs
[mongo-url]: https://www.mongodb.com/
[mongo-shard-url]: https://docs.mongodb.com/manual/sharding/
[nginx-url]: https://www.nginx.com/
[docker-install-url]: https://docs.docker.com/engine/installation/
[docker-swarm-url]: https://docs.docker.com/engine/swarm/swarm-tutorial/
[docker-machine-url]: https://docs.docker.com/machine/get-started/#create-a-machine
