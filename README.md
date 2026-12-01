# Bilirse-Ustam-Bilir<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>UstaBul & MaliyetHesap - Hizmet Platformu</title>
    <style>
        :root {
            --primary: #2563eb;
            --secondary: #d97706;
            --success: #16a34a;
            --bg: #f8fafc;
            --card: #ffffff;
            --text: #1e293b;
        }
        body { font-family: sans-serif; background: var(--bg); color: var(--text); margin: 0; padding: 10px; }
        header { text-align: center; margin-bottom: 20px; }
        .tabs { display: flex; gap: 10px; margin-bottom: 20px; justify-content: center; }
        button { padding: 10px 15px; border: none; border-radius: 8px; background: #e2e8f0; cursor: pointer; font-weight: bold; }
        button.active { background: var(--primary); color: white; }
        .tab-content { display: none; }
        .tab-content.active { display: block; }
        .card { background: var(--card); padding: 15px; border-radius: 12px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); margin-bottom: 15px; }
        label { display: block; margin-top: 10px; font-size: 0.9em; }
        input, select, textarea { width: 100%; padding: 8px; margin-top: 5px; border: 1px solid #cbd5e1; border-radius: 6px; box-sizing: border-box; }
        .price-box { font-size: 1.2em; font-weight: bold; color: var(--primary); margin-top: 15px; text-align: center; }
        .btn-full { width: 100%; background: var(--success); color: white; border: none; padding: 12px; border-radius: 8px; font-size: 1em; cursor: pointer; margin-top: 15px; }
        .free-badge { color: var(--success); font-weight: bold; }
        .commission-badge { color: var(--secondary); font-weight: bold; }
    </style>
</head>
<body>

<header>
    <h2>UstaBul & MaliyetHesap</h2>
</header>

<div class="tabs">
    <button class="active" onclick="switchTab('customer')">Hizmet Al (Müşteri)</button>
    <button onclick="switchTab('contractor')">Usta Paneli</button>
    <button onclick="switchTab('calc')">Teklif Hesapla</button>
</div>

<!-- Müşteri Ekranı -->
<div id="customer" class="tab-content active">
    <h3>Fiyat Hesapla ve Talep Oluştur</h3>
    <div class="card">
        <label>İş Kategorisi:</label>
        <select id="catSelect" onchange="calculateCost()">
            <option value="alcisiva">Alçı Sıva</option>
            <option value="satenboya">Saten Alçı + Boya</option>
            <option value="sadeceboya">Sadece İç Cephe Boya</option>
        </select>

        <label>Alan (m²):</label>
        <input type="number" id="areaInput" value="100" oninput="calculateCost()">

        <div class="price-box">Tahmini Tutar: <span id="estimatedPrice">0</span> ₺</div>

        <label>Adınız Soyadınız:</label>
        <input type="text" id="custName" placeholder="Ahmet Yılmaz">
        <label>Telefon Numaranız:</label>
        <input type="tel" id="custPhone" placeholder="05xx xxx xx xx">
        <label>Konum (İlçe/Mahalle):</label>
        <input type="text" id="custLocation" placeholder="Balıkesir / Merkez">

        <button class="btn-full" onclick="submitRequest()">Ücretsiz Talep Oluştur</button>
    </div>
</div>

<!-- Usta Ekranı -->
<div id="contractor" class="tab-content">
    <h3>Açık Müşteri Talepleri</h3>
    <div id="jobsList"></div>
</div>

<!-- Usta Maliyet Hesapla Ekranı -->
<div id="calc" class="tab-content">
    <h3>Usta Sahada Teklif Hesaplayıcı</h3>
    <div class="card">
        <label>Malzeme Gideri (TL):</label>
        <input type="number" id="matCost" value="0" oninput="calcContractor()">
        <label>İşçilik Gideri (TL):</label>
        <input type="number" id="labCost" value="0" oninput="calcContractor()">
        <label>Ek Masraflar (Nakliye vb.):</label>
        <input type="number" id="extraCost" value="0" oninput="calcContractor()">
        
        <div class="price-box">Müşteri Toplam Fiyatı: <span id="totalClientPrice">0</span> ₺</div>
        <button class="btn-full" onclick="copyWhatsApp()">WhatsApp Teklif Metni Kopyala</button>
    </div>
</div>

<script>
    let jobs = [
        { id: 1, name: "Mehmet Bey", service: "Alçı Sıva", price: 12000, phone: "0532...", location: "Altıeylül", freeUsed: false }
    ];
    let contractorStats = { jobsTaken: 0 };

    function switchTab(tabId) {
        document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
        document.querySelectorAll('.tabs button').forEach(el => el.classList.remove('active'));
        document.getElementById(tabId).classList.add('active');
        event.currentTarget.classList.add('active');
        if(tabId === 'contractor') renderJobs();
    }

    function calculateCost() {
        const cat = document.getElementById('catSelect').value;
        const area = document.getElementById('areaInput').value;
        let rate = 100;
        if(cat === 'satenboya') rate = 150;
        if(cat === 'sadeceboya') rate = 80;
        document.getElementById('estimatedPrice').innerText = area * rate;
    }

    function submitRequest() {
        const name = document.getElementById('custName').value;
        const phone = document.getElementById('custPhone').value;
        const loc = document.getElementById('custLocation').value;
        const service = document.getElementById('catSelect').options[document.getElementById('catSelect').selectedIndex].text;
        const price = document.getElementById('estimatedPrice').innerText;

        if(!name || !phone) { alert("Lütfen ad ve telefon giriniz."); return; }

        jobs.push({ id: Date.now(), name, service, price: parseInt(price), phone, location: loc, freeUsed: false });
        alert("Talebiniz başarıyla oluşturuldu!");
        renderJobs();
    }

    function renderJobs() {
        const container = document.getElementById('jobsList');
        container.innerHTML = '';
        if(jobs.length === 0) container.innerHTML = '<p>Henüz açık talep yok.</p>';
        
        jobs.forEach(job => {
            const isFirst = contractorStats.jobsTaken === 0 && !job.freeUsed;
            const costText = isFirst ? '<span class="free-badge">ÜCRETSİZ (1. İş Hakkı)</span>' : '<span class="commission-badge">100 ₺ Komisyon</span>';
            
            const card = document.createElement('div');
            card.className = 'card';
            card.innerHTML = `
                <h4>${job.service} - ${job.price} ₺</h4>
                <p>Müşteri: ${job.name} (${job.location})</p>
                <p>Maliyet Durumu: ${costText}</p>
                <button onclick="acceptJob(${job.id})">İşi Al ve İletişime Geç</button>
            `;
            container.appendChild(card);
        });
    }

    function acceptJob(jobId) {
        const job = jobs.find(j => j.id === jobId);
        const isFirst = contractorStats.jobsTaken === 0 && !job.freeUsed;
        
        if(isFirst) {
            contractorStats.jobsTaken++;
            job.freeUsed = true;
            alert("Tebrikler! İlk eşleşmeniz ücretsiz. Müşteri Telefonu: " + job.phone);
        } else {
            const confirmPay = confirm("Bu eşleşme için 100 ₺ komisyon tahsil edilecektir. Onaylıyor musunuz?");
            if(confirmPay) {
                contractorStats.jobsTaken++;
                alert("Ödeme onaylandı! Müşteri Telefonu: " + job.phone);
            }
        }
        renderJobs();
    }

    function calcContractor() {
        const mat = parseFloat(document.getElementById('matCost').value) || 0;
        const lab = parseFloat(document.getElementById('labCost').value) || 0;
        const extra = parseFloat(document.getElementById('extraCost').value) || 0;
        document.getElementById('totalClientPrice').innerText = mat + lab + extra;
    }

    function copyWhatsApp() {
        const total = document.getElementById('totalClientPrice').innerText;
        const text = `Merhaba, talep ettiğiniz iş için toplam fiyatımız: ${total} ₺. Detayları görüşmek üzere arayabilirsiniz.`;
        navigator.clipboard.writeText(text);
        alert("WhatsApp teklif metni kopyalandı!");
    }

    calculateCost();
</script>
</body>
</html>
