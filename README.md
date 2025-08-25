# werewolf-gm-helper
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Werewolf GM Helper — 40 Roles (TH)</title>
<style>
    :root{
        --bg:#0f1220; --card:#181c2f; --soft:#232846; --text:#e6eaf9; --muted:#aeb6dd; --acc:#7aa2ff; --danger:#ff7685; --ok:#6be19b; --warn:#ffb86b;
    }
    *{box-sizing:border-box}
    body{margin:0; font-family:system-ui,Segoe UI,Roboto,"TH Sarabun New",Prompt,Helvetica,Arial,sans-serif; background:linear-gradient(180deg,#0b0e1a, #121633 55%, #0b0e1a); color:var(--text)}
    .container{max-width:1200px;margin:auto;padding:20px}
    h1,h2,h3{margin:0 0 10px}
    h1{font-size:28px}
    h2{font-size:22px;color:var(--acc)}
    p{color:var(--muted)}
    .grid{display:grid;gap:14px}
    .g2{grid-template-columns:repeat(2,1fr)}
    .g3{grid-template-columns:repeat(3,1fr)}
    .card{background:var(--card); border:1px solid #243; padding:16px; border-radius:16px; box-shadow:0 8px 24px rgba(0,0,0,.25)}
    input,select,button,textarea{background:var(--soft); color:var(--text); border:1px solid #2d335a; border-radius:10px; padding:10px; width:100%}
    textarea{min-height:130px; resize:vertical}
    button{cursor:pointer; font-weight:600}
    .row{display:flex;gap:10px; align-items:center}
    .row > *{flex:1}
    .tag{display:inline-block; padding:2px 8px; border-radius:999px; background:#2a315d; color:#cfe; font-size:12px; margin-right:6px}
    .pill{padding:6px 10px; border-radius:999px; background:#1f274b; font-size:12px; display:inline-flex; align-items:center; gap:6px}
    .ok{background:linear-gradient(90deg,#1f4,#0b8)}
    .danger{background:linear-gradient(90deg,#f44,#b00)}
    .warn{background:linear-gradient(90deg,#fb3,#d70)}
    .muted{opacity:.8}
    table{width:100%; border-collapse:collapse; overflow:hidden; border-radius:12px}
    th,td{padding:10px; border-bottom:1px solid #2a3057; text-align:left}
    tr.dead{opacity:.55}
    .flex{display:flex; gap:10px; align-items:center; flex-wrap:wrap}
    .right{margin-left:auto}
    .hidden{display:none}
    .center{text-align:center}
    .log{max-height:220px; overflow:auto; padding:10px; background:#0e1330; border-radius:12px; border:1px solid #263}
    .footer{opacity:.7; font-size:12px; margin-top:8px}
    .inline-btn{display:inline-block; padding:6px 10px; border-radius:8px; border:1px solid #344; background:#1b2042; cursor:pointer}
    .summary{margin-top:20px; background:#121830; padding:16px; border-radius:16px}
    details summary{cursor:pointer}
    .role-chip{display:inline-block;margin:3px 6px 0 0; padding:4px 8px; border-radius:999px; background:#24305a; font-size:12px}
    .col{display:flex;flex-direction:column;gap:10px}
    .kbd{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace; background:#0e163a; border:1px solid #334; padding:2px 6px; border-radius:6px}
</style>
</head>
<body>
    <div class="container grid">
        <header class="card">
            <h1>🎲 Werewolf GM Helper — ตัวช่วยผู้ดำเนินเกม (40 โรล)</h1>
            <p>ไฟล์เดียว เล่นบนมือถือได้ — สุ่ม/กำหนดบทบาท, เดินเกมกลางคืน-กลางวัน, โหวต, บันทึกเหตุการณ์, และสรุปผล พร้อมคู่มือ 40 โรลภาษาไทย</p>
            <div class="flex"><span class="tag">ไทย</span><span class="tag">ออฟไลน์</span><span class="tag">ไม่มีโฆษณา</span><span class="tag">โฮสต์โหมด</span></div>
        </header>

        <section id="setup" class="card grid g2">
            <div>
                <h2>1) รายชื่อผู้เล่น</h2>
                <textarea id="names" placeholder="พิมพ์ชื่อ ผู้เล่นละ 1 บรรทัด"></textarea>
                <div class="row">
                    <button id="btnSample">ตัวอย่างรายชื่อ</button>
                    <button id="btnClear">ล้างรายชื่อ</button>
                </div>
                <div class="footer">ทิป: ใส่อีโมจิ/หมายเลขต่อท้ายชื่อได้ เช่น “แพร 🦊” ช่วยจับคู่ไว</div>
            </div>
            <div>
                <h2>2) โหมดมอบบทบาท</h2>
                <div class="grid">
                    <label class="row">วิธีมอบบทบาท
                        <select id="assignMode">
                            <option value="auto">สุ่มตามชุดโรล</option>
                            <option value="manual">กำหนดเองทีละคน</option>
                        </select>
                    </label>
                    <label class="row">ชุดโรล (แนะนำ)
                        <select id="preset">
                            <option value="classic">Classic: หมาป่า/ผู้ทำนาย/หมอ + ชาวบ้าน</option>
                            <option value="power">Power: เพิ่มกามเทพ/พราน/แม่มด/บอดี้การ์ด</option>
                            <option value="chaos">Chaos: ผสมโรลพิเศษเยอะ</option>
                            <option value="custom">Custom: เลือกเองจาก 40 โรล</option>
                        </select>
                    </label>
                </div>
                <details style="margin-top:6px">
                    <summary>เลือกโรลเอง (Custom)</summary>
                    <div id="rolePicker" class="flex" style="margin-top:8px; gap:8px; align-items:flex-start"></div>
                </details>
                <div class="row" style="margin-top:10px">
                    <button id="btnStart" class="ok">เริ่มเกม</button>
                    <button id="btnExport" class="inline-btn">บันทึกสถานะ (ไฟล์ .json)</button>
                    <input id="importJson" type="file" accept="application/json" />
                </div>
            </div>
        </section>

        <section id="game" class="card hidden">
            <div class="flex">
                <h2>⚙️ กระดานเกม</h2>
                <div class="right flex">
                    <span class="pill">รอบที่ <span id="round">1</span></span>
                    <span class="pill" id="phasePill">🌙 กลางคืน</span>
                    <button id="btnReveal" class="inline-btn">🔓 เผยบทบาท</button>
                    <button id="btnReset" class="inline-btn">เริ่มใหม่</button>
                </div>
            </div>

            <div class="grid g2" style="margin-top:10px">
                <div class="col">
                    <div>
                        <h3>รายชื่อผู้เล่น</h3>
                        <table id="tblPlayers"></table>
                    </div>

                    <div>
                        <h3>บันทึกเหตุการณ์</h3>
                        <div id="log" class="log"></div>
                    </div>

                    <div id="summary" class="summary hidden">
                        <h3>📊 สรุปผลเกม</h3>
                        <div id="summaryContent"></div>
                    </div>
                </div>

                <div class="col">
                    <div id="panelNight">
                        <h3>🌙 กลางคืน</h3>
                        <div class="grid">
                            <label>🐺 หมาป่าเลือกเป้าหมาย<select id="wolfTarget"></select></label>
                            <label>🔮 ผู้ทำนาย/ญาณทิพย์ ตรวจ<select id="seerTarget"></select></label>
                            <label>🛡️ หมอ/นักบวช/บอดี้การ์ด ปกป้อง<select id="docTarget"></select></label>
                            <label class="hidden" id="lblWitchSave">🧪 แม่มด (รักษา 1 ครั้ง)<select id="witchSave"></select></label>
                            <label class="hidden" id="lblWitchKill">☠️ แม่มด (พิษ 1 ครั้ง)<select id="witchKill"></select></label>
                            <label class="hidden" id="lblCupidA">💘 กามเทพ เลือกคู่รัก A<select id="cupidA"></select></label>
                            <label class="hidden" id="lblCupidB">💘 กามเทพ เลือกคู่รัก B<select id="cupidB"></select></label>
                            <label class="hidden" id="lblCult">🕯️ เจ้าลัทธิ ดึงเข้าลัทธิ<select id="cultTarget"></select></label>
                            <label class="hidden" id="lblAlpha">🐺‍⬛ จ่าฝูง เปลี่ยนเป็นหมาป่า (แทนฆ่า) <select id="alphaConvert"></select></label>
                        </div>
                        <div class="row" style="margin-top:8px">
                            <button id="btnResolveNight" class="ok">ยืนยันกลางคืน</button>
                            <button id="btnSkipNight">ข้ามกลางคืน</button>
                        </div>
                        <div id="seerResult" class="pill" style="margin-top:6px"></div>
                    </div>

                    <div id="panelDay" class="hidden">
                        <h3>☀️ กลางวัน & โหวต</h3>
                        <div class="row">
                            <label>เลือกผู้ถูกโหวต<select id="voteTarget"></select></label>
                            <button id="btnAddVote">เพิ่มคะแนน</button>
                            <button id="btnClearVote">ล้างคะแนน</button>
                        </div>
                        <table id="tblVotes" style="margin-top:8px"></table>
                        <div class="row">
                            <button id="btnExecute" class="danger">ประหาร</button>
                            <button id="btnSkipLynch">ไม่มีประหาร</button>
                        </div>
                    </div>

                    <div id="panelNotice" class="center" style="margin-top:10px"></div>

                    <details class="card" style="margin-top:12px">
                        <summary>📚 คู่มือโรล (40 บทบาท) — แตะเพื่อเปิด</summary>
                        <div id="roleDocs" style="margin-top:8px"></div>
                    </details>
                </div>
            </div>
        </section>
    </div>

<script>
// ============ ข้อมูลโรล 40 บทบาท (ชื่อ, สรุป, เงื่อนไข, โน้ต GM) ============
const ROLES40 = [
 {key:'CUPID', name:'กามเทพ', side:'พิเศษ', summary:'คืนแรกเลือกผู้เล่น 2 คนเป็นคู่รัก หากคนใดตาย อีกคนตายตามทันที', win:'ตามฝ่ายของคู่ หากต่างฝ่ายจะชนะเมื่อเหลือคู่รัก 2 คนสุดท้าย', notes:'GM เรียกคืนแรกเท่านั้น; สามารถเลือกตัวเองได้'},
 {key:'DRUNK', name:'ขี้เมา', side:'ชาวบ้าน*', summary:'คืนที่ 3 ถูกปลุกให้ทราบบทบาทจริงที่ซ่อนไว้', win:'ตามบทบาทจริง', notes:'เตรียมสุ่มการ์ดลับ 1 ใบให้คนนี้ตั้งแต่เริ่มเกม'},
 {key:'WITCHER', name:'จอมเวท', side:'ชาวบ้าน', summary:'แต่ละคืนทำใครสักคนเป็นใบ้ในวันถัดไป (ห้ามซ้ำเป้าเดิมในเกมเดียว)', win:'หมู่บ้านชนะ', notes:'แทร็ก “ใบ้แล้ว” ต่อผู้เล่น; โฮสต์กำกับบทสนทนา'},
 {key:'PRINCE', name:'เจ้าชาย', side:'ชาวบ้าน', summary:'ถูกโหวตประหารจะรอด เปิดเผยตน และสิ้นสุดวันทันที', win:'หมู่บ้านชนะ', notes:'ธง “กันโหวตครั้งแรก”'},
 {key:'CULT', name:'เจ้าลัทธิ', side:'ลัทธิ', summary:'ทุกคืนดึง 1 คนเข้าลัทธิ (เป้าหมายไม่รู้ตัว) ชนะเมื่อผู้เล่นที่เหลือ (ไม่รวมตน) อยู่ลัทธิทั้งหมด', win:'ลัทธิชนะเมื่อเหลือแต่สมาชิก', notes:'ถ้าตาย คนแรกที่ถูกดึงเป็นหัวหน้าคนใหม่ (ตัวเลือกปรับกติกา)'},
 {key:'VILLAGER', name:'ชาวบ้าน', side:'ชาวบ้าน', summary:'ไม่มีพลังพิเศษ ช่วยสืบหาหมาป่า', win:'หมู่บ้านชนะ', notes:''},
 {key:'AURA', name:'ญาณทิพย์', side:'ชาวบ้าน', summary:'ตรวจว่าผู้เล่นคนนั้นเป็นตัวละครพิเศษหรือไม่ (ไม่ใช่ชาวบ้าน/หมาป่าปกติ)', win:'หมู่บ้านชนะ', notes:'โหมดพิเศษ: บอกว่าอยู่ฝ่ายชาวบ้านได้ถ้าบทบาทพิเศษเยอะ'},
 {key:'CHAOS', name:'ตัวป่วน', side:'อิสระ', summary:'ต่อวันถัดไป ขอให้ประหาร 2 คนได้ 1 ครั้งต่อเกม', win:'ตามสถานการณ์', notes:'มีปุ่มใช้ครั้งเดียวเพื่อเปิดโหมด “โหวตสองคน”'},
 {key:'SEER', name:'เทพพยากรณ์', side:'ชาวบ้าน', summary:'กลางคืนดูคน 1 คนเป็นหมาป่าหรือไม่', win:'หมู่บ้านชนะ', notes:'ผลสาธิตบนหน้าจอให้ GM เท่านั้น'},
 {key:'PRIEST', name:'นักบวช', side:'ชาวบ้าน', summary:'ให้พร 1 คนกันตาย 1 ครั้ง (คงคุ้มครองไว้แม้นักบวชตาย)', win:'หมู่บ้านชนะ', notes:'ติดธง protectOnce ต่อเป้าหมาย'},
 {key:'MYSTIC_DET', name:'นักสืบเรื่องลี้ลับ', side:'ชาวบ้าน', summary:'ตรวจสามคนติด (เป้าหมาย+ซ้าย+ขวา) ว่ามีหมาป่าหรือไม่', win:'หมู่บ้านชนะ', notes:'GM แปลผลด้วยตนเองจากรายชื่อ'},
 {key:'HAG', name:'นางปีศาจ', side:'หมาป่าช่วย', summary:'ค้นหาเทพพยากรณ์ทุกคืน; เห็นเป็นชาวบ้านในสายตาผู้ทำนาย', win:'หมาป่าชนะ', notes:'อาจให้รู้หมาป่าคืนแรก (ตัวเลือก)'},
 {key:'MAYOR', name:'นายกเทศมนตรี', side:'พิเศษ', summary:'น้ำหนักโหวต x2', win:'ตามฝ่ายตั้งต้น', notes:'นับคะแนนคูณ 2'},
 {key:'HUNTER', name:'นายพราน', side:'ชาวบ้าน', summary:'เมื่อตาย ยิงใคร 1 คนไปด้วยทันที', win:'หมู่บ้านชนะ', notes:'หลังประกาศตาย เปิดตัวเลือกยิงทันที'},
 {key:'BODYGUARD', name:'บอดี้การ์ด', side:'ชาวบ้าน', summary:'เลือกปกป้อง 1 คนทุกคืน ห้ามซ้ำสองคืนติด', win:'หมู่บ้านชนะ', notes:'แทร็กคนที่ปกป้องล่าสุด'},
 {key:'CURSED', name:'ผู้ต้องคำสาป', side:'ชาวบ้าน→หมาป่า', summary:'ถ้าถูกหมาป่ากัด จะไม่ตายแต่เปลี่ยนข้างเป็นหมาป่า', win:'เปลี่ยนตามข้างใหม่', notes:'GM เปลี่ยน role เมื่อถูกโจมตี'},
 {key:'INFECTED', name:'ผู้ป่วยติดเชื้อ', side:'ชาวบ้าน', summary:'ถ้าถูกหมาป่ากัด หมาป่าจะงดฆ่าคืนถัดไป', win:'หมู่บ้านชนะ', notes:'ติดธง skipKillNextNight'},
 {key:'PACIFIST', name:'ผู้รักสันติ', side:'ชาวบ้าน (โหวตช่วย)', summary:'มักลงคะแนนให้ “ไม่ประหาร”', win:'หมู่บ้านชนะ', notes:'ให้ GM ใช้เป็นน้ำหนักทางสังคม/house rule'},
 {key:'WHISPER', name:'พรายกระซิบ', side:'ผู้ชมช่วย', summary:'ตายคืนแรก จากนั้นฝากตัวอักษร 10 ตัว เผยเช้าละ 1 ตัว', win:'ตามฝ่ายตั้งต้น', notes:'มีช่องบันทึกข้อความ 10 ตัว'},
 {key:'MASONS', name:'ภราดรแห่งเมสัน', side:'ชาวบ้านทีม', summary:'คืนแรกมองเห็นกันเอง ห้ามพูดถึงตรงๆ', win:'หมู่บ้านชนะ', notes:'ติ๊กผู้เล่นที่เป็นเมสันหลายคน'},
 {key:'DOPPLE', name:'ภูตจำแลง', side:'ชาวบ้าน→สวมบท', summary:'เลือกเป้าในคืนแรก เมื่อเป้าตาย รับบทนั้นทันที', win:'ตามบทใหม่', notes:'GM เปลี่ยน role เมื่อทริกเกอร์'},
 {key:'FOOL', name:'ยาจก (Scapegoat alt.)', side:'อิสระ', summary:'ชนะเมื่อถูกกำจัด (ปรับกติกา: คนเดียวชนะ)', win:'ถูกกำจัดสำเร็จ', notes:'อย่าสับกับ Scapegoat ที่ชนะเมื่อ “ถูกโหวต”'},
 {key:'WOLVES', name:'มนุษย์หมาป่า', side:'หมาป่า', summary:'ทุกคืนรวมกันเลือกฆ่า 1 คน', win:'จำนวนหมาป่า ≥ ชาวบ้าน', notes:'เมื่อลูกมนุษย์ตายหมาสามารถฆ่าได้2คนในคืนถัดไป'},
 {key:'LONE', name:'มนุษย์หมาป่าเดียวดาย', side:'อิสระ', summary:'ชนะเมื่อเหลือคนสุดท้าย (หรือเงื่อนไข parity)', win:'อยู่คนเดียวสุดท้าย', notes:'ตื่นพร้อมหมาป่าเพื่อเลือกเป้า'},
 {key:'WITCH', name:'แม่มด', side:'ชาวบ้าน', summary:'มีน้ำยาชุบชีวิต 1 และพิษ 1 ใช้คืนใดก็ได้', win:'หมู่บ้านชนะ', notes:'มีตัวเลือก save/kill ครั้งละ 1'},
 {key:'MEDUSA', name:'แม่หมอ', side:'ชาวบ้าน', summary:'สาปให้ผู้เล่นออกจากเกม 1 วัน (คุ้มกันจากเหตุอื่น)', win:'หมู่บ้านชนะ', notes:'ทำ "พัก 1 วัน" กับเป้าหมาย'},
 {key:'HALF', name:'ลูกครึ่งมนุษย์หมาป่า', side:'ชาวบ้าน*', summary:'ผู้ทำนายเห็นเป็นหมาป่าแม้ไม่ใช่', win:'หมู่บ้านชนะ', notes:'ผลตรวจพิเศษ'},
 {key:'CUB', name:'ลูกมนุษย์หมาป่า', side:'หมาป่า', summary:'ถ้าตาย หมาป่าฆ่าได้ 2 คนในคืนถัดไป', win:'หมาป่าชนะ', notes:'ติดธง doubleKillNextNight'},
 {key:'VAMPIRE', name:'แวมไพร์', side:'ฝ่ายที่ 3', summary:'เลือกเป้าหมายกลางคืน เป้าตายตอนเริ่มโหวตของวันถัดไป', win:'แวมไพร์เหลือรอดสุดท้าย', notes:'ไม่โดนหมาป่าฆ่าตอนกลางคืน'},
 {key:'SEER_APP', name:'ศิษย์เทพพยากรณ์', side:'ชาวบ้าน', summary:'เมื่อผู้ทำนายตาย กลายเป็นผู้ทำนาย', win:'หมู่บ้านชนะ', notes:'โหมดพิเศษ: ตรวจต้อง 2 ครั้งจึงรู้ผล'},
 {key:'MINION', name:'สมุนรับใช้', side:'หมาป่าทีม', summary:'คืนแรกหมาป่าเลือก 1 คนเป็นสมุน อยู่ฝ่ายหมาป่าแต่ไม่ตื่นตอนฆ่า', win:'หมาป่าชนะ', notes:'ผู้ทำนายเห็นเป็นชาวบ้าน'},
 {key:'TOUGH', name:'หนุ่มถึก', side:'ชาวบ้าน', summary:'ถูกหมาป่ากัดจะตายในคืนถัดไป (หน่วง 1 คืน)', win:'หมู่บ้านชนะ', notes:'ติดคิว “กำลังจะตาย”'},
 {key:'THUG', name:'อันธพาล', side:'อิสระ', summary:'คืนแรกเลือก 2 เป้า ต้องให้ทั้งคู่ตายและตนรอด', win:'เมื่อเงื่อนไขครบ', notes:'โหมดพิเศษ: เป้า 4 คน เกมจบทันทีเมื่อครบ'},
 {key:'IDIOT', name:'ไอ้ทึ่ม', side:'อิสระ/บ้าน', summary:'โหวตให้ "กำจัด" เสมอ (หรือ house rule สุ่มให้ใครสักคนเป็นแบบลับๆ)', win:'—', notes:'ให้นับคะแนนฝั่งโฮสต์'},
 {key:'ALPHA', name:'มนุษย์หมาป่าจ่าฝูง', side:'หมาป่า', summary:'คืนที่มีหมาป่าตาย สามารถแปลงเป้าเป็นหมาป่าแทนฆ่า (ได้ครั้งเดียว)', win:'หมาป่าชนะ', notes:'ตัวเลือกแปลงในแผงกลางคืน'},
 {key:'HUNTRESS', name:'พรานหญิง', side:'ชาวบ้าน', summary:'มีสิทธิ์ยิงครั้งเดียวในเกม ในคืนใดก็ได้', win:'หมู่บ้านชนะ', notes:'ปุ่มใช้ 1 ครั้ง'},
 {key:'BOMBER', name:'มือระเบิดพลีชีพ', side:'อิสระ/บ้าน', summary:'ตายแล้วเพื่อนบ้านซ้าย-ขวาตายด้วย (นับขวาตายก่อน)', win:'—', notes:'GM เลือกเพื่อนบ้านตามลำดับที่นั่ง'},
 {key:'HYPNO', name:'นักสะกดจิต', side:'ชาวบ้าน', summary:'ทุกคืนเลือก 2 คน ระบบบอกว่าอยู่ฝ่ายเดียวกันหรือไม่', win:'หมู่บ้านชนะ', notes:'GM ตีความจากข้อมูล'},
 {key:'KNOWER', name:'เทพผู้รู้แจ้ง', side:'ชาวบ้าน+', summary:'ทุกคืนทราบบทบาทแน่ชัดของเป้าหมาย', win:'หมู่บ้านชนะ', notes:'แทนผู้ทำนายในบางวง'},
 {key:'REVEALER', name:'ผู้เผยตัวตน', side:'ชาวบ้าน', summary:'ชี้คน ถ้าเป็นหมาป่าคนนั้นตายและชี้ต่อได้ แต่ถ้าชี้ผิดตัวเองตาย', win:'หมู่บ้านชนะ', notes:'ปุ่มเสี่ยงทายต่อเนื่องในคืนเดียว'}
];

// ============ สถานะเกม ============
const state = {
    players: [], // {name, roleKey, roleName, alive, tags:{}, notes: ''}
    round: 1,
    phase: 'night',
    votes: {},
    revealed: false,
    lovers: [], // [nameA, nameB]
    cult: new Set(),
    witch: {saveLeft:1, killLeft:1},
    bodyguardLast:null,
    wolfFlags: {skipKillNext:false, doubleKillNext:false},
    drunkRevealRound:3,
    alphaUsed:false,
    bansheeLetters:"", // พรายกระซิบ
    dayModifiers:{doubleLynch:false},
    hiddenCardForDrunk:null,
    presetRoles: new Set(),
};

const $=id=>document.getElementById(id);
const el = sel=>document.querySelector(sel);
const shuffle=a=>a.map(v=>[Math.random(),v]).sort((a,b)=>a[0]-b[0]).map(v=>v[1]);
const escapeHtml=str=>String(str).replace(/[&<>"']/g,s=>({"&":"&amp;","<":"&lt;",">":"&gt;","\"":"&quot;","'":"&#39;"}[s]));

function roleByKey(key){return ROLES40.find(r=>r.key===key)}
function livePlayers(){return state.players.filter(p=>p.alive)}
function wolvesAlive(){return livePlayers().filter(p=>isWolfSide(p)).length}
function isWolfSide(p){return ['WOLVES','LONE','ALPHA','CUB'].includes(p.roleKey) || p.tags?.isWolf}

// ============ UI: สร้างรายการโรลให้เลือก (Custom) ============
function buildRolePicker(){
    const wrap = $('rolePicker');
    wrap.innerHTML = '';
    ROLES40.forEach(r=>{
        const id = 'pick_'+r.key;
        const d=document.createElement('div');
        d.style.cssText='min-width:180px;background:#101534;border:1px solid #2d335a;border-radius:10px;padding:8px;';
        d.innerHTML = `<label style="display:flex;gap:6px;align-items:center"><input type="checkbox" id="${id}"> <span class="role-chip">${r.side}</span> ${r.name}</label><div style="font-size:12px;opacity:.8;margin-top:4px">${escapeHtml(r.summary)}</div>`;
        wrap.appendChild(d);
    });
}

// ============ ตารางผู้เล่น & ตัวเลือก ============
function renderPlayers(){
    $('tblPlayers').innerHTML = '<tr><th>ชื่อ</th><th>สถานะ</th><th>บทบาท</th><th>โน้ต</th></tr>'+
        state.players.map(p=>`<tr class="${p.alive?'':'dead'}"><td>${escapeHtml(p.name)}</td><td>${p.alive?'🙂 สด':'💀 ตาย'}</td><td>${state.revealed?escapeHtml(p.roleName):'🔒'}</td><td><button class="inline-btn" onclick="editNote('${escapeHtml(p.name)}')">โน้ต</button></td></tr>`).join('');
}
function editNote(name){
    const p = state.players.find(x=>x.name===name);
    const nv = prompt('ใส่โน้ตสำหรับ '+name, p.notes||'')
    if(nv!==null){p.notes=nv; log('📝 โน้ตของ '+name+': '+escapeHtml(nv))}
}
function optionLive(){return '<option value="">—</option>'+livePlayers().map(p=>`<option>${escapeHtml(p.name)}</option>`).join('')}
function renderSelects(){
    ['wolfTarget','seerTarget','docTarget','witchSave','witchKill','cupidA','cupidB','cultTarget','alphaConvert','voteTarget'].forEach(id=>$(id).innerHTML=optionLive());
}

// ============ Log & Phase ============
function log(msg){
    const time = `<span class="muted kbd">R${state.round} ${state.phase==='night'?'🌙':'☀️'}</span>`;
    $('log').innerHTML += time+' '+msg+'<br>';
    $('log').scrollTop = $('log').scrollHeight;
}
function setPhase(ph){
    state.phase=ph;
    $('phasePill').textContent = ph==='night'?'🌙 กลางคืน':'☀️ กลางวัน';
    $('panelNight').classList.toggle('hidden',ph!=='night');
    $('panelDay').classList.toggle('hidden',ph!=='day');
    $('panelNotice').textContent='';
}

// ============ ตรวจเงื่อนไขชนะ ============
function checkWin(){
    // ชนะของคู่รัก (ต่างฝ่าย) เหลือแค่ 2 คน
    if(state.lovers.length===2){
        const alive = livePlayers();
        const aliveNames = new Set(alive.map(p=>p.name));
        if(alive.length===2 && aliveNames.has(state.lovers[0]) && aliveNames.has(state.lovers[1])){
            return '💞 คู่รักชนะ (กามเทพ)';
        }
    }
    // ลัทธิ: ถ้าเจ้าลัทธิมีชีวิต และผู้เล่นที่เหลือ (ยกเว้นเจ้า) อยู่ในลัทธิหมด
    const cultLeader = state.players.find(p=>p.alive && p.roleKey==='CULT');
    if(cultLeader){
        const others = livePlayers().filter(p=>p.name!==cultLeader.name);
        if(others.length>0 && others.every(p=>state.cult.has(p.name))) return '🕯️ ลัทธิชนะ';
    }
    // หมาป่า vs หมู่บ้าน
    const w = wolvesAlive();
    const v = livePlayers().length - w;
    if(w<=0) return '🎉 หมู่บ้านชนะ';
    if(w>=v) return '😈 หมาป่าชนะ';
    return null;
}

// ============ เริ่มเกม ============
$('btnSample').onclick=()=>{
    $('names').value = ['เอ็กซ์','บีม','แพร','มายด์','นนท์','จูน','อิ้ง','วิน','แป้ง','ต้น'].join('\n')
}
$('btnClear').onclick=()=>$('names').value='';

$('btnStart').onclick=()=>{
    const names=$('names').value.split(/\n+/).map(s=>s.trim()).filter(Boolean);
    if(names.length<5){alert('อย่างน้อย 5 คน');return}
    // เลือกบทบาทตาม preset/custom
    const preset = $('preset').value;
    const chosenKeys = new Set();
    if(preset==='classic'){
        chosenKeys.add('WOLVES'); chosenKeys.add('SEER'); chosenKeys.add('PRIEST');
    }else if(preset==='power'){
        ['WOLVES','SEER','PRIEST','HUNTER','WITCH','BODYGUARD','CUPID'].forEach(k=>chosenKeys.add(k));
    }else if(preset==='chaos'){
        ['WOLVES','SEER','PRIEST','HAG','WITCH','CULT','AURA','DOPPLE','CURSED','ALPHA','HUNTRESS','KNOWER','REVEALER','MINION','CUB','FOOL','BOMBER','THUG','DRUNK'].forEach(k=>chosenKeys.add(k));
    }else{
        // custom – อ่าน checkbox
        ROLES40.forEach(r=>{ const cb = document.getElementById('pick_'+r.key); if(cb && cb.checked) chosenKeys.add(r.key); });
    }
    state.presetRoles = chosenKeys;

    // ให้จำนวนบทบาท = จำนวนผู้เล่น (ส่วนเกินเติมชาวบ้าน)
    let rolePool = Array.from(chosenKeys);
    while(rolePool.length < names.length) rolePool.push('VILLAGER');
    rolePool = shuffle(rolePool).slice(0, names.length);

    // หากมี DRUNK ให้สุ่มการ์ดลับให้
    if(rolePool.includes('DRUNK')){
        const poolForDrunk = ROLES40.map(r=>r.key).filter(k=>k!=='DRUNK');
        state.hiddenCardForDrunk = shuffle(poolForDrunk)[0];
    }

    // จัดสรร
    state.players = shuffle(names).map((n,i)=>{
        const key = rolePool[i];
        const r = roleByKey(key);
        return {name:n, roleKey:key, roleName:r.name, alive:true, tags:{}, notes:''}
    });

    // รีเซ็ตสถานะ
    state.round=1; state.phase='night'; state.votes={}; state.revealed=false; state.lovers=[]; state.cult=new Set();
    state.witch={saveLeft: rolePool.includes('WITCH')?1:0, killLeft: rolePool.includes('WITCH')?1:0};
    state.bodyguardLast=null; state.wolfFlags={skipKillNext:false, doubleKillNext:false}; state.alphaUsed=false; state.bansheeLetters=""; state.dayModifiers={doubleLynch:false};

    $('setup').classList.add('hidden');
    $('game').classList.remove('hidden');
    setPhase('night'); renderPlayers(); renderSelects(); buildRoleDocs();
    prepareNightUIs();
    $('log').innerHTML=''; log('เริ่มเกม');
}

// ============ คู่มือโรล (แสดงทั้งหมด) ============
function buildRoleDocs(){
    const box=$('roleDocs');
    box.innerHTML='';
    ROLES40.forEach((r,idx)=>{
        const d=document.createElement('details');
        d.style.marginBottom='8px';
        const s=document.createElement('summary');
        s.innerHTML = `${idx+1}. <span class="role-chip">${r.side}</span> ${r.name}`;
        const p=document.createElement('div');
        p.innerHTML = `<div style="opacity:.9;margin-top:6px">${escapeHtml(r.summary)}</div><div class="muted" style="margin-top:6px"><b>เงื่อนไขชนะ:</b> ${escapeHtml(r.win||'-')}</div><div class="muted" style="margin-top:6px"><b>บันทึกผู้คุมเกม:</b> ${escapeHtml(r.notes||'-')}</div>`;
        d.appendChild(s); d.appendChild(p); box.appendChild(d);
    })
}

// ============ ปรับ UI กลางคืนตามโรลที่มี ============
function prepareNightUIs(){
    const has = k=>state.players.some(p=>p.roleKey===k);
    // กามเทพ เฉพาะคืนแรก
    $('lblCupidA').classList.toggle('hidden', !(has('CUPID') && state.round===1));
    $('lblCupidB').classList.toggle('hidden', !(has('CUPID') && state.round===1));
    // เจ้าลัทธิ
    $('lblCult').classList.toggle('hidden', !has('CULT'));
    // แม่มด
    $('lblWitchSave').classList.toggle('hidden', !has('WITCH') || state.witch.saveLeft<=0);
    $('lblWitchKill').classList.toggle('hidden', !has('WITCH') || state.witch.killLeft<=0);
    // จ่าฝูง (คืนที่มีหมาป่าตายก่อนหน้า)
    $('lblAlpha').classList.toggle('hidden', !has('ALPHA') || state.alphaUsed);
}

// ============ กลางคืน: ดำเนินผล ============
$('btnResolveNight').onclick=()=>{
    const wolf = $('wolfTarget').value;
    const seer = $('seerTarget').value;
    const doc = $('docTarget').value;
    const witchSave = $('witchSave').value;
    const witchKill = $('witchKill').value;
    const cupidA = $('cupidA').value; const cupidB = $('cupidB').value;
    const cultT = $('cultTarget').value;
    const alphaT = $('alphaConvert').value;

    let deathsTonight = [];

    // ——— กามเทพ (คืนแรกเท่านั้น)
    if(state.round===1 && cupidA && cupidB && cupidA!==cupidB && state.lovers.length===0){
        state.lovers=[cupidA, cupidB];
        log(`💘 จับคู่รัก: ${cupidA} ❤ ${cupidB}`);
    }

    // ——— ผู้ทำนาย/ญาณทิพย์/รู้แจ้ง
    if(seer){
        const p=state.players.find(x=>x.name===seer);
        const r=roleByKey(p.roleKey);
        let text = `${p.name} = ${r.name}`;
        // กฎพิเศษคร่าว ๆ
        if(p.roleKey==='HALF') text += ' (ตรวจเหมือนหมาป่า)';
        if(p.roleKey==='HAG') text = `${p.name} = ดูเหมือนชาวบ้านต่อผู้ทำนาย`;
        $('seerResult').textContent = text; log('🔍 ผลตรวจ: '+escapeHtml(text));
    } else $('seerResult').textContent='';

    // ——— เจ้าลัทธิ
    if(cultT){ state.cult.add(cultT); log('🕯️ เข้าลัทธิ: '+cultT); }

    // ——— แม่มด ชุบชีวิต / พิษ
    if(witchSave){ if(state.witch.saveLeft>0){ state.witch.saveLeft--; log('🧪 แม่มดเตรียมชุบชีวิต: '+witchSave); } }
    if(witchKill){ if(state.witch.killLeft>0){ state.witch.killLeft--; deathsTonight.push(witchKill); log('☠️ แม่มดวางพิษ: '+witchKill); } }

    // ——— บอดี้การ์ด/นักบวช/หมอ (ปกป้องหนึ่งคน)
    let protectedTarget = doc || (witchSave||'');

    // ——— หมาป่าจู่โจม
    let wolfVictims = [];
    if(!state.wolfFlags.skipKillNext){
        if(wolf){
            // จ่าฝูง: เลือกแปลงแทนฆ่า
            if(alphaT){
                if(!state.alphaUsed){
                    const target = state.players.find(p=>p.name===alphaT);
                    if(target && target.alive && !isWolfSide(target)){
                        target.roleKey='WOLVES'; target.roleName=roleByKey('WOLVES').name; target.tags.isWolf=true; state.alphaUsed=true;
                        log(`🐺‍⬛ จ่าฝูงเปลี่ยน ${alphaT} ให้เป็นหมาป่า (งดฆ่าในคืนนี้)`);
                    }
                }
            } else {
                // โจมตีปกติ
                wolfVictims.push(wolf);
                if(state.wolfFlags.doubleKillNext){
                    // เลือกเป้าหมายที่สองถ้าตั้งไว้ (ให้ GM เลือกผ่าน wolfTarget ครั้งหน้าไม่ได้ จึงขอสุ่มอีกคนชั่วคราว)
                    const others = livePlayers().map(p=>p.name).filter(n=>n!==wolf);
                    if(others.length){ wolfVictims.push(others[0]); log('🐺 คืนนี้หมาป่าฆ่า 2 เป้า (เพราะลูกหมาป่าตายก่อนหน้า)'); }
                    state.wolfFlags.doubleKillNext=false;
                }
            }
        }
    } else {
        log('😷 หมาป่างดฆ่าคืนนี้ (ติดเชื้อ)');
        state.wolfFlags.skipKillNext=false;
    }

    // ——— ประมวลผลเหยื่อหมาป่า แบบความสามารถพิเศษ
    for(const victimName of wolfVictims){
        if(!victimName) continue;
        if(protectedTarget && protectedTarget===victimName){
            log('🛡️ '+victimName+' รอดเพราะถูกปกป้อง'); continue;
        }
        const vic = state.players.find(p=>p.name===victimName);
        if(!vic || !vic.alive) continue;
        if(vic.roleKey==='CURSED'){ // แปลงร่างแทนตาย
            vic.roleKey='WOLVES'; vic.roleName=roleByKey('WOLVES').name; vic.tags.isWolf=true;
            log('🩸 ผู้ต้องคำสาป '+victimName+' ไม่ตายและกลายเป็นหมาป่า');
        } else if(vic.roleKey==='INFECTED'){
            deathsTonight.push(victimName); state.wolfFlags.skipKillNext=true; log('😷 ผู้ป่วยติดเชื้อโดนกัด — หมาป่างดฆ่าคืนถัดไป');
        } else if(vic.roleKey==='TOUGH'){
            vic.tags.delayedDeath=true; log('💪 หนุ่มถึก '+victimName+' จะตายในคืนถัดไป');
        } else {
            deathsTonight.push(victimName);
        }
    }

    // ——— ฆ่าจากแม่มด (พิษ) และอื่น ๆ รวมไว้ใน deathsTonight
    // ล้างซ้ำและไม่รวมคนที่ถูกปกป้อง
    deathsTonight = [...new Set(deathsTonight)].filter(n=>!protectedTarget || n!==protectedTarget);

    // ——— ทริกเกอร์ "หนุ่มถึก" ที่โดนธงเมื่อคืนก่อน
    state.players.filter(p=>p.alive && p.tags.delayedDeath).forEach(p=>{ deathsTonight.push(p.name); p.tags.delayedDeath=false; log('⏱️ '+p.name+' (หนุ่มถึก) เสียชีวิตที่ถูกหน่วง'); });

    // ——— ใช้ผลตายจริง
    let reallyDied=[];
    for(const name of [...new Set(deathsTonight)]){
        const t=state.players.find(p=>p.name===name);
        if(t && t.alive){ t.alive=false; reallyDied.push(name); }
    }

    // ——— ลูกหมาป่าตาย? => คืนถัดไปฆ่า 2
    for(const name of reallyDied){
        const p=state.players.find(x=>x.name===name);
        if(p.roleKey==='CUB'){ state.wolfFlags.doubleKillNext=true; log('🐺 ลูกหมาป่าตาย — คืนถัดไปหมาป่าฆ่า 2'); }
    }

    // ——— กฎคู่รัก: ตรอมใจ
    if(state.lovers.length===2){
        for(const d of [...reallyDied]){
            if(state.lovers.includes(d)){
                const other = state.lovers[0]===d ? state.lovers[1] : state.lovers[0];
                const op = state.players.find(p=>p.name===other);
                if(op && op.alive){ op.alive=false; reallyDied.push(other); log('💔 '+other+' ตรอมใจตายตามคู่รัก'); }
            }
        }
    }

    // ——— ประกาศผลกลางคืน
    if(reallyDied.length){ $('panelNotice').textContent = `${reallyDied.join(', ')} เสียชีวิต`; log('☠️ ตายกลางคืน: '+reallyDied.join(', ')); }
    else { $('panelNotice').textContent='ไม่มีใครตาย'; log('🌙 ไม่มีผู้เสียชีวิตคืนนี้'); }

    renderPlayers(); renderSelects();
    const win=checkWin(); if(win){ endGame(win); return; }

    // ——— DRUNK: คืนที่ 3 เปิดบทบาทจริง
    if(state.round===3){
        const drunk = state.players.find(p=>p.roleKey==='DRUNK');
        if(drunk){ drunk.roleKey=state.hiddenCardForDrunk; drunk.roleName=roleByKey(drunk.roleKey).name; log('🍺 ขี้เมารู้บทบาทจริง: '+drunk.roleName); }
    }

    // ไปกลางวัน
    setPhase('day'); state.votes={}; renderVotes();
    prepareNightUIs();
}
$('btnSkipNight').onclick=()=>{ log('⏭️ ข้ามกลางคืน'); setPhase('day'); state.votes={}; renderVotes(); }

// ============ กลางวัน/โหวต ============
function renderVotes(){
    const rows=Object.entries(state.votes).sort((a,b)=>b[1]-a[1]);
    $('tblVotes').innerHTML='<tr><th>ชื่อ</th><th>คะแนน</th></tr>'+rows.map(([n,c])=>`<tr><td>${escapeHtml(n)}</td><td>${c}</td></tr>`).join('');
}
$('btnAddVote').onclick=()=>{
    const v=$('voteTarget').value; if(!v) return;
    // นายกเทศมนตรี x2
    const mayor = state.players.find(p=>p.alive && p.roleKey==='MAYOR');
    const add = mayor?2:1;
    state.votes[v]=(state.votes[v]||0)+add; renderVotes();
}
$('btnClearVote').onclick=()=>{ state.votes={}; renderVotes(); }
$('btnExecute').onclick=()=>{
    const e=Object.entries(state.votes).sort((a,b)=>b[1]-a[1]); if(!e.length){log('ไม่มีคะแนน'); return}
    let [name] = e[0];
    const target = state.players.find(x=>x.name===name);
    if(!target || !target.alive){return}

    // เจ้าชายรอดครั้งเดียวและจบวันทันที
    if(target.roleKey==='PRINCE' && !target.tags.revealedPrince){
        target.tags.revealedPrince=true; log('👑 เจ้าชายเปิดเผยตัวและรอดการประหาร'); $('panelNotice').textContent='เจ้าชายรอด โหมดกลางคืนทันที';
        setPhase('night'); state.votes={}; renderVotes(); prepareNightUIs(); return;
    }

    // Scapegoat (ในลิสต์ใช้ชื่อ FOOL/คนจนไว้แล้ว — ถ้าคุณต้องการแบบ “ถูกโหวตชนะทันที” ให้ติ๊กเอง)
    if(target.roleKey==='FOOL'){
        log('🧢 ยาจกถูกโหวต — ชนะเงื่อนไขส่วนตัว!'); endGame('🏁 ยาจกชนะทันที'); return;
    }

    // ประหารจริง
    target.alive=false; log('⚖️ ประหาร: '+name);

    // นายพราน/พรานหญิง ยิงตอบโต้
    if(['HUNTER','HUNTRESS'].includes(target.roleKey) && !target.tags.usedShot){
        const canShoot = livePlayers().map(p=>p.name).filter(n=>n!==name);
        const shoot = prompt('เป้าหมายที่ถูกยิง (พิมพ์ชื่อให้ตรง)\nตัวเลือก: '+canShoot.join(', '));
        if(shoot && canShoot.includes(shoot)){
            const sp = state.players.find(p=>p.name===shoot); if(sp && sp.alive){ sp.alive=false; log('🎯 ถูกยิงตาย: '+shoot); }
        } else { log('🎯 พรานยิงขึ้นฟ้า'); }
        target.tags.usedShot=true;
    }

    // มือระเบิดพลีชีพ: เพื่อนบ้านซ้าย-ขวาตายด้วย (ขวาก่อน)
    if(target.roleKey==='BOMBER'){
        const idx = state.players.findIndex(p=>p.name===name);
        const left = state.players[(idx-1+state.players.length)%state.players.length];
        const right = state.players[(idx+1)%state.players.length];
        if(right?.alive){ right.alive=false; log('💥 ระเบิดโดน (ขวา): '+right.name); }
        if(left?.alive){ left.alive=false; log('💥 ระเบิดโดน (ซ้าย): '+left.name); }
    }

    renderPlayers();
    const win=checkWin(); if(win){ endGame(win); return; }

    afterDay(name);
}
$('btnSkipLynch').onclick=()=>{ log('🙅 ไม่มีประหาร'); afterDay(null); }

function afterDay(name){
    if(name) $('panelNotice').textContent=`${name} ถูกประหาร`;
    renderPlayers(); renderSelects();
    const win=checkWin(); if(win){ endGame(win); return; }
    state.round++; $('round').textContent=state.round; setPhase('night'); state.votes={}; renderVotes(); prepareNightUIs();
}

// ============ เผยบทบาท/รีเซ็ต/บันทึกสรุป ============
function endGame(msg){ $('panelNotice').textContent=msg; state.revealed=true; renderPlayers(); log(msg); renderSummary(msg); }
$('btnReveal').onclick=()=>{ state.revealed=!state.revealed; renderPlayers() };
$('btnReset').onclick=()=>{ if(confirm('เริ่มใหม่ทั้งหมด?')) location.reload(); };

function renderSummary(result){
    const list=state.players.map(p=>`<li>${escapeHtml(p.name)} — ${escapeHtml(p.roleName)} ${p.alive?'🙂':'💀'}</li>`).join('');
    $('summaryContent').innerHTML=`<p>ผลลัพธ์: ${escapeHtml(result)}</p><ul>${list}</ul>`;
    $('summary').classList.remove('hidden');
}

// ============ Export/Import ============
$('btnExport').onclick=()=>{
    const data = JSON.stringify(state, null, 2);
    const blob = new Blob([data], {type:'application/json'});
    const a = document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='werewolf_state_round'+state.round+'.json'; a.click();
}
$('importJson').addEventListener('change', (ev)=>{
    const f=ev.target.files?.[0]; if(!f) return; const fr=new FileReader();
    fr.onload=()=>{ try{
        const s = JSON.parse(fr.result);
        Object.assign(state, s, {cult:new Set(s.cult||[]) });
        renderPlayers(); renderSelects(); setPhase(state.phase); buildRoleDocs(); prepareNightUIs(); $('setup').classList.add('hidden'); $('game').classList.remove('hidden');
        log('📥 โหลดสถานะเกมจากไฟล์แล้ว');
    }catch(e){ alert('ไฟล์ไม่ถูกต้อง'); }}; fr.readAsText(f);
});

// ============ เริ่มต้น ============
buildRolePicker();
</script>
</body>
</html>
