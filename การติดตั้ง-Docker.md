# การติดตั้ง Docker Ubuntu
### การติดตั้งจะทำเป็นลำดับดังนี้

1. การ Set up repository.
2. ติดตั้ง Docker Engine.

> **ข้อควรระวัง **ในกรณีที่ติดตั้งกับเครื่องที่เป็น**เครื่องเก่า** **มีการใช้งาน**เดิ่มอยู่ก่อนแล้ว ตรวจสอบให้แน่ใจ ดูก่อนว่า**มีการใช้งาน Docker อยู่หรือไม่** ด้วยคำสั่ง `docker info` หรือ `sudo docker info` หากมีการติดตั้งอยู่ **ให้ติดต่อผู้ดูแลระบบ**ก่อน ว่ามีการใช้งานหรือไม่ สามารถที่จะ **Upgrade Docker** ได้หรือไม่ เพราะเราจำเป็นต้องใช้ **Docker ในเวอร์ชั่นที่ Support กับระบบ** แต่หากไม่มีการใช้งาน สามารถใช้วิธีติดตั้ง ตามปกติได้เลย เพราะเราจะทำการ **ลบ** และ **ลงตัวเวอร์ชั่นที่เราต้องการ**

---

### 1. การติดตั้ง Repository ของ Docker ไม่ทำอาจลงไม่ได้ นะจ๊ะ!!!

> ก่อนที่เราจะติดตั้ง Docker CE ในเครื่องที่ยังไม่เคยลง Docker CE มาก่อน เราจำเป็นต้องทำการ กำหนด repository สำหรับการ ติดตั้ง และ การ อัพเดท Docker ก่อน โดยมีวิธีดังนี้

1. Update `apt` package index ด้วยคำสั่ง

```shell
$ sudo apt-get update
```

2. เพิ่มความสามารถให้ `apt` ดึงข้อมูลจาก repository แบบ SSL HTTPS ได้ด้วยคำสั่ง

```shell
$ sudo apt-get install \
apt-transport-https \
ca-certificates \
curl \
software-properties-common
```

3. เป็นเหตุผลเรื่องความปลอดภัย เพิ่ม Docker’s official GPG key ใช้สำหรับการตรวจสอบระหว่างการติดตั้ง ว่าเราได้ดึงข้อมูลติดตั้งผ่าน Server ของ Docker จริงๆ ด้วยคำสั่ง

```shell
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

* ตรวจสอบ key กุญแจโดยใช้คำสั่ง

```shell
$ sudo apt-key fingerprint 0EBFCD88
pub 4096R/0EBFCD88 2017-02-22
Key fingerprint = 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88
uid Docker Release (CE deb) <docker@docker.com>
sub 4096R/F273FCD8 2017-02-22
```

4. เพิ่ม repository ตามรหัสรุ่นของ Ubuntu ในที่นี้จะเป็นแบบ amd64 สามารถดูรหัส Ubuntu การติดตั้งแบบอื่นๆ ได้จาก [คลิก](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#set-up-the-repository "รายละเอียดการติดตั้งด้วย Ubuntu รหัสอื่น")

```shell
$ sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs)\
stable"
```

---

### 2. การติดตั้ง Docker Engine CE

1. ทำการ Update รายการ`apt`package ด้วยคำสั่ง

```shell
$ sudo apt-get update
```

1. ติดตั้ง Docker CE เวอร์ชั่นล่าสุด ถ้าเกิดมีการติดตั้งอยู่แล้วจะเป็นการติดตั้งตัวใหม่ทับลงไป

```shell
$ sudo apt-get install docker-ce
```

1. ในระบบที่ใช้งานจริง\(on production systems\) เพื่อความชัว เราควรตรวจสอบเวอร์ชั่นการติดตั้ง Docker CE ลงไปด้วย โดยเราสามารถใช้สำสั่งตามด้านล่างนี้เพื่อตรวจสอบดูเวอร์ชั่น เพราะในกรณีที่มีการเชื่อมต่อ Docker หลายๆ เครื่องผ่าน Swarm ควรจะเป็นเวอร์ชั่นเดียวกันจะดีที่สุด

```shell
$ apt-cache madison docker-ce

docker-ce | 17.09.0~ce-0~ubuntu | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
```

คำสั่งด้านล้างนี้ ไว้เป็นตัวเลือก หากเวอร์ชั่นที่เราติดตั้งไม่ตรงกันกับเครื่อง manager node เราสามารถกำหนดเวอร์ชั่นการติดตั้งด้วยคำสั่งด้านล่างนี้

```shell
$ sudo apt-get install docker-ce=<VERSION>
```

---

#### ทดสอบการทำงานของ Docker

- ในการตรวจสอบการติดตั้งการทำงานให้เรา สั่งสร้างการทำงานของอิมเมจ`hello-world`ดู ด้วยคำสั่งด้านล่าง

> ผู้พัฒนา BeeStorage พบว่า การสั่งการทำงานในครั้งแรกนั้น จะทำการดึงข้อมูลอิมเมจ จาก Server ของ Docker ไม่ผ่าน ถ้าไม่ผ่านให้ลองใช้คำสั่งซ้ำอีกครั้ง

```shell
$ sudo docker run hello-world
```

---



[^1]: [Install Docker Ubunter[^2]](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)

[^2]: [Install Docker All OS](https://docs.docker.com/engine/installation/)
