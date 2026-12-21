
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>PUMA ENERGY PNG LIMITED - Non-Conformance Management</title>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}body{margin:0;background:#eef1f3;color:#111}
header{background:#c00;color:#fff;padding:14px;text-align:center;position:sticky;top:0;z-index:10}
header h1{margin:0;font-size:20px}header p{font-size:12px;margin:4px 0}header a{color:#fff;font-weight:bold}
nav{display:flex;background:#fff;position:sticky;top:72px;z-index:10;box-shadow:0 2px 5px rgba(0,0,0,.1)}
nav button{flex:1;padding:12px 3px;border:0;background:#fff;font-weight:bold;cursor:pointer;font-size:12px}
nav button.active{background:#c00;color:#fff}
.wrap{max-width:900px;margin:0 auto;padding:12px}.card{background:#fff;border-radius:10px;padding:14px;margin-bottom:12px;box-shadow:0 1px 4px rgba(0,0,0,.08)}
label{font-weight:bold;font-size:13px;display:block;margin-top:10px}input,select,textarea{width:100%;padding:10px;margin-top:4px;border:1px solid #ccc;border-radius:6px;font-size:14px}
textarea{min-height:65px}.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
@media(max-width:600px){.row{grid-template-columns:1fr}}
.btn{background:#111;color:#fff;border:0;padding:12px;border-radius:8px;font-weight:bold;cursor:pointer;width:100%;margin-top:10px}
.btnR{background:#c00}.btnY{background:#ffcc00;color:#111}.btnG{background:#25D366}.btnW{background:#fff;color:#111;border:1px solid #ccc}
canvas{border:1px dashed #333;width:100%;height:110px;background:#fff;touch-action:none}
img.prev{width:100%;max-height:220px;object-fit:cover;border-radius:8px;margin-top:8px}
table{width:100%;border-collapse:collapse;font-size:12px}th,td{border:1px solid #ddd;padding:6px;text-align:left}th{background:#111;color:#fff}
.hidden{display:none}.stat{display:grid;grid-template-columns:1fr 1fr;gap:10px}.stat div{background:#fff;border:2px solid #c00;border-radius:10px;padding:14px;text-align:center}
.stat b{font-size:32px;display:block;color:#c00}.stat span{font-size:12px;font-weight:bold}
footer{background:#111;color:#fff;text-align:center;padding:12px;font-size:12px}footer a{color:#ffcc00}
</style></head><body>
<header><h1>PUMA ENERGY PNG LIMITED</h1><p>NON-CONFORMANCE MANAGEMENT | NCR - NCC - SUMMARY - LIST<br>Email: <a href="mailto:Samson.Savakumai@gmail.com">Samson.Savakumai@gmail.com</a></p></header>
<nav>
<button onclick="showTab('ncr')" id="bncr" class="active">TAB - NCR</button>
<button onclick="showTab('ncc')" id="bncc">TAB - NCC</button>
<button onclick="showTab('sum')" id="bsum">TAB - SUMMARY<br>STATISTICS</button>
<button onclick="showTab('list')" id="blist">TAB - LIST</button>
</nav>
<div class="wrap">

<!-- ========== TAB NCR ========== -->
<div id="tab-ncr"><div class="card"><h2>TAB - NCR - Non-Conformance Report</h2>
<div class="row"><div><label>NCR No:</label><input id="ncrNo" placeholder="NCR-001"></div><div><label>Date / Time Reported:</label><input type="datetime-local" id="ncrDate"></div></div>
<div class="row"><div><label>Reported By:</label><input id="ncrBy" placeholder="Name"></div><div><label>Site / Location:</label><select id="ncrSite"><option>Rabaul</option><option>Kokopo Depot</option><option>Kokopo</option><option>Kavieng</option><option>Kimbe</option><option>Other</option></select></div></div>
<label>TYPE - Tick One:</label>
<label><input type="radio" name="ncrType" value="UNSAFE PRACTICE" checked> UNSAFE PRACTICE - Person doing unsafe act</label>
<label><input type="radio" name="ncrType" value="UNSAFE CONDITION"> UNSAFE CONDITION - Place / Equipment unsafe</label>
<label>1. WHAT HAPPENED?</label><textarea id="ncrWhat" placeholder="Describe..."></textarea>
<div class="row"><div><label>Where Exactly?</label><input id="ncrWhere"></div><div><label>Who / What Is Involved? Person / Equipment / Vehicle:</label><input id="ncrWho"></div></div>
<label>2. RISK LEVEL - Tick One:</label><select id="ncrRisk"><option>HIGH - Stop Work Now</option><option>MEDIUM - Fix Today</option><option>LOW - Fix This Week</option></select>
<label>3. IMMEDIATE ACTION TAKEN:</label>
<label><input type="checkbox" class="ncrAct" value="Stopped Work"> Stopped Work</label>
<label><input type="checkbox" class="ncrAct" value="Isolated Power / Fuel"> Isolated Power / Fuel</label>
<label><input type="checkbox" class="ncrAct" value="Barricaded Area"> Barricaded Area</label>
<label><input type="checkbox" class="ncrAct" value="Cleaned Spill"> Cleaned Spill</label>
<label><input type="checkbox" class="ncrAct" value="Told Supervisor"> Told Supervisor</label>
<label>Details:</label><textarea id="ncrAction"></textarea>
<label>4. BEFORE PHOTO - MUST TAKE PHOTO</label><input type="file" accept="image/*" capture="environment" onchange="previewImg(event,'ncrImg')"><img id="ncrImg" class="prev" style="display:none">
<label>5. REPORTED TO:</label><div class="row"><div><label>Supervisor / Manager:</label><input id="ncrTo"></div><div><label>Phone:</label><input id="ncrPhone"></div></div>
<div class="row"><div><label>Reporter Signature:</label><canvas id="sigNCR1"></canvas><button class="btn btnW" onclick="clearSig('sigNCR1')">Clear</button></div><div><label>Supervisor Signature - Received:</label><canvas id="sigNCR2"></canvas><button class="btn btnW" onclick="clearSig('sigNCR2')">Clear</button></div></div>
<label>Status At This Point: [ ] OPEN</label>
<button class="btn btnY" onclick="saveNCR()">SAVE NCR - Add To NCR List</button>
<button class="btn btnR" onclick="exportNCR('pdf')">NCR Export to PDF</button>
<button class="btn" onclick="exportNCR('excel')">NCR Export to Excel</button>
<button class="btn btnG" onclick="sendNCR()">NCR PDF / EXCEL Report - Send to Email: Samson.Savakumai@gmail.com</button>
</div></div>

<!-- ========== TAB NCC ========== -->
<div id="tab-ncc" class="hidden"><div class="card"><h2>TAB - NCC - Non-Conformance Close Out</h2>
<div class="row"><div><label>NCR No:</label><select id="nccNo" onchange="loadNCRToNCC()"><option value="">-- Select NCR No from NCR List --</option></select></div><div><label>Date Reported:</label><input type="date" id="nccDate"></div></div>
<div class="row"><div><label>Site:</label><input id="nccSite"></div><div><label>Problem:</label><input id="nccProblem"></div></div>
<label>6. WHAT WAS DONE TO FIX IT? - Corrective Action</label><textarea id="nccFix"></textarea>
<div class="row"><div><label>Fixed By:</label><input id="nccFixedBy"></div><div><label>Date Fixed:</label><input type="date" id="nccDateFixed"></div></div>
<div class="row"><div><label>Assigned To Fix:</label><input id="nccAssigned"></div><div><label>Date Due:</label><input type="date" id="nccDue"></div></div>
<label>7. HOW WILL WE STOP IT HAPPENING AGAIN? - Preventive Action</label>
<label><input type="checkbox" class="nccPrev" value="Toolbox Talk / Training Done"> Toolbox Talk / Training Done</label>
<label><input type="checkbox" class="nccPrev" value="New Procedure / Signage"> New Procedure / Signage Put Up</label>
<label><input type="checkbox" class="nccPrev" value="Equipment Repaired / Replaced"> Equipment Repaired / Replaced</label>
<label><input type="checkbox" class="nccPrev" value="PPE Issued"> PPE Issued</label>
<label>Details:</label><textarea id="nccPrevDetail"></textarea>
<label>8. VERIFICATION - Supervisor Must Check</label>
<div class="row"><div><label>Checked By:</label><input id="nccCheckedBy"></div><div><label>Date Checked:</label><input type="date" id="nccCheckedDate"></div></div>
<label>Is It Fixed Properly?</label><select id="nccStatus"><option value="CLOSED">YES - CLOSED - Safe now, photo taken</option><option value="OPEN">NO - NOT CLOSED - Still unsafe, need more work</option></select>
<label>New Due Date (If Not Closed):</label><input type="date" id="nccNewDue">
<label>AFTER PHOTO - MUST TAKE PHOTO</label><input type="file" accept="image/*" capture="environment" onchange="previewImg(event,'nccImg')"><img id="nccImg" class="prev" style="display:none">
<label>9. CLOSE OUT SIGNATURES:</label>
<div class="row"><div><label>Technician Who Fixed It:</label><canvas id="sigNCC1"></canvas><button class="btn btnW" onclick="clearSig('sigNCC1')">Clear</button></div><div><label>Supervisor - Verified & Closed:</label><canvas id="sigNCC2"></canvas><button class="btn btnW" onclick="clearSig('sigNCC2')">Clear</button></div></div>
<label>Customer / Site Manager - If Needed:</label><input id="nccCust">
<label>FINAL STATUS:</label><select id="nccFinal"><option>CLOSED</option><option>OPEN - Still To Fix</option></select>
<button class="btn btnY" onclick="saveNCC()">SAVE NCC - Add To NCC List</button>
<button class="btn btnR" onclick="exportNCC('pdf')">NCC Export to PDF</button>
<button class="btn" onclick="exportNCC('excel')">NCC Export to Excel</button>
<button class="btn btnG" onclick="sendNCC()">NCC PDF / EXCEL Report - Send to Email: Samson.Savakumai@gmail.com</button>
</div></div>

<!-- ========== TAB SUMMARY ========== -->
<div id="tab-sum" class="hidden"><div class="card"><h2>TAB - SUMMARY STATISTICS</h2>
<p><b>EXTRACTS LIVE DATA FROM NCR and NCC Entry</b> - Auto-updates when you save NCR / NCC.</p>
<div class="row"><div><label>Period From:</label><input type="date" id="sumFrom"></div><div><label>Period To:</label><input type="date" id="sumTo"></div></div>
<label>Site:</label><select id="sumSite" onchange="renderSummary()"><option value="">All Sites</option><option>Rabaul</option><option>Kokopo Depot</option><option>Kokopo</option><option>Kavieng</option><option>Kimbe</option><option>Other</option></select>
<button class="btn" onclick="renderSummary()">REFRESH SUMMARY</button>
<h3>1. TOTALS - 4 NUMBERS ONLY</h3>
<div class="stat">
<div><b id="sNCR">0</b><span>1. Reports of Non-Conformance Reported - (NCR)</span></div>
<div><b id="sNCC">0</b><span>2. Non-Conformance Closed - (NCC)</span></div>
<div><b id="sUP">0</b><span>3. Number of Unsafe Practice - (UP)</span></div>
<div><b id="sUC">0</b><span>4. Number of Unsafe Condition - (UC)</span></div>
</div>
<p><b>Check:</b> UP + UC must = NCR | <b>Still Open:</b> NCR - NCC = <b id="sOpen">0</b> Open</p>
<h3>2. BREAKDOWN BY TYPE</h3><div id="byType"></div>
<h3>3. BREAKDOWN BY RISK</h3><div id="byRisk"></div>
<h3>4. BREAKDOWN BY SITE / LOCATION</h3><div id="bySite"></div>
<h3>5. STILL OPEN - LIST - MUST FIX</h3><div id="stillOpen"></div>
<div class="row"><div><label>Prepared By:</label><input id="sumBy"></div><div><label>Date:</label><input type="date" id="sumDate"></div></div>
<label>Verified By - Supervisor:</label><input id="sumVer">
<button class="btn btnR" onclick="exportSummary('pdf')">NCC & NCR Export to PDF</button>
<button class="btn" onclick="exportSummary('excel')">NCC & NCR Export to Excel</button>
<button class="btn btnG" onclick="sendSummary()">NCC & NCR PDF / EXCEL Report - Send to Email: Samson.Savakumai@gmail.com</button>
</div></div>

<!-- ========== TAB LIST ========== -->
<div id="tab-list" class="hidden">
<div class="card"><h2>NCR LIST - All From NCR Data - Automatically Updated</h2><div id="ncrList"></div>
<button class="btn btnR" onclick="exportList('NCR','pdf')">Export NCR List as PDF</button>
<button class="btn" onclick="exportList('NCR','excel')">Export NCR List as Excel</button>
<button class="btn btnG" onclick="sendList('NCR')">Email NCR List - Samson.Savakumai@gmail.com</button></div>
<div class="card"><h2>NCC LIST - All From NCC Data - Automatically Updated</h2><div id="nccList"></div>
<button class="btn btnR" onclick="exportList('NCC','pdf')">Export NCC List as PDF</button>
<button class="btn" onclick="exportList('NCC','excel')">Export NCC List as Excel</button>
<button class="btn btnG" onclick="sendList('NCC')">Email NCC List - Samson.Savakumai@gmail.com</button></div>
</div>

</div>
<footer><b>PUMA ENERGY PNG LIMITED</b> | NON-CONFORMANCE MANAGEMENT | Email: Samson.Savakumai@gmail.com | Site Default: Rabaul</footer>
<script>
const EMAIL="Samson.Savakumai@gmail.com";
let ncrs=JSON.parse(localStorage.getItem('puma_ncr')||'[]');
let nccs=JSON.parse(localStorage.getItem('puma_ncc')||'[]');
let imgData={};
function showTab(t){['ncr','ncc','sum','list'].forEach(k=>{document.getElementById('tab-'+k).classList.toggle('hidden',k!==t);document.getElementById('b'+k).classList.toggle('active',k===t)});if(t==='sum')renderSummary();if(t==='list')renderList();if(t==='ncc')fillNCCDropdown()}
function previewImg(e,id){let r=new FileReader();r.onload=()=>{let im=document.getElementById(id);im.src=r.result;im.style.display='block';imgData[id]=r.result};r.readAsDataURL(e.target.files[0])}
function setupSig(id){let c=document.getElementById(id);if(!c)return;let ctx=c.getContext('2d');let d=false;function pos(e){let r=c.getBoundingClientRect();let t=e.touches?e.touches[0]:e;return{x:t.clientX-r.left,y:t.clientY-r.top}}
c.addEventListener('mousedown',e=>{d=true;let p=pos(e);ctx.beginPath();ctx.moveTo(p.x,p.y)});c.addEventListener('mousemove',e=>{if(!d)return;let p=pos(e);ctx.lineTo(p.x,p.y);ctx.stroke()});c.addEventListener('mouseup',()=>d=false);
c.addEventListener('touchstart',e=>{d=true;let p=pos(e);ctx.beginPath();ctx.moveTo(p.x,p.y)});c.addEventListener('touchmove',e=>{if(!d)return;e.preventDefault();let p=pos(e);ctx.lineTo(p.x,p.y);ctx.stroke()});c.addEventListener('touchend',()=>d=false);}
['sigNCR1','sigNCR2','sigNCC1','sigNCC2'].forEach(setupSig);
function clearSig(id){let c=document.getElementById(id);c.getContext('2d').clearRect(0,0,c.width,c.height)}
function getType(){return document.querySelector('input[name="ncrType"]:checked').value}
function saveNCR(){
let r={no:document.getElementById('ncrNo').value||('NCR-'+(ncrs.length+1)),date:document.getElementById('ncrDate').value,by:document.getElementById('ncrBy').value,site:document.getElementById('ncrSite').value,type:getType(),what:document.getElementById('ncrWhat').value,where:document.getElementById('ncrWhere').value,who:document.getElementById('ncrWho').value,risk:document.getElementById('ncrRisk').value,action:document.getElementById('ncrAction').value,acts:[...document.querySelectorAll('.ncrAct:checked')].map(c=>c.value).join(', '),to:document.getElementById('ncrTo').value,phone:document.getElementById('ncrPhone').value,img:imgData['ncrImg']||'',id:Date.now(),status:'OPEN'};
ncrs.unshift(r);localStorage.setItem('puma_ncr',JSON.stringify(ncrs));alert('NCR SAVED - '+r.no+' - '+r.type);renderSummary();showTab('list')}
function fillNCCDropdown(){let s=document.getElementById('nccNo');s.innerHTML='<option value="">-- Select NCR No --</option>'+ncrs.map(r=>`<option value="${r.no}">${r.no} - ${r.site} - ${r.type}</option>`).join('')}
function loadNCRToNCC(){let no=document.getElementById('nccNo').value;let r=ncrs.find(x=>x.no===no);if(!r)return;document.getElementById('nccSite').value=r.site;document.getElementById('nccProblem').value=r.what;document.getElementById('nccDate').value=r.date?r.date.slice(0,10):''}
function saveNCC(){
let r={no:document.getElementById('nccNo').value,date:document.getElementById('nccDate').value,site:document.getElementById('nccSite').value,problem:document.getElementById('nccProblem').value,fix:document.getElementById('nccFix').value,fixedBy:document.getElementById('nccFixedBy').value,dateFixed:document.getElementById('nccDateFixed').value,assigned:document.getElementById('nccAssigned').value,due:document.getElementById('nccDue').value,prev:[...document.querySelectorAll('.nccPrev:checked')].map(c=>c.value).join(', '),prevDetail:document.getElementById('nccPrevDetail').value,checkedBy:document.getElementById('nccCheckedBy').value,checkedDate:document.getElementById('nccCheckedDate').value,status:document.getElementById('nccStatus').value,newDue:document.getElementById('nccNewDue').value,img:imgData['nccImg']||'',cust:document.getElementById('nccCust').value,final:document.getElementById('nccFinal').value,id:Date.now()};
nccs.unshift(r);localStorage.setItem('puma_ncc',JSON.stringify(nccs));
// Update NCR status if closed
let n=ncrs.find(x=>x.no===r.no);if(n&&r.status==='CLOSED'){n.status='CLOSED';localStorage.setItem('puma_ncr',JSON.stringify(ncrs))}
alert('NCC SAVED - '+r.no+' - '+r.status);renderSummary();showTab('sum')}
function filtered(){let site=document.getElementById('sumSite').value;let f=document.getElementById('sumFrom').value;let t=document.getElementById('sumTo').value;return {n:ncrs.filter(r=>(!site||r.site===site)),c:nccs.filter(r=>(!site||r.site===site))}}
function renderSummary(){
let {n,c}=filtered();
let up=n.filter(r=>r.type.includes('PRACTICE')).length;let uc=n.filter(r=>r.type.includes('CONDITION')).length;
let closed=c.filter(r=>r.status==='CLOSED').length;
document.getElementById('sNCR').textContent=n.length;document.getElementById('sNCC').textContent=closed;document.getElementById('sUP').textContent=up;document.getElementById('sUC').textContent=uc;document.getElementById('sOpen').textContent=n.length-closed;
let upClosed=c.filter(r=>{let o=ncrs.find(x=>x.no===r.no);return o&&o.type.includes('PRACTICE')&&r.status==='CLOSED'}).length;
let ucClosed=c.filter(r=>{let o=ncrs.find(x=>x.no===r.no);return o&&o.type.includes('CONDITION')&&r.status==='CLOSED'}).length;
document.getElementById('byType').innerHTML=`<table><tr><th>Type</th><th>Reported</th><th>Closed</th><th>Still Open</th></tr><tr><td>Unsafe Practice - UP</td><td>${up}</td><td>${upClosed}</td><td>${up-upClosed}</td></tr><tr><td>Unsafe Condition - UC</td><td>${uc}</td><td>${ucClosed}</td><td>${uc-ucClosed}</td></tr><tr><td><b>TOTAL</b></td><td><b>${n.length}</b></td><td><b>${closed}</b></td><td><b>${n.length-closed}</b></td></tr></table>`;
let risks=['HIGH','MEDIUM','LOW'];document.getElementById('byRisk').innerHTML='<table><tr><th>Risk</th><th>Total</th><th>Closed</th><th>Still Open</th></tr>'+risks.map(rk=>{let tot=n.filter(x=>x.risk.includes(rk)).length;let cl=c.filter(x=>{let o=ncrs.find(y=>y.no===x.no);return o&&o.risk.includes(rk)&&x.status==='CLOSED'}).length;return `<tr><td>${rk}</td><td>${tot}</td><td>${cl}</td><td>${tot-cl}</td></tr>`}).join('')+'</table>';
let sites=[...new Set(n.map(x=>x.site))];document.getElementById('bySite').innerHTML='<table><tr><th>Site</th><th>NCR</th><th>NCC</th><th>UP</th><th>UC</th><th>Still Open</th></tr>'+sites.map(s=>{let sn=n.filter(x=>x.site===s);let sc=c.filter(x=>x.site===s&&x.status==='CLOSED');return `<tr><td>${s}</td><td>${sn.length}</td><td>${sc.length}</td><td>${sn.filter(x=>x.type.includes('PRACTICE')).length}</td><td>${sn.filter(x=>x.type.includes('CONDITION')).length}</td><td>${sn.length-sc.length}</td></tr>`}).join('')+'</table>';
let open=n.filter(x=>{let cl=c.find(y=>y.no===x.no&&y.status==='CLOSED');return !cl});
document.getElementById('stillOpen').innerHTML=open.length?'<table><tr><th>NCR No</th><th>Date</th><th>Type</th><th>Site</th><th>Problem</th><th>Due</th><th>Assigned</th></tr>'+open.map((r,i)=>{let cc=nccs.find(y=>y.no===r.no);return `<tr><td>${r.no}</td><td>${r.date||''}</td><td>${r.type}</td><td>${r.site}</td><td>${r.what}</td><td>${cc?cc.due||cc.newDue||'':''}</td><td>${cc?cc.assigned||'':''}</td></tr>`}).join('')+'</table>':'<p>All Closed - No Open NCRs.</p>';
}
function renderList(){
document.getElementById('ncrList').innerHTML=ncrs.length?'<table><tr><th>NCR No</th><th>Date</th><th>Site</th><th>Type</th><th>Risk</th><th>Status</th><th>Problem</th></tr>'+ncrs.map(r=>`<tr><td>${r.no}</td><td>${r.date||''}</td><td>${r.site}</td><td>${r.type}</td><td>${r.risk}</td><td>${r.status}</td><td>${r.what}</td></tr>`).join('')+'</table>':'<p>No NCRs yet.</p>';
document.getElementById('nccList').innerHTML=nccs.length?'<table><tr><th>NCR No</th><th>Site</th><th>Fixed By</th><th>Date Fixed</th><th>Status</th><th>Fix</th></tr>'+nccs.map(r=>`<tr><td>${r.no}</td><td>${r.site}</td><td>${r.fixedBy}</td><td>${r.dateFixed}</td><td>${r.status}</td><td>${r.fix}</td></tr>`).join('')+'</table>':'<p>No NCCs yet.</p>';
}
function download(name,content,type){let b=new Blob(['\ufeff',content],{type});let a=document.createElement('a');a.href=URL.createObjectURL(b);a.download=name;a.click()}
function exportNCR(kind){let t='PUMA ENERGY PNG LIMITED - NCR REPORT\nEmail: '+EMAIL+'\n'+ncrs.map(r=>`${r.no} | ${r.date} | ${r.site} | ${r.type} | ${r.risk} | ${r.what} | Action:${r.action} | Status:${r.status}`).join('\n');if(kind==='excel'){download('PUMA-NCR.csv','NCR No,Date,Site,Type,Risk,Problem,Action,Status\n'+ncrs.map(r=>`"${r.no}","${r.date}","${r.site}","${r.type}","${r.risk}","${(r.what||'').replace(/"/g,'')}","${(r.action||'').replace(/"/g,'')}","${r.status}"`).join('\n'),'text/csv')}else{download('PUMA-NCR.doc',t,'application/msword')}if(kind==='pdf')window.print()}
function exportNCC(kind){let t='PUMA ENERGY PNG LIMITED - NCC REPORT\nEmail: '+EMAIL+'\n'+nccs.map(r=>`${r.no} | ${r.site} | Fixed By:${r.fixedBy} | ${r.dateFixed} | ${r.status} | Fix:${r.fix}`).join('\n');if(kind==='excel'){download('PUMA-NCC.csv','NCR No,Site,Fixed By,Date Fixed,Status,Fix\n'+nccs.map(r=>`"${r.no}","${r.site}","${r.fixedBy}","${r.dateFixed}","${r.status}","${(r.fix||'').replace(/"/g,'')}"`).join('\n'),'text/csv')}else{download('PUMA-NCC.doc',t,'application/msword')}if(kind==='pdf')window.print()}
function exportSummary(kind){let {n,c}=filtered();let closed=c.filter(r=>r.status==='CLOSED').length;let txt=`PUMA ENERGY PNG LIMITED - SUMMARY STATISTICS\nNCR:${n.length} NCC:${closed} UP:${n.filter(r=>r.type.includes('PRACTICE')).length} UC:${n.filter(r=>r.type.includes('CONDITION')).length} Open:${n.length-closed}\n`+n.map(r=>`${r.no} | ${r.site} | ${r.type} | ${r.risk} | ${r.what}`).join('\n');if(kind==='excel'){download('PUMA-SUMMARY.csv','NCR,NCC,UP,UC,Open\n'+n.length+','+closed+','+n.filter(r=>r.type.includes('PRACTICE')).length+','+n.filter(r=>r.type.includes('CONDITION')).length+','+(n.length-closed)+'\n\nNCR No,Site,Type,Risk,Problem\n'+n.map(r=>`"${r.no}","${r.site}","${r.type}","${r.risk}","${(r.what||'').replace(/"/g,'')}"`).join('\n'),'text/csv')}else{download('PUMA-SUMMARY.doc',txt,'application/msword')}if(kind==='pdf')window.print()}
function exportList(type,kind){if(type==='NCR')exportNCR(kind);else exportNCC(kind)}
function sendNCR(){let body=encodeURIComponent('PUMA ENERGY PNG LIMITED - NCR REPORT\n\n'+ncrs.map(r=>`${r.no} | ${r.site} | ${r.type} | ${r.risk} | ${r.what} | Status:${r.status}`).join('\n'));window.location.href=`mailto:${EMAIL}?subject=${encodeURIComponent('PUMA NCR Report')}&body=${body}`}
function sendNCC(){let body=encodeURIComponent('PUMA ENERGY PNG LIMITED - NCC REPORT\n\n'+nccs.map(r=>`${r.no} | ${r.site} | Fixed By:${r.fixedBy} | ${r.status} | Fix:${r.fix}`).join('\n'));window.location.href=`mailto:${EMAIL}?subject=${encodeURIComponent('PUMA NCC Report')}&body=${body}`}
function sendSummary(){let {n,c}=filtered();let closed=c.filter(r=>r.status==='CLOSED').length;let body=encodeURIComponent(`PUMA ENERGY PNG LIMITED - SUMMARY STATISTICS\nNCR: ${n.length}\nNCC: ${closed}\nUP: ${n.filter(r=>r.type.includes('PRACTICE')).length}\nUC: ${n.filter(r=>r.type.includes('CONDITION')).length}\nStill Open: ${n.length-closed}\n\nStill Open List:\n`+n.filter(x=>!c.find(y=>y.no===x.no&&y.status==='CLOSED')).map(r=>`${r.no} - ${r.site} - ${r.type} - ${r.what}`).join('\n'));window.location.href=`mailto:${EMAIL}?subject=${encodeURIComponent('PUMA NCR/NCC Summary')}&body=${body}`}
function sendList(type){if(type==='NCR')sendNCR();else sendNCC()}
document.getElementById('ncrNo').value='NCR-'+String(ncrs.length+1).padStart(3,'0');renderSummary();renderList();
</script></body></html>
