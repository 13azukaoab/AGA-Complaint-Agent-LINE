# Task Tracking — AGA Complaint Agent (LINE)

อัปเดตล่าสุด: 8 ตุลาคม 2569 (mirror สรุปข้ามกลุ่ม + คำสั่ง #groupid + บังคับ # นำหน้า)

---

## ✅ เสร็จแล้ว — ระบบ Production พร้อมใช้งาน 100%

### Phase 18 — Mirror สรุปข้ามกลุ่ม + #groupid + บังคับ # (8 ต.ค. 2569) ✅ deploy แล้ว (revision 00020-4h4)

> โจทย์: กลุ่มใหม่ (ผู้บริหาร) `C508e43f2cdf1d654eb8740b813a41008` ต้องเห็น Flex สรุปของกลุ่มหน้างาน `Cc0527...` — แยก "กลุ่มแสดง" ออกจาก "กลุ่มต้นทางข้อมูล"

**① Mirror สรุปข้ามกลุ่ม (commit `9115f0b`):**
- `src/notify.js` — type `weekly`/`monthly` เปลี่ยนจาก "ยิงกลุ่มตัวเอง" → อ่าน env **`SUMMARY_MIRRORS`** (`"กลุ่มแสดง:กลุ่มต้นทาง"` หลายคู่คั่น `,`)
- คำนวณสรุปจาก `source` → `pushFlex` เข้า `display` · dev override: `?display=&source=` (คู่เดียว) · `?group=` (แสดงสรุปตัวเอง)
- env ตั้งจริง 2 คู่: `Cc0527...:Cc0527...` (กลุ่มหน้างานดูตัวเอง) + `C508e43f...:Cc0527...` (กลุ่มใหม่ดูของหน้างาน)
- ⚠️ ค่า env มี `,` → ตั้งผ่าน `--update-env-vars "^@^SUMMARY_MIRRORS=..."` (เปลี่ยน delimiter)

**② คำสั่ง `#groupid` (commit `4cfde90`):**
- `src/index.js` — พิมพ์ `#groupid` ในกลุ่ม → บอทตอบ Group ID กลับ (ใช้ตั้งค่า SUMMARY_MIRRORS / ALLOWED_GROUP_IDS เอง)

**③ บังคับ `#` นำหน้า (commit `b498936` + `a1e7c2a`):**
- `#สรุปเดือน` / `#สรุปสัปดาห์` / `#groupid` / `#dashboard` / `#ขอลิงค์` — เปลี่ยน `#` จาก optional → **บังคับ** (anchored `^#...$`) กันคำในประโยคปกติทริกเกอร์บอท/เด้ง Flex เกินจำเป็น
- คงเดิมไม่ต้องมี `#`: `งานค้าง`, `ปิดงาน Wxxx`

**④ Docs (commit `c523e83`, `31746be`):** README ตารางคำสั่ง (เพิ่ม # commands) + env SUMMARY_MIRRORS + scheduler weekly/monthly · ลบแถว "ปิดงานพร้อมรูป" (ยกเลิกเก็บรูปแล้ว)

**Deploy:** build/deploy จาก **เครื่อง local** (gcloud login ไว้แล้ว ไม่ต้องเปิด Cloud Shell) → revision 00017→00020 · ✅ ทดสอบ push monthly เข้ากลุ่มใหม่ผ่าน (`sent:1`) · user ยืนยันใช้งานได้ปกติ

### Cost Optimization + ยกเลิกเก็บรูป (5 ต.ค. 2569) — ✅ deploy แล้ว (revision 00016-sbn)
> เป้าหมาย: ลดค่า Gemini (฿377 YTD = ~90% ของค่า agent) — Cloud Run ถูกมาก (~฿45)
> deploy: image digest `1cff89f...` (เก่า `758e1402`), revision `aga-complaint-agent-00016-sbn` serving 100%

**โค้ด (3 commit: `9b6e556` ลบรูป · `657db02` A+B · `1b9aed6` docs):**
- **A — pre-filter chatter:** `isTrivialChatter()` ใน `src/gemini.js` คัดข้อความตอบรับ/ทักทาย/emoji ล้วน ก่อนยิง Gemini (conservative — ทดสอบแล้ว complaint ไม่ดรอป)
- **B — ย่อ prompt:** บีบ prose/ตัดคำอธิบายซ้ำ เก็บ mapping อาคารครบ 67 แห่ง + ย้าย `${text}` ไปท้ายสุด
  - หมายเหตุ: prod ใช้ `GEMINI_MODEL=gemini-3.8-flash` (env override) ต้อง prompt ≥4,096 tok ถึง cache ได้ — prompt เรา ~1,500 tok จึง **ลด token ตรงๆ** แทน caching
- **ยกเลิกระบบเก็บรูปจาก LINE:** ลบ `uploadPhotoToGCS`/`appendClosePhoto`/`pendingPhotos`/`recentCloses` + ตัด dependency `@google-cloud/storage` — ปิดงานด้วยข้อความอย่างเดียว เก็บรูป manual
  - ⚠️ **bucket `aga-complaint-photos` คงไว้** — ยังเก็บไอคอนปลวก Flex (`icons/termite.png`) + รูปเก่าในชีต

**ล้างของค้าง project เก่า `qcs-bait-app-v5` (ตรวจ SKU แล้ว — ฿119/ปี):**
- รูป (Cloud Storage) ~฿0.09/ปี เท่านั้น — ไม่ใช่ตัวแพง
- ✅ ลบ Cloud Run service เก่า `aga-complaint-agent` (min-instances>0 ค้าง) → −฿87/ปี
- ✅ ลบ image เก่าใน repo `cloud-run-source-deploy` (9.99 GB) → −฿25/ปี
- คงไว้: bucket `aga-complaint-photos`, repo `gcf-artifacts` + 4 Cloud Functions ของ QCS Bait App (ยังใช้อยู่)

**รวมประหยัด:** ~฿112/ปี (ของค้าง) + ค่า Gemini ที่ลดต่อเนื่องหลัง deploy
- ⏳ ค้าง: เฝ้า accuracy 2-3 วันแรก (log `⏭️ pre-filter` + ความแม่นแยกตึก/severity) · ดู bill เดือนหน้าว่า gen-lang (Gemini) ลดจริง

### Phase 1–4 — Core System
- LINE Webhook รับข้อความจากกลุ่ม
- Gemini AI วิเคราะห์ complaint + กรองสรุปประชุม/ขอข้อมูล/นัดหมาย
- Google Sheets บันทึกข้อมูล (columns A–U)
- Deploy บน Google Cloud Run ✅

### Phase 6 — Work Order Close System
- `src/index.js` — ตรวจ command `รับทราบ WXXX` / `ปิดงาน WXXX [วิธีปิด]`
- `src/sheets.js` — เพิ่ม WO ID (column N) + status columns (O–U)
- ทดสอบ end-to-end ผ่าน: complaint → WO ID → รับทราบ → ปิดงาน
- catchCount: ดึงจาก regex `/(\d+)\s*ตัว/` → column U

### Phase 7 — Notification System (เสร็จและทดสอบจริงแล้ว ✅)
- `src/notify.js` — 3 endpoint types ทำงานครบ:

| Type | เวลา | พฤติกรรม |
|------|------|---------|
| `?type=morning` | 08:30 | ส่งทุกกลุ่มใน `ALLOWED_GROUP_IDS`: 🔴 งานค้างข้ามวัน / 🟢 ไม่มีค้าง |
| `?type=check` | 12:00 | งานเปิดวันนี้เท่านั้น — ส่งเฉพาะกลุ่มที่มีค้าง |
| `?type=daily` | 17:30 | สรุปรายวัน: งานวันนี้ทั้งหมด แยก ปิด/ยังไม่ปิด |

- `src/sheets.js` — เพิ่ม `groupId` ใน `getAllWorkOrders()` (แก้ bug daily ไม่ส่ง)
- Cloud Scheduler 3 jobs: `aga-notify-morning` / `aga-notify-check` / `aga-notify-daily`
- `ALLOWED_GROUP_IDS=Cc0527ed1a845f03d9a01ab04b1835e56` set ใน Cloud Run env
- Security: `/notify` ป้องกันด้วย `X-Notify-Key` header — บอทภายนอกโดนบล็อก 403
- ลด 16:00 ออก (ทับซ้อนกับ 12:00) — `aga-notify-check` เหลือแค่ 12:00

### Phase 8 — Dashboard (เสร็จ 100%)
- `dashboard.html` — single-file HTML เชื่อม `/api/dashboard`
- KPI cards, กราฟ 7 ชุด (ชนิดแมลง/พื้นที่/SLA/แนวโน้ม/catchCount ฯลฯ)
- VS Mode: เปรียบเทียบเดือน/อาคาร/กลุ่ม LINE
- Keyboard Shortcuts: ESC / 1 / 2 / / / ← → / R / C / ?
- Photo modal: หลายรูป + ลูกศร + download
- Manual refresh, Export CSV + PDF
- Netlify redirect: `/` → `/dashboard.html`
- URL: `https://aga-complaint-agent-line.netlify.app/dashboard.html`

### Phase 9 — Commands & UX
- `index.js`: command "dashboard" / "ขอลิงค์" → reply ลิงค์ Netlify
- `index.js`: command "งานค้าง" → รายการงานที่ยังไม่ปิดในกลุ่ม
- Sheet column U หัวข้อ "จำนวนที่ติด" ✅

### Phase 10 — Bug Fixes & Notify Enhancement (18 มิ.ย. 2569)

**Bug Fixes:**
- `index.js`: regex ปิดงาน รองรับ 2 รูปแบบ — `"ปิดงาน W009 ..."` และ `"W009 ปิดงาน ..."` (เดิมรูปแบบที่ 2 กลายเป็นเปิด WO ใหม่)
- `index.js`: `handleClose` เปลี่ยน `pushMessage` → `safeReply` (ปิดงานแล้ว reply ไม่ขึ้นในบางกลุ่ม)
- Cloud Run `ALLOWED_GROUP_IDS`: เพิ่มกลุ่มที่ 2 — morning alert ส่งครบทั้ง 2 กลุ่มแล้ว
- `gemini.js`: เพิ่มกฎกรอง "ปิดงาน" ไม่ให้ Gemini จัดเป็น complaint

**Notify Format Upgrade:**
- 08:30: เพิ่มเบอร์ติดต่อ + format เหมือน "งานค้าง" (emoji/ชั้น/เวลา)
- 12:00: เปลี่ยน format ใหม่เหมือน "งานค้าง" (เดิมเป็น plain text)
- 17:30: เพิ่ม เวลาปิด / ผู้ปิด / วิธีปิด / จำนวนที่จับได้ ในส่วน ✅ ปิดแล้ว

**Canonical Building Names:**
- `gemini.js`: เพิ่ม location map 6 อาคาร (สยามมินทร์, 100ปีฯ, เฉลิมพระเกียรติ ฯลฯ)
- `scripts/fix-locations.js`: script แก้ชื่ออาคารใน Sheet ย้อนหลัง (รัน manual เมื่อต้องการ)
- แก้ข้อมูลเก่าใน Google Sheet 7 row แล้ว

### Phase 11 — Dashboard: Column Filter + Heatmap Upgrade (24 ก.ค. 2569)

**Column Filter (ตารางรายการงาน):**
- เพิ่มแถว filter ใต้หัวตาราง 13 คอลัมน์ — text input (WO/วันที่/ผู้แจ้ง/พื้นที่/ชั้น/วิธีปิด) + dropdown (กลุ่ม LINE/ชนิด/สถานะ/ผู้ปิดงาน)
- `passColFilters()` กรอง AND ร่วมกับ search box / date range เดิม
- ปุ่ม "ล้าง" reset ทุก column filter ด้วย

**Heatmap อาคาร×เดือน:**
- เปลี่ยนโทนสีน้ำเงิน → แดง (อ่านง่ายขึ้น)
- คลิกชื่อตึก หรือคลิกช่อง (cell) → drill-down ไปตารางรายการงาน (กรอง location, คลิก cell กรองเดือนนั้นด้วย)
- เพิ่มคอลัมน์ "แนวโน้ม" ▲/▼ เทียบเดือนล่าสุด vs เดือนก่อน
- Dropdown เลือกช่วงเดือน (3/6/12) และจำนวนตึกที่แสดง (5/10/20/ทั้งหมด)

**Bug Fix — Quick Date Preset:**
- แก้ `toISOString()` (UTC) → local date string ป้องกันวันที่เพี้ยนข้ามเขตเวลา
- "เดือนนี้" เดิม bug ใช้สิ้นเดือนก่อนหน้าเป็น `to` → แก้เป็นวันที่ 1 ถึงสิ้นเดือนปัจจุบันจริง
- "สัปดาห์นี้" แก้ให้ครอบจันทร์–อาทิตย์ (เดิม to = วันนี้)

ไฟล์ที่แก้: `dashboard.html` (commit `5255c0f`)

### Phase 12 — Summary in "งานค้าง" + Sheet Cleanup (24 ก.ค. 2569)

**Summary column M:**
- `src/sheets.js` — `getOpenWorkOrders()` เพิ่ม field `summary: row[12]` (column M)
- `src/index.js` — คำสั่ง "งานค้าง" แสดง 📝 สรุปเนื้อหา complaint (ตัด 60 ตัวอักษร)
- commit `01f239d` — deploy ผ่าน Cloud Build

**Sheet Cleanup (รัน script แล้ว):**
- ลบ W035, W037 (ซ้ำ) + แก้ W040 floor → ชั้น 2 ผ่าน `scripts/fix-sheet-duplicates.js`

**Diagram + gitignore:**
- ปรับ layout ผัง workflow `AGA-Complaint-Agent.drawio` + gitignore `.drawio.bkp` — commit `2b61189`

**ยกเลิกจาก TODO (user ตัดออก):**
- Monthly spend cap Gemini (ค่าใช้จ่ายต่ำ ~฿3/เดือน)
- อัปเกรด LINE OA plan (ใช้ Free ต่อ)

### Phase 13 — Dashboard: Excel-filter + a11y + กราฟชนิด×อาคาร (24 ก.ค. 2569)

**ตาราง "รายการงาน" — filter แบบ Excel (commit `3251d20`):**
- "วันที่แจ้ง" → popup เลือกช่วงวันที่ (from-to)
- "ผู้แจ้ง/ชนิด/พื้นที่/ผู้ปิดงาน" → multi-select checkbox + ค้นหา + เลือกทั้งหมด
- popup ใช้ `position:fixed` หนี clip ของ overflow-x · ปิดด้วยคลิกนอก/ESC/scroll

**a11y + popup flip (commit `de88642`):**
- muted text (slate-400 → slate-500) ใน light mode ผ่าน contrast 4.5:1 (เดิม 2.3-2.6) · dark mode คงเดิมผ่าน `body:not(.dark)` + helper `MUTED()`
- placeholder เข้มขึ้น · heatmap header/canvas ใช้สี mode-aware
- filter popup flip ขึ้นเมื่อพื้นที่ล่างจอไม่พอ

**กราฟใหม่ "ชนิดสัตว์รบกวน แยกตามอาคาร" (commit `66d918d` + `114d212`):**
- Stacked bar แนวนอน — แต่ละแท่ง = 1 อาคาร แบ่งสีตามชนิด (top 6 + "อื่นๆ")
- คลิกแท่ง → กรองตารางเฉพาะอาคารนั้น
- filter bar ของกราฟเอง (อิสระจากตาราง): อาคาร multi-check (เทียบหลายตึก) + เดือน dropdown + ชนิด multi-check + ล้าง
- สีชนิดคงที่ (`pestColorFor`) จัดตามความถี่รวม ไม่เปลี่ยนตาม filter

**กฎใหม่ใน CLAUDE.md (commit `646cb82`):**
- งาน design สำคัญ → ทำ preview/mockup ให้ user เลือกก่อนเขียนโค้ดจริง

ไฟล์ที่แก้: `dashboard.html`, `CLAUDE.md`

**⚠️ ค้างตรวจเอง:** Cloud Build deploy ของ commit `01f239d` (summary column M — backend) — ดูที่ Cloud Build History (gcloud ไม่ได้ติดตั้งบนเครื่อง local จึงเช็คแทนไม่ได้)

### Phase 14 — Dashboard: Sidebar redesign + หน้า "อาคาร × เดือน" + Building Normalize (30 ก.ค. 2569)

**Sidebar layout ใหม่ (แทน tab bar เดิม) — mockup 5B ที่ user เลือก:**
- Sidebar ซ้าย: ภาพรวม / เปรียบเทียบ VS / **อาคาร × เดือน (ใหม่)** / Heatmap ชั้น / Work Orders / รูปหลักฐาน / Export CSV-PDF / Shortcuts / ตั้งค่า-สมาชิก (placeholder)
- Mobile responsive (ทดสอบ iPhone 15 Pro 393×852): sidebar → drawer + hamburger ☰, grid ปรับเป็น 1-2 คอลัมน์
- commit `00234cc`, `b096de2`

**หน้าใหม่ "อาคาร × เดือน" — 6 มุมมอง + ฟีเจอร์เสริม 1-5 (ตาม mockup ที่ user เลือกทำทั้งหมด):**
- Heatmap อาคาร×เดือน (Top 15, ไล่สี 7 ระดับ) + Stacked Bar (Top 6 + อื่นๆ) + Δ% vs เดือนก่อน + Top Movers ↑↓ + Small Multiples 12 อาคาร
- **[1] Drill-down** — คลิกแถวอาคาร → modal รายการงาน (WO/วันที่/ชั้น/สถานะ/SLA/รูป)
- **[2] Auto-insight** — สรุปข้อความอัตโนมัติ (เทรนด์ MoM, hotspot ใหม่, อันดับ 1, งานค้าง)
- **[3] ดาวน์โหลด PNG** ปุ่ม ⬇ บน stacked bar
- **[4] เลือกช่วงเดือน** segment 3/6/12/ทั้งหมด
- **[5] KPI sparkline** ในการ์ด (งานรวม/hotspot#1/hotspot ใหม่/%ปิด)
- Filter ชนิดสัตว์แบบ **multi-select checkbox** (ใช้ร่วมกับ filter บนตารางหลัก ผ่าน `colState.pestType`)
- commit `00234cc`, `5ab777d`

**Bug fixes (แจ้งจาก user):**
- กราฟใน BPM โตไม่หยุด (Chart.js `responsive:true` บน canvas ที่ parent ไม่มี height ตายตัว) → wrap ด้วย `<div style="height:Xpx">` — commit `b096de2`
- PDF export กระจาย → print CSS หน้า BPM บังคับ 1 คอลัมน์ + ซ่อน sidebar
- ปุ่ม "รูปหลักฐาน" กดแล้วตารางว่าง (bug: search ไม่ครอบ closeMethod) → เปลี่ยนเป็น **แกลเลอรีรูป** (modal grid รวมรูปจากงานที่กรองอยู่)
- Small multiples ล้นกรอบมือถือ (canvas วัดค้าง 300px ตอน layout ยังไม่ reflow) → `max-width:100%` + `requestAnimationFrame` + resize handler
- เอากราฟ "งานตามความรุนแรง" ออกตามคำขอ
- commit `f652db3`

**Building Normalization — แก้ปัญหาอาคารซ้ำถูกแยกเป็นคนละพื้นที่ (สำคัญมาก):**
- User ส่งทะเบียนอาคารทางการ **67 อาคาร (Bldg_001–067, 5 กลุ่ม)** มาเทียบ
- สร้าง `docs/building-registry.md` — **single source of truth** (ทะเบียนเต็ม + คำ/สะกดที่ map เข้า + คู่ชื่อห้ามสับสน เช่น ศรีสังวาลย์≠ศรีสวรินทิรา)
- เพิ่มฟิลด์ `r.building` (normalize จาก `r.location`) ตอนโหลดข้อมูลครั้งเดียว ผ่าน `bpmBuildingOf()`
- **แก้ทั่วทั้ง dashboard ไม่ใช่แค่หน้า BPM** — filter คอลัมน์ "พื้นที่", กราฟ Top 10 พื้นที่, อาคาร×ชั้น (drill+heatmap), ชนิด×อาคาร, งานแจ้งซ้ำ ทั้งหมดเปลี่ยนมาใช้ `building`
- คง `location` ดิบไว้ที่ตาราง/ค้นหา/แกลเลอรีรูป/Export CSV (เก็บรายละเอียดหน่วยย่อย)
- ผลลัพธ์ verified: 90 ชื่อดิบ → 32 อาคารมาตรฐาน, total 186 ครบ, filter "ตึก 72 ปี" ได้ครบ 15 งานทุกหน่วยย่อย
- การตัดสินใจ: "หอพักพยาบาล" เดี่ยว→หอ 1 · หอพักนักศึกษาแพทย์≠ตึกปฏิบัติการสารสนเทศ (แยก) · ตึกวางแผนครอบครัวเก็บแยก · นอกทะเบียน→"อื่นๆ (นอกทะเบียน)"
- commit `bc1f48e`, `773ed52`

ไฟล์ที่แก้: `dashboard.html`, `docs/building-registry.md` (ใหม่), `mockups/5A-5B-5C-6*.html` (ใหม่)

### Phase 15 — gemini.js normalize + upgrade 3.6-flash (2 ส.ค. 2569) ✅ DONE

**สิ่งที่ทำ (commit `4b36b7d`):**
1. เพิ่ม normalize table 30+ alias เข้า prompt `src/gemini.js` (ครอบคลุมทะเบียน 67 อาคาร ที่ใช้จริง)
2. Warning คู่ชื่อคล้าย: ศรีสังวาลย์≠ศรีสวรินทิรา, อานันทมหิดล≠อานันทราช, ตึก 10≠อาคาร 100 ปี, ตึกนวมินทร์≠ตึก 84 ปี, หอพักนศพ.≠ปฏิบัติการสารสนเทศ
3. Conservative rule: ตรงชัดเจนเท่านั้น, สงสัย = คงชื่อดิบ (กัน over-normalize เช่น "ห้องยา 103")
4. Upgrade model `gemini-3.5-flash` → `gemini-3.6-flash` (Jul 21, 2026, output ถูกกว่า 17%)

**Test:**
- Local (`scratchpad/test_normalize.js`, 14 samples): 3.5-flash 12/14 OK + 2 correct fallback · 3.6-flash 12/14 OK + 2 correct fallback (identical)
- Production verified (2 ส.ค. 14:31): ข้อความจริง "ตึกสยามินทร์ ชั้น 2 ห้องจดหมายเหตุ" → Sheet บันทึก `location=ตึกสยามินทร์`, `floor=ชั้น 2` ถูกต้อง · W176 เปิด+ปิด+สรุปงานค้าง ครบรอบ

**Decision log (grill-me session):**
- Q1 quality vs cost → **quality** (ค่าใช้จ่ายจริง ~฿3/mo, mis-normalize เสียหายกว่าเซฟ)
- Q2 3.6 vs 3.5 flash → **3.6** (ใหม่กว่า, output ถูกกว่า, งานเป็น one-shot ไม่ใช่ agentic)
- Q3 rollout → **prompt + model รวม commit เดียว** (test local pass ทั้งคู่)
- Q4 timing → **deploy ทันที** (user online monitoring, blast ต่ำ, rollback = `git revert 4b36b7d`)

**ไฟล์ที่แก้:** `src/gemini.js`

**หมายเหตุ regression `findOriginalWO`:** followup ที่พิมพ์ alias เดิม (เช่น "ธนาคารเลือด") หลัง deploy → normalize เป็น "ตึก 72 ปี", จะไม่ match กับ WO เก่าที่เก็บ "ธนาคารเลือด" → สร้าง WO ใหม่แทน tag เป็น followup. Not fatal — พลาดแค่ flag, ระบบเปิดงานปกติ. รอข้อมูลเก่าอายุครบไม่ต้อง fix

---

### Phase 16 — Dashboard: หน้า "ผู้แจ้ง" + "ช่วงเวลาการแจ้ง" + Filter enhance + Chart-enlarge modal (4 ส.ค. 2569) ✅ DONE

**Grill-me spec ล็อก 4/4:** (1) Filter B chips · (2) Reporter ตาม mockup + chart-enlarge · (3) Time ตาม mockup · (4) Extras A+C

**4 commits deploy รอบเดียว (netlify auto):**
| # | Commit | Feat |
|---|---|---|
| 1 | `bd814b9` | Universal chart-enlarge modal + ปุ่ม 🔍 (14 charts) · ESC/click-outside/✕ ปิด |
| 2 | `5b59cce` | bpMonth → preset chips (7d/30d/90d/tm/all/custom) + date range |
| 3 | `67ab132` | หน้า "ผู้แจ้ง" 👤 + alert ผู้แจ้งซ้ำ + Export CSV + fix modal title |
| 4 | `72e715b` | หน้า "ช่วงเวลาการแจ้ง" ⏰ + heatmap 7×24 + hour/dow bar + line trend |

**สิ่งที่ทำจริง:**
- Sidebar เพิ่ม 2 items: `👤 ผู้แจ้ง` · `⏰ ช่วงเวลาการแจ้ง` (badge NEW)
- setTab handle 'reporter' + 'time'
- ใช้ `contactName` (col J) + `contactPhone` (col K) — NOT senderName
- Chart-enlarge modal (Q2 addon): universal button 🔍 บนกราฟทุก card, hover ให้เห็น, click เปิด modal ขนาด 960×540 · ปิด ESC/nokrob/✕
- Alert threshold (Q4A): ≥5 งาน/สัปดาห์/อาคารเดียว/ผู้แจ้ง
- Export CSV (Q4C): reporter+phone+count+bldg+top3pest+lastDate+%close (BOM Excel-safe)
- Fix mid-turn (user feedback): small multi mini-chart → title = ชื่ออาคารจาก sibling <p> · dataset ไม่มี label → hide legend (แก้ "undefined")

**Verified local:** 5 tabs switch OK · Reporter 65 คน / top คุณรุ่งนภา · Time 110 งาน peak 09:00 อังคาร · Heatmap 168 cells · Charts+modal+CSV คลีน zero error

ไฟล์ที่แก้: `dashboard.html`

#### Revision 1 — Reporter table แสดงชื่ออาคาร+ชั้น + ลบ NEW badge (commit `3c813f6`)

User feedback หลัง deploy: อยากเห็นชื่ออาคารจริงในตาราง (ไม่ใช่แค่จำนวน) + เพิ่มคอลัมน์ชั้น + เอา badge "NEW" ออก (ผ่านช่วงใหม่แล้ว)

- คอลัมน์ "อาคาร": จากตัวเลข count → **ชื่ออาคารจริง** เรียงตามความถี่ + `(n)` เมื่อ >1 ครั้ง (เช่น "ตึกสยามินทร์ (4), ตึก 84 ปี (3)")
- เพิ่มคอลัมน์ใหม่ "ชั้น" — list ชั้นทั้งหมดที่แจ้ง เรียง numeric (เช่น "ชั้น 2, ชั้น 10, ชั้น 11/2")
- `computeReporterStats` เพิ่ม `bldgCounts` (name→count) + `floors` (Set)
- Export CSV update ตาม (header เพิ่มชั้น)
- ลบ `<span class="sb-badge">NEW</span>` ออก 3 sidebar items

#### Revision 2 — Dataviz audit + palette fix (commit `cdf75e6`)

User สั่งให้ใช้ dataviz skill audit charts หน้า Reporter+Time — รัน `node scripts/validate_palette.js` จริง (ไม่เดา) พบ 4 ปัญหา แก้ครบ:

| # | ระดับ | จุด | ปัญหา | Fix |
|---|---|---|---|---|
| 1 | 🔴 Critical | `tmHeatmap` (วัน×ชั่วโมง) | Rainbow sequential (blue→amber→red) สำหรับ magnitude — ตรง anti-pattern "Rainbow / non-neighbor sequential" | เปลี่ยนเป็น blue เดียว 6-step monotone (จาก dataviz `palette.md` ramp) + แก้ text contrast (เข้ม/อ่อนตาม step) |
| 2 | 🟠 High | `chartHour`/`chartDow` | Peak-highlight amber ชนกับ status "warning" + base color ไม่ใช่ documented hex | Emphasis pattern: เทา (`#94a3b8`) ทุกแท่ง + blue (`#3987e5`) เด่นเฉพาะ peak |
| 3 | 🟡 Medium | `PEST_PALETTE` (ทั้งแอป) | CVD **FAIL จริง**: `#ca8a04`↔`#ea580c` ΔE 2.9 (ต้อง≥8), `#ea580c`↔`#dc2626` normal-vision 8.7 (ต้อง≥15) | แทนด้วย documented 6-slot `['#3987e5','#d95926','#199e70','#c98500','#d55181','#008300']` — validate PASS ทั้ง light+dark surface จริงของแอป (`#ffffff`/`#1e293b`) |
| 4 | 🟢 Low | `chartTopReporters`/`chartTimeLine` | hex ไม่ใช่ documented palette | Snap เป็น `#3987e5` |

**Fix #3 กระทบทั้งแอป** — `pestColorFor()` ใช้ร่วมกับ BPM stacked chart เดิม (ไม่ใช่แค่ Reporter) ตามกฎ "never mix themes within a dashboard"

Verified local: heatmap ไล่เฉดเดียวถูก, peak highlight เด่นชัด, pest แยกสีง่ายขึ้น

---

### Phase 17 — Flex สรุปรายสัปดาห์/รายเดือน + Cloud Scheduler (28 ก.ย. 2569) ✅

**ฟีเจอร์ใหม่:** สรุปงานเป็น **LINE Flex message** สวยงาม แยก weekly (header 🔵 น้ำเงิน) / monthly (header 🔴 แดง) — ต่อยอดจาก notify text เดิม

**Command on-demand (reply ฟรี ไม่กิน quota — แต่ละกลุ่มพิมพ์ = สรุปเฉพาะกลุ่มตัวเอง):**
- `#สรุปสัปดาห์` (หรือ `สรุปสัปดาห์`) → weekly สัปดาห์นี้ (จันทร์→ตอนนี้)
- `#สรุปเดือน` (หรือ `สรุปเดือน`) → monthly เดือนนี้ + เทียบเดือนก่อน ▲▼

**Scheduled (push):** Cloud Scheduler 2 job บน `aga-complaint-line` (asia-southeast1):
| job | cron | เวลา | สรุปช่วง |
|-----|------|------|---------|
| `aga-summary-weekly` | `30 8 * * 1` | จันทร์ 08:30 | สัปดาห์ที่แล้ว (จ-อา) |
| `aga-summary-monthly` | `30 8 1 * *` | วันที่ 1 08:30 | เดือนก่อน |

**เนื้อหาการ์ด (ตัดงานแจ้งซ้ำทุก metric):**
- KPI: งานทั้งหมด/ปิดแล้ว/ค้าง + อัตราปิด% · monthly เพิ่มแถบเทียบเดือนก่อน (งานเข้า ▲▼% + อัตราปิด ▲▼)
- ชนิดสัตว์ 6 หมวด (หนู/ปลวก/แมลงสาบ/ยุง/มด/อื่นๆ) + แถบ — **ปลวก = icon รูปจริง** (`gs://aga-complaint-photos/icons/termite.png`), ที่เหลือ emoji
- อาคาร TOP 3 (weekly) / TOP 5 (monthly) "(เคสแจ้ง)" — นับตาม location
- 🐀 หนูที่จับได้รวม (sum catchCount เฉพาะหมวดหนู)

**ไฟล์:**
- `src/summary.js` (ใหม่) — คำนวณสถิติจาก Sheet (รอบเวลา, จัดหมวดสัตว์, นับอาคาร, เทียบเดือน)
- `src/flex.js` (ใหม่) — สร้างการ์ด Flex จากข้อมูล (weekly/monthly)
- `src/index.js` — command #สรุปสัปดาห์/#สรุปเดือน (real data, reply) + ลบ sample builders
- `src/notify.js` — เพิ่ม type=weekly/monthly (push, รองรับ `?group=` สำหรับ dev)
- commit `3682be0` — validated กับข้อมูลจริง 428 WOs

**Security:** คืน `NOTIFY_KEY` ป้องกัน /notify (scheduler ส่ง header `X-Notify-Key`) — /notify ไม่มี key = **403** ✅

**✅ Go-live แล้ว (28 ก.ย.):**
- ตั้ง `ALLOWED_GROUP_IDS=Cc0527...,C0c96...` (2 กลุ่ม) + แก้ scheduler URI เอา `&group=` ออก → **auto-push ยิงครบทุกกลุ่มใน list**
- **command #สรุปสัปดาห์/#สรุปเดือน = ใช้ได้ทุกกลุ่มที่บอทอยู่** (on-demand ไม่จำกัดกลุ่ม, ไม่ต้องอยู่ใน ALLOWED_GROUP_IDS)

**⚠️ เหลือ (ทำเมื่อพร้อม):**
1. **push quota เต็ม 0** ตอนนี้ → scheduled ยิงจริงได้ตอน LINE reset ต้นเดือน (~1 ต.ค.) · weekly job แรก = จันทร์หน้า
2. เพิ่มบอทเข้ากลุ่มใหม่ → command ใช้ได้ทันที แต่ถ้าอยากให้ได้ **auto-push** ด้วย ต้องเพิ่ม group ID ใน `ALLOWED_GROUP_IDS`
3. pest icon อีก 5 ตัว (หนู/แมลงสาบ/ยุง/มด/อื่นๆ) ยังเป็น emoji — อยากเข้าชุดปลวก: หา icon เพิ่ม + อัปโหลด `gs://aga-complaint-photos/icons/`

**คำสั่งจัดการ scheduler:**
```bash
gcloud scheduler jobs list --project aga-complaint-line --location asia-southeast1
gcloud scheduler jobs run aga-summary-weekly --project aga-complaint-line --location asia-southeast1   # ยิงทดสอบทันที (กิน quota)
gcloud scheduler jobs pause|resume|delete aga-summary-weekly --project aga-complaint-line --location asia-southeast1
```

---

## 🖥️ Dev Environment (เครื่อง local — 4 ส.ค. 2569)

### Python + hookify แก้ 2 บั๊กเรียงกัน

1. **`python3`/`python` ใช้ไม่ได้** — Windows App Execution Alias ชี้ไป Microsoft Store stub แทน python.exe จริง (แม้ติดตั้ง Python จาก python.org แล้ว) → แก้ด้วย Settings → Apps → Advanced app settings → App execution aliases → toggle "Python (default)" + "Python install manager" off→on
2. **hookify rule ไม่ trigger แม้ python ใช้ได้แล้ว** — `config_loader.py` เปิดไฟล์ด้วย `open(path, 'r')` ไม่ระบุ encoding → Windows default เป็น cp1252 → อ่านไฟล์ rule ที่มีภาษาไทย/emoji ไม่ออก → error ถูก swallow เงียบ (print stderr แล้ว skip) → แก้ด้วย `PYTHONUTF8=1` (User env var ถาวร, ตั้งผ่าน `[Environment]::SetEnvironmentVariable`)

**หลังแก้:** ต้องเปิด Claude Code session ใหม่ (terminal ใหม่) ให้ env var มีผล — verified ผ่าน direct script test แล้ว (`permissionDecision: deny` ออกถูกต้อง) แต่ยังไม่ได้ verify ผ่าน live session จริง (รอ user เปิดเครื่องรอบหน้า)

### Hookify rules ที่สร้างไว้ (ยังไม่ commit — `.claude/` ถูก gitignore)

| Rule | File | Action | Trigger |
|---|---|---|---|
| `block-secret-commit` | `.claude/hookify.block-secret-commit.local.md` | 🚨 block | `git add` โดน `Secret Key.env` / `credentials/*.json,txt,pem,key` / `.env` |
| `remind-test-gemini` | `.claude/hookify.remind-test-gemini.local.md` | ⚠️ warn | Edit/Write `src/gemini.js` — เตือนรัน `test_normalize.js` |

**TODO เปิดเครื่องรอบหน้า:** ทดสอบ `git add -f "Secret Key.env"` ใน session ใหม่ → ควรโดน block จริง (รอบก่อนหน้ายังไม่ block เพราะ 2 บั๊กข้างบน)

---

## 📋 สถานะระบบปัจจุบัน (8 ต.ค. 2569)

| Component | สถานะ |
|-----------|-------|
| **GCP Project** | ✅ **`aga-complaint-line` (#929114248743)** — ย้ายจาก `qcs-bait-app-v5` (28 ก.ย.) · มี lien กันลบ |
| **Cloud Run URL** | ✅ `https://aga-complaint-agent-929114248743.asia-southeast1.run.app` |
| Cloud Run Backend | ✅ **revision 00020-4h4** · `--no-cpu-throttling` + 512Mi · SA `929114248743-compute@` |
| Netlify Dashboard | ✅ commit `cdf75e6` (Phase 16 + dataviz audit fix — ล่าสุด, ยังไม่แตะตั้งแต่ ส.ค.) |
| Gemini Model | ✅ `gemini-3.8-flash` + retry · key จาก `aga-complaint-line` (paid tier) · override ผ่าน env `GEMINI_MODEL` (สลับ 3.6 ได้ถ้า 3.8 เจอ 503 บ่อย) |
| Google Sheet Grid | ✅ ขยายอัตโนมัติเมื่อเต็ม (`ensureGridCapacity` — commit `26c7fb2`) |
| Cloud Scheduler morning (08:30) | ⏸️ **Paused ตั้งใจ** (user ยืนยัน 31 ก.ค. 2569) |
| Cloud Scheduler check (12:00) | ⏸️ **Paused ตั้งใจ** (user ยืนยัน 31 ก.ค. 2569) |
| Cloud Scheduler daily (17:30) | ✅ Enabled |
| Cloud Scheduler weekly (จันทร์ 08:30) | ✅ Enabled — Flex สรุปรายสัปดาห์ (ตาม SUMMARY_MIRRORS) |
| Cloud Scheduler monthly (วันที่ 1 08:30) | ✅ Enabled — Flex สรุปรายเดือน (ตาม SUMMARY_MIRRORS) |
| ALLOWED_GROUP_IDS | ✅ 2 กลุ่ม: ศิริราช + Test (ใช้กับ morning/daily) |
| SUMMARY_MIRRORS | ✅ 2 คู่: `Cc0527...:Cc0527...` + `C508e43f...(Project.ศิริราช_พุทธมณฑล):Cc0527...` |
| Security `/notify` | ✅ X-Notify-Key header |
| Budget alert | ✅ `AGA Siriraj Complaint Bot_Budget Alert (เฉพาะบอทศิริราช)` **฿100/เดือน** — เตือน 50% / 90% / 100% + forecast 100% (ปรับจาก ฿50, 50/100% เมื่อ 27 พ.ย. 2569) · budget อื่นในบัญชี: Bait Bot ฿150, ยอดรวมทั้งบัญชี ฿300 |
| Cloud Run billing | ⚠️ `cpu-throttling: false` (instance-based) — **ตั้งใจ** เพราะ webhook ตอบ 200 ก่อนแล้วค่อยประมวลผล · ค่าใช้จ่ายพุ่งช่วงปลายเดือนเพราะ free tier หมด (ดู incident 27 พ.ย.) |
| Building Name Normalize (Dashboard) | ✅ 32 อาคารมาตรฐาน จากทะเบียน 67 อาคาร — `docs/building-registry.md` |
| Building Name Normalize (gemini.js / ต้นทาง) | ✅ Deploy 2 ส.ค. — production verified (W176 = ตึกสยามินทร์) |

> ✅ **หมายเหตุ 31 ก.ค.:** user ยืนยันแล้วว่า pause morning (08:30) + check (12:00) **เป็นการตั้งใจ** ไม่ใช่ bug/ลืมเปิด — ตอนนี้กลุ่ม LINE จะได้รับแจ้งเตือนแค่สรุปรายวันตอนเย็น (17:30) เท่านั้น ถ้าต้องการเปิด morning/check กลับมาในอนาคต ไปที่ Cloud Scheduler console → เลือก job → กด Resume

---

## 🩹 ประวัติปัญหา (Incident Log)

> บันทึกปัญหาที่เจอจริงในระบบ production พร้อมสาเหตุ+วิธีแก้ — เผื่อเกิดซ้ำจะได้เช็ค pattern ได้เร็ว

### 27 พ.ย. 2569 — ค่า Cloud Run พุ่งช่วง 23–26 พ.ย. (ไม่ใช่ bug — free tier หมด)

- **อาการ:** กราฟ billing ของ project `aga-complaint-line` รายวันกระโดดจาก ~฿0.3–2 เป็น ฿6–13/วัน · 23–26 พ.ย. รวม ฿33.08 เทียบกับ 16–22 พ.ย. ฿6.31 (+1,037%)
- **สาเหตุ:**
  1. **Free tier รายเดือนของ Cloud Run หมด** (ใช้ร่วมกันทั้ง billing account) — CPU 16–22 พ.ย. คิดเงิน ฿25.01 แต่ free tier หักให้หมด → จ่าย ฿0 · 23–26 พ.ย. คิดเงิน ฿28.41 แต่ free tier หักได้แค่ ฿2.56 → จ่าย ฿25.85 (ยืนยันด้วยการตัด `FREE_TIER` ออกจาก report แล้วส่วนลดหายหมด) · ช่วง 29–31 ต.ค. ก็เกิดแบบเดียวกัน แล้วรีเซ็ตวันที่ 1
  2. **ข้อความในกลุ่มเพิ่มขึ้นราว 2 เท่า** — webhook จาก LINE ~14 → ~27 ครั้ง/วัน (เป็นข้อความจริงทั้งหมด ไม่ใช่ bot) · ค่า Gemini/วัน ฿0.63 → ฿1.54
  3. ต้นเหตุที่ทำให้ free tier หมดเร็ว: `cpu-throttling: false` = instance-based billing → 1 ข้อความทำให้ instance เปิดค้างและเสียเงิน ~15 นาที (99% ของค่า Cloud Run คือ SKU "CPU (Instance-based billing)")
- **ทำไมยังไม่เปลี่ยนเป็น request-based:** webhook ตอบ 200 ก่อนแล้วค่อยประมวลผล ถ้าเปิด throttling งานหลังตอบจะค้าง · และย้ายงานไปทำก่อนตอบก็ไม่ได้ เพราะงานแจ้งปัญหาใช้เวลา median 8.4 วิ / p90 13.9 วิ / max 33.6 วิ + cold start ~4 วิ ขณะที่ LINE เคยตัดสาย (499) ที่ 3.6–5.9 วิ (18 พ.ย.) → ถ้าจะทำต้องใช้คิว **Cloud Tasks** (แผน B′: webhook ใส่คิวแล้วตอบ 200 → worker `/tasks/line-event` ประมวลผล → เปิด throttling)
- **ตัดสินใจ (user):** เลือก **A+C** — คง instance-based ไว้ (เสีย ~฿25–40 ปลายเดือน) + ปรับ budget alert เดิม (เฉพาะบอทศิริราช) เป็น ฿100/เดือน เตือน 50/90/100% + forecast 100% (ตัวที่ agent สร้างซ้ำถูกลบแล้ว) · ทำ B′ เมื่อ alert เตือนบ่อย หรือข้อความ/กลุ่มเพิ่มขึ้นจนค่าใช้จ่ายสูง (ประเมินว่าถ้าข้อความเพิ่ม 2 เท่า → ~฿150/เดือน)
- **วิธีเช็คครั้งหน้า:** Billing → Reports ใช้ URL params `timeRange=CUSTOM_RANGE;from=YYYY-MM-DD;to=YYYY-MM-DD;grouping=GROUP_BY_SKU;projects=aga-complaint-line` แล้วดูคอลัมน์ "Other savings" ของ SKU CPU ถ้าส่วนลดหายแปลว่า free tier หมด

### 31 ก.ค. 2569 — บอทตอบ "บันทึก Work Order ไม่สำเร็จ (ระบบขัดข้อง)" ทุกครั้ง

- **อาการ:** ทุกข้อความแจ้งงานใหม่ในกลุ่ม LINE ได้รับ `⚠️ บันทึก Work Order ไม่สำเร็จ (ระบบขัดข้อง)` — Gemini วิเคราะห์ได้ปกติ (เห็นข้อมูลครบ) แต่บันทึกไม่ติด
- **วิธีเช็คตอนเจอ:** `gcloud run services logs read aga-complaint-agent --region asia-southeast1 --limit=30 | grep "บันทึก Sheet ไม่สำเร็จ"`
- **สาเหตุจริง (จาก log):** `Range ('ชีต1'!A188:U188) exceeds grid limits. Max rows: 187` — **Google Sheet มีกริดแค่ 187 แถว เต็มพอดี** (header + 186 งาน) ไม่ใช่ปัญหาสิทธิ์ Service Account (เป็น Editor อยู่แล้ว) — อ่าน Sheet ได้ปกติ (dashboard โชว์ข้อมูลได้) แต่เขียนแถวใหม่ไม่ได้เพราะ grid ไม่มีที่ว่าง
- **แก้ทันที:** เพิ่มแถวใน Google Sheet UI (เพิ่ม 1000 แถว)
- **แก้ถาวร:** commit `26c7fb2` — เพิ่ม `ensureGridCapacity()` ใน `src/sheets.js`: ดัก error "exceeds grid limits" → `appendDimension` ขยายกริด +500 แถวอัตโนมัติ แล้วเขียนใหม่ (ไม่ต้องเพิ่มแถวเองอีกตลอดไป)
- **บทเรียน:** "อ่านได้ เขียนไม่ได้" ไม่ได้แปลว่าสิทธิ์เสมอไป — เช็ค log จริงก่อนสรุป root cause

### 24 ก.ย. 2569 — บอทเงียบทั้งระบบ (ไม่เปิด work order + "งานค้าง" ไม่ตอบ) ✅ แก้แล้ว

- **อาการ:** ส่งเคสใหม่/พิมพ์ "งานค้าง" ในกลุ่ม LINE บอท**ไม่ตอบอะไรเลย** ทุกคำสั่ง — ต่างจาก incident 31 ก.ค. ที่บอทยังตอบ error กลับมา (รอบนี้เงียบสนิท = backend ตาย)
- **วิธีเช็คตอนเจอ:**
  - ping backend: `curl -s -o /dev/null -w "%{http_code}" "https://aga-complaint-agent-396358198178.asia-southeast1.run.app/"` → ได้ **500/503/429** (ปกติต้อง 200)
  - อ่าน log severity: `gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="aga-complaint-agent" AND severity>=WARNING' --project qcs-bait-app-v5 --limit=10 --freshness=1d --format="value(timestamp,textPayload)"`
- **สาเหตุจริง (ลำดับเหตุการณ์):**
  1. **user ลบ project `qcs-bait-app-v5`** (ตั้งใจ/ทดลอง) → project เข้าสถานะ `DELETE_REQUESTED` (grace period ~30 วัน)
  2. project ถูกลบ → **billing หลุด** อัตโนมัติ → log แสดง `The request failed because billing is disabled for this project.`
  3. อาการหลอก: project ที่เพิ่งลบ metadata ยังค้าง → `gcloud describe/logging/billing link` ยัง**ทำได้** แต่ Cloud Run **start instance/deploy ไม่ได้** → ทุก request `429 no available instance` หรือ `500/503`
- **สิ่งที่หลงทางระหว่าง debug (บันทึกกันพลาดซ้ำ):**
  - ❌ ครั้งแรกสรุปว่าเป็น "billing disabled" อย่างเดียว → link billing account `01F132-3C808D-BB0970` กลับ (`billingEnabled: true`) **แต่ไม่หาย** เพราะตัว project ถูกลบ
  - ❌ `gemini-3.8-flash` (commit `6a1b649`) เคยสงสัยว่าชื่อ model ผิด → **ยืนยันแล้วว่าถูกต้อง** (อยู่ใน list models + generateContent HTTP 200) ไม่เกี่ยวกับ incident นี้
  - ✅ ตัวชี้ขาด: `gcloud run services update ... ` เด้ง error `Project #396358198178 has been deleted.` = project ถูกลบจริง
- **แก้:** user รัน (หรือสั่งให้รัน) `gcloud projects undelete qcs-bait-app-v5` → project กลับ `ACTIVE`
- **การกู้ (timeline):** undelete → project ACTIVE ทันที แต่ Cloud Run ค่อยๆ กลับมา — serving flap (200↔429) ~1-2 ชม. แล้วนิ่งเป็น 200 · control-plane (deploy/update) ยังค้าง `has been deleted` นานกว่า (แต่**ไม่จำเป็น**ต่อการที่บอทจะทำงาน — serving นิ่งพอแล้ว)
- **✅ ยืนยันหายจริง (24 ก.ย. ~15:30):** พิมพ์ "งานค้าง" → บอทตอบ "ไม่มีงานค้าง ✅" · ส่งเคสจริง → เปิด **W401** สำเร็จ (Gemini parse: หนู / อาคาร 100 ปีฯ ชั้น 6 / ผู้แจ้ง+เบอร์ครบ) + เขียน Sheet ติด
- **checklist ที่ใช้ยืนยัน:**
  1. ~~redeploy สำเร็จ~~ — ยังค้าง "deleted" (propagation ฝั่ง Google) **แต่ไม่จำเป็น** ข้ามได้
  2. ✅ ping `/` = 200 ติดกัน (ไม่ flap)
  3. ✅ "งานค้าง" → บอทตอบ
  4. ✅ เคสจริง → เปิด WO + เขียน Sheet
- **บทเรียน:** อย่าลบ Google Cloud project ที่ยังมี service รันอยู่ · billing error อาจเป็น**อาการปลายเหตุ**ของ project ที่ถูกลบ — เช็คด้วยคำสั่งที่แตะ control-plane (`services update`) จะเห็น "has been deleted" ชัดกว่า · undelete project แล้ว Cloud Run ไม่กลับมาทันที ต้องรอ propagate (นาที–ชั่วโมง)

### 28 ก.ย. 2569 — บอทเงียบซ้ำ (3 ปัญหาซ้อน) → ย้าย project ใหม่ ✅ แก้แล้ว

รอบนี้เจอ 3 ปัญหาคนละสาเหตุ ในวันเดียว:

**① Gemini credit หมด (เช้า — บอทไม่เปิด work):**
- อาการ: ส่งเคสใหม่ บอทไม่เปิด WO (แต่ "งานค้าง" ยังตอบ — เพราะ command นี้ไม่ใช้ Gemini)
- สาเหตุ: Gemini API ตอบ `402 RESOURCE_EXHAUSTED: prepayment credits depleted` → `analyzeComplaint()` คืน null → ข้าม ไม่เปิด WO
- แก้: **เติมเครดิต Gemini** ที่ https://ai.studio (billing account `01F132-3C808D-BB0970`) · ยืนยัน `gemini-3.8-flash` → 200 OK (ชื่อ model ถูก ไม่เกี่ยว)

**② LINE push quota เต็ม 300/300:**
- อาการ: push การ์ดเข้ากลุ่มไม่ได้ → `429 monthly limit`
- ไม่กระทบงานหลัก (ปกติบอทใช้ **reply ฟรี** ตอบเคสสด · push ใช้แค่ scheduler/backfill) — รอ reset ต้นเดือน หรือ upgrade LINE OA plan

**③ project `qcs-bait-app-v5` ถูกลบซ้ำ (สาย — บอทเงียบสนิท) → ย้าย project:**
- อาการ: "งานค้าง"/เคสใหม่ ไม่ตอบเลย · `curl /` = **404 จาก Google Frontend** (ไม่ใช่ของแอป) · log หยุดตั้งแต่ 25 ก.ย.
- สาเหตุ: **user เผลอลบ project เอง** (audit log: `DeleteProject` โดย oab_oabza) — undelete แล้ว project = ACTIVE แต่ **Cloud Run control-plane ค้าง `has been deleted`** (deploy/update ไม่ได้, URL ยัง 404) นานเกินรอ
- ตัดสินใจ: **ย้ายไป project ใหม่ `aga-complaint-line` (#929114248743)** เพื่อตัดปัญหาถาวร
- ขั้นตอนย้าย:
  1. สร้าง project + billing — ติด quota เต็ม (5 project) → **ปลด billing project เปล่า `gen-lang-client-0473769217`** เปิดช่อง
  2. เปิด API (run/build/ar/sheets/storage) + **lien กันลบ**
  3. `gcloud run deploy --source .` + env vars (LINE/Gemini/SHEET_ID) ผ่าน **default compute SA** `929114248743-compute@` + `--no-cpu-throttling --memory=512Mi`
  4. **แชร์ Google Sheet** ให้ SA ใหม่ (Editor) + ให้สิทธิ์ bucket `aga-complaint-photos` (`storage.objectAdmin`)
  5. **LINE webhook** → `https://aga-complaint-agent-929114248743.asia-southeast1.run.app/webhook` + Verify Success
  6. อัปเดต config/docs (commit `cc50739`): dashboard.html, cloudbuild.yaml, README, CLAUDE.md, deploy.md
- ยืนยันหาย: งานค้าง / เปิด **W412** / ปิด W412 / `/api/dashboard` 422 รายการ — ผ่านครบ
- backfill: **W409/W410/W411** (3 เคสที่ค้างตอน Gemini credit หมด) เขียนกลับเข้า Sheet
- ป้องกัน: ใส่ **lien กันลบทั้ง project เก่า + ใหม่** — เผลอกดลบซ้ำจะโดนบล็อก
- **บทเรียน:** (1) 404 จาก Google Frontend + `services update` เด้ง "has been deleted" = project ถูกลบจริง (แม้ `describe/list` ยังทำได้) (2) undelete คืน project แต่ Cloud Run อาจไม่ฟื้น — ย้าย project ใหม่เร็วกว่ารอ (3) billing account มี quota จำนวน project — ปลดตัวเปล่าเปิดช่องได้ (4) **ใส่ lien ทุก production project** กันมือลั่น

**อัปเดตเพิ่ม (28 ก.ย. บ่าย) — fix รูป + cleanup:**
- 🐛 พบ+แก้ bug: `uploadPhotoToGCS` (`src/index.js`) บังคับใช้ key file `qcs-bait-app-v5-...json` แม้บน Cloud Run → ไฟล์ไม่มีใน container → รูปไม่อัปโหลดบน project ใหม่ · แก้ให้ใช้ **metadata SA (ADC)** บน Cloud Run (commit `0a3ad01`, deploy revision 00004) — SA ใหม่มีสิทธิ์ bucket แล้ว
- 🪣 **bucket `aga-complaint-photos`:** คงไว้ที่ project เก่า (ล็อก lien กันลบ + SA ใหม่เข้าถึงได้) — ไม่ย้ายจริง เพราะชื่อ bucket เป็น global-unique การย้ายต้องแก้ URL รูปใน Sheet 400+ แถว = กระทบ production
- 🗑️ **service เก่าใน `qcs-bait-app-v5`:** ยังไม่ลบ (ไม่มีค่าใช้จ่าย scale-to-zero) — ลบเองได้ที่ Console เมื่อต้องการ

**อัปเดตเพิ่ม (28 ก.ย. บ่ายแก่ๆ) — บอทไม่เปิด WO อีก (2 สาเหตุใหม่ หลังย้าย):**
- **① GEMINI_API_KEY ที่กรอกตอน setup เป็น key ผิด (free tier):** log แสดง `429 free_tier_requests limit 20/day` — key ที่กรอกเข้า Cloud Run เป็นคนละตัว อยู่ free tier · แก้: อัปเดต env เป็น key ถูกจาก `Secret Key.env` (paid tier, ลงท้าย `...xWnVnA`) · **บทเรียน:** free tier = 429/`free_tier_requests` · paid = 402/`prepayment` — ดู error แยก tier ได้
- **② `gemini-3.8-flash` เจอ 503 "high demand" เป็นระยะ:** ทดสอบ 3.8 = 2/3 สำเร็จ · 3.6/3.7/flash-latest = 3/3 · แก้ (commit `de41921`): เปลี่ยน default → **`gemini-3.6-flash`** + เพิ่ม **`generateWithRetry`** (retry 3 ครั้ง 800ms→2s เมื่อเจอ 503/429/network) · override model ได้ผ่าน env `GEMINI_MODEL` · deploy revision 00006
- ✅ verified local: 2 เคสจริง (อดุลยเดช/สยามินทร์) คืนผลถูก + retry จับ transient error ได้
- ✅ verified production (revision 00006): เปิด **W414** สำเร็จ (ปลวก/ตึกอดุลยเดชวิกรม ชั้น5) · log ยืนยัน model = `gemini-3.6-flash` · retry ทำงานจริงใน prod
- ✅ user เปิด **Auto-reload** เครดิต Gemini แล้ว → กัน 402 (credit หมด) ไม่ให้ซ้ำ
- **สรุปเกราะป้องกันครบ:** paid key (กัน free-tier 429) + auto-reload (กัน 402) + 3.6-flash+retry (กัน 503) + lien (กันลบ project)

**อัปเดตเพิ่ม (28 ก.ย. เย็น) — Gemini key ตาย (เพราะลบ project) + multi-WO fix:**
- **ต้นเหตุ:** ลบ project `gen-lang-client-0473769217` (คิดว่าว่าง) แต่ที่จริง **Gemini key ของบอท (`...xWnVnA`) ผูกอยู่ที่นั่น** → key ตาย (`400 API_KEY_INVALID`) → บอทวิเคราะห์ไม่ได้ ไม่เปิด WO
  - ⚠️ **บทเรียนสำคัญ:** ก่อนลบ project **ต้องเช็คว่าไม่มี API key ที่ระบบใช้อยู่ผูกกับมัน** (ครั้งนี้เข้าใจว่าไม่ได้ใช้ key จากตัวนั้น แต่จริงๆ บอทใช้อยู่ → verify ก่อนลบเสมอ)
- **แก้:** สร้าง Gemini key ใหม่จาก AI Studio ใน project **`aga-complaint-line`** (บอทเอง — มี billing = paid tier + มี lien กันลบ → key ไม่ตายจากการลบ project อีก) · อัปเดต env service + Secret Key.env · ตั้ง `GEMINI_MODEL=gemini-3.8-flash` (ตาม user request) — revision 00007
- **Multi-WO bug (commit `3993df9`, revision 00008):** แจ้ง 2 เคสในข้อความเดียว → เปิด WO ครบ 2 (Sheet) แต่โชว์แค่ 1 การ์ด (WO ที่ 2 ใช้ push → quota เต็ม)
  - แก้: `replyMessage` รับ array → ส่งทุก WO เป็น**การ์ดแยกใน reply ครั้งเดียว** (LINE รับ 5 ข้อความ/reply, ฟรี ไม่กิน push) · เกิน 5 ค่อย fallback push · ทดสอบ W420+W421 โชว์ครบ
- **Deep audit ผ่านครบ:** paid tier (ยิง key 25 ครั้ง = 200 ทั้งหมด ไม่เจอ free_tier) · **เปิด WO เชื่อถือได้ ไม่ขึ้นกับ push** (Sheet write + retry — log พิสูจน์ W417 เขียน Sheet ติดแม้ push fail 429) · dashboard 426 รายการ · local+prod key ตรงกัน
- **Cleanup:** ลบ `gen-lang-client-0473769217` (ว่าง) สำเร็จ · `bait-check-in-webapp` user ลบเอง

---

## 📁 ไฟล์หลักของโปรเจกต์

| ไฟล์ | หน้าที่ |
|------|--------|
| `src/index.js` | Webhook handler + routing คำสั่งทั้งหมด |
| `src/sheets.js` | อ่าน/เขียน Google Sheets (columns A–U) |
| `src/notify.js` | Endpoint /notify — morning/check/daily + **weekly/monthly (Flex)** |
| `src/gemini.js` | เรียก Gemini AI + กรองข้อความที่ไม่ใช่ complaint |
| `src/summary.js` | **(ใหม่)** คำนวณสถิติสรุป weekly/monthly จาก Sheet |
| `src/flex.js` | **(ใหม่)** สร้าง LINE Flex การ์ดสรุป (weekly/monthly) |
| `dashboard.html` | Dashboard (VS Mode, Charts, Photo modal, Shortcuts) |
| `netlify.toml` | Redirect `/` → `/dashboard.html` |
| `CLAUDE.md` | กฎ deploy + commit |
| `docs/deploy.md` | ขั้นตอน deploy แบบละเอียด |
| `docs/task.md` | ไฟล์นี้ — tracking งาน |
| `docs/building-registry.md` | ทะเบียนอาคารมาตรฐาน 67 อาคาร — ใช้ normalize dashboard + อ้างอิง train บอท |

---

## 🛠 คำสั่งที่ใช้บ่อย

```bash
# ดู logs ล่าสุด
gcloud run services logs read aga-complaint-agent --region asia-southeast1 --limit=20

# ทดสอบ notify endpoints
curl -s "https://aga-complaint-agent-929114248743.asia-southeast1.run.app/notify?type=morning" | python3 -m json.tool
curl -s "https://aga-complaint-agent-929114248743.asia-southeast1.run.app/notify?type=check" | python3 -m json.tool
curl -s "https://aga-complaint-agent-929114248743.asia-southeast1.run.app/notify?type=daily" | python3 -m json.tool

# rollback ถ้า code พัง
git log --oneline
git revert <commit-hash>

# deploy ใหม่ (project ใหม่ aga-complaint-line)
cd ~/aga-agent && git pull origin main
gcloud config set project aga-complaint-line
gcloud run deploy aga-complaint-agent --source . --region asia-southeast1
# หมายเหตุ: env vars/SA ถูกตั้งไว้แล้ว — deploy ซ้ำจะคงค่าเดิม
```
