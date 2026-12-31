let visitorClasses=[],visitorSubjects=[];
const firebaseConfig={apiKey:"AIzaSyBoVu1cTd3r3XuzI8ddyivzaIrwucyP1KU",authDomain:"telegram-channel-865e4.firebaseapp.com",projectId:"telegram-channel-865e4",storageBucket:"telegram-channel-865e4.firebasestorage.app",messagingSenderId:"358639430043",appId:"1:358639430043:web:bc6b748ec4a95fc847993e",measurementId:"G-KXPB2E328S"};
firebase.initializeApp(firebaseConfig);
const auth=firebase.auth(),db=firebase.firestore(),booksCollection=db.collection("books");
let books=[],activeSubject="all",searchTerm="",editingBookId=null;
let authenticatedAdmin=false,authReady=false,bookSnapshotReady=false;
let lastRenderedAdminOrder=[];

function normalize(v){return String(v||"").toLowerCase().trim()}
function inferSubject(b){if(b.subject)return b.subject;const s=normalize(`${b.title} ${b.category}`);if(s.includes("physics")||s.includes("physic"))return"Physics";if(s.includes("chemistry")||s.includes("chemical"))return"Chemistry";if(s.includes("biology")||s.includes("botany")||s.includes("zoology"))return"Biology";if(s.includes("hindi"))return"Hindi";if(s.includes("english"))return"English";if(s.includes("math")||s.includes("jee"))return"Mathematics";return"Other"}
function escapeHtml(v){return String(v??"").replaceAll("&","&amp;").replaceAll("<","&lt;").replaceAll(">","&gt;").replaceAll('"',"&quot;").replaceAll("'","&#039;")}
function safeUrl(v){try{const u=new URL(String(v));return ["http:","https:"].includes(u.protocol)?u.href:"#"}catch{return"#"}}
function hasOrderIndex(b){return b.orderIndex!==null&&b.orderIndex!==undefined&&b.orderIndex!==""&&Number.isFinite(Number(b.orderIndex))}
function fallbackSort(items){
  return [...items].map((b,i)=>({b,i})).sort((x,y)=>{
    const xt=x.b.createdAt?.toMillis?x.b.createdAt.toMillis():0;
    const yt=y.b.createdAt?.toMillis?y.b.createdAt.toMillis():0;
    if(xt&&yt&&xt!==yt)return yt-xt;
    if(xt&&!yt)return -1;
    if(!xt&&yt)return 1;
    return x.i-y.i;
  }).map(x=>x.b);
}
function sortBooks(items){
  const list=[...items];
  if(list.length && list.every(hasOrderIndex)){
    return list.sort((a,b)=>Number(a.orderIndex)-Number(b.orderIndex)||String(a.id).localeCompare(String(b.id)));
  }
  const legacy=list.filter(b=>!hasOrderIndex(b));
  const indexed=list.filter(hasOrderIndex).sort((a,b)=>Number(a.orderIndex)-Number(b.orderIndex)||String(a.id).localeCompare(String(b.id)));
  return indexed.length?fallbackSort(legacy).concat(indexed):fallbackSort(legacy);
}
let pendingBookDownload="";
function openTutorial(){const modal=document.getElementById("tutorialModal");if(!modal)return;modal.classList.add("show");modal.setAttribute("aria-hidden","false");document.body.classList.add("tutorial-open");}
function closeTutorial(){const modal=document.getElementById("tutorialModal");if(!modal)return;modal.classList.remove("show");modal.setAttribute("aria-hidden","true");document.body.classList.remove("tutorial-open");const frame=document.getElementById("tutorialVideo");if(frame){const src=frame.getAttribute("src");frame.setAttribute("src",src)}pendingBookDownload="";}
function requestBookDownload(event,url){if(event)event.preventDefault();if(sessionStorage.getItem("uvstudyxTutorialComplete")==="yes"){window.open(url,"_blank","noopener,noreferrer");return false;}pendingBookDownload=url;openTutorial();return false;}
function confirmTutorialWatched(){sessionStorage.setItem("uvstudyxTutorialComplete","yes");const url=pendingBookDownload;closeTutorial();if(url&&url!=="#")window.open(url,"_blank","noopener,noreferrer");else showToast("Tutorial marked complete. You can now download books.");}
document.addEventListener("keydown",e=>{if(e.key==="Escape"){closeTutorial();toggleVisitorFilter(false);closeBookDetail()}});
auth.setPersistence(firebase.auth.Auth.Persistence.LOCAL).catch(e=>console.error("Auth persistence setup failed:",e));
auth.onAuthStateChanged(async user=>{
  authReady=true;authenticatedAdmin=false;
  if(user){
    try{
      const adminDoc=await db.collection("admins").doc(user.uid).get();
      authenticatedAdmin=adminDoc.exists&&adminDoc.data()?.role==="admin";
      if(authenticatedAdmin){
        if(document.getElementById("adminModal")){renderAdminBooks();document.getElementById("adminModal").classList.add("show");}
      }else{
        await auth.signOut();
        document.getElementById("loginError").textContent="This account is not authorized as an admin.";
      }
    }catch(error){console.error("Admin permission check failed:",error);document.getElementById("loginError").textContent="Could not verify admin access. Check Firebase rules and connection.";await auth.signOut().catch(()=>{});}
  }else{
    document.getElementById("adminModal")?.classList.remove("show");
  }
});
booksCollection.onSnapshot(s=>{
  books=sortBooks(s.docs.map(d=>({id:d.id,...d.data()})));
  bookSnapshotReady=true;
  renderBooks();
  if(document.getElementById("adminModal")?.classList.contains("show")&&authenticatedAdmin)renderAdminBooks();
},e=>{
  console.error("Books loading failed:",e);
  document.getElementById("resultText").textContent="Unable to load books. Please refresh or try again.";
  document.getElementById("emptyState").hidden=true;
});

function filteredBooks(){const q=normalize(searchTerm);return books.filter(b=>{const sub=inferSubject(b);const classes=Array.isArray(b.classes)?b.classes:(b.class?[b.class]:[]);const text=normalize(`${b.title} ${b.category} ${sub} ${classes.join(" ")}`);const classMatch=!visitorClasses.length||visitorClasses.some(c=>classes.some(x=>normalize(x).replace(/^class\s*/,"")===normalize(c).replace(/^class\s*/,"")||normalize(x).includes(normalize(c))));const subjectMatch=!visitorSubjects.length||visitorSubjects.some(s=>normalize(sub)===normalize(s)||normalize(b.subject||"")===normalize(s));return classMatch&&subjectMatch&&(activeSubject==="all"||sub===activeSubject)&&(!q||text.includes(q))})}
function toggleVisitorFilter(force){const backdrop=document.getElementById("visitorFilterBackdrop");if(!backdrop)return;const open=typeof force==="boolean"?force:backdrop.hidden;backdrop.hidden=!open;document.body.classList.toggle("visitor-filter-open",open)}
function applyVisitorFilters(){visitorClasses=[...document.querySelectorAll("#visitorClassOptions input:checked")].map(x=>x.value);visitorSubjects=[...document.querySelectorAll("#visitorSubjectOptions input:checked")].map(x=>x.value);activeSubject="all";document.querySelectorAll("#subjectTabs button").forEach(b=>b.classList.toggle("active",b.dataset.subject==="all"));renderBooks();toggleVisitorFilter(false);document.getElementById("books").scrollIntoView({behavior:"smooth",block:"start"})}
function renderBooks(){const grid=document.getElementById("booksGrid"),empty=document.getElementById("emptyState");if(!grid)return;const list=filteredBooks();document.getElementById("countAll").textContent=books.length;document.querySelectorAll("#subjectTabs button[data-subject]").forEach(btn=>{const sub=btn.dataset.subject;if(sub!=="all")btn.querySelector("span").textContent=books.filter(b=>inferSubject(b)===sub).length});grid.innerHTML=list.map(b=>{const sub=inferSubject(b),url=safeUrl(b.download),classes=Array.isArray(b.classes)?b.classes:(b.class?[b.class]:[]);return `<article class="book-card" role="button" tabindex="0" onclick="openBookDetail('${escapeHtml(b.id)}')" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();openBookDetail('${escapeHtml(b.id)}')}"><div class="cover-wrap"><img class="book-cover" src="${escapeHtml(safeUrl(b.image))}" alt="${escapeHtml(b.title)} cover" loading="lazy" onerror="this.src='https://placehold.co/600x800/f0f2f5/667085?text=Book+Cover'"><span class="subject-badge">${escapeHtml(sub)}</span><span class="book-cover-shine" aria-hidden="true"></span></div><div class="book-info"><div class="book-meta"><span>${escapeHtml(classes.join(", ")||"Study Material")}${b.category?" • "+escapeHtml(b.category):""}</span></div><h3>${escapeHtml(b.title)}</h3><p class="view-details-hint">View book details ›</p><div class="book-card-actions"><button class="book-card-download" type="button" onclick="event.stopPropagation();openBookDetail('${escapeHtml(b.id)}')" aria-label="Open ${escapeHtml(b.title)} details to download"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M12 3v12m-5-5 5 5 5-5M4 17v3h16v-3"/></svg><span>Download</span></button><button class="book-card-share" type="button" onclick="event.stopPropagation();openBookDetail('${escapeHtml(b.id)}')" aria-label="Open ${escapeHtml(b.title)} details to share"><svg aria-hidden="true" viewBox="0 0 24 24"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><path d="m8.7 10.7 6.6-4.4m-6.6 9.4 6.6 2.6"/></svg><span>Share</span></button></div></div></article>`}).join("");empty.hidden=list.length>0;document.getElementById("resultText").textContent=`Showing ${list.length} of ${books.length} book${books.length===1?"":"s"}`}
function openBookDetail(id){const b=books.find(x=>String(x.id)===String(id));if(!b)return;const sub=inferSubject(b),url=safeUrl(b.download),classes=Array.isArray(b.classes)?b.classes:(b.class?[b.class]:[]);const bookClasses=classes.map(x=>normalize(x).replace(/^class\s*/,''));const related=books.filter(x=>String(x.id)!==String(b.id)).sort((a,c)=>{const getClasses=x=>(Array.isArray(x.classes)?x.classes:(x.class?[x.class]:[])).map(v=>normalize(v).replace(/^class\s*/,''));const score=x=>{const xc=getClasses(x);let n=0;if(bookClasses.some(v=>xc.includes(v)))n+=100;if(normalize(inferSubject(x))===normalize(sub))n+=10;return n};return score(c)-score(a)});const shareData=encodeURIComponent(JSON.stringify({title:b.title,subject:sub,url:b.download}));document.getElementById("bookDetailContent").innerHTML=`<div class="book-product-layout"><div class="book-product-image"><img src="${escapeHtml(safeUrl(b.image))}" alt="${escapeHtml(b.title)} cover" onerror="this.src='https://placehold.co/600x800/f0f2f5/667085?text=Book+Cover'"></div><div class="book-product-info"><span class="product-subject">${escapeHtml(sub)}</span><h2>${escapeHtml(b.title)}</h2><p class="product-meta">${escapeHtml(classes.join(" • ")||"Study Material")}${b.category?" · "+escapeHtml(b.category):""}</p><p class="product-description">${escapeHtml((b.details||"Study material for your learning and practice. This resource is intended to support revision, concept review, and question practice. Open the download link below to access the available resource.").trim())}</p><div class="product-availability">✓ Digital book / study material</div><div class="product-actions"><a class="product-get-book" href="${escapeHtml(url)}" onclick="return requestBookDownload(event,this.href)"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M12 3v12m-5-5 5 5 5-5M4 17v3h16v-3"/></svg> Download</a><button class="product-share" onclick="shareBook(decodeURIComponent('${shareData}'))"><svg aria-hidden="true" viewBox="0 0 24 24"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><path d="m8.7 10.7 6.6-4.4m-6.6 9.4 6.6 2.6"/></svg> Share</button></div></div></div><section class="related-books"><h3>More books you may like</h3><div class="related-book-grid">${related.map(x=>`<button class="related-book" onclick="openBookDetail('${escapeHtml(x.id)}')"><img src="${escapeHtml(safeUrl(x.image))}" alt="${escapeHtml(x.title)} cover" loading="lazy"><span>${escapeHtml(x.title)}</span></button>`).join("")||'<p>No other books available right now.</p>'}</div></section><div class="product-sticky-actions"><a href="${escapeHtml(url)}" onclick="return requestBookDownload(event,this.href)"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M12 3v12m-5-5 5 5 5-5M4 17v3h16v-3"/></svg> Download</a><button onclick="shareBook(decodeURIComponent('${shareData}'))"><svg aria-hidden="true" viewBox="0 0 24 24"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><path d="m8.7 10.7 6.6-4.4m-6.6 9.4 6.6 2.6"/></svg> Share</button></div>`;const back=document.getElementById("bookDetailBackdrop");back.hidden=false;document.body.classList.add("book-detail-open");back.scrollTop=0;window.scrollTo(0,0)}
function closeBookDetail(){const back=document.getElementById("bookDetailBackdrop");if(back)back.hidden=true;document.body.classList.remove("book-detail-open")}

async function shareBook(raw){try{const d=JSON.parse(raw);const text=`📚 ${d.title}\n${d.subject}\n\n${location.href}`;if(navigator.share){await navigator.share({title:d.title,text,url:location.href})}else{await navigator.clipboard.writeText(text);showToast("Book link copied!")}}catch(e){if(e.name!=="AbortError")showToast("Unable to share on this device")}}
function showToast(msg){let t=document.getElementById("toast");if(!t){t=document.createElement("div");t.id="toast";document.body.appendChild(t)}t.textContent=msg;t.classList.add("show");setTimeout(()=>t.classList.remove("show"),2200)}
function handleSearch(v){searchTerm=v;renderBooks()}
function clearSearch(){document.getElementById("bookSearch").value="";searchTerm="";renderBooks()}
function setSubject(sub,el){activeSubject=sub;document.querySelectorAll("#subjectTabs button").forEach(b=>b.classList.toggle("active",b.dataset.subject===sub));if(sub!=="all"){const btn=[...document.querySelectorAll("#subjectTabs button")].find(b=>b.dataset.subject===sub);if(btn)btn.classList.add("active")}document.getElementById("books").scrollIntoView({behavior:"smooth",block:"start"});renderBooks()}
function resetFilters(){toggleVisitorFilter(false);activeSubject="all";searchTerm="";visitorClasses=[];visitorSubjects=[];document.getElementById("bookSearch").value="";document.querySelectorAll("#visitorClassOptions input,#visitorSubjectOptions input").forEach(x=>x.checked=false);document.querySelectorAll("#subjectTabs button").forEach(b=>b.classList.toggle("active",b.dataset.subject==="all"));renderBooks()}
function toggleMenu(){document.getElementById("nav").classList.toggle("open")}
document.querySelectorAll("#nav a").forEach(a=>a.addEventListener("click",()=>document.getElementById("nav").classList.remove("open")));
document.getElementById("year").textContent=new Date().getFullYear();
const channelSlides=[...document.querySelectorAll(".channel-slide")];let activeChannel=0;
const channelJoinButton=document.getElementById("channelJoinButton");
const channelLinks=[
  {url:"https://t.me/+-LuCVehl9tY3NDll",label:"Join Channel",buttonClass:"telegram-btn"},
  {url:"https://whatsapp.com/channel/0029Vb9HMKTJf05TqvWPpc0k",label:"Join Channel",buttonClass:"whatsapp-btn"},
  {url:"https://youtube.com/@uvstudyx_vip?si=fQ8tQuWaJG-arxqv",label:"Subscribe Now",buttonClass:"youtube-btn"}
];
function showChannel(index){
  if(!channelSlides.length)return;
  activeChannel=(index+channelSlides.length)%channelSlides.length;
  channelSlides.forEach((slide,i)=>{slide.hidden=i!==activeChannel;slide.classList.toggle("active",i===activeChannel)});
  if(channelJoinButton){
    const current=channelLinks[activeChannel];
    channelJoinButton.href=current.url;
    channelJoinButton.className="channel-btn "+current.buttonClass;
    channelJoinButton.innerHTML=current.label+' <span>›</span>';
  }
}
function changeChannel(step){showChannel(activeChannel+step);}
showChannel(0);


let tapCount=0,tapTimer=null;
document.querySelector(".brand img").addEventListener("click",()=>{
  tapCount++;clearTimeout(tapTimer);tapTimer=setTimeout(()=>tapCount=0,450);
  if(tapCount===2){tapCount=0;document.getElementById("loginModal").classList.add("show");setTimeout(()=>document.getElementById("adminEmail").focus(),50);}
});
function closeLogin(){document.getElementById("loginModal").classList.remove("show");document.getElementById("adminPassword").value="";document.getElementById("loginError").textContent="";}
async function loginAdmin(){
  const email=document.getElementById("adminEmail").value.trim(),password=document.getElementById("adminPassword").value;
  const error=document.getElementById("loginError");
  if(!email||!password){error.textContent="Enter your admin email and password.";return;}
  error.textContent="Signing in…";
  try{
    const credential=await auth.signInWithEmailAndPassword(email,password);
    const adminDoc=await db.collection("admins").doc(credential.user.uid).get();
    if(!adminDoc.exists||adminDoc.data()?.role!=="admin"){
      await auth.signOut();error.textContent="This account is not authorized as an admin.";return;
    }
    authenticatedAdmin=true;closeLogin();renderAdminBooks();document.getElementById("adminModal").classList.add("show");
  }catch(e){console.error("Admin sign-in failed:",e);error.textContent=e.code==="auth/invalid-credential"?"Incorrect email or password.":(e.message||"Sign-in failed. Please try again.");}
}
async function logoutAdmin(){try{await auth.signOut();authenticatedAdmin=false;document.getElementById("adminModal").classList.remove("show");closeBookForm();showToast("Admin signed out.");}catch(e){console.error(e);showToast("Could not sign out. Please try again.");}}
function closeAdmin(){document.getElementById("adminModal").classList.remove("show");closeBookForm();}
function requireAdmin(){if(!auth.currentUser||!authenticatedAdmin)throw new Error("Admin authentication required.");}
function openBookForm(id=null){editingBookId=id;const form=document.getElementById("bookForm");form.hidden=false;document.getElementById("formTitle").textContent=id?"Edit Book":"Add New Book";const b=id?books.find(x=>x.id===id):{title:"",category:"",image:"",download:"",subject:"Physics",classes:[]};document.getElementById("bookTitle").value=b?.title||"";document.getElementById("bookSubject").value=inferSubject(b||{})||"Other";document.getElementById("bookCategory").value=b?.category||"";document.getElementById("bookDetails").value=b?.details||"";updateBookDetailsWordCount();const selectedClasses=Array.isArray(b?.classes)?b.classes:(b?.class?[b.class]:[]);document.querySelectorAll("#bookClasses input[type=checkbox]").forEach(cb=>cb.checked=selectedClasses.includes(cb.value));document.getElementById("bookImage").value=b?.image||"";document.getElementById("bookDownload").value=b?.download||"";document.getElementById("bookImageFile").value="";document.getElementById("imageUploadStatus").textContent="";updateBookImagePreview(b?.image||"");document.querySelector("#bookForm .primary").textContent=id?"Save Changes":"Add Book";form.scrollIntoView({behavior:"smooth",block:"start"})}
function closeBookForm(){document.getElementById("bookForm").hidden=true;editingBookId=null}
function updateBookDetailsWordCount(){const field=document.getElementById("bookDetails"),counter=document.getElementById("bookDetailsWordCount");if(!field||!counter)return;const count=field.value.trim()?field.value.trim().split(/\s+/).length:0;counter.textContent=count+" words";counter.classList.toggle("recommended",count>=200&&count<=250);}
document.addEventListener("DOMContentLoaded",()=>{const field=document.getElementById("bookDetails");if(field)field.addEventListener("input",updateBookDetailsWordCount);});
function updateBookImagePreview(url){const wrap=document.getElementById("bookImagePreview"),img=document.getElementById("bookImagePreviewImg");if(!wrap||!img)return;if(url&&/^https?:\/\//i.test(url)){img.src=url;wrap.hidden=false}else{img.removeAttribute("src");wrap.hidden=true}}
document.addEventListener("DOMContentLoaded",()=>{const field=document.getElementById("bookImage");if(field)field.addEventListener("input",()=>updateBookImagePreview(field.value.trim()))});
async function uploadBookCover(input){const file=input.files&&input.files[0];if(!file)return;const status=document.getElementById("imageUploadStatus");const button=document.querySelector(".image-pick-btn");if(!file.type.startsWith("image/")){status.textContent="Please choose an image file.";return}if(file.size>32*1024*1024){status.textContent="Image must be smaller than 32 MB.";return}status.textContent="Preparing image for fast upload…";if(button){button.disabled=true;button.textContent="Preparing…"}try{let uploadFile=file;/* Resize and convert large covers to WebP before upload to reduce upload time. */if(window.createImageBitmap){const bitmap=await createImageBitmap(file);const maxSide=1200;const scale=Math.min(1,maxSide/Math.max(bitmap.width,bitmap.height));if(scale<1||file.size>700*1024){const canvas=document.createElement("canvas");canvas.width=Math.max(1,Math.round(bitmap.width*scale));canvas.height=Math.max(1,Math.round(bitmap.height*scale));const ctx=canvas.getContext("2d");ctx.drawImage(bitmap,0,0,canvas.width,canvas.height);const blob=await new Promise(resolve=>canvas.toBlob(resolve,"image/webp",0.78));bitmap.close?.();if(blob&&blob.size<file.size){uploadFile=new File([blob],(file.name.replace(/\.[^.]+$/,"")||"book-cover")+".webp",{type:"image/webp",lastModified:Date.now()})}}}const sizeText=(uploadFile.size/1024/1024).toFixed(2);status.textContent=uploadFile===file?"Uploading cover…":"Optimized to "+sizeText+" MB. Uploading…";if(button)button.textContent="Uploading…";const data=new FormData();data.append("image",uploadFile);const response=await fetch("https://api.imgbb.com/1/upload?key=7d83be92b7a79360956fe92e170bfe99",{method:"POST",body:data});const result=await response.json();if(!response.ok||!result.success||!result.data?.url)throw new Error(result.error?.message||"Image upload failed");document.getElementById("bookImage").value=result.data.url;updateBookImagePreview(result.data.url);status.textContent="✓ Image uploaded. Cover URL added automatically."}catch(error){console.error("ImgBB upload error:",error);status.textContent="Upload failed. Check your internet/API key or paste an image URL manually."}finally{if(button){button.disabled=false;button.innerHTML='<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 5.5A1.5 1.5 0 0 1 5.5 4h13A1.5 1.5 0 0 1 20 5.5v13a1.5 1.5 0 0 1-1.5 1.5h-13A1.5 1.5 0 0 1 4 18.5z"/><circle cx="9" cy="9" r="1.5"/><path d="m5 17 4.5-4.5 3 3L15 13l4 4"/></svg> Choose from Gallery'}}}
async function saveBook(){
  try{requireAdmin();}catch(e){alert(e.message);return;}
  const b={title:document.getElementById("bookTitle").value.trim(),subject:document.getElementById("bookSubject").value,classes:[...document.querySelectorAll("#bookClasses input[type=checkbox]:checked")].map(cb=>cb.value),category:document.getElementById("bookCategory").value.trim(),details:document.getElementById("bookDetails").value.trim(),image:document.getElementById("bookImage").value.trim(),download:document.getElementById("bookDownload").value.trim()};
  if(!b.title||!b.classes.length||!b.image||!b.download){alert("Please enter the book name, select at least one class/exam, add a cover image and download link.");return;}
  const wasEditing=!!editingBookId;
  try{
    if(wasEditing)await booksCollection.doc(editingBookId).update({...b,updatedAt:firebase.firestore.FieldValue.serverTimestamp()});
    else{
      const maxIndex=books.reduce((max,x)=>hasOrderIndex(x)?Math.max(max,Number(x.orderIndex)):max,-1);
      await booksCollection.add({...b,orderIndex:maxIndex+1,createdAt:firebase.firestore.FieldValue.serverTimestamp(),updatedAt:firebase.firestore.FieldValue.serverTimestamp()});
    }
    closeBookForm();showToast(wasEditing?"Book updated":"Book added");
  }catch(e){console.error(e);alert("Book save failed. Check your admin account and Firestore rules.");}
}
async function deleteBook(id){
  try{requireAdmin();}catch(e){alert(e.message);return;}
  const b=books.find(x=>x.id===id);if(!b)return;
  if(confirm(`Delete “${b.title}” permanently?`))try{
    await booksCollection.doc(id).delete();
    showToast("Book deleted. Updating positions…");
    // Reindex remaining records in one transaction, without touching their other fields.
    const remaining=books.filter(x=>x.id!==id);
    if(remaining.length<=450){
      await db.runTransaction(async tx=>{
        const refs=remaining.map(x=>booksCollection.doc(x.id));
        const snaps=[];
        for(const ref of refs)snaps.push(await tx.get(ref));
        snaps.forEach((snap,index)=>{if(snap.exists)tx.update(snap.ref,{orderIndex:index});});
      });
    }
  }catch(e){console.error(e);alert("Delete or order update failed. Check Firestore rules.");}
}
let reorderPressTimer=null,reorderActiveRow=null,reorderMoved=false,reorderPointerId=null,reorderStartY=0,reorderHandle=null;
function renderAdminBooks(){
  const box=document.getElementById("adminBooks");
  lastRenderedAdminOrder=books.map(b=>b.id);
  box.innerHTML=books.length?books.map(b=>`<div class="admin-book" data-book-id="${escapeHtml(b.id)}"><button class="book-drag-handle" type="button" aria-label="Drag to reorder ${escapeHtml(b.title)}" title="Drag to reorder">☰</button><img src="${escapeHtml(safeUrl(b.image))}" alt=""><div class="admin-book-info"><b>${escapeHtml(b.title)}</b><small>${escapeHtml(inferSubject(b))} • ${escapeHtml((Array.isArray(b.classes)?b.classes:(b.class?[b.class]:[])).join(", ")||"Class not set")} • ${escapeHtml(b.category||"")}</small></div><div class="admin-actions"><button class="small-btn" type="button" onclick="openBookForm('${escapeHtml(b.id)}')">Edit</button><button class="small-btn danger" type="button" onclick="deleteBook('${escapeHtml(b.id)}')">Delete</button></div></div>`).join(""):"<p class='admin-empty'>No books added yet.</p>";
  bindAdminBookReordering(box);
}
function bindAdminBookReordering(box){
  if(box.dataset.reorderBound==="yes")return;
  box.dataset.reorderBound="yes";
  // Android Chrome may show its native long-press menu on drag handles.
  // Suppress only that menu on the handle so the rest of the page remains normal.
  box.addEventListener("contextmenu",e=>{
    if(e.target.closest(".book-drag-handle")) e.preventDefault();
  });
  box.addEventListener("pointerdown",e=>{
    const handle=e.target.closest(".book-drag-handle");
    if(!handle||!box.contains(handle))return;
    if(e.pointerType==="mouse"&&e.button!==0)return;
    const row=handle.closest(".admin-book");
    if(!row)return;
    clearTimeout(reorderPressTimer);reorderActiveRow=row;reorderHandle=handle;reorderMoved=false;reorderStartY=e.clientY;reorderPointerId=e.pointerId;
    if(e.pointerType==="mouse")startBookDrag();
    else reorderPressTimer=setTimeout(startBookDrag,430);
  });
  function startBookDrag(){
    if(!reorderActiveRow)return;
    reorderActiveRow.classList.add("is-reordering");
    try{reorderActiveRow.setPointerCapture?.(reorderPointerId);}catch(_){}
    if(navigator.vibrate)navigator.vibrate(35);
  }
  box.addEventListener("pointermove",e=>{
    if(!reorderActiveRow||e.pointerId!==reorderPointerId)return;
    if(!reorderActiveRow.classList.contains("is-reordering")){
      if(Math.abs(e.clientY-reorderStartY)>12){clearTimeout(reorderPressTimer);reorderActiveRow=null;reorderHandle=null;reorderPointerId=null;}
      return;
    }
    e.preventDefault();reorderMoved=true;
    const target=document.elementFromPoint(e.clientX,e.clientY)?.closest(".admin-book");
    if(!target||target===reorderActiveRow||target.parentElement!==box)return;
    const rect=target.getBoundingClientRect();
    if(e.clientY<rect.top+rect.height/2)box.insertBefore(reorderActiveRow,target);
    else box.insertBefore(reorderActiveRow,target.nextSibling);
  });
  const finish=async e=>{
    if(reorderPointerId!==null&&e.pointerId!==reorderPointerId)return;
    clearTimeout(reorderPressTimer);
    const row=reorderActiveRow,wasDragging=!!row?.classList.contains("is-reordering");
    if(row)row.classList.remove("is-reordering");
    reorderActiveRow=null;reorderHandle=null;reorderPointerId=null;
    if(wasDragging&&reorderMoved)await saveAdminBookOrder();
  };
  box.addEventListener("pointerup",finish);
  box.addEventListener("pointercancel",finish);
}
async function saveAdminBookOrder(){
  try{requireAdmin();}catch(e){alert(e.message);renderAdminBooks();return;}
  const box=document.getElementById("adminBooks");
  const ids=[...box.querySelectorAll(".admin-book")].map(row=>row.dataset.bookId);
  if(ids.length>450){alert("This library has too many books for one safe atomic reorder. No order was changed.");renderAdminBooks();return;}
  try{
    await db.runTransaction(async tx=>{
      const refs=ids.map(id=>booksCollection.doc(id));
      const snaps=[];
      for(const ref of refs)snaps.push(await tx.get(ref));
      if(snaps.some(s=>!s.exists))throw new Error("The book list changed during reordering. Please retry.");
      const current=sortBooks(snaps.map(s=>({id:s.id,...s.data()}))).map(b=>b.id);
      if(current.length!==lastRenderedAdminOrder.length||current.some((id,i)=>id!==lastRenderedAdminOrder[i])){
        throw new Error("Another admin changed the book order. Refresh the list and try again.");
      }
      ids.forEach((id,index)=>tx.update(booksCollection.doc(id),{orderIndex:index}));
    });
    showToast("Book arrangement saved!");
  }catch(e){console.error("Book order save failed:",e);alert(e.message||"Could not save the new book order. Check your connection and Firestore rules.");renderAdminBooks();}
}
renderBooks();


// Telegram welcome popup: shown whenever the website opens.
function openTelegramPopup(){
  const popup=document.getElementById('telegramPopup');
  if(!popup)return;
  popup.classList.add('show');
  popup.setAttribute('aria-hidden','false');
  document.body.classList.add('popup-open');
}
function closeTelegramPopup(){
  const popup=document.getElementById('telegramPopup');
  if(!popup)return;
  popup.classList.remove('show');
  popup.setAttribute('aria-hidden','true');
  document.body.classList.remove('popup-open');
}
document.addEventListener('DOMContentLoaded',()=>{
  setTimeout(openTelegramPopup,120);
});
document.addEventListener('keydown',(e)=>{if(e.key==='Escape')closeTelegramPopup();});
