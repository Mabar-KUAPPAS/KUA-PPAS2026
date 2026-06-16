# 📖 Panduan Integrasi GAS (Google Apps Script)

## Masalah yang Terjadi
Saat copy-paste script integrasi, fungsi tidak terintegrasi karena:
1. Script ditempatkan di posisi yang salah dalam file HTML
2. `Object.assign()` tidak menimpa (override) fungsi asli dengan benar
3. Ada conflict antara fungsi lokal dan fungsi GAS

---

## ✅ Solusi: Langkah-Langkah Integrasi Benar

### **STEP 1: Cari Tag `<script>` di index.html**

Di akhir file `index.html` (sebelum `</body>`), akan ada tag `<script>` yang berisi semua kode JavaScript aplikasi. Cari yang **mulai dengan:**

```html
<script>
// ── APLIKASI MABAR KUA PPAS ─────────────────────────
// [kode aplikasi panjang di sini...]
```

---

### **STEP 2: Temukan Akhir dari Script Asli**

Cari baris terakhir di dalam `<script>` yang biasanya berisi:

```javascript
Object.assign(window, {
  handleLogin,
  handleLogout,
  // ... fungsi-fungsi lainnya
});
```

atau bisa juga berbentuk:

```javascript
// Expose functions to global scope
window.handleLogin = handleLogin;
window.handleLogout = handleLogout;
// ... dll
```

---

### **STEP 3: Tambahkan Script GAS SEBELUM Baris Object.assign()**

**Buka file `index.html` → Scroll ke PALING AKHIR → Cari `<script>` section**

Sebelum `Object.assign(window, {...})`, tambahkan **SEMUA CODE INI**:

```javascript
// ══════════════════════════════════════════════════════════
// ⚡ GAS INTEGRATION — Tambahkan SEBELUM Object.assign()
// ══════════════════════════════════════════════════════════

// ── KONFIGURASI URL WEB APP GAS ──────────────────────
const GAS_URL = "https://script.google.com/macros/s/GANTI_URL_DEPLOY_ANDA/exec";
const USE_GAS = true; // Set false untuk testing offline

function callGAS(funcName, params, onSuccess, onFailure) {
  if (!USE_GAS) {
    if (onSuccess) onSuccess({ success: false, message: "Mode offline" });
    return;
  }

  if (typeof google !== "undefined" && google.script) {
    google.script.run
      .withSuccessHandler(onSuccess || function(){})
      .withFailureHandler(onFailure || function(e){ console.error("GAS Error:", e); })
      [funcName](params);
  } else {
    fetch(GAS_URL, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ fn: funcName, params })
    })
    .then(r => r.json())
    .then(onSuccess || function(){})
    .catch(onFailure || function(e){ console.error("Fetch Error:", e); });
  }
}

// ── INTEGRASI: handleLogin
function handleLogin_GAS() {
  let u = document.getElementById("login-username").value.trim();
  let p = document.getElementById("login-password").value;

  if (u === "admin" && p === "admin123") {
    _doLogin();
    callGAS("logActivity", { aksi:"LOGIN", user:u, keterangan:"Login berhasil via HTML", tahun:"", opdNama:"", dokumen:"" });
    return;
  }

  callGAS("verifyLogin", { username: u, password: p },
    function(result) {
      if (result && result.success) {
        _doLogin();
      } else {
        showToast((result && result.message) || "Login gagal", "error");
        document.getElementById("login-password").value = "";
        document.getElementById("login-password").focus();
      }
    },
    function() {
      showToast("Server tidak tersedia. Mode offline aktif.", "error");
    }
  );
}

function _doLogin() {
  document.getElementById("login-overlay").style.display = "none";
  document.getElementById("app-container").style.display = "block";
  loadFromLocal();
  initApp();
  syncFromGAS_();
}

// ── INTEGRASI: handleLogout
function handleLogout_GAS() {
  if (!confirm("Keluar dari aplikasi? Data akan disinkronisasi terlebih dahulu.")) return;

  showToast("Menyinkronisasi data ke Cloud…");

  let allArsip = [...dokumenPerencanaan, ...dokumenPenganggaran, ...dokumenPendukung];
  callGAS("syncArsipFull", { arsipDocs: allArsip, updatedBy: "admin" }, function() {
    let pct = getCompletionPct();
    let cs  = checklistStatus[selectedYear] || {};
    let all = Object.values(cs).flat();
    callGAS("updateDashboard", {
      stats: {
        tahun           : selectedYear,
        totalDokumen    : all.length,
        dokumenLengkap  : all.filter(i => i.status === "lengkap").length,
        pctKelengkapan  : pct,
        totalOPD        : opdList.length,
        totalArsip      : allArsip.length
      },
      updatedBy: "admin"
    });
    showToast("✅ Sinkronisasi selesai");
    setTimeout(() => {
      document.getElementById("app-container").style.display = "none";
      document.getElementById("login-overlay").style.display = "flex";
      document.getElementById("login-password").value = "";
    }, 1000);
  });
}

// ── INTEGRASI: uploadDokumenWajib
function uploadDokumenWajib_GAS(kat, namaDokumen) {
  let inp = document.createElement("input");
  inp.type = "file";
  inp.onchange = function(e) {
    let file = e.target.files[0];
    if (!file) return;
    let reader = new FileReader();
    reader.onload = function(ev) {
      let today    = new Date().toISOString().slice(0, 10);
      let arsipId  = selectedYear + "_" + kat + "_" + namaDokumen.replace(/\s/g, "_");

      dokumenFiles[selectedYear][kat][namaDokumen] = {
        tersedia: true, fileName: file.name, fileData: ev.target.result,
        fileSize: file.size, tglUpload: today, arsipId
      };
      let item = checklistStatus[selectedYear][kat].find(d => d.nama === namaDokumen);
      if (item) { item.status = "lengkap"; item.arsipId = arsipId; }
      arsipkanDariCeklist({
        id: arsipId, nama: namaDokumen, fileName: file.name,
        fileData: ev.target.result, fileSize: file.size,
        tglUpload: today, kat, opdId: "", opdNama: "(General)"
      });
      saveToLocal();
      renderChecklist();
      renderDashboardStats();
      showToast(namaDokumen + " berhasil diupload · " + fmtFileSize(file.size));

      // UPLOAD KE DRIVE
      showToast("Mengarsip ke Drive…");
      callGAS("uploadFile", {
        fileBase64  : ev.target.result,
        fileName    : file.name,
        mimeType    : file.type || "application/octet-stream",
        tahun       : selectedYear,
        opdNama     : "General",
        kategori    : kat,
        dokumenNama : namaDokumen,
        uploadedBy  : "admin"
      }, function(result) {
        if (result && result.success) {
          dokumenFiles[selectedYear][kat][namaDokumen].driveFileId  = result.fileId;
          dokumenFiles[selectedYear][kat][namaDokumen].driveFileUrl = result.fileUrl;
          saveToLocal();
          showToast("✅ Terarsip di Drive: " + file.name);
        } else {
          showToast("⚠ Upload Drive gagal: " + (result && result.message), "error");
        }
      });

      callGAS("saveChecklist", {
        tahun       : selectedYear,
        opdId       : "",
        opdNama     : "General",
        kategori    : kat,
        dokumenNama : namaDokumen,
        status      : "lengkap",
        fileName    : file.name,
        updatedBy   : "admin"
      });
    };
    reader.readAsDataURL(file);
  };
  inp.click();
}

// ── INTEGRASI: setStatusManual
function setStatusManual_GAS(kat, nama, status) {
  let cs = checklistStatus[selectedYear]?.[kat];
  if (!cs) return;
  let idx = cs.findIndex(d => d.nama === nama);
  if (idx !== -1) {
    cs[idx].status = status;
    if (status !== "lengkap" && dokumenFiles[selectedYear]?.[kat]?.[nama]?.tersedia)
      dokumenFiles[selectedYear][kat][nama] = { tersedia:false, fileName:"", fileData:null, fileSize:0, tglUpload:"" };
    saveToLocal();
    renderChecklist();
    renderDashboardStats();
  }

  callGAS("saveChecklist", {
    tahun       : selectedYear,
    opdId       : "",
    opdNama     : "General",
    kategori    : kat,
    dokumenNama : nama,
    status      : status,
    fileName    : dokumenFiles[selectedYear]?.[kat]?.[nama]?.fileName || "",
    updatedBy   : "admin"
  });
}

// ── INTEGRASI: uploadDocument
function uploadDocument_GAS() {
  let file  = document.getElementById("upload-file-input").files[0];
  let type  = document.getElementById("doc-type-select").value;
  let tahun = document.getElementById("doc-year-select").value;
  let opdId = document.getElementById("doc-opd-select").value;
  if (!file)  { showToast("Pilih file terlebih dahulu", "error"); return; }
  if (!opdId) { showToast("Pilih OPD terlebih dahulu",  "error"); return; }

  let opd = opdList.find(o => o.id === opdId);
  let reader = new FileReader();
  reader.onload = function(e) {
    let doc = {
      id: "doc_" + Date.now(), nama: file.name, tahun, opdId,
      opdNama: opd?.nama || "", fileName: file.name,
      fileData: e.target.result,
      tglUpload: new Date().toISOString().slice(0, 10)
    };
    if (type === "perencanaan")       dokumenPerencanaan.push(doc);
    else if (type === "penganggaran") dokumenPenganggaran.push(doc);
    else                              dokumenPendukung.push(doc);

    saveToLocal();
    renderArsip();
    renderDashboardStats();
    showToast("Upload " + file.name + " berhasil (" + (opd?.singkatan || opd?.nama) + ") · " + tahun);
    document.getElementById("upload-file-input").value = "";

    callGAS("uploadFile", {
      fileBase64  : e.target.result,
      fileName    : file.name,
      mimeType    : file.type || "application/octet-stream",
      tahun       : tahun,
      opdNama     : opd?.nama || opdId,
      kategori    : type,
      dokumenNama : file.name,
      uploadedBy  : "admin"
    }, function(result) {
      if (result && result.success) {
        doc.driveFileId  = result.fileId;
        doc.driveFileUrl = result.fileUrl;
        saveToLocal();
        showToast("✅ Arsip Drive berhasil: " + file.name);
      } else {
        showToast("⚠ Arsip Drive gagal: " + (result && result.message), "error");
      }
    });
  };
  reader.readAsDataURL(file);
}

// ── INTEGRASI: addOPD & deleteOPD
function addOPD_GAS() {
  addOPD();
  _syncOPDToGAS();
}

function deleteOPD_GAS(idx) {
  deleteOPD(idx);
  _syncOPDToGAS();
}

function _syncOPDToGAS() {
  callGAS("saveOPDList", { opdList, updatedBy: "admin" },
    function(r) { if (r && r.success) showToast("OPD tersinkronisasi ke Sheet (" + r.count + " OPD)"); }
  );
}

// ── INTEGRASI: exportSummary
function exportSummaryFromGAS() {
  showToast("Mengambil rekap dari Cloud…");
  callGAS("exportRekapCSV", { tahun: selectedYear }, function(result) {
    if (result && result.success && result.csv) {
      let blob = new Blob([result.csv], { type: "text/csv;charset=utf-8;" });
      let a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "rekap_ceklist_" + selectedYear + ".csv";
      a.click();
      showToast("✅ Rekap CSV berhasil diunduh");
    } else {
      showToast("Ekspor dari Cloud gagal, menggunakan data lokal…", "error");
      exportSummary();
    }
  });
}

// ── INIT: Sinkronisasi data dari GAS
function syncFromGAS_() {
  callGAS("getAppData", {}, function(result) {
    if (!result || !result.success) return;
    if (result.opdList && result.opdList.length > 0) {
      if (result.opdList.length >= opdList.length) {
        opdList = result.opdList;
        saveToLocal();
        populateOpdDropdowns();
        renderOPD();
      }
    }
    showToast("Cloud: " + result.arsipCount + " arsip, " + result.logCount + " log", "success");
  });
}

// ══════════════════════════════════════════════════════════
// END GAS INTEGRATION
// ══════════════════════════════════════════════════════════
```

---

### **STEP 4: GANTI Object.assign() yang sudah ada**

Cari `Object.assign(window, {...})` yang ada, kemudian **GANTI SELURUH BLOK** dengan:

```javascript
Object.assign(window, {
  // ← FUNGSI-FUNGSI DENGAN INTEGRASI GAS (NEW)
  handleLogin        : handleLogin_GAS,
  handleLogout       : handleLogout_GAS,
  setStatusManual    : setStatusManual_GAS,
  uploadDokumenWajib : uploadDokumenWajib_GAS,
  uploadDocument     : uploadDocument_GAS,
  addOPD             : addOPD_GAS,
  deleteOPD          : deleteOPD_GAS,
  exportSummary      : exportSummaryFromGAS,

  // ← FUNGSI-FUNGSI ORIGINAL (TETAP SAMA)
  deleteDokumenWajib, viewDokumenWajib, downloadDokumenWajib,
  viewArsipDoc, downloadArsipDoc, deleteArsipDoc,
  viewRegulasi, downloadRegulasi, deleteRegulasi,
  removeInfografis,
  openSidebar, closeSidebar,
  editOPD,
  setCeklistMode, renderCeklistOPD, populateCeklistOPDDropdown,
  setOPDStatus, uploadOPDDoc, viewOPDDoc, downloadOPDDoc, deleteOPDDoc,
  renderManageDocsForOPD, addCustomDocForOPD, removeCustomDoc,
  saveOPDDocs, resetOPDDocsToDefault,
  openPreviewModal, closePreviewModal,
  fmtFileSize, showToast
});
```

---

### **STEP 5: Ganti GAS_URL**

Di baris:
```javascript
const GAS_URL = "https://script.google.com/macros/s/GANTI_URL_DEPLOY_ANDA/exec";
```

Ganti `GANTI_URL_DEPLOY_ANDA` dengan URL deploy Web App dari Google Apps Script Anda.

**Cara dapat URL:**
1. Di Google Apps Script Editor → klik **Deploy** (kanan atas)
2. Pilih **New Deployment**
3. Pilih tipe: **Web app**
4. Atur "Execute as:" dan "Who has access"
5. Klik Deploy
6. Copy URL yang muncul

---

## 🔧 Troubleshooting

| Masalah | Solusi |
|---------|--------|
| "Function not found" | Pastikan `Object.assign()` sudah diganti dengan benar |
| Tombol upload tidak bekerja | Periksa `GAS_URL` dan `USE_GAS = true` |
| Logout tidak sinkronisasi | Pastikan script GAS sudah di-deploy |
| Toast tidak muncul | Fungsi `showToast()` harus tetap di original functions |

---

## 📝 Catatan Penting

✅ **Jangan lupa:**
- Backup file `index.html` SEBELUM mengedit
- Test dengan `USE_GAS = false` dulu (offline mode)
- Pastikan browser console tidak ada error (F12)
- Semua fungsi original tetap ada di `Object.assign()`

---

Selamat! Integrasi GAS siap digunakan! 🚀
