[English](https://github.com/nazhan0-dev) · ภาษาไทย

# สวัสดีครับ ผมนัสฮาน 👋

<a href="mailto:Nashansama1234@gmail.com"><picture>  <source media="(prefers-color-scheme: dark)" srcset="img/intern-th-dark.svg">  <img src="img/intern-th-light.svg" alt="กำลังหาที่ฝึกงาน"></picture></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/typing-role-th-dark.svg">
  <img src="img/typing-role-th-light.svg" alt="Full-stack developer และ Software engineer">
</picture>

ผมเรียนวิทยาการคอมพิวเตอร์ ชั้นปีที่ 3 มหาวิทยาลัยราชภัฏสงขลา ชอบทำเว็บแอปจากปัญหาที่เจอในชีวิตจริง เช่น ราคาทอง เวลาละหมาด และการจัดเวร รปภ. โดยทำครบทุกส่วน ตั้งแต่ฐานข้อมูล API จนถึงหน้าเว็บที่คนใช้

ตอนนี้มี 3 โปรเจกต์ที่เปิดใช้งานจริงแล้ว ส่วน Beacon กับ IT Hub เริ่มจากงาน workshop และงานในคอร์ส แล้วผมพัฒนาต่อจนเป็นระบบที่สมบูรณ์ขึ้น ช่วงนี้กำลังเรียนรู้สถาปัตยกรรมฝั่ง Backend กับระบบคลาวด์ และกำลังหาที่ฝึกงานที่ได้ทำงานจริงร่วมกับทีม

### ทำอะไรได้บ้าง

- **พาเว็บขึ้นใช้งานจริงได้** GoldWatch รันอยู่บน Vercel, Render และ TiDB Cloud ทุกครั้งที่แก้โค้ด GitHub Actions จะตรวจ รัน test และ build ให้ แล้วเปิดทั้งระบบด้วย Docker Compose เพื่อเช็กว่าใช้ได้จริง
- **ทำ API ที่ปลอดภัย** Beacon เก็บ JWT ใน httpOnly cookie กัน CSRF และพักการล็อกอินเมื่อใส่รหัสผิด 5 ครั้ง ส่วน BranchFlow แยกสิทธิ์ 4 บทบาท แต่ละสาขาเห็นเฉพาะข้อมูลของตัวเอง
- **ดูแลข้อมูลให้ถูกต้อง** ใช้ transaction พร้อมล็อกแถว สองคนจัดเวรพร้อมกันใน Beacon ก็ไม่เกินจำนวน และคูปองใน IT Hub ใช้เกินสิทธิ์ไม่ได้
- **ทำระบบเรียลไทม์และแผนที่** BranchFlow ส่งตำแหน่งคนขับขึ้นแผนที่ผ่าน Socket.IO พร้อมประมาณเวลาถึง ส่วน Beacon ให้เข้ากะได้เฉพาะเมื่อ GPS อยู่ใกล้จุดเวร
- **รวมข้อมูลจากหลายแหล่ง** GoldWatch รวมราคาจาก API กับที่ดึงจากหน้าเว็บ HTML ส่วน Prayer Times นำเข้าไฟล์ Excel ทางการ 77 ไฟล์ ถ้าผิดแม้ค่าเดียวจะไม่บันทึก
- **เขียน test** ทั้ง unit, API และ integration test ด้วย JUnit, Testcontainers, Jest, Vitest และ node:test เฉพาะ Beacon มีมากกว่า 200 เคส
- **ออกแบบให้คนใช้ง่าย** Prayer Times ใช้บนมือถือและแบบออฟไลน์ได้ มี 4 ภาษา รวมถึงอาหรับที่อ่านจากขวาไปซ้าย และใช้ด้วยคีย์บอร์ดอย่างเดียวได้
- **ทำงานเป็นทีม** ทำ Songkhla SOS กับเพื่อนอีก 4 คน และ AI Game Lab กันสองคน

### เทคโนโลยีที่ใช้

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/toolkit-th-dark.svg">
  <img src="img/toolkit-th-light.svg" alt="หน้าเว็บ: React, Next.js, TypeScript, Tailwind. หลังบ้าน: Node.js, Express, Socket.IO, Java, Spring Boot, Python. ฐานข้อมูล: MySQL, TiDB Cloud, Spring Data JPA, Flyway. Deploy and DevOps: Vercel, Render, Docker, Git, GitHub Actions. ออกแบบและทดสอบ: Figma, Jira, Postman. เครื่องมือ AI: ChatGPT, Codex, Claude, Claude Code, Gemini, Grok">
</picture>

### โปรเจกต์เด่น

<p><a href="https://github.com/nazhan0-dev/Branch-Flow"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-branchflow-th-dark.svg"><img src="img/work-branchflow-th-light.svg" width="100%" align="top" alt="BranchFlow: พอสต็อกสาขาใกล้หมด ระบบจะร่างคำขอเติมให้ คลังกลางกดอนุมัติ แล้วทุกคนติดตามรถส่งของได้ ผู้ใช้ 4 บทบาท: สาขา คลังกลาง คนขับ และผู้บริหาร; เห็นตำแหน่งรถบนแผนที่แบบเรียลไทม์ผ่าน Socket.IO; เสนอวิธีแบ่งของให้แต่ละสาขาเมื่อของไม่พอ. React, Express, MySQL, Socket.IO, Leaflet"></picture></a><a href="https://github.com/nazhan0-dev/Branch-Flow"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-branchflow-code-th-dark.svg"><img src="img/work-branchflow-code-th-light.svg" width="100%" align="top" alt="ดูโค้ด BranchFlow"></picture></a></p>

<p><a href="https://gold-watch-phi.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-goldwatch-th-dark.svg"><img src="img/work-goldwatch-th-light.svg" width="100%" align="top" alt="GoldWatch: ราคาทองไทยกับทองโลกกระจายอยู่หลายเว็บ GoldWatch รวมไว้ที่เดียวและเก็บประวัติให้ย้อนดู ดึงราคาจาก API และ HTML แหล่งหนึ่งล่ม แหล่งอื่นยังทำงานต่อ; กราฟตั้งแต่ 1 วันถึง 1 ปี รวมข้อมูลด้วย SQL; API ล่มก็ยังแสดงราคาล่าสุดที่มี. Next.js, TypeScript, Spring Boot, MySQL, Docker"></picture></a><a href="https://gold-watch-phi.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-goldwatch-web-th-dark.svg"><img src="img/work-goldwatch-web-th-light.svg" width="50%" align="top" alt="เปิดเว็บไซต์ GoldWatch"></picture></a><a href="https://github.com/nazhan0-dev/Gold-Watch"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-goldwatch-code-th-dark.svg"><img src="img/work-goldwatch-code-th-light.svg" width="50%" align="top" alt="ดูโค้ด GoldWatch"></picture></a></p>

<p><a href="https://prayer-times-th.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-prayer-times-th-dark.svg"><img src="img/work-prayer-times-th-light.svg" width="100%" align="top" alt="Prayer Times: เวลาละหมาดครบ 77 จังหวัดและเมืองทั่วโลก ใช้ได้ทั้งไทย อังกฤษ มลายู และอาหรับ มี test เทียบเวลาทุกช่องกับตาราง Excel ต้นฉบับ; ใช้แบบออฟไลน์ได้ และติดตั้งเป็นแอปได้; ในไทยหาจังหวัดจากในเครื่อง ไม่ส่งพิกัดออกไป. Next.js, TypeScript, Tailwind, Vitest"></picture></a><a href="https://prayer-times-th.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-prayer-times-web-th-dark.svg"><img src="img/work-prayer-times-web-th-light.svg" width="50%" align="top" alt="เปิดเว็บไซต์ Prayer Times"></picture></a><a href="https://github.com/nazhan0-dev/prayer-times-web"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-prayer-times-code-th-dark.svg"><img src="img/work-prayer-times-code-th-light.svg" width="50%" align="top" alt="ดูโค้ด Prayer Times"></picture></a></p>

<p><a href="https://github.com/nazhan0-dev/Workshop-Map-Beacon"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-beacon-map-th-dark.svg"><img src="img/work-beacon-map-th-light.svg" width="100%" align="top" alt="Beacon: เริ่มจากงาน workshop React หน้าเดียว แล้วพัฒนาต่อเป็นระบบจัดเวร รปภ. เต็มรูปแบบ ลากคนลงแผนที่ หมุดบอกว่าจุดไหนครบ ขาด หรือว่าง; เข้ากะด้วย GPS ต้องอยู่ในระยะของจุดเวรเท่านั้น; REST API 45 เส้น มีทั้งการลาและรายงานเหตุการณ์. React, Express, MySQL, Leaflet"></picture></a><a href="https://github.com/nazhan0-dev/Workshop-Map-Beacon"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-beacon-map-code-th-dark.svg"><img src="img/work-beacon-map-code-th-light.svg" width="100%" align="top" alt="ดูโค้ด Beacon"></picture></a></p>

### โปรเจกต์อื่น ๆ

<p><a href="https://github.com/nazhan0-dev/ithub-fullstack-ecommerce"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ithub-th-dark.svg"><img src="img/work-ithub-th-light.svg" width="50%" align="top" alt="IT Hub: ร้านค้าออนไลน์ จ่ายเงินผ่าน Stripe ต่อยอดจากคอร์สโดยเพิ่มคูปอง แจ้งเตือน รายการโปรด และระบบจัดการแบนเนอร์"></picture></a><a href="https://github.com/sawarindev2005/Songkhla_SOS"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-songkhla-sos-th-dark.svg"><img src="img/work-songkhla-sos-th-light.svg" width="50%" align="top" alt="Songkhla SOS: แจ้งขอความช่วยเหลือน้ำท่วม ที่พักพิง และสั่งการหน่วยกู้ภัย (ทีม 5 คน)"></picture></a><a href="https://github.com/nazhan0-dev/ithub-fullstack-ecommerce"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ithub-code-th-dark.svg"><img src="img/work-ithub-code-th-light.svg" width="50%" align="top" alt="ดูโค้ด IT Hub"></picture></a><a href="https://github.com/sawarindev2005/Songkhla_SOS"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-songkhla-sos-code-th-dark.svg"><img src="img/work-songkhla-sos-code-th-light.svg" width="50%" align="top" alt="ดูโค้ด Songkhla SOS"></picture></a><a href="https://aigamelab-th.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ai-game-lab-th-dark.svg"><img src="img/work-ai-game-lab-th-light.svg" width="50%" align="top" alt="AI Game Lab: เว็บเกมพิกเซลสำหรับคลาส AI ของเด็ก ๆ ทำกันสองคน"></picture></a><a href="https://github.com/nazhan0-dev/python-algorithm-visualizers"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-algorithms-th-dark.svg"><img src="img/work-algorithms-th-light.svg" width="50%" align="top" alt="Python Algorithm Visualizers: วางเส้นทางรถ EV ด้วย Dijkstra และโปรแกรมแสดงการเรียงลำดับกับการค้นหา (งานทีม)"></picture></a><a href="https://aigamelab-th.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ai-game-lab-web-th-dark.svg"><img src="img/work-ai-game-lab-web-th-light.svg" width="25%" align="top" alt="เปิดเว็บไซต์ AI Game Lab"></picture></a><a href="https://github.com/sawarindev2005/ai-game-lab"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ai-game-lab-code-th-dark.svg"><img src="img/work-ai-game-lab-code-th-light.svg" width="25%" align="top" alt="ดูโค้ด AI Game Lab"></picture></a><a href="https://github.com/nazhan0-dev/python-algorithm-visualizers"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-algorithms-code-th-dark.svg"><img src="img/work-algorithms-code-th-light.svg" width="50%" align="top" alt="ดูโค้ด Algorithm Visualizers"></picture></a></p>

<a href="mailto:Nashansama1234@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="img/contact-card-th-dark.svg"><img src="img/contact-card-th-light.svg" width="100%" alt="ส่งอีเมลหานัสฮาน: Nashansama1234@gmail.com"></picture></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nazhan0-dev/nazhan0-dev/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/nazhan0-dev/nazhan0-dev/output/snake-light.svg" width="100%" alt="งูกินช่อง contribution บน GitHub">
</picture>

<p align="center"><sub>ภาพกะบะฮ์ใน Prayer Times: AishaAbdel, Wikimedia Commons, CC BY-SA 4.0</sub></p>
