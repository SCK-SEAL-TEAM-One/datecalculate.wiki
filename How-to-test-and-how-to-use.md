## How to Test
### วิธีการใช้ Script make files
1. `make all` เป็นการใช้คำสั่ง run ทั้งหมดที่มีใน script
2. `make unit`  เป็นคำสั่งการ run unit test 
3. `make integrate` เป็นคำสั่งการ run integrate test (ในชั้นของ repository)
4. `make build` เป็นคำสั่งการ build image docker
5. `make build_stub`  เป็นคำสั่งการ build ตัว stubby ขึ้นมาสำหรับการจำลองข้อมูล test
6. `make accept` เป็นคำสั่ง start service และ seed ข้อมูลลง database เพื่อ run test acceptance พร้อม clear data และ down service ของ docker
7. `make push` เป็นคำสั่งการ push image docker ขึ้นไปที่ registry
8. `make deploy` เป็นคำสั่งการ deploy ขึ้นไปที่ dev environment
9. `make test_system` เป็นคำสั่งการ run test Acceptance test ที่ Dev/SIT 
10. `make tag` เป็นคำสั่งติด tag Git กับ Docker
11. `make deploy_sit` เป็นคำสั่ง deploy ที่ SIT environment
12. `make deploy_uat` เป็นคำสั่ง deploy ที่ UAT environment
13. `make startdb` เป็นคำสั่งการ start database mongoDB
14. `make run` เป็นคำสั่งการ run main
15. `make seed` เป็นคำสั่งการ insert data ลงใน database
16. `make acceptance` เป็นคำสั่งการ run acceptance test ด้วย newman
17. `make teardown` เป็นคำสั่ง down service ของ docker
18. `make test_run` เป็นคำสั่ง start service
19. `make test_reconcile` เป็นคำสั่งทดสอบ batch ของ reconcile
20. `make retry` เป็นคำสั่ง run acceptance test เฉพาะ case ของ retry ด้วย newman

## How to Use
****การทดสอบนี้ รองรับการทดสอบแค่ Linux กับ macOS เท่านั้น**

## สิ่งที่ต้องเตรียมให้พร้อมก่อนทดสอบ

| Tools | Version | Description |
| --- | --- | --- |
| nodejs | 10.13.0 ขึ้นไป | ใช้สำหรับรัน npm และ newman ใน Command Line Interface |
| npm | 6.2.0 ขึ้นไป | ใช้สำหรับติดตั้ง newman ในเครื่องผ่าน Command Line Interface |
| docker | 18.03.0 Community Edition ขึ้นไป | ใช้สำหรับสร้างและรัน Container ของ Insurance Gateway |
| newman | 4.0.0 ขึ้นไป | ใช้สำหรับรัน Acceptance Test เป็น Postman ในเวอร์ชันของ Command Line Interface |
| go | 1.11 ขึ้นไป | ใช้สำหรับรัน Unit Test, Build เป็น Binary File |

## วิธีเซ็ต Configuration ของ Gateway

1. เข้าไปยังที่อยู่ project ของ banking agent platform
```sh
$   cd banking-agent-platform
```

2. สร้างโฟลเดอร์ configs
```sh
$   mkdir configs
```

3. ย้ายเข้าไปยังโฟลเดอร์ configs
```sh
$   cd configs
```

4. สร้างไฟล์ default.yml โดยตัว gateway จะอ่าน config จากไฟล์นี้เป็นค่าเริ่มต้นเสมอ
```sh
$   cat > default.yml
```

5. copy config ด้านล่างนี้ไปวาง เพื่อทำการเพิ่ม config ที่ใช้ทดสอบใน local แล้วกด Enter
```yml
mongo:
  endpoint: localhost:27017
port: 3000
expire_time: 5
```

### คำอธิบาย configuration ของ banking agent platform

| Type | Name | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| mongo | endpoint | localhost:27017 | ตั้งค่าที่อยู่ของ mongodb ในที่นี้เรียกใช้ตัวที่จำลองขึ้นมาภายในเครื่องที่ใช้ทดสอบที่ PORT=27017 |
| port | | 3000 | ตั้งค่า binding port ของ banking agent platform |
| expire_time | | 5 | ตั้งค่าให้หมดเวลาของ reference code

6. กด ctrl+c เพื่อออกจากการเพิ่ม config เข้าไป

7. ย้ายออกไปยังโฟลเดอร์ชื่อ banking agent platform
```sh
$   cd ..
```

## ขั้นตอนการทดสอบ

****หากไม่ทำขั้นตอนเซ็ต Configuration มาก่อน จะรัน Banking Agent Platform ไม่ได้**

1. เข้าไปยังที่อยู่ project ของ banking agent platform
```sh
$   cd banking agent platform
```

2. รัน docker compose ภายในเครื่อง local เพื่อสร้าง container สำหรับจำลอง mongodb
```sh
$   docker-compose -f script/docker-compose.backing-service.yml up -d
```

3. รัน seed ข้อมูลที่ต้องใช้ เข้าไปใน container ชื่อ insurance-gateway-mongo ภายในเครื่อง local
```sh
$   docker exec -it banking-agent-mongo mongo mongodb://localhost:27017/banking_agent /tmp/init-seed.js
```

4. ย้ายเข้าไปยังโฟลเดอร์ชื่อ src เพื่อ build banking agent
```sh
$   cd src
```

5. รันการทดสอบของ go รวมถึงแสดงผล coverage
```sh
$   go test -cover ./...
```

6. **(ถ้ารันการทดสอบผ่าน)** build banking agent เป็น binary file ชื่อ banking_agent
```sh
$   go build cmd/bankingagent/main.go
```

7. รัน binary file ชื่อ insurance_gateway เป็น Background Process
```sh
$   ./banking_agent &
```

8. ย้ายเข้าไปยังโฟลเดอร์ชื่อ atdd/api เพื่อรัน acceptance test ของ banking_agent
```sh
$   cd ../atdd/api
```

9. รัน acceptance test ทั้งหมดด้วย newman โดยใช้ environment ของ local_environment
```sh
$   newman run atdd/api/banking_agent_collection.json -e atdd/api/environment/local_environment.json -d atdd/api/data/deposit-success.json
```

10. ปิด Process ที่รันอยู่ที่ background process ที่พึ่งเปิดไปล่าสุด โดย $! จะคืนค่ากลับมาเป็น PID ของ Process
```sh
$   kill $!
```

11. ย้ายออกไปยังโฟลเดอร์ชื่อ banking-agent
```sh
$   cd ../..
```

12. ย้ายเข้าไปยังโฟลเดอร์ชื่อ src เพื่อลบ banking-agent binary
```sh
$   cd src
```

13. ลบ binary file ของ banking-agent
```sh
$   rm banking_agent
```

14. รัน docker compose ภายในเครื่อง local เพื่อหยุดและลบ container ที่ใช้จำลอง mongodb, tippaya, and esb service
```sh
$   docker-compose -f docker-compose.backing-service.yml down
```

15. ลบ cache ที่ใช้ในการทดสอบของ go
```sh
$   go clean -testcache
```