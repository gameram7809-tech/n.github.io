import { useState, useEffect, useRef } from "react";

// 4 OPD rooms share one queue pool; others are independent
const OPD_ROOMS = [
  { id: "OPD1", label: "อายุรกรรม 1", short: "อายุรกรรม", icon: "🫀", color: "#0ea5e9", room: "ห้องตรวจ 1" },
  { id: "OPD2", label: "อายุรกรรม 2", short: "อายุรกรรม", icon: "🫀", color: "#0ea5e9", room: "ห้องตรวจ 2" },
  { id: "OPD3", label: "อายุรกรรม 3", short: "อายุรกรรม", icon: "🫀", color: "#0ea5e9", room: "ห้องตรวจ 3" },
  { id: "OPD4", label: "อายุรกรรม 4", short: "อายุรกรรม", icon: "🫀", color: "#0ea5e9", room: "ห้องตรวจ 4" },
];

const SINGLE_ROOMS = [
  { id: "EYE",  label: "ห้องตรวจตา",  short: "ตรวจตา",     icon: "👁️", color: "#f59e0b", room: "ห้องตรวจตา" },
  { id: "ORTHO",label: "ออร์โธปิดิกส์",short:"กระดูก",     icon: "🦴", color: "#8b5cf6", room: "ห้องกระดูก" },
  { id: "XRAY", label: "ห้องเอ็กเรย์", short: "เอ็กเรย์",  icon: "🩻", color: "#06b6d4", room: "ห้องเอ็กเรย์" },
  { id: "ER",   label: "ฉุกเฉิน",      short: "ฉุกเฉิน",   icon: "🚨", color: "#ef4444", room: "ห้องฉุกเฉิน" },
];

const ALL_DEPTS = [...OPD_ROOMS, ...SINGLE_ROOMS];

// Screen layout: 4 screens
const SCREENS = [
  { id: 0, label: "จอที่ 1 — อายุรกรรม", type: "opd" },
  { id: 1, label: "จอที่ 2 — ตรวจตา / กระดูก", type: "pair", depts: ["EYE", "ORTHO"] },
  { id: 2, label: "จอที่ 3 — เอ็กเรย์", type: "pair", depts: ["XRAY"] },
  { id: 3, label: "จอที่ 4 — ฉุกเฉิน / ภาพรวม", type: "er_summary" },
];

function pad(n) { return String(n).padStart(3, "0"); }

function Clock() {
  const [t, setT] = useState(new Date());
  useEffect(() => { const id = setInterval(() => setT(new Date()), 1000); return () => clearInterval(id); }, []);
  return <span>{t.toLocaleTimeString("th-TH", { hour: "2-digit", minute: "2-digit", second: "2-digit" })}</span>;
}

function numToThai(n) {
  const ones = ["","หนึ่ง","สอง","สาม","สี่","ห้า","หก","เจ็ด","แปด","เก้า"];
  const tens = ["","สิบ","ยี่สิบ","สามสิบ","สี่สิบ","ห้าสิบ","หกสิบ","เจ็ดสิบ","แปดสิบ","เก้าสิบ"];
  if (n === 0) return "ศูนย์";
  let r = "";
  const h = Math.floor(n/100), t = Math.floor((n%100)/10), o = n%10;
  if (h) r += ones[h]+"ร้อย";
  if (t) r += tens[t];
  if (o) r += (t===1&&o===1) ? "เอ็ด" : ones[o];
  return r;
}

function playDing(onEnd) {
  try {
    const ctx = new (window.AudioContext||window.webkitAudioContext)();
    [0,0.15,0.3].forEach((t,i) => {
      const o=ctx.createOscillator(),g=ctx.createGain();
      o.connect(g);g.connect(ctx.destination);
      o.frequency.value=[880,1100,1320][i];
      g.gain.setValueAtTime(0.3,ctx.currentTime+t);
      g.gain.exponentialRampToValueAtTime(0.001,ctx.currentTime+t+0.4);
      o.start(ctx.currentTime+t);o.stop(ctx.currentTime+t+0.4);
    });
    setTimeout(()=>onEnd&&onEnd(),800);
  } catch(e){onEnd&&onEnd();}
}

function playAlert() {
  try {
    const ctx = new (window.AudioContext||window.webkitAudioContext)();
    [0,0.22].forEach(t=>{
      const o=ctx.createOscillator(),g=ctx.createGain();
      o.connect(g);g.connect(ctx.destination);
      o.frequency.value=660;o.type="sine";
      g.gain.setValueAtTime(0.4,ctx.currentTime+t);
      g.gain.exponentialRampToValueAtTime(0.001,ctx.currentTime+t+0.3);
      o.start(ctx.currentTime+t);o.stop(ctx.currentTime+t+0.3);
    });
  } catch(e){}
}

function speakQueue(num, deptLabel, room) {
  if (!window.speechSynthesis) return;
  window.speechSynthesis.cancel();
  const thaiNum = numToThai(num);
  playDing(() => {
    const text = `ขอเชิญ หมายเลข ${thaiNum} ${deptLabel} ${room} ค่ะ`;
    const say = (onEnd) => {
      const u = new SpeechSynthesisUtterance(text);
      u.lang="th-TH"; u.rate=0.7; u.pitch=1.2; u.volume=1;
      const voices = window.speechSynthesis.getVoices();
      const thaiVoices = voices.filter(v=>v.lang==="th-TH"||v.lang.startsWith("th"));
      const femaleVoice = thaiVoices.find(v=>["female","woman","girl"].some(k=>v.name.toLowerCase().includes(k)))
        || thaiVoices.find(v=>!v.name.toLowerCase().includes("male"))
        || thaiVoices[0];
      if(femaleVoice) u.voice=femaleVoice;
      if(onEnd) u.onend=onEnd;
      window.speechSynthesis.speak(u);
    };
    say(()=>setTimeout(()=>say(),400));
  });
}

// ─── Single room card (compact, for unified display) ──────────────────────────
function RoomCard({ d, q, flashId, isOpd, large }) {
  const isFlash = flashId === d.id;
  const isAvail = q.roomStatus === "available";
  return (
    <div style={{
      background: isFlash ? `${d.color}20` : "rgba(255,255,255,0.05)",
      border: isFlash ? `2px solid ${d.color}` : "2px solid rgba(255,255,255,0.09)",
      borderRadius: 16, padding: large ? "18px 22px" : "14px 16px",
      transition: "all 0.35s", display: "flex", flexDirection: "column", gap: 10,
      boxShadow: isFlash ? `0 0 32px ${d.color}40` : "none",
    }}>
      {/* Header */}
      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between"}}>
        <div style={{display:"flex",alignItems:"center",gap:8}}>
          <span style={{fontSize: large ? 26 : 20}}>{d.icon}</span>
          <div>
            <div style={{color:"#fff",fontWeight:800,fontSize: large ? 16 : 13}}>{d.label}</div>
            <div style={{color:"rgba(255,255,255,0.4)",fontSize:11}}>{d.room}</div>
          </div>
        </div>
        {isAvail
          ? <div style={{background:"#22c55e22",border:"1px solid #22c55e",color:"#4ade80",borderRadius:8,padding:"2px 9px",fontSize:11,fontWeight:700,display:"flex",alignItems:"center",gap:4}}><span style={{animation:"pulse 1.2s infinite"}}>●</span>ว่าง</div>
          : <div style={{background:"rgba(255,255,255,0.06)",color:"rgba(255,255,255,0.25)",borderRadius:8,padding:"2px 8px",fontSize:10}}>ตรวจอยู่</div>
        }
      </div>
      {/* Numbers */}
      <div style={{display:"flex",gap:8}}>
        <div style={{flex:1,background:"rgba(0,0,0,0.25)",borderRadius:10,padding: large ? "12px 14px" : "8px 10px"}}>
          <div style={{color:"rgba(255,255,255,0.35)",fontSize:10,marginBottom:2}}>กำลังตรวจ</div>
          <div style={{color:isFlash?d.color:"#fff",fontWeight:900,fontSize: large ? 44 : 32,lineHeight:1,letterSpacing:-2,transition:"color 0.3s"}}>
            {q.called[0] ? pad(q.called[0]) : "—"}
          </div>
        </div>
        <div style={{flex:1,background:"rgba(0,0,0,0.25)",borderRadius:10,padding: large ? "12px 14px" : "8px 10px"}}>
          <div style={{color:"rgba(255,255,255,0.35)",fontSize:10,marginBottom:2}}>ถัดไป</div>
          <div style={{color:"rgba(255,255,255,0.45)",fontWeight:700,fontSize: large ? 44 : 32,lineHeight:1,letterSpacing:-2}}>
            {q.waiting[0] ? pad(q.waiting[0]) : "—"}
          </div>
        </div>
      </div>
      {/* Queue tags */}
      {q.waiting.length > 1 && (
        <div style={{display:"flex",flexWrap:"wrap",gap:4}}>
          {q.waiting.slice(1,6).map(n=>(
            <span key={n} style={{background:`${d.color}22`,color:d.color,borderRadius:5,padding:"1px 8px",fontSize:12,fontWeight:700}}>{pad(n)}</span>
          ))}
          {q.waiting.length > 6 && <span style={{color:"rgba(255,255,255,0.3)",fontSize:11,alignSelf:"center"}}>+{q.waiting.length-6}</span>}
        </div>
      )}
    </div>
  );
}

// ─── Unified single display (all rooms together) ────────────────────────────
function UnifiedDisplay({ queues, opdQueue, flashDeptId, flashRoomId, lastCalled }) {
  return (
    <div style={{
      background:"linear-gradient(160deg,#060e1f 0%,#0b1a3a 60%,#060e1f 100%)",
      borderRadius:20, overflow:"hidden", border:"1.5px solid rgba(255,255,255,0.07)",
      boxShadow:"0 8px 40px rgba(0,0,0,0.4)"
    }}>
      {/* Top bar */}
      <div style={{background:"rgba(0,0,0,0.4)",padding:"10px 22px",display:"flex",alignItems:"center",justifyContent:"space-between",borderBottom:"1px solid rgba(255,255,255,0.07)"}}>
        <div style={{display:"flex",alignItems:"center",gap:10}}>
          <div style={{width:8,height:8,borderRadius:"50%",background:"#22c55e",animation:"pulse 2s infinite"}}/>
          <span style={{color:"rgba(255,255,255,0.5)",fontSize:13,fontWeight:600}}>🏥 จอแสดงคิว — ทุกห้องตรวจ</span>
        </div>
        <div style={{display:"flex",alignItems:"center",gap:16}}>
          {lastCalled && (
            <div style={{display:"flex",alignItems:"center",gap:8,background:"rgba(255,255,255,0.06)",borderRadius:10,padding:"5px 14px"}}>
              <span style={{color:"rgba(255,255,255,0.4)",fontSize:12}}>เรียกล่าสุด</span>
              <span style={{color:"#fff",fontWeight:900,fontSize:20,letterSpacing:-1}}>{pad(lastCalled.num)}</span>
              <span style={{color:"rgba(255,255,255,0.7)",fontSize:13}}>{lastCalled.dept.icon} {lastCalled.dept.label}</span>
            </div>
          )}
          <span style={{color:"rgba(255,255,255,0.3)",fontSize:13}}><Clock/></span>
        </div>
      </div>

      <div style={{padding:"18px 20px",display:"flex",flexDirection:"column",gap:18}}>

        {/* ── อายุรกรรม section ── */}
        <div>
          <div style={{display:"flex",alignItems:"center",gap:10,marginBottom:10}}>
            <div style={{width:3,height:20,background:"#0ea5e9",borderRadius:2}}/>
            <span style={{color:"rgba(255,255,255,0.6)",fontSize:13,fontWeight:700,letterSpacing:1}}>🫀 อายุรกรรม</span>
            <div style={{flex:1,height:1,background:"rgba(255,255,255,0.07)",marginLeft:4}}/>
            <div style={{background:"rgba(14,165,233,0.15)",border:"1px solid rgba(14,165,233,0.3)",borderRadius:8,padding:"3px 12px",fontSize:12,color:"#38bdf8",fontWeight:700}}>
              รอรวม {opdQueue.waiting.length} คน
            </div>
          </div>
          <div style={{display:"grid",gridTemplateColumns:"repeat(4,1fr)",gap:10}}>
            {OPD_ROOMS.map(d=>(
              <RoomCard key={d.id} d={d} q={queues[d.id]} flashId={flashRoomId} large={false}/>
            ))}
          </div>
        </div>

        {/* ── Other rooms ── */}
        <div>
          <div style={{display:"flex",alignItems:"center",gap:10,marginBottom:10}}>
            <div style={{width:3,height:20,background:"rgba(255,255,255,0.2)",borderRadius:2}}/>
            <span style={{color:"rgba(255,255,255,0.6)",fontSize:13,fontWeight:700,letterSpacing:1}}>🏥 ห้องตรวจเฉพาะทาง</span>
            <div style={{flex:1,height:1,background:"rgba(255,255,255,0.07)",marginLeft:4}}/>
          </div>
          <div style={{display:"grid",gridTemplateColumns:"repeat(5,1fr)",gap:10}}>
            {SINGLE_ROOMS.map(d=>(
              <RoomCard key={d.id} d={d} q={queues[d.id]} flashId={flashDeptId} large={false}/>
            ))}
          </div>
        </div>

      </div>
    </div>
  );
}

// ═══════════════════════════════════════════════════════════════════════════════
export default function HospitalQueue() {
  const [tab, setTab] = useState("display");

  // opdQueue: shared waiting list for all 4 OPD rooms
  const [opdQueue, setOpdQueue] = useState({ waiting: [] });
  // queues per room/dept
  const [queues, setQueues] = useState(()=>{
    const s={};
    ALL_DEPTS.forEach(d=>{s[d.id]={called:[],waiting:[],roomStatus:"busy"};});
    return s;
  });

  const [tickets, setTickets] = useState([]);
  const [lastCalled, setLastCalled] = useState(null);
  const [flashDeptId, setFlashDeptId] = useState(null);
  const [flashRoomId, setFlashRoomId] = useState(null);
  const [assignNum, setAssignNum] = useState("");
  const [assignType, setAssignType] = useState("OPD"); // "OPD" or dept id
  const [printTicket, setPrintTicket] = useState(null);
  const [notifications, setNotifications] = useState([]);
  const ticketRef = useRef(0);
  const notifRef = useRef(0);
  const prevStatus = useRef({});

  // Room-available notifications
  useEffect(()=>{
    ALL_DEPTS.forEach(d=>{
      const prev=prevStatus.current[d.id];
      const curr=queues[d.id].roomStatus;
      if(prev==="busy"&&curr==="available"){
        notifRef.current++;
        setNotifications(p=>[{id:notifRef.current,deptId:d.id,deptLabel:d.label,icon:d.icon,color:d.color,time:new Date().toLocaleTimeString("th-TH"),dismissed:false},...p.slice(0,19)]);
        playAlert();
      }
      prevStatus.current[d.id]=curr;
    });
  },[queues]);

  const issueTicket = (typeId) => {
    ticketRef.current++;
    const num=ticketRef.current;
    const isOpd=typeId==="OPD";
    const label=isOpd?"อายุรกรรม":ALL_DEPTS.find(d=>d.id===typeId)?.label;
    const ticket={num,typeId,label,time:new Date().toLocaleTimeString("th-TH"),isOpd};
    setTickets(p=>[...p,ticket]);
    if(isOpd) setOpdQueue(p=>({...p,waiting:[...p.waiting,num]}));
    else setQueues(p=>({...p,[typeId]:{...p[typeId],waiting:[...p[typeId].waiting,num]}}));
    setPrintTicket(ticket);
    setTab("ticket");
  };

  const assignTicket = () => {
    const num=parseInt(assignNum);
    if(!num||num<1) return;
    const isOpd=assignType==="OPD";
    if(num>ticketRef.current) ticketRef.current=num;
    const label=isOpd?"อายุรกรรม":ALL_DEPTS.find(d=>d.id===assignType)?.label;
    const exists=tickets.find(t=>t.num===num);
    if(!exists) setTickets(p=>[...p,{num,typeId:assignType,label,time:new Date().toLocaleTimeString("th-TH"),isOpd}]);
    if(isOpd){
      setOpdQueue(p=>p.waiting.includes(num)?p:{...p,waiting:[...p.waiting,num]});
    } else {
      // remove from opd pool if reassigning
      setOpdQueue(p=>({...p,waiting:p.waiting.filter(x=>x!==num)}));
      ALL_DEPTS.forEach(d=>{setQueues(p=>({...p,[d.id]:{...p[d.id],waiting:p[d.id].waiting.filter(x=>x!==num)}}));});
      setQueues(p=>({...p,[assignType]:{...p[assignType],waiting:[...p[assignType].waiting,num]}}));
    }
    setAssignNum("");
  };

  // Call next for OPD: pick least-busy available room, or any room
  const callNextOpd = (roomId) => {
    if(opdQueue.waiting.length===0) return;
    const num=opdQueue.waiting[0];
    const room=OPD_ROOMS.find(r=>r.id===roomId);
    setOpdQueue(p=>({...p,waiting:p.waiting.slice(1)}));
    setQueues(p=>({...p,[roomId]:{...p[roomId],called:[num,...p[roomId].called.slice(0,4)],roomStatus:"busy"}}));
    setLastCalled({num,dept:room});
    setFlashRoomId(roomId);
    setFlashDeptId(null);
    speakQueue(num, room.short, room.room);
    setTimeout(()=>setFlashRoomId(null),3000);
  };

  const callNextSingle = (deptId) => {
    const q=queues[deptId];
    if(!q.waiting.length) return;
    const num=q.waiting[0];
    const dept=ALL_DEPTS.find(d=>d.id===deptId);
    setQueues(p=>({...p,[deptId]:{...p[deptId],waiting:p[deptId].waiting.slice(1),called:[num,...p[deptId].called.slice(0,4)],roomStatus:"busy"}}));
    setLastCalled({num,dept});
    setFlashDeptId(deptId);
    setFlashRoomId(null);
    speakQueue(num,dept.label,dept.room);
    setTimeout(()=>setFlashDeptId(null),3000);
  };

  const setRoomStatus=(id,status)=>setQueues(p=>({...p,[id]:{...p[id],roomStatus:status}}));
  const dismissNotif=(id)=>setNotifications(p=>p.map(n=>n.id===id?{...n,dismissed:true}:n));
  const activeNotifs=notifications.filter(n=>!n.dismissed);

  const TABS=[
    {id:"display",label:"📺 จอแสดงคิว"},
    {id:"admin",label:"⚙️ จัดการคิว"},
    {id:"kiosk",label:"🎫 รับบัตรคิว"},
    {id:"room",label:"🚪 สถานะห้อง"},
  ];

  return (
    <div style={{fontFamily:"'Sarabun','Noto Sans Thai',sans-serif",minHeight:"100vh",background:"#f0f4f8",color:"#1e293b"}}>
      <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;700;800&display=swap" rel="stylesheet"/>
      <style>{`
        @keyframes pulse{0%,100%{opacity:1}50%{opacity:0.4}}
        @keyframes slideIn{from{opacity:0;transform:translateX(40px)}to{opacity:1;transform:translateX(0)}}
        @keyframes fadeInScale{from{opacity:0;transform:scale(0.97)}to{opacity:1;transform:scale(1)}}
      `}</style>

      {/* Floating notifications */}
      <div style={{position:"fixed",top:80,right:20,zIndex:1000,display:"flex",flexDirection:"column",gap:10,maxWidth:300}}>
        {activeNotifs.slice(0,4).map(n=>(
          <div key={n.id} style={{background:"#fff",borderRadius:14,padding:"12px 14px",boxShadow:`0 8px 28px ${n.color}40`,border:`2px solid ${n.color}`,animation:"slideIn 0.3s ease",display:"flex",alignItems:"center",gap:10}}>
            <span style={{fontSize:22}}>{n.icon}</span>
            <div style={{flex:1}}>
              <div style={{fontWeight:700,fontSize:13,color:n.color}}>🟢 ห้องว่าง!</div>
              <div style={{fontWeight:600,fontSize:12}}>{n.deptLabel}</div>
            </div>
            <button onClick={()=>dismissNotif(n.id)} style={{background:"none",border:"none",cursor:"pointer",color:"#94a3b8",fontSize:18}}>×</button>
          </div>
        ))}
      </div>

      {/* Header */}
      <div style={{background:"linear-gradient(135deg,#0f4c81,#1a73e8)",boxShadow:"0 4px 20px rgba(0,0,0,0.2)"}}>
        <div style={{maxWidth:1200,margin:"0 auto",padding:"13px 24px",display:"flex",alignItems:"center",justifyContent:"space-between"}}>
          <div style={{display:"flex",alignItems:"center",gap:12}}>
            <div style={{width:42,height:42,borderRadius:11,background:"rgba(255,255,255,0.15)",display:"flex",alignItems:"center",justifyContent:"center",fontSize:22}}>🏥</div>
            <div>
              <div style={{color:"#fff",fontWeight:800,fontSize:18}}>ระบบเรียกคิวผู้ป่วย</div>
              <div style={{color:"rgba(255,255,255,0.6)",fontSize:12}}>Hospital Queue Management</div>
            </div>
          </div>
          <div style={{display:"flex",gap:6}}>
            {TABS.map(t=>(
              <button key={t.id} onClick={()=>setTab(t.id)} style={{padding:"7px 13px",borderRadius:9,border:"none",cursor:"pointer",fontFamily:"inherit",fontSize:12,fontWeight:600,background:tab===t.id?"#fff":"rgba(255,255,255,0.15)",color:tab===t.id?"#0f4c81":"#fff",transition:"all 0.2s",position:"relative"}}>
                {t.label}
                {t.id==="room"&&activeNotifs.length>0&&<span style={{position:"absolute",top:-5,right:-5,background:"#ef4444",color:"#fff",borderRadius:"50%",width:16,height:16,fontSize:10,fontWeight:700,display:"flex",alignItems:"center",justifyContent:"center"}}>{activeNotifs.length}</span>}
              </button>
            ))}
          </div>
        </div>
      </div>

      <div style={{maxWidth:1200,margin:"0 auto",padding:"20px 24px"}}>

        {/* ── DISPLAY: unified single screen ── */}
        {tab==="display"&&(
          <UnifiedDisplay queues={queues} opdQueue={opdQueue} flashDeptId={flashDeptId} flashRoomId={flashRoomId} lastCalled={lastCalled}/>
        )}

        {/* ── ADMIN ── */}
        {tab==="admin"&&(
          <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:20}}>
            {/* Assign */}
            <div style={{background:"#fff",borderRadius:16,padding:22,boxShadow:"0 2px 12px rgba(0,0,0,0.06)"}}>
              <div style={{fontWeight:700,fontSize:17,marginBottom:16}}>🔗 กำหนดคิวเข้าห้องตรวจ</div>
              <div style={{marginBottom:12}}>
                <label style={{fontSize:13,color:"#64748b",display:"block",marginBottom:5}}>หมายเลขคิว</label>
                <input type="number" min="1" value={assignNum} onChange={e=>setAssignNum(e.target.value)} placeholder="เช่น 001"
                  style={{width:"100%",padding:"9px 13px",borderRadius:9,border:"2px solid #e2e8f0",fontSize:15,fontFamily:"inherit",outline:"none",boxSizing:"border-box"}}/>
              </div>
              <div style={{marginBottom:16}}>
                <label style={{fontSize:13,color:"#64748b",display:"block",marginBottom:5}}>ห้องตรวจ</label>
                <select value={assignType} onChange={e=>setAssignType(e.target.value)}
                  style={{width:"100%",padding:"9px 13px",borderRadius:9,border:"2px solid #e2e8f0",fontSize:14,fontFamily:"inherit",outline:"none",background:"#fff"}}>
                  <option value="OPD">🫀 อายุรกรรม (คิวรวม)</option>
                  {SINGLE_ROOMS.map(d=><option key={d.id} value={d.id}>{d.icon} {d.label} ({d.room})</option>)}
                </select>
              </div>
              <button onClick={assignTicket} style={{width:"100%",padding:11,borderRadius:9,border:"none",cursor:"pointer",background:"linear-gradient(135deg,#0f4c81,#1a73e8)",color:"#fff",fontFamily:"inherit",fontWeight:700,fontSize:14}}>
                ✅ กำหนดห้องตรวจ
              </button>
            </div>

            {/* Call queue */}
            <div style={{background:"#fff",borderRadius:16,padding:22,boxShadow:"0 2px 12px rgba(0,0,0,0.06)"}}>
              <div style={{fontWeight:700,fontSize:17,marginBottom:16}}>📢 เรียกคิว</div>
              {/* OPD 4 rooms */}
              <div style={{marginBottom:14}}>
                <div style={{fontSize:13,color:"#64748b",fontWeight:600,marginBottom:8}}>🫀 อายุรกรรม — รอ {opdQueue.waiting.length} คน</div>
                <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:7}}>
                  {OPD_ROOMS.map(r=>(
                    <div key={r.id} style={{display:"flex",alignItems:"center",gap:8,background:"#f8fafc",borderRadius:10,padding:"8px 12px",border:"1.5px solid #e0f2fe"}}>
                      <div style={{flex:1}}>
                        <div style={{fontWeight:700,fontSize:13}}>{r.room}</div>
                        <div style={{color:"#94a3b8",fontSize:11}}>ตรวจอยู่: {queues[r.id].called[0]?pad(queues[r.id].called[0]):"—"}</div>
                      </div>
                      <button onClick={()=>callNextOpd(r.id)} disabled={!opdQueue.waiting.length} style={{padding:"6px 12px",borderRadius:7,border:"none",cursor:opdQueue.waiting.length?"pointer":"not-allowed",background:opdQueue.waiting.length?"#0ea5e9":"#e2e8f0",color:opdQueue.waiting.length?"#fff":"#94a3b8",fontFamily:"inherit",fontWeight:700,fontSize:11,whiteSpace:"nowrap"}}>
                        📢 เรียก
                      </button>
                    </div>
                  ))}
                </div>
              </div>
              {/* Single rooms */}
              <div style={{display:"flex",flexDirection:"column",gap:7}}>
                {SINGLE_ROOMS.map(d=>{
                  const q=queues[d.id];
                  return (
                    <div key={d.id} style={{display:"flex",alignItems:"center",gap:10,padding:"8px 12px",background:"#f8fafc",borderRadius:10,border:`1.5px solid ${d.color}30`}}>
                      <span style={{fontSize:16}}>{d.icon}</span>
                      <div style={{flex:1}}>
                        <div style={{fontWeight:600,fontSize:13}}>{d.label} <span style={{color:"#94a3b8",fontWeight:400,fontSize:11}}>· {d.room}</span></div>
                        <div style={{color:"#94a3b8",fontSize:11}}>รอ {q.waiting.length} คน {q.waiting[0]?`· ถัดไป: ${pad(q.waiting[0])}`:""}
                        </div>
                      </div>
                      <button onClick={()=>callNextSingle(d.id)} disabled={!q.waiting.length} style={{padding:"6px 12px",borderRadius:7,border:"none",cursor:q.waiting.length?"pointer":"not-allowed",background:q.waiting.length?d.color:"#e2e8f0",color:q.waiting.length?"#fff":"#94a3b8",fontFamily:"inherit",fontWeight:700,fontSize:11,whiteSpace:"nowrap"}}>
                        📢 เรียก
                      </button>
                    </div>
                  );
                })}
              </div>
            </div>

            {/* Ticket list */}
            <div style={{gridColumn:"1/-1",background:"#fff",borderRadius:16,padding:22,boxShadow:"0 2px 12px rgba(0,0,0,0.06)"}}>
              <div style={{fontWeight:700,fontSize:17,marginBottom:14}}>📋 รายการบัตรคิวทั้งหมด ({tickets.length} ใบ)</div>
              {tickets.length===0?(
                <div style={{color:"#94a3b8",textAlign:"center",padding:"26px 0"}}>ยังไม่มีบัตรคิว</div>
              ):(
                <table style={{width:"100%",borderCollapse:"collapse",fontSize:13}}>
                  <thead><tr style={{borderBottom:"2px solid #f1f5f9"}}>
                    {["หมายเลข","แผนก","เวลา","สถานะ"].map(h=><th key={h} style={{padding:"8px 12px",textAlign:"left",color:"#64748b",fontWeight:600}}>{h}</th>)}
                  </tr></thead>
                  <tbody>
                    {tickets.slice().reverse().map(t=>{
                      const isOpd=t.isOpd;
                      const inOpdWait=isOpd&&opdQueue.waiting.includes(t.num);
                      const inOpdCalled=isOpd&&OPD_ROOMS.some(r=>queues[r.id].called.includes(t.num));
                      const dept=SINGLE_ROOMS.find(d=>d.id===t.typeId);
                      const inWait=!isOpd&&dept&&queues[t.typeId].waiting.includes(t.num);
                      const inCalled=!isOpd&&dept&&queues[t.typeId].called.includes(t.num);
                      const color=isOpd?"#0ea5e9":dept?.color;
                      return (
                        <tr key={t.num} style={{borderBottom:"1px solid #f1f5f9"}}>
                          <td style={{padding:"8px 12px",fontWeight:800,fontSize:18,color}}>{pad(t.num)}</td>
                          <td style={{padding:"8px 12px"}}>{t.label}</td>
                          <td style={{padding:"8px 12px",color:"#64748b",fontSize:11}}>{t.time}</td>
                          <td style={{padding:"8px 12px"}}>
                            {(inOpdCalled||inCalled)?<span style={{background:"#dcfce7",color:"#16a34a",padding:"2px 8px",borderRadius:6,fontSize:11,fontWeight:600}}>✅ เรียกแล้ว</span>
                            :(inOpdWait||inWait)?<span style={{background:"#fef3c7",color:"#d97706",padding:"2px 8px",borderRadius:6,fontSize:11,fontWeight:600}}>⏳ รอเรียก</span>
                            :<span style={{background:"#f1f5f9",color:"#94a3b8",padding:"2px 8px",borderRadius:6,fontSize:11,fontWeight:600}}>—</span>}
                          </td>
                        </tr>
                      );
                    })}
                  </tbody>
                </table>
              )}
            </div>
          </div>
        )}

        {/* ── KIOSK ── */}
        {tab==="kiosk"&&!printTicket&&(
          <div>
            <div style={{textAlign:"center",marginBottom:22}}>
              <div style={{fontWeight:800,fontSize:24,marginBottom:4}}>รับบัตรคิว</div>
              <div style={{color:"#64748b"}}>กรุณาเลือกห้องตรวจที่ต้องการ</div>
            </div>
            <div style={{display:"grid",gridTemplateColumns:"repeat(3,1fr)",gap:14}}>
              {/* OPD single card */}
              <button onClick={()=>issueTicket("OPD")} style={{background:"#fff",borderRadius:18,padding:"22px 14px",border:"2px solid rgba(14,165,233,0.4)",cursor:"pointer",textAlign:"center",fontFamily:"inherit",transition:"all 0.2s",boxShadow:"0 4px 14px rgba(0,0,0,0.06)",gridColumn:"span 1"}}
                onMouseEnter={e=>e.currentTarget.style.transform="translateY(-3px)"} onMouseLeave={e=>e.currentTarget.style.transform=""}>
                <div style={{fontSize:36,marginBottom:8}}>🫀</div>
                <div style={{fontWeight:800,fontSize:16,marginBottom:2}}>อายุรกรรม</div>
                <div style={{color:"#94a3b8",fontSize:12,marginBottom:10}}>ห้องตรวจ 1–4 (4 ห้อง)</div>
                <div style={{background:"#0ea5e9",color:"#fff",borderRadius:9,padding:"7px 0",fontWeight:700,fontSize:13}}>รอ {opdQueue.waiting.length} คน</div>
              </button>
              {SINGLE_ROOMS.map(d=>{
                const isAvail=queues[d.id].roomStatus==="available";
                return (
                  <button key={d.id} onClick={()=>issueTicket(d.id)} style={{background:"#fff",borderRadius:18,padding:"22px 14px",border:isAvail?`2px solid ${d.color}`:`2px solid ${d.color}40`,cursor:"pointer",textAlign:"center",fontFamily:"inherit",transition:"all 0.2s",boxShadow:isAvail?`0 6px 22px ${d.color}25`:"0 4px 14px rgba(0,0,0,0.06)"}}
                    onMouseEnter={e=>e.currentTarget.style.transform="translateY(-3px)"} onMouseLeave={e=>e.currentTarget.style.transform=""}>
                    <div style={{fontSize:36,marginBottom:8}}>{d.icon}</div>
                    <div style={{fontWeight:800,fontSize:16,marginBottom:2}}>{d.label}</div>
                    <div style={{color:"#94a3b8",fontSize:12,marginBottom:8}}>{d.room}</div>
                    {isAvail&&<div style={{background:"#dcfce7",color:"#16a34a",borderRadius:7,padding:"2px 0",fontSize:11,fontWeight:700,marginBottom:6}}>🟢 ห้องว่าง</div>}
                    <div style={{background:d.color,color:"#fff",borderRadius:9,padding:"7px 0",fontWeight:700,fontSize:13}}>รอ {queues[d.id].waiting.length} คน</div>
                  </button>
                );
              })}
            </div>
          </div>
        )}

        {tab==="ticket"&&printTicket&&(
          <div style={{display:"flex",justifyContent:"center",alignItems:"center",minHeight:400}}>
            <div style={{textAlign:"center"}}>
              <div style={{background:"#fff",borderRadius:20,padding:"34px 46px",boxShadow:"0 20px 60px rgba(0,0,0,0.12)",border:`4px solid ${printTicket.isOpd?"#0ea5e9":SINGLE_ROOMS.find(d=>d.id===printTicket.typeId)?.color}`,maxWidth:340,margin:"0 auto 20px"}}>
                <div style={{fontSize:14,color:"#64748b",marginBottom:2}}>โรงพยาบาลตัวอย่าง</div>
                <div style={{width:44,height:2,background:"#e2e8f0",margin:"8px auto 14px"}}/>
                <div style={{fontSize:40}}>{printTicket.isOpd?"🫀":SINGLE_ROOMS.find(d=>d.id===printTicket.typeId)?.icon}</div>
                <div style={{fontWeight:700,fontSize:17,margin:"6px 0 2px"}}>{printTicket.label}</div>
                <div style={{color:"#94a3b8",fontSize:12,marginBottom:18}}>{printTicket.isOpd?"ห้องตรวจ 1–4":SINGLE_ROOMS.find(d=>d.id===printTicket.typeId)?.room}</div>
                <div style={{color:"#94a3b8",fontSize:12}}>หมายเลขคิวของคุณ</div>
                <div style={{fontWeight:900,fontSize:72,color:printTicket.isOpd?"#0ea5e9":SINGLE_ROOMS.find(d=>d.id===printTicket.typeId)?.color,lineHeight:1,margin:"2px 0 6px",letterSpacing:-4}}>{pad(printTicket.num)}</div>
                <div style={{color:"#94a3b8",fontSize:11}}>รับบัตรเวลา {printTicket.time}</div>
                <div style={{marginTop:16,background:"#f8fafc",borderRadius:9,padding:"9px 12px"}}>
                  <div style={{color:"#64748b",fontSize:12}}>มีผู้รอตรวจก่อนท่าน</div>
                  <div style={{fontWeight:700,fontSize:20}}>{Math.max(0,(printTicket.isOpd?opdQueue.waiting.length:queues[printTicket.typeId]?.waiting.length||0)-1)} คน</div>
                </div>
              </div>
              <div style={{display:"flex",gap:10,justifyContent:"center"}}>
                <button onClick={()=>{setPrintTicket(null);setTab("kiosk");}} style={{padding:"10px 22px",borderRadius:10,border:"2px solid #e2e8f0",background:"#fff",fontFamily:"inherit",fontWeight:700,fontSize:13,cursor:"pointer"}}>🎫 รับบัตรเพิ่ม</button>
                <button onClick={()=>{setTab("display");setActiveScreen(null);}} style={{padding:"10px 22px",borderRadius:10,border:"none",background:"linear-gradient(135deg,#0f4c81,#1a73e8)",color:"#fff",fontFamily:"inherit",fontWeight:700,fontSize:13,cursor:"pointer"}}>📺 ดูจอแสดงคิว</button>
              </div>
            </div>
          </div>
        )}

        {/* ── ROOM STATUS ── */}
        {tab==="room"&&(
          <div>
            <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:18}}>
              <div>
                <div style={{fontWeight:800,fontSize:21}}>🚪 สถานะห้องตรวจ</div>
                <div style={{color:"#64748b",fontSize:13,marginTop:2}}>กดว่างแล้ว → ระบบแจ้งเตือนทันที</div>
              </div>
              {activeNotifs.length>0&&<button onClick={()=>setNotifications([])} style={{padding:"7px 13px",borderRadius:9,border:"1.5px solid #fca5a5",background:"#fff",color:"#ef4444",fontFamily:"inherit",fontWeight:600,fontSize:12,cursor:"pointer"}}>✕ ล้างทั้งหมด ({activeNotifs.length})</button>}
            </div>
            {/* OPD 4 rooms */}
            <div style={{background:"#fff",borderRadius:14,padding:18,marginBottom:16,boxShadow:"0 2px 10px rgba(0,0,0,0.06)"}}>
              <div style={{fontWeight:700,fontSize:15,marginBottom:12,color:"#0ea5e9"}}>🫀 อายุรกรรม (4 ห้อง) — รอในคิวรวม {opdQueue.waiting.length} คน</div>
              <div style={{display:"grid",gridTemplateColumns:"repeat(4,1fr)",gap:10}}>
                {OPD_ROOMS.map(d=>{
                  const q=queues[d.id]; const isAvail=q.roomStatus==="available";
                  return (
                    <div key={d.id} style={{background:isAvail?"#f0fdf4":"#fef2f2",border:isAvail?"1.5px solid #bbf7d0":"1.5px solid #fecaca",borderRadius:11,padding:"12px 14px",textAlign:"center"}}>
                      <div style={{fontWeight:700,fontSize:14,marginBottom:2}}>{d.room}</div>
                      <div style={{fontWeight:800,fontSize:22,color:isAvail?"#22c55e":"#ef4444",margin:"4px 0"}}>{q.called[0]?pad(q.called[0]):"—"}</div>
                      <div style={{display:"flex",gap:5,justifyContent:"center",marginTop:8}}>
                        <button onClick={()=>setRoomStatus(d.id,"busy")} style={{flex:1,padding:"5px 0",borderRadius:7,border:"none",cursor:"pointer",fontFamily:"inherit",fontWeight:700,fontSize:11,background:!isAvail?"#ef4444":"#f1f5f9",color:!isAvail?"#fff":"#94a3b8"}}>🔴</button>
                        <button onClick={()=>setRoomStatus(d.id,"available")} style={{flex:1,padding:"5px 0",borderRadius:7,border:"none",cursor:"pointer",fontFamily:"inherit",fontWeight:700,fontSize:11,background:isAvail?"#22c55e":"#f1f5f9",color:isAvail?"#fff":"#94a3b8"}}>🟢</button>
                      </div>
                    </div>
                  );
                })}
              </div>
            </div>
            {/* Single rooms */}
            <div style={{display:"grid",gridTemplateColumns:"repeat(5,1fr)",gap:12,marginBottom:20}}>
              {SINGLE_ROOMS.map(d=>{
                const q=queues[d.id]; const isAvail=q.roomStatus==="available";
                return (
                  <div key={d.id} style={{background:"#fff",borderRadius:13,padding:16,boxShadow:isAvail?`0 6px 24px ${d.color}20`:"0 2px 8px rgba(0,0,0,0.05)",border:isAvail?`2px solid ${d.color}`:"2px solid #f1f5f9",transition:"all 0.3s",textAlign:"center"}}>
                    <div style={{fontSize:28,marginBottom:6}}>{d.icon}</div>
                    <div style={{fontWeight:700,fontSize:13,marginBottom:2}}>{d.label}</div>
                    <div style={{color:"#94a3b8",fontSize:11,marginBottom:10}}>{d.room}</div>
                    <div style={{fontWeight:800,fontSize:24,color:isAvail?d.color:"#334155",marginBottom:8}}>{q.called[0]?pad(q.called[0]):"—"}</div>
                    <div style={{display:"flex",gap:5}}>
                      <button onClick={()=>setRoomStatus(d.id,"busy")} style={{flex:1,padding:"6px 0",borderRadius:7,border:"none",cursor:"pointer",fontFamily:"inherit",fontWeight:700,fontSize:11,background:!isAvail?"#ef4444":"#f1f5f9",color:!isAvail?"#fff":"#94a3b8"}}>🔴</button>
                      <button onClick={()=>setRoomStatus(d.id,"available")} style={{flex:1,padding:"6px 0",borderRadius:7,border:"none",cursor:"pointer",fontFamily:"inherit",fontWeight:700,fontSize:11,background:isAvail?d.color:"#f1f5f9",color:isAvail?"#fff":"#94a3b8"}}>🟢</button>
                    </div>
                  </div>
                );
              })}
            </div>
            {/* Notif history */}
            <div style={{background:"#fff",borderRadius:14,padding:20,boxShadow:"0 2px 10px rgba(0,0,0,0.06)"}}>
              <div style={{fontWeight:700,fontSize:16,marginBottom:12}}>🔔 ประวัติการแจ้งเตือน</div>
              {notifications.length===0?(
                <div style={{color:"#94a3b8",textAlign:"center",padding:"22px 0"}}>ยังไม่มีการแจ้งเตือน</div>
              ):(
                <div style={{display:"flex",flexDirection:"column",gap:6}}>
                  {notifications.map(n=>(
                    <div key={n.id} style={{display:"flex",alignItems:"center",gap:10,padding:"9px 13px",borderRadius:9,background:n.dismissed?"#f8fafc":`${n.color}08`,border:`1.5px solid ${n.dismissed?"#f1f5f9":n.color+"30"}`,opacity:n.dismissed?0.5:1}}>
                      <span style={{fontSize:18}}>{n.icon}</span>
                      <div style={{flex:1}}><div style={{fontWeight:700,fontSize:13}}>ห้องว่าง — {n.deptLabel}</div><div style={{color:"#94a3b8",fontSize:11}}>{n.time}</div></div>
                      {!n.dismissed?<button onClick={()=>dismissNotif(n.id)} style={{background:"none",border:"1.5px solid #e2e8f0",borderRadius:7,padding:"3px 9px",cursor:"pointer",color:"#64748b",fontSize:11,fontFamily:"inherit"}}>รับทราบ</button>:<span style={{color:"#94a3b8",fontSize:11}}>✓</span>}
                    </div>
                  ))}
                </div>
              )}
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
