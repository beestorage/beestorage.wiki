# Docker overlay network

Overlay network ของตัว swarm มีหน้าที่ในการสร้างโครงข่าย network การติดต่อระหว่าง crointrainer ในกลุ่มเข้าด้วยกันแบบอัตโนมัต แม้ว่า crointrainer นั้นจะทำงานอยู่กันคนละ เครื่อง หรือ ตั้งอยู่คนละที่กัน แต่หากเชื่อมต่อกันด้วย swarm แล้ว เวลาเราประกาศ overlay network เพียงบรรทัดเดียวก็สามารถที่จะให้เครื่องทั้งหมด เห็นเสมือนอยู่ใน network เดียวกันได้

โดยในตัวอย่างนี้ เราจะลองสร้าง overlay network ทั้งหมด 2 ตัวคือ
* thumborapi
* mongoIMG  

---
#### สร้าง Overlay network.
เราสามารถตรวจสอบ โครงข่าย network ของ docker โดยใช้คำสั่งที่เครื่อง manage node ตามด้านล่าง
```
$ sudo docker network ls
```

- ด้านล่างแสดงการตรวจสอบว่ายัง **ไม่มี** mongoIMG และ thumborapi
```
$ sudo docker network ls
NETWORK ID NAME DRIVER SCOPE
9244fa98d963 bridge bridge local
6a58b889446c docker_gwbridge bridge local
4c6a631c6f1f host host local
zvdpwcbkiuwu ingress overlay swarm
874a55835152 none null local
```

เราจะมาลองสร้างกัน ด้วยคำสั่ง
```
$ sudo docker network create --attachable -d overlay thumborapi
$ sudo docker network create --attachable -d overlay mongoIMG
```

- ด้านล่างแสดงการตรวจสอบว่า **มี** mongoIMG และ thumborapi แล้ว

```
$ sudo docker network ls
NETWORK ID NAME DRIVER SCOPE
9244fa98d963 bridge bridge local
6a58b889446c docker_gwbridge bridge local
4c6a631c6f1f host host local
zvdpwcbkiuwu ingress overlay swarm
mqvo332xtwxo mongoIMG overlay swarm
874a55835152 none null local
itm1618bzv22 thumborapi overlay swarm
```


หากไม่สามารถสร้างได้ ลองตรวจสอบว่า ได้ทำที่เครื่องที่เป็น manager node หรือไม่ หรือ ที่เครื่อง manager node ได้ทำการกำหนดค่า Docker Swarm หรือยัง `$ sudo docker swarm init`
