<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aplikasi Absensi Siswa - Face Recognition</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>📸 Sistem Absensi Siswa</h1>
            <p>Menggunakan Facial Recognition</p>
        </header>

        <div class="main-content">
            <!-- Section: Registrasi Wajah -->
            <section class="section" id="registerSection">
                <h2>1. Registrasi Data Siswa</h2>
                <div class="form-group">
                    <label for="studentName">Nama Siswa:</label>
                    <input type="text" id="studentName" placeholder="Masukkan nama siswa">
                </div>
                <div class="form-group">
                    <label for="studentId">NIS:</label>
                    <input type="text" id="studentId" placeholder="Masukkan NIS">
                </div>
                <div class="form-group">
                    <label for="studentClass">Kelas:</label>
                    <input type="text" id="studentClass" placeholder="Contoh: XII IPA 1">
                </div>
                <button id="startRegisterBtn" class="btn btn-primary">Mulai Registrasi Wajah</button>
                <div id="registrationStatus" class="status-message"></div>
            </section>

            <!-- Section: Kamera untuk Registrasi -->
            <section class="section" id="cameraRegisterSection" style="display: none;">
                <h2>Ambil Foto Wajah</h2>
                <div class="camera-container">
                    <video id="registerVideo" autoplay playsinline></video>
                    <canvas id="registerCanvas" style="display: none;"></canvas>
                </div>
                <div class="button-group">
                    <button id="captureBtn" class="btn btn-success">📷 Ambil Foto</button>
                    <button id="cancelRegisterBtn" class="btn btn-danger">Batal</button>
                </div>
                <div id="captureResult"></div>
            </section>

            <!-- Section: Absensi -->
            <section class="section" id="attendanceSection">
                <h2>2. Absensi Masuk</h2>
                <button id="startAttendanceBtn" class="btn btn-primary">Mulai Absensi</button>
            </section>

            <!-- Section: Kamera untuk Absensi -->
            <section class="section" id="cameraAttendanceSection" style="display: none;">
                <h2>Lakukan Pengenalan Wajah</h2>
                <div class="camera-container">
                    <video id="attendanceVideo" autoplay playsinline></video>
                    <canvas id="attendanceCanvas" style="display: none;"></canvas>
                </div>
                <div class="button-group">
                    <button id="detectBtn" class="btn btn-success">🔍 Deteksi Wajah</button>
                    <button id="cancelAttendanceBtn" class="btn btn-danger">Batal</button>
                </div>
                <div id="detectionResult"></div>
            </section>

            <!-- Section: Daftar Siswa Terdaftar -->
            <section class="section" id="studentListSection">
                <h2>3. Data Siswa Terdaftar</h2>
                <button id="refreshListBtn" class="btn btn-secondary">🔄 Muat Ulang</button>
                <div id="studentList" class="student-list"></div>
            </section>

            <!-- Section: Laporan Absensi -->
            <section class="section" id="attendanceReportSection">
                <h2>4. Laporan Absensi</h2>
                <button id="exportBtn" class="btn btn-secondary">📥 Export ke CSV</button>
                <button id="clearDataBtn" class="btn btn-danger">🗑️ Hapus Semua Data</button>
                <div id="attendanceReport" class="report-table"></div>
            </section>
        </div>
    </div>

    <!-- Script untuk Face Detection -->
    <script src="https://cdn.jsdelivr.net/npm/tracking@1.1.3/build/tracking-min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/tracking@1.1.3/build/data/face-min.js"></script>
    <script src="app.js"></script>
</body>
</html>
