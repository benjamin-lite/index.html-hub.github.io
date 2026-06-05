<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portofolio Benjamin Raphael</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI', sans-serif;
}

body{
    background:#f5f7fa;
    color:#333;
}

header{
    background:linear-gradient(135deg,#ff6b35,#ff8c42);
    color:white;
    text-align:center;
    padding:80px 20px;
}

header h1{
    font-size:3rem;
    margin-bottom:10px;
}

header p{
    font-size:1.2rem;
}

.container{
    max-width:1000px;
    margin:auto;
    padding:40px 20px;
}

.card{
    background:white;
    padding:25px;
    border-radius:15px;
    margin-bottom:25px;
    box-shadow:0 5px 15px rgba(0,0,0,0.1);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.section-title{
    color:#ff6b35;
    margin-bottom:15px;
    border-bottom:3px solid #ff6b35;
    display:inline-block;
    padding-bottom:5px;
}

.info-list{
    list-style:none;
}

.info-list li{
    margin:10px 0;
    font-size:1.05rem;
}

.badge{
    display:inline-block;
    background:#ff6b35;
    color:white;
    padding:5px 12px;
    border-radius:20px;
    margin-top:10px;
}

footer{
    background:#1f2937;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:30px;
}
</style>
</head>
<body>

<header>
    <h1>Benjamin Raphael</h1>
    <p>Mahasiswa STEI-K ITB | Pecinta Basket</p>
</header>

<div class="container">

    <div class="card">
        <h2 class="section-title">Tentang Saya</h2>
        <p>
            Saya adalah Benjamin Raphael, seorang mahasiswa STEI-K ITB yang
            memiliki minat pada teknologi, organisasi, dan olahraga basket.
            Saya senang bekerja dalam tim, belajar hal baru, serta mengembangkan
            kemampuan kepemimpinan dan komunikasi.
        </p>
    </div>

    <div class="card">
        <h2 class="section-title">Data Diri</h2>
        <ul class="info-list">
            <li><strong>Nama:</strong> Benjamin Raphael</li>
            <li><strong>Umur:</strong> Tidak disebutkan</li>
            <li><strong>Hobi:</strong> Basket 🏀</li>
        </ul>
    </div>

    <div class="card">
        <h2 class="section-title">Pendidikan</h2>
        <ul class="info-list">
            <li>
                <strong>STEI-K ITB</strong><br>
                Sekolah Teknik Elektro dan Informatika
            </li>
        </ul>
    </div>

    <div class="card">
        <h2 class="section-title">Pengalaman Organisasi</h2>
        <ul class="info-list">
            <li>
                <strong>OSIS</strong><br>
                Aktif dalam kegiatan organisasi sekolah serta berpartisipasi
                dalam perencanaan dan pelaksanaan berbagai acara.
            </li>
        </ul>
    </div>

    <div class="card">
        <h2 class="section-title">Pengalaman Magang</h2>
        <ul class="info-list">
            <li>
                <strong>RANS Entertainment</strong><br>
                Mendapatkan pengalaman bekerja dalam lingkungan industri kreatif,
                berkolaborasi dengan tim dan mendukung berbagai kegiatan operasional.
            </li>
        </ul>
    </div>

    <div class="card">
        <h2 class="section-title">Minat & Keahlian</h2>
        <span class="badge">Basket</span>
        <span class="badge">Kerja Tim</span>
        <span class="badge">Komunikasi</span>
        <span class="badge">Teknologi</span>
        <span class="badge">Kepemimpinan</span>
    </div>

</div>

<footer>
    <p>&copy; 2026 Benjamin Raphael | Portfolio Website</p>
</footer>

</body>
</html>
