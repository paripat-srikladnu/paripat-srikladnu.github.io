# [**Paripat Srikladnu**](Profile.md)

## Digital certificate 
### คำนิยามจาก [CISPP แหล่งอ้างอิง](https://www.isc2.org/certifications/cissp/cissp-student-glossary#d)
- An electronic document that contains the name of an organization or individual, the business address, the digital signature of the certificate authority issuing the certificate, the certificate holder’s public key, a serial number, and the expiration date. Used to bind individuals and entities to their public keys. Issued by a trusted third party referred to as a Certificate Authority (CA).

### นิยามตาม [NIST Glossary แหล่งอ้างอิง](https://csrc.nist.gov/glossary/term/digital_certificate)
- A set of data that uniquely identifies a public key that has a corresponding private key and an owner that is authorized to use the key pair. The certificate contains the owner’s public key and possibly other information and is digitally signed by a certification authority (i.e., a trusted party), thereby binding the public key to the owner.

## คำแปลด้วย AI

## แปลโดย Gemini

คำนิยามจาก [CISPP แหล่งอ้างอิง](https://www.isc2.org/certifications/cissp/cissp-student-glossary#d)
- เอกสารอิเล็กทรอนิกส์ที่บรรจุชื่อขององค์กรหรือบุคคล ที่อยู่ทางธุรกิจ ลายเซ็นดิจิทัลของหน่วยงานออกใบรับรอง (Certificate Authority) ที่เป็นผู้ออกใบรับรองนั้น กุญแจสาธารณะ (Public Key) ของผู้ถือใบรับรอง หมายเลขซีเรียล (Serial Number) และวันหมดอายุ ใช้สำหรับผูกโยงบุคคลและนิติบุคคลเข้ากับกุญแจสาธารณะของตน โดยออกให้โดยบุคคลที่สามที่เชื่อถือได้ซึ่งเรียกว่า หน่วยงานออกใบรับรอง (Certificate Authority หรือ CA)

- คำนิยามตาม [NIST Glossary แหล่งอ้างอิง](https://csrc.nist.gov/glossary/term/digital_certificate)
ชุดข้อมูลที่ระบุเอกลักษณ์เฉพาะตัวของกุญแจสาธารณะ (Public Key) ซึ่งมีกุญแจส่วนตัว (Private Key) ที่จับคู่กันอยู่ และระบุตัวเจ้าของที่ได้รับอนุญาตให้ใช้คู่กุญแจ (Key Pair) ดังกล่าว โดยใบรับรองจะบรรจุกุญแจสาธารณะของเจ้าของและอาจรวมถึงข้อมูลอื่นๆ ด้วย และได้รับการลงนามดิจิทัลโดยหน่วยงานออกใบรับรอง (Certification Authority ซึ่งหมายถึงบุคคลที่เชื่อถือได้) เพื่อเป็นการผูกโยงกุญแจสาธารณะนั้นเข้ากับตัวเจ้าของ

แปลโดย ChatGPT

คำนิยามจาก [CISPP แหล่งอ้างอิง](https://www.isc2.org/certifications/cissp/cissp-student-glossary#d)
- เอกสารอิเล็กทรอนิกส์ที่ประกอบด้วยชื่อขององค์กรหรือบุคคล ที่อยู่ทางธุรกิจ ลายมือชื่อดิจิทัลของหน่วยงานออกใบรับรอง (Certificate Authority) กุญแจสาธารณะ (Public Key) ของผู้ถือใบรับรอง หมายเลขประจำใบรับรอง และวันหมดอายุ ใช้เพื่อเชื่อมโยงบุคคลและหน่วยงานเข้ากับกุญแจสาธารณะของตน โดยออกให้โดยบุคคลที่สามที่เชื่อถือได้ ซึ่งเรียกว่า หน่วยงานออกใบรับรอง (Certificate Authority: CA)

นิยามตาม [NIST Glossary แหล่งอ้างอิง](https://csrc.nist.gov/glossary/term/digital_certificate)
- ชุดข้อมูลที่ใช้ระบุกุญแจสาธารณะได้อย่างเฉพาะเจาะจง โดยมีกุญแจส่วนตัวที่สอดคล้องกันและมีเจ้าของที่ได้รับอนุญาตให้ใช้คู่กุญแจดังกล่าว ใบรับรองประกอบด้วยกุญแจสาธารณะของเจ้าของและอาจมีข้อมูลอื่น ๆ เพิ่มเติม อีกทั้งได้รับการลงลายมือชื่อดิจิทัลโดยหน่วยงานรับรอง (Certification Authority) ซึ่งเป็นบุคคลหรือหน่วยงานที่เชื่อถือได้ เพื่อยืนยันความเชื่อมโยงระหว่างกุญแจสาธารณะกับเจ้าของกุญแจนั้น

## ยกตัวอย่างให้เห็นภาพ เช่น
ลองเปรียบเทียบกับ "บัตรประชาชน"
สมมติคุณไปติดต่อธนาคาร พนักงานจะรู้ได้อย่างไรว่าคุณคือ "คุณ" จริงๆ ไม่ใช่คนแอบอ้าง? คุณต้องยื่น บัตรประชาชน ให้ดู ซึ่งในบัตรจะมีองค์ประกอบตรงตามนิยามเป๊ะ:

- ชื่อและที่อยู่ของคุณ = ชื่อองค์กร/บุคคล และที่อยู่ทางธุรกิจ

- รูปถ่ายของคุณบนบัตร = Public Key (กุญแจสาธารณะที่เอาไว้ยืนยันตัวตนให้คนอื่นดู)

- เลขบัตร 13 หลัก & วันหมดอายุ = หมายเลขซีเรียล (Serial Number) และวันหมดอายุของใบรับรอง

- ตราครุฑ / ลายเซ็นนายทะเบียน (กรมการปกครอง) = ลายเซ็นดิจิทัลของ CA (Certificate Authority) ซึ่งเป็นหน่วยงานกลางที่ทุกคนเชื่อถือ เป็นคนออกบัตรให้เพื่อรับรองว่า "รูปนี้กับชื่อนี้เป็นคนเดียวกันจริงๆ"
