<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Fungsi Algoritma Genetika (GA)?", "id": "Optimasi Dan Pencarian Solusi Terbaik." },
  { "en": "Apa Hasil Dari Algoritma K-Means?", "id": "Pengelompokan Data Menjadi K Cluster." },
  { "en": "Apa Fungsi Algoritma Dijkstra?", "id": "Mencari Jarak Terpendek Antar Node." },
  { "en": "Apa Hasil Dari Algoritma Fast Fourier Transform (FFT)?", "id": "Transformasi Sinyal Waktu Ke Frekuensi." },
  { "en": "Apa Fungsi Algoritma Support Vector Machine (SVM)?", "id": "Klasifikasi Dan Regresi Data." },
  { "en": "Apa Hasil Dari Algoritma Particle Swarm Optimization (PSO)?", "id": "Solusi Optimal Dari Pencarian Berkelompok." },
  { "en": "Apa Fungsi Algoritma Fuzzy Logic?", "id": "Pengambilan Keputusan Dengan Logika Samar." },
  { "en": "Apa Hasil Dari Algoritma Kalman Filter?", "id": "Estimasi Keadaan Sistem Dinamis." },
  { "en": "Apa Fungsi Algoritma Backpropagation?", "id": "Melatih Jaringan Saraf Tiruan." },
  { "en": "Apa Hasil Dari Algoritma Principal Component Analysis (PCA)?", "id": "Reduksi Dimensi Data." },
  { "en": "Apa Fungsi Algoritma Ant Colony Optimization (ACO)?", "id": "Optimasi Berdasarkan Perilaku Koloni Semut." },
  { "en": "Apa Hasil Dari Algoritma Decision Tree?", "id": "Model Prediksi Berbentuk Pohon Keputusan." },
  { "en": "Apa Fungsi Algoritma Naive Bayes?", "id": "Klasifikasi Berdasarkan Teorema Bayes." },
  { "en": "Apa Hasil Dari Algoritma Apriori?", "id": "Menemukan Aturan Asosiasi Antar Item." },
  { "en": "Apa Fungsi Algoritma Kruskal?", "id": "Mencari Minimum Spanning Tree Graf." },
  { "en": "Apa Hasil Dari Algoritma Prim?", "id": "Mencari Minimum Spanning Tree Graf." },
  { "en": "Apa Fungsi Algoritma Breadth-First Search (BFS)?", "id": "Pencarian Graf Berbasis Lebar." },
  { "en": "Apa Hasil Dari Algoritma Depth-First Search (DFS)?", "id": "Pencarian Graf Berbasis Kedalaman." },
  { "en": "Apa Fungsi Algoritma Simulated Annealing?", "id": "Optimasi Probabilistik Untuk Masalah Global." },
  { "en": "Apa Hasil Dari Algoritma Bellman-Ford?", "id": "Jarak Terpendek Dengan Bobot Negatif." },
  { "en": "Apa Fungsi Algoritma Floyd-Warshall?", "id": "Jarak Terpendek Semua Pasangan Node." },
  { "en": "Apa Hasil Dari Algoritma Convolutional Neural Network (CNN)?", "id": "Klasifikasi Dan Pengenalan Objek Gambar." },
  { "en": "Apa Fungsi Algoritma Recurrent Neural Network (RNN)?", "id": "Memproses Data Berurutan Atau Runtun." },
  { "en": "Apa Hasil Dari Algoritma Long Short-Term Memory (LSTM)?", "id": "Memproses Data Urutan Jangka Panjang." },
  { "en": "Apa Fungsi Algoritma Gated Recurrent Unit (GRU)?", "id": "Varian LSTM Dengan Komputasi Lebih Cepat." },
  { "en": "Apa Hasil Dari Algoritma K-Nearest Neighbors (K-NN)?", "id": "Klasifikasi Berdasarkan Tetangga Terdekat." },
  { "en": "Apa Fungsi Algoritma Random Forest?", "id": "Klasifikasi Dan Regresi Dengan Pohon." },
  { "en": "Apa Hasil Dari Algoritma Gradient Boosting?", "id": "Model Prediksi Ensemble Yang Kuat." },
  { "en": "Apa Fungsi Algoritma AdaBoost (Adaptive Boosting)?", "id": "Meningkatkan Performa Klasifier Lemah." },
  { "en": "Apa Hasil Dari Algoritma XGBoost (Extreme Gradient Boosting)?", "id": "Implementasi Gradient Boosting Yang Dioptimalkan." },
  { "en": "Apa Fungsi Algoritma LightGBM (Light Gradient Boosting Machine)?", "id": "Kerangka Kerja Gradient Boosting Cepat." },
  { "en": "Apa Hasil Dari Algoritma CatBoost (Categorical Boosting)?", "id": "Gradient Boosting Untuk Data Kategorikal." },
  { "en": "Apa Fungsi Algoritma Linear Regression?", "id": "Memodelkan Hubungan Linear Antar Variabel." },
  { "en": "Apa Hasil Dari Algoritma Logistic Regression?", "id": "Klasifikasi Biner Dengan Fungsi Sigmoid." },
  { "en": "Apa Fungsi Algoritma Levenberg-Marquardt?", "id": "Solusi Non-Linear Metode Kuadrat Terkecil." },
  { "en": "Apa Hasil Dari Algoritma Singular Value Decomposition (SVD)?", "id": "Dekomposisi Matriks Menjadi Tiga Matriks." },
  { "en": "Apa Fungsi Algoritma Independent Component Analysis (ICA)?", "id": "Memisahkan Sinyal Sumber Yang Independen." },
  { "en": "Apa Hasil Dari Algoritma Wavelet Transform?", "id": "Analisis Sinyal Dalam Domain Waktu-Frekuensi." },
  { "en": "Apa Fungsi Algoritma Viterbi?", "id": "Menemukan Urutan Keadaan Tersembunyi Optimal." },
  { "en": "Apa Hasil Dari Algoritma Hidden Markov Model (HMM)?", "id": "Model Statistik Untuk Sistem Markov." },
  { "en": "Apa Fungsi Algoritma Expectation-Maximization (EM)?", "id": "Estimasi Parameter Model Statistik Probabilistik." },
  { "en": "Apa Hasil Dari Algoritma Gibbs Sampling?", "id": "Algoritma Markov Chain Monte Carlo." },
  { "en": "Apa Fungsi Algoritma Metropolis-Hastings?", "id": "Algoritma Markov Chain Monte Carlo." },
  { "en": "Apa Hasil Dari Algoritma Canny Edge Detection?", "id": "Mendeteksi Tepi Pada Citra Digital." },
  { "en": "Apa Fungsi Algoritma Hough Transform?", "id": "Mendeteksi Bentuk Geometris Dalam Citra." },
  { "en": "Apa Hasil Dari Algoritma Scale-Invariant Feature Transform (SIFT)?", "id": "Mendeteksi Fitur Lokal Dalam Citra." },
  { "en": "Apa Fungsi Algoritma Speeded Up Robust Features (SURF)?", "id": "Detektor Dan Deskriptor Fitur Lokal." },
  { "en": "Apa Hasil Dari Algoritma Binary Robust Independent Elementary Features (BRIEF)?", "id": "Deskriptor Biner Cepat Untuk Visi Komputer." },
  { "en": "Apa Fungsi Algoritma Oriented FAST and Rotated BRIEF (ORB)?", "id": "Alternatif Cepat Untuk SIFT Dan SURF." },
  { "en": "Apa Hasil Dari Algoritma Viola-Jones?", "id": "Deteksi Objek Real-Time Dalam Citra." },
  { "en": "Apa Fungsi Algoritma Lucas-Kanade?", "id": "Estimasi Aliran Optik Dalam Video." },
  { "en": "Apa Hasil Dari Algoritma Mean Shift?", "id": "Algoritma Pelacakan Dan Segmentasi Visual." },
  { "en": "Apa Fungsi Algoritma Active Contour Model (Snakes)?", "id": "Segmentasi Objek Dalam Citra." },
  { "en": "Apa Hasil Dari Algoritma Watershed?", "id": "Segmentasi Citra Berbasis Topografi." },
  { "en": "Apa Fungsi Algoritma Region Growing?", "id": "Segmentasi Citra Berdasarkan Kemiripan Piksel." },
  { "en": "Apa Hasil Dari Algoritma Otsu's Method?", "id": "Thresholding Citra Biner Otomatis." },
  { "en": "Apa Fungsi Algoritma Histogram Equalization?", "id": "Meningkatkan Kontras Citra Digital." },
  { "en": "Apa Hasil Dari Algoritma Fourier Slice Theorem?", "id": "Rekonstruksi Citra Dari Proyeksi." },
  { "en": "Apa Fungsi Algoritma Maximum Likelihood Estimation (MLE)?", "id": "Estimasi Parameter Model Statistik." },
  { "en": "Apa Hasil Dari Algoritma Maximum A Posteriori (MAP) Estimation?", "id": "Estimasi Parameter Dengan Informasi Prior." },
  { "en": "Apa Fungsi Algoritma Bayesian Inference?", "id": "Metode Inferensi Statistik Berbasis Teorema Bayes." },
  { "en": "Apa Hasil Dari Algoritma Monte Carlo Simulation?", "id": "Simulasi Berbasis Pengambilan Sampel Acak." },
  { "en": "Apa Fungsi Algoritma Finite Element Method (FEM)?", "id": "Solusi Numerik Persamaan Diferensial Parsial." },
  { "en": "Apa Hasil Dari Algoritma Finite Difference Method (FDM)?", "id": "Metode Numerik Untuk Aproksimasi Turunan." },
  { "en": "Apa Fungsi Algoritma Finite Volume Method (FVM)?", "id": "Metode Numerik Untuk Hukum Konservasi." },
  { "en": "Apa Hasil Dari Algoritma Method Of Moments (MoM)?", "id": "Solusi Numerik Persamaan Integral Elektromagnetik." },
  { "en": "Apa Fungsi Algoritma Finite-Difference Time-Domain (FDTD)?", "id": "Metode Komputasi Elektromagnetik Domain Waktu." },
  { "en": "Apa Hasil Dari Algoritma Beamforming?", "id": "Pemrosesan Sinyal Untuk Transmisi Terarah." },
  { "en": "Apa Fungsi Algoritma Space-Time Adaptive Processing (STAP)?", "id": "Filtrasi Sinyal Radar Adaptif." },
  { "en": "Apa Hasil Dari Algoritma Matched Filter?", "id": "Mendeteksi Sinyal Dikenal Dalam Derau." },
  { "en": "Apa Fungsi Algoritma Constant False Alarm Rate (CFAR)?", "id": "Deteksi Target Radar Dengan Ambang Adaptif." },
  { "en": "Apa Hasil Dari Algoritma Pulse-Doppler Processing?", "id": "Pengukuran Jarak Dan Kecepatan Target." },
  { "en": "Apa Fungsi Algoritma Moving Target Indication (MTI)?", "id": "Membedakan Target Bergerak Dari Clutter." },
  { "en": "Apa Hasil Dari Algoritma Synthetic Aperture Radar (SAR)?", "id": "Pencitraan Resolusi Tinggi Dari Sensor Bergerak." },
  { "en": "Apa Fungsi Algoritma Inverse Synthetic Aperture Radar (ISAR)?", "id": "Pencitraan Target Bergerak Resolusi Tinggi." },
  { "en": "Apa Hasil Dari Algoritma Multiple-Input Multiple-Output (MIMO)?", "id": "Meningkatkan Kapasitas Komunikasi Nirkabel." },
  { "en": "Apa Fungsi Algoritma Orthogonal Frequency-Division Multiplexing (OFDM)?", "id": "Skema Modulasi Digital Multi-Carrier." },
  { "en": "Apa Hasil Dari Algoritma Turbo Codes?", "id": "Kode Koreksi Kesalahan Performa Tinggi." },
  { "en": "Apa Fungsi Algoritma Low-Density Parity-Check (LDPC) Codes?", "id": "Kode Koreksi Kesalahan Linear Blok." },
  { "en": "Apa Hasil Dari Algoritma Viterbi Decoder?", "id": "Dekode Kode Konvolusi Secara Optimal." },
  { "en": "Apa Fungsi Algoritma BCJR (Bahl-Cocke-Jelinek-Raviv) Algorithm?", "id": "Dekode Kode Konvolusi Dan Turbo." },
  { "en": "Apa Hasil Dari Algoritma Tomlinson-Harashima Precoding?", "id": "Teknik Precoding Untuk Kanal ISI." },
  { "en": "Apa Fungsi Algoritma Zero-Forcing Equalizer?", "id": "Menghilangkan Interferensi Antar Simbol (ISI)." },
  { "en": "Apa Hasil Dari Algoritma Minimum Mean Square Error (MMSE) Equalizer?", "id": "Mengurangi Efek ISI Dan Derau." },
  { "en": "Apa Fungsi Algoritma Decision Feedback Equalizer (DFE)?", "id": "Equalizer Non-Linear Untuk Menghilangkan ISI." },
  { "en": "Apa Hasil Dari Algoritma Rake Receiver?", "id": "Memanfaatkan Lintasan Sinyal Multipath." },
  { "en": "Apa Fungsi Algoritma Adaptive Filtering?", "id": "Filter Digital Yang Menyesuaikan Koefisiennya." },
  { "en": "Apa Hasil Dari Algoritma Least Mean Squares (LMS) Algorithm?", "id": "Algoritma Filter Adaptif Sederhana." },
  { "en": "Apa Fungsi Algoritma Recursive Least Squares (RLS) Algorithm?", "id": "Algoritma Filter Adaptif Konvergensi Cepat." },
  { "en": "Apa Hasil Dari Algoritma Maximum Power Point Tracking (MPPT)?", "id": "Mengekstrak Daya Maksimum Dari Panel Surya." },
  { "en": "Apa Fungsi Algoritma Perturb And Observe (P&O)?", "id": "Algoritma MPPT Sederhana Dan Populer." },
  { "en": "Apa Hasil Dari Algoritma Incremental Conductance?", "id": "Algoritma MPPT Dengan Pelacakan Akurat." },
  { "en": "Apa Fungsi Algoritma Proportional-Integral-Derivative (PID) Controller?", "id": "Kontrol Umpan Balik Loop Tertutup." },
  { "en": "Apa Hasil Dari Algoritma Fuzzy PID Controller?", "id": "Kontroler PID Dengan Logika Fuzzy." },
  { "en": "Apa Fungsi Algoritma Sliding Mode Control (SMC)?", "id": "Teknik Kontrol Non-Linear Yang Kuat." },
  { "en": "Apa Hasil Dari Algoritma Model Predictive Control (MPC)?", "id": "Kontrol Lanjut Berbasis Model Proses." },
  { "en": "Apa Fungsi Algoritma State Estimation?", "id": "Mengestimasi Keadaan Internal Suatu Sistem." },
  { "en": "Apa Hasil Dari Algoritma Luenberger Observer?", "id": "Estimator Keadaan Untuk Sistem Linear." },
  { "en": "Apa Fungsi Algoritma Extended Kalman Filter (EKF)?", "id": "Estimasi Keadaan Untuk Sistem Non-Linear." },
  { "en": "Apa Hasil Dari Algoritma Unscented Kalman Filter (UKF)?", "id": "Estimasi Keadaan Non-Linear Yang Lebih Akurat." },
  { "en": "Apa Fungsi Algoritma Particle Filter?", "id": "Estimasi Keadaan Berbasis Monte Carlo." },
  { "en": "Apa Hasil Dari Algoritma Simultaneous Localization And Mapping (SLAM)?", "id": "Peta Lingkungan Dan Lokalisasi Robot." },
  { "en": "Apa Fungsi Algoritma A* (A-Star)?", "id": "Pencarian Jalur Terpendek Graf Cerdas." },
  { "en": "Apa Hasil Dari Algoritma Rapidly-Exploring Random Tree (RRT)?", "id": "Perencanaan Jalur Ruang Konfigurasi Tinggi." },
  { "en": "Apa Fungsi Algoritma Dynamic Window Approach (DWA)?", "id": "Navigasi Robot Reaktif Menghindari Rintangan." },
  { "en": "Apa Hasil Dari Algoritma Bug Algorithms?", "id": "Algoritma Navigasi Robot Sederhana." },
  { "en": "Apa Fungsi Algoritma Boids?", "id": "Simulasi Perilaku Kawanan Burung Atau Ikan." },
  { "en": "Apa Hasil Dari Algoritma Flocking?", "id": "Perilaku Kolektif Terkoordinasi Agen Otonom." },
  { "en": "Apa Fungsi Algoritma Linear Quadratic Regulator (LQR)?", "id": "Kontrol Optimal Untuk Sistem Linear." },
  { "en": "Apa Hasil Dari Algoritma H-Infinity Control?", "id": "Sintesis Kontroler Kuat Untuk Ketidakpastian." },
  { "en": "Apa Fungsi Algoritma Lyapunov Stability?", "id": "Analisis Stabilitas Sistem Dinamis Non-Linear." },
  { "en": "Apa Hasil Dari Algoritma Backstepping?", "id": "Desain Kontroler Non-Linear Rekursif." },
  { "en": "Apa Fungsi Algoritma Feedback Linearization?", "id": "Mengubah Sistem Non-Linear Menjadi Linear." },
  { "en": "Apa Hasil Dari Algoritma Adaptive Control?", "id": "Kontroler Yang Menyesuaikan Dengan Perubahan Sistem." },
  { "en": "Apa Fungsi Algoritma Robust Control?", "id": "Desain Kontroler Tahan Terhadap Ketidakpastian." },
  { "en": "Apa Hasil Dari Algoritma System Identification?", "id": "Membangun Model Matematika Dari Data." },
  { "en": "Apa Fungsi Algoritma Autoregressive–Moving-Average (ARMA) Model?", "id": "Model Runtun Waktu Stasioner." },
  { "en": "Apa Hasil Dari Algoritma Autoregressive Integrated Moving Average (ARIMA) Model?", "id": "Model Runtun Waktu Non-Stasioner." },
  { "en": "Apa Fungsi Algoritma Box-Jenkins Method?", "id": "Metodologi Identifikasi Model ARIMA." },
  { "en": "Apa Hasil Dari Algoritma Spectral Analysis?", "id": "Analisis Sinyal Dalam Domain Frekuensi." },
  { "en": "Apa Fungsi Algoritma Periodogram?", "id": "Estimator Kerapatan Spektral Daya Sinyal." },
  { "en": "Apa Hasil Dari Algoritma Welch's Method?", "id": "Memperbaiki Estimasi Periodogram." },
  { "en": "Apa Fungsi Algoritma Autocorrelation?", "id": "Korelasi Sinyal Dengan Versi Tertundanya." },
  { "en": "Apa Hasil Dari Algoritma Cross-Correlation?", "id": "Ukuran Kemiripan Dua Sinyal." },
  { "en": "Apa Fungsi Algoritma Phase-Locked Loop (PLL)?", "id": "Sinkronisasi Fasa Sinyal Referensi." },
  { "en": "Apa Hasil Dari Algoritma Frequency-Locked Loop (FLL)?", "id": "Sinkronisasi Frekuensi Sinyal Masukan." },
  { "en": "Apa Fungsi Algoritma Delay-Locked Loop (DLL)?", "id": "Sinkronisasi Waktu Tunda Sinyal." },
  { "en": "Apa Hasil Dari Algoritma Costas Loop?", "id": "Demodulasi Sinyal Pembawa Termodulasi." },
  { "en": "Apa Fungsi Algoritma Early-Late Gate Synchronizer?", "id": "Sinkronisasi Simbol Dalam Komunikasi Digital." },
  { "en": "Apa Hasil Dari Algoritma Gardner Timing Recovery?", "id": "Estimasi Kesalahan Waktu Tanpa Data." },
  { "en": "Apa Fungsi Algoritma Mueller-Muller Timing Recovery?", "id": "Algoritma Sinkronisasi Waktu Umpan Balik." },
  { "en": "Apa Hasil Dari Algoritma Godard Algorithm (Constant Modulus Algorithm)?", "id": "Equalisasi Buta Untuk Sinyal Modulasi." },
  { "en": "Apa Fungsi Algoritma MUSIC (Multiple Signal Classification)?", "id": "Estimasi Arah Kedatangan Sinyal." },
  { "en": "Apa Hasil Dari Algoritma ESPRIT (Estimation Of Signal Parameters Via Rotational Invariance Techniques)?", "id": "Estimasi Arah Kedatangan Resolusi Tinggi." },
  { "en": "Apa Fungsi Algoritma Independent Vector Analysis (IVA)?", "id": "Pemisahan Sumber Buta Multi-Channel." },
  { "en": "Apa Hasil Dari Algoritma Principal Component Analysis (PCA) Whitening?", "id": "Transformasi Data Menjadi Tidak Berkorelasi." },
  { "en": "Apa Fungsi Algoritma Zero-Component Analysis (ZCA) Whitening?", "id": "Transformasi Whitening Yang Paling Mirip Asli." },
  { "en": "Apa Hasil Dari Algoritma Factor Analysis?", "id": "Model Statistik Untuk Menjelaskan Varians." },
  { "en": "Apa Fungsi Algoritma Linear Discriminant Analysis (LDA)?", "id": "Reduksi Dimensi Untuk Klasifikasi." },
  { "en": "Apa Hasil Dari Algoritma Quadratic Discriminant Analysis (QDA)?", "id": "Analisis Diskriminan Dengan Batas Kuadratik." },
  { "en": "Apa Fungsi Algoritma Gaussian Mixture Model (GMM)?", "id": "Model Probabilistik Untuk Representasi Data." },
  { "en": "Apa Hasil Dari Algoritma DBSCAN (Density-Based Spatial Clustering Of Applications With Noise)?", "id": "Algoritma Clustering Berbasis Kepadatan." },
  { "en": "Apa Fungsi Algoritma OPTICS (Ordering Points To Identify The Clustering Structure)?", "id": "Generalisasi Algoritma DBSCAN." },
  { "en": "Apa Hasil Dari Algoritma BIRCH (Balanced Iterative Reducing And Clustering Using Hierarchies)?", "id": "Algoritma Clustering Untuk Data Besar." },
  { "en": "Apa Fungsi Algoritma Agglomerative Clustering?", "id": "Metode Clustering Hierarkis Bottom-Up." },
  { "en": "Apa Hasil Dari Algoritma Divisive Clustering?", "id": "Metode Clustering Hierarkis Top-Down." },
  { "en": "Apa Fungsi Algoritma Expectation-Maximization For GMM?", "id": "Melatih Parameter Model GMM." },
  { "en": "Apa Hasil Dari Algoritma Variational Bayes For GMM?", "id": "Inferensi Bayesian Untuk GMM." },
  { "en": "Apa Fungsi Algoritma Markov Chain Monte Carlo (MCMC)?", "id": "Pengambilan Sampel Dari Distribusi Probabilitas." },
  { "en": "Apa Hasil Dari Algoritma Dynamic Programming?", "id": "Memecahkan Masalah Kompleks Menjadi Sub-Masalah." },
  { "en": "Apa Fungsi Algoritma Greedy Algorithm?", "id": "Membuat Pilihan Optimal Lokal." },
  { "en": "Apa Hasil Dari Algoritma Divide And Conquer?", "id": "Memecah Masalah Menjadi Sub-Masalah Independen." },
  { "en": "Apa Fungsi Algoritma Branch And Bound?", "id": "Algoritma Pencarian Untuk Optimasi Diskrit." },
  { "en": "Apa Hasil Dari Algoritma Tabu Search?", "id": "Metode Pencarian Heuristik Lokal." },
  { "en": "Apa Fungsi Algoritma Hill Climbing?", "id": "Teknik Optimasi Matematika Iteratif." },
  { "en": "Apa Hasil Dari Algoritma Beam Search?", "id": "Algoritma Pencarian Yang Mengeksplorasi Graf." },
  { "en": "Apa Fungsi Algoritma Newton-Raphson Method?", "id": "Menemukan Akar Fungsi Bernilai Riil." },
  { "en": "Apa Hasil Dari Algoritma Gradient Descent?", "id": "Algoritma Optimasi Iteratif Orde Pertama." },
  { "en": "Apa Fungsi Algoritma Stochastic Gradient Descent (SGD)?", "id": "Varian Gradient Descent Untuk Data Besar." },
  { "en": "Apa Hasil Dari Algoritma Mini-Batch Gradient Descent?", "id": "Kompromi Antara SGD Dan Batch GD." },
  { "en": "Apa Fungsi Algoritma Adam (Adaptive Moment Estimation)?", "id": "Algoritma Optimasi Untuk Pembelajaran Mesin." },
  { "en": "Apa Hasil Dari Algoritma RMSprop (Root Mean Square Propagation)?", "id": "Metode Optimasi Gradient Descent Adaptif." },
  { "en": "Apa Fungsi Algoritma Adagrad (Adaptive Gradient Algorithm)?", "id": "Algoritma Laju Pembelajaran Adaptif." },
  { "en": "Apa Hasil Dari Algoritma Adadelta?", "id": "Ekstensi Adagrad Yang Mengurangi Laju Pembelajaran." },
  { "en": "Apa Fungsi Algoritma FISTA (Fast Iterative Shrinkage-Thresholding Algorithm)?", "id": "Algoritma Optimasi Proksimal Cepat." },
  { "en": "Apa Hasil Dari Algoritma Douglas-Rachford Splitting?", "id": "Algoritma Optimasi Untuk Masalah Terpisah." },
  { "en": "Apa Fungsi Algoritma Alternating Direction Method Of Multipliers (ADMM)?", "id": "Algoritma Optimasi Terdistribusi." },
  { "en": "Apa Hasil Dari Algoritma Interior-Point Method?", "id": "Algoritma Optimasi Polinomial-Waktu." },
  { "en": "Apa Fungsi Algoritma Simplex Method?", "id": "Algoritma Pemrograman Linear." },
  { "en": "Apa Hasil Dari Algoritma Karmarkar's Algorithm?", "id": "Algoritma Interior-Point Pertama Yang Efisien." },
  { "en": "Apa Fungsi Algoritma Ellipsoid Method?", "id": "Algoritma Optimasi Konveks." },
  { "en": "Apa Hasil Dari Algoritma Frank-Wolfe Algorithm?", "id": "Algoritma Optimasi Konveks Iteratif." },
  { "en": "Apa Fungsi Algoritma Conjugate Gradient Method?", "id": "Algoritma Iteratif Untuk Sistem Linear." },
  { "en": "Apa Hasil Dari Algoritma Lanczos Algorithm?", "id": "Iterasi Arnoldi Untuk Matriks Hermite." },
  { "en": "Apa Fungsi Algoritma Arnoldi Iteration?", "id": "Algoritma Iteratif Untuk Masalah Eigenvalue." },
  { "en": "Apa Hasil Dari Algoritma QR Algorithm?", "id": "Algoritma Eigenvalue Berbasis Dekomposisi QR." },
  { "en": "Apa Fungsi Algoritma Jacobi Eigenvalue Algorithm?", "id": "Metode Iteratif Untuk Nilai Eigen." },
  { "en": "Apa Hasil Dari Algoritma Power Iteration?", "id": "Algoritma Iteratif Untuk Nilai Eigen Dominan." },
  { "en": "Apa Fungsi Algoritma Inverse Iteration?", "id": "Algoritma Eigenvalue Terdekat Dengan Perkiraan." },
  { "en": "Apa Hasil Dari Algoritma Rayleigh Quotient Iteration?", "id": "Algoritma Eigenvalue Konvergensi Cepat." },
  { "en": "Apa Fungsi Algoritma Cholesky Decomposition?", "id": "Dekomposisi Matriks Hermite Positif-Definit." },
  { "en": "Apa Hasil Dari Algoritma LU Decomposition?", "id": "Faktorisasi Matriks Sebagai Produk Matriks." },
  { "en": "Apa Fungsi Algoritma QR Decomposition?", "id": "Dekomposisi Matriks Menjadi Matriks Ortogonal." },
  { "en": "Apa Hasil Dari Algoritma Gram-Schmidt Process?", "id": "Metode Ortonormalisasi Himpunan Vektor." },
  { "en": "Apa Fungsi Algoritma Householder Transformation?", "id": "Refleksi Linear Vektor Terhadap Bidang." },
  { "en": "Apa Hasil Dari Algoritma Givens Rotation?", "id": "Rotasi Pada Bidang Dua Dimensi." },
  { "en": "Apa Fungsi Algoritma Fast Inverse Square Root?", "id": "Algoritma Cepat Untuk Menghitung Invers." },
  { "en": "Apa Hasil Dari Algoritma Cooley-Tukey FFT Algorithm?", "id": "Algoritma FFT Paling Umum." },
  { "en": "Apa Fungsi Algoritma Rader's FFT Algorithm?", "id": "Algoritma FFT Untuk Ukuran Prima." },
  { "en": "Apa Hasil Dari Algoritma Bluestein's FFT Algorithm (Chirp Z-Transform)?", "id": "Algoritma FFT Untuk Ukuran Sembarang." },
  { "en": "Apa Fungsi Algoritma Goertzel Algorithm?", "id": "Mendeteksi Komponen Frekuensi Tertentu." },
  { "en": "Apa Hasil Dari Algoritma Filter-Bank Summation (FBS) Method?", "id": "Implementasi Efisien Bank Filter DFT." },
  { "en": "Apa Fungsi Algoritma Hilbert Transform?", "id": "Transformasi Linear Untuk Fungsi Riil." },
  { "en": "Apa Hasil Dari Algoritma Savitzky-Golay Filter?", "id": "Filter Penghalusan Data Digital." },
  { "en": "Apa Fungsi Algoritma Moving Average Filter?", "id": "Filter Respons Impuls Finit Sederhana." },
  { "en": "Apa Hasil Dari Algoritma Butterworth Filter?", "id": "Filter Dengan Respon Frekuensi Datar." },
  { "en": "Apa Fungsi Algoritma Chebyshev Filter?", "id": "Filter Dengan Riap Passband Atau Stopband." },
  { "en": "Apa Hasil Dari Algoritma Elliptic (Cauer) Filter?", "id": "Filter Dengan Riap Di Kedua Band." },
  { "en": "Apa Fungsi Algoritma Bessel Filter?", "id": "Respon Fasa Linear Maksimal Datar." },
  { "en": "Apa Hasil Dari Algoritma Linkwitz-Riley Filter?", "id": "Crossover Audio Dengan Fasa Sempurna." },
  { "en": "Apa Fungsi Algoritma Parks-McClellan?", "id": "Desain Filter FIR Linear-Phase Optimal." },
  { "en": "Apa Hasil Dari Algoritma Remez Exchange?", "id": "Inti Dari Algoritma Parks-McClellan." },
  { "en": "Apa Fungsi Algoritma Jendela Untuk Desain FIR?", "id": "Desain Filter FIR Dengan Mengalikan Jendela." },
  { "en": "Apa Hasil Dari Metode Sampling Frekuensi?", "id": "Desain Filter FIR Dari Sampel Frekuensi." },
  { "en": "Apa Fungsi Algoritma Levinson Recursion?", "id": "Solusi Efisien Untuk Matriks Toeplitz." },
  { "en": "Apa Hasil Dari Algoritma Schur?", "id": "Algoritma Cepat Untuk Dekomposisi Matriks." },
  { "en": "Apa Fungsi Algoritma Gerchberg-Saxton?", "id": "Algoritma Iteratif Pengambilan Fasa." },
  { "en": "Apa Hasil Dari Algoritma Fienup?", "id": "Peningkatan Algoritma Pengambilan Fasa." },
  { "en": "Apa Fungsi Algoritma Direct Digital Synthesis (DDS)?", "id": "Menghasilkan Bentuk Gelombang Frekuensi Fleksibel." },
  { "en": "Apa Hasil Dari Algoritma Numerically Controlled Oscillator (NCO)?", "id": "Generator Sinyal Digital Presisi Tinggi." },
  { "en": "Apa Fungsi Algoritma CORDIC (COordinate Rotation DIgital Computer)?", "id": "Algoritma Efisien Untuk Fungsi Trigonometri." },
  { "en": "Apa Hasil Dari Algoritma BKM?", "id": "Algoritma Serupa CORDIC Untuk Logaritma." },
  { "en": "Apa Fungsi Algoritma Karatsuba?", "id": "Algoritma Perkalian Cepat Untuk Bilangan Besar." },
  { "en": "Apa Hasil Dari Algoritma Toom-Cook?", "id": "Generalisasi Algoritma Perkalian Karatsuba." },
  { "en": "Apa Fungsi Algoritma Schönhage–Strassen?", "id": "Algoritma Perkalian Asimtotik Sangat Cepat." },
  { "en": "Apa Hasil Dari Algoritma Montgomery Modular Multiplication?", "id": "Perkalian Modular Efisien Tanpa Pembagian." },
  { "en": "Apa Fungsi Algoritma Barrett Reduction?", "id": "Pengurangan Modular Cepat Untuk Kriptografi." },
  { "en": "Apa Hasil Dari Algoritma Euclidean?", "id": "Menghitung Pembagi Persekutuan Terbesar (GCD)." },
  { "en": "Apa Fungsi Algoritma Extended Euclidean?", "id": "Menghitung Invers Multiplikatif Modular." },
  { "en": "Apa Hasil Dari Algoritma Chinese Remainder Theorem (CRT)?", "id": "Menyelesaikan Sistem Kekongruenan Simultan." },
  { "en": "Apa Fungsi Algoritma Miller-Rabin Primality Test?", "id": "Uji Probabilistik Untuk Bilangan Prima." },
  { "en": "Apa Hasil Dari Algoritma AKS (Agrawal–Kayal–Saxena) Primality Test?", "id": "Uji Primality Deterministik Polinomial-Waktu." },
  { "en": "Apa Fungsi Algoritma Pollard's Rho?", "id": "Algoritma Faktorisasi Bilangan Bulat." },
  { "en": "Apa Hasil Dari Algoritma Quadratic Sieve?", "id": "Algoritma Faktorisasi Bilangan Bulat Cepat." },
  { "en": "Apa Fungsi Algoritma General Number Field Sieve (GNFS)?", "id": "Algoritma Klasik Tercepat Faktorisasi Bilangan." },
  { "en": "Apa Hasil Dari Algoritma Shor?", "id": "Algoritma Kuantum Untuk Faktorisasi Bilangan." },
  { "en": "Apa Fungsi Algoritma Grover?", "id": "Algoritma Kuantum Untuk Pencarian Database." },
  { "en": "Apa Hasil Dari Algoritma Quantum Fourier Transform (QFT)?", "id": "Analog Kuantum Dari Transformasi Fourier." },
  { "en": "Apa Fungsi Algoritma Deutsch-Jozsa?", "id": "Menunjukkan Keunggulan Komputasi Kuantum." },
  { "en": "Apa Hasil Dari Algoritma Simon?", "id": "Contoh Lain Keunggulan Komputasi Kuantum." },
  { "en": "Apa Fungsi Algoritma RSA (Rivest–Shamir–Adleman)?", "id": "Algoritma Kriptografi Kunci Publik Asimetris." },
  { "en": "Apa Hasil Dari Algoritma Diffie-Hellman Key Exchange?", "id": "Pertukaran Kunci Aman Melalui Kanal Publik." },
  { "en": "Apa Fungsi Algoritma ElGamal Encryption?", "id": "Sistem Kriptografi Kunci Publik Berbasis DH." },
  { "en": "Apa Hasil Dari Algoritma Elliptic Curve Cryptography (ECC)?", "id": "Kriptografi Kunci Publik Berbasis Kurva Elips." },
  { "en": "Apa Fungsi Algoritma Advanced Encryption Standard (AES)?", "id": "Standar Enkripsi Simetris Yang Populer." },
  { "en": "Apa Hasil Dari Algoritma Data Encryption Standard (DES)?", "id": "Standar Enkripsi Simetris Yang Terdahulu." },
  { "en": "Apa Fungsi Algoritma Triple DES (3DES)?", "id": "Aplikasi DES Tiga Kali Per Blok." },
  { "en": "Apa Hasil Dari Algoritma Blowfish?", "id": "Cipher Blok Simetris Cepat Dan Bebas." },
  { "en": "Apa Fungsi Algoritma Twofish?", "id": "Cipher Blok Simetris Finalis Kontes AES." },
  { "en": "Apa Hasil Dari Algoritma RC4 (Rivest Cipher 4)?", "id": "Stream Cipher Yang Banyak Digunakan." },
  { "en": "Apa Fungsi Algoritma SHA (Secure Hash Algorithm) Family?", "id": "Fungsi Hash Kriptografis Standar." },
  { "en": "Apa Hasil Dari Algoritma MD5 (Message Digest 5)?", "id": "Fungsi Hash Kriptografis Yang Usang." },
  { "en": "Apa Fungsi Algoritma HMAC (Hash-based Message Authentication Code)?", "id": "Konstruksi Kode Otentikasi Pesan." },
  { "en": "Apa Hasil Dari Algoritma Digital Signature Algorithm (DSA)?", "id": "Standar Tanda Tangan Digital Federal AS." },
  { "en": "Apa Fungsi Algoritma Elliptic Curve Digital Signature Algorithm (ECDSA)?", "id": "Varian DSA Berbasis Kurva Elips." },
  { "en": "Apa Hasil Dari Algoritma Huffman Coding?", "id": "Kompresi Data Lossless Entropi Optimal." },
  { "en": "Apa Fungsi Algoritma Lempel-Ziv-Welch (LZW)?", "id": "Algoritma Kompresi Lossless Universal." },
  { "en": "Apa Hasil Dari Algoritma Lempel-Ziv 77 (LZ77) Dan 78 (LZ78)?", "id": "Algoritma Kompresi Berbasis Kamus." },
  { "en": "Apa Fungsi Algoritma Arithmetic Coding?", "id": "Kompresi Data Entropi Yang Efisien." },
  { "en": "Apa Hasil Dari Algoritma Run-Length Encoding (RLE)?", "id": "Bentuk Kompresi Data Lossless Sederhana." },
  { "en": "Apa Fungsi Algoritma Burrows-Wheeler Transform (BWT)?", "id": "Transformasi Data Reversibel Untuk Kompresi." },
  { "en": "Apa Hasil Dari Algoritma Move-To-Front Transform?", "id": "Pengkodean Data Untuk Kompresi Lanjutan." },
  { "en": "Apa Fungsi Algoritma Delta Encoding?", "id": "Menyimpan Data Sebagai Perbedaan Antar Nilai." },
  { "en": "Apa Hasil Dari Algoritma Reed-Solomon Codes?", "id": "Kode Koreksi Kesalahan Non-Biner." },
  { "en": "Apa Fungsi Algoritma Golay Codes?", "id": "Kode Koreksi Kesalahan Sempurna." },
  { "en": "Apa Hasil Dari Algoritma Hamming Codes?", "id": "Keluarga Kode Koreksi Kesalahan Linear." },
  { "en": "Apa Fungsi Algoritma Cyclic Redundancy Check (CRC)?", "id": "Fungsi Deteksi Kesalahan Untuk Data." },
  { "en": "Apa Hasil Dari Algoritma Checksum?", "id": "Metode Sederhana Untuk Deteksi Kesalahan." },
  { "en": "Apa Fungsi Algoritma Parity Check?", "id": "Bentuk Paling Sederhana Deteksi Kesalahan." },
  { "en": "Apa Hasil Dari Algoritma Fountain Codes (Rateless Codes)?", "id": "Kode Koreksi Kesalahan Untuk Kanal Terhapus." },
  { "en": "Apa Fungsi Algoritma Raptor Codes?", "id": "Kelas Pertama Fountain Codes Linear-Time." },
  { "en": "Apa Hasil Dari Algoritma Space-Time Block Coding (STBC)?", "id": "Teknik Transmisi Untuk Sistem MIMO." },
  { "en": "Apa Fungsi Algoritma Space-Time Trellis Coding (STTC)?", "id": "Menggabungkan Pengkodean Kanal Dengan Sinyal MIMO." },
  { "en": "Apa Hasil Dari Algoritma Alamouti's Code?", "id": "Kode Blok Ruang-Waktu Sederhana." },
  { "en": "Apa Fungsi Algoritma BLAST (Bell Labs Layered Space-Time)?", "id": "Arsitektur Deteksi Sinyal MIMO." },
  { "en": "Apa Hasil Dari Algoritma Sphere Decoding?", "id": "Deteksi Optimal Sinyal MIMO Kompleksitas Rendah." },
  { "en": "Apa Fungsi Algoritma Successive Interference Cancellation (SIC)?", "id": "Teknik Deteksi Multi-User Iteratif." },
  { "en": "Apa Hasil Dari Algoritma Carrier Sense Multiple Access (CSMA)?", "id": "Protokol Kontrol Akses Media Probabilistik." },
  { "en": "Apa Fungsi Algoritma ALOHA Protocol?", "id": "Protokol Akses Acak Jaringan Komputer." },
  { "en": "Apa Hasil Dari Algoritma Slotted ALOHA?", "id": "Peningkatan Kinerja Dari Protokol ALOHA." },
  { "en": "Apa Fungsi Algoritma Token Ring Protocol?", "id": "Protokol Kontrol Akses Berbasis Token." },
  { "en": "Apa Hasil Dari Algoritma Spanning Tree Protocol (STP)?", "id": "Mencegah Bridge Loops Dalam Jaringan Ethernet." },
  { "en": "Apa Fungsi Algoritma Routing Information Protocol (RIP)?", "id": "Protokol Routing Vektor Jarak." },
  { "en": "Apa Hasil Dari Algoritma Open Shortest Path First (OSPF)?", "id": "Protokol Routing Link-State." },
  { "en": "Apa Fungsi Algoritma Border Gateway Protocol (BGP)?", "id": "Protokol Routing Gateway Eksterior Standar." },
  { "en": "Apa Hasil Dari Algoritma Enhanced Interior Gateway Routing Protocol (EIGRP)?", "id": "Protokol Routing Hibrida Cisco." },
  { "en": "Apa Fungsi Algoritma Distance-Vector Routing?", "id": "Protokol Routing Berdasarkan Vektor Jarak." },
  { "en": "Apa Hasil Dari Algoritma Link-State Routing?", "id": "Protokol Routing Berbasis Status Tautan." },
  { "en": "Apa Fungsi Algoritma TCP Congestion Control?", "id": "Mengatur Lalu Lintas Jaringan Internet." },
  { "en": "Apa Hasil Dari Algoritma Additive Increase/Multiplicative Decrease (AIMD)?", "id": "Algoritma Kontrol Kemacetan Umpan Balik." },
  { "en": "Apa Fungsi Algoritma Slow Start?", "id": "Mencegah Kemacetan Jaringan Awal." },
  { "en": "Apa Hasil Dari Algoritma Congestion Avoidance?", "id": "Fase Setelah Slow Start Dalam TCP." },
  { "en": "Apa Fungsi Algoritma Fast Retransmit And Fast Recovery?", "id": "Peningkatan TCP Untuk Paket Hilang." },
  { "en": "Apa Hasil Dari Algoritma Bloom Filter?", "id": "Struktur Data Probabilistik Hemat Ruang." },
  { "en": "Apa Fungsi Algoritma Cuckoo Hashing?", "id": "Skema Hashing Dengan Pencarian Waktu Konstan." },
  { "en": "Apa Hasil Dari Algoritma Skip List?", "id": "Struktur Data Probabilistik Untuk Pencarian." },
  { "en": "Apa Fungsi Algoritma Treap?", "id": "Pohon Pencarian Biner Berdasarkan Prioritas." },
  { "en": "Apa Hasil Dari Algoritma Red-Black Tree?", "id": "Pohon Pencarian Biner Seimbang Sendiri." },
  { "en": "Apa Fungsi Algoritma AVL Tree?", "id": "Pohon Pencarian Biner Seimbang Sendiri Pertama." },
  { "en": "Apa Hasil Dari Algoritma B-Tree?", "id": "Struktur Data Pohon Seimbang Untuk Memori." },
  { "en": "Apa Fungsi Algoritma Splay Tree?", "id": "Pohon Pencarian Biner Amortisasi Efisien." },
  { "en": "Apa Hasil Dari Algoritma Fenwick Tree (Binary Indexed Tree)?", "id": "Struktur Data Untuk Prefix Sums Efisien." },
  { "en": "Apa Fungsi Algoritma Segment Tree?", "id": "Struktur Data Untuk Menyimpan Interval." },
  { "en": "Apa Hasil Dari Algoritma K-D Tree?", "id": "Struktur Data Partisi Ruang." },
  { "en": "Apa Fungsi Algoritma Ball Tree?", "id": "Struktur Data Partisi Ruang Hirarkis." },
  { "en": "Apa Hasil Dari Algoritma Cover Tree?", "id": "Struktur Data Pohon Untuk Metrik Ruang." },
  { "en": "Apa Fungsi Algoritma Disjoint Set Union (DSU)?", "id": "Struktur Data Untuk Himpunan Terpisah." },
  { "en": "Apa Hasil Dari Algoritma Knuth-Morris-Pratt (KMP)?", "id": "Algoritma Pencarian String Efisien." },
  { "en": "Apa Fungsi Algoritma Boyer-Moore?", "id": "Algoritma Pencarian String Yang Efisien." },
  { "en": "Apa Hasil Dari Algoritma Rabin-Karp?", "id": "Algoritma Pencarian String Menggunakan Hashing." },
  { "en": "Apa Fungsi Algoritma Z-Algorithm?", "id": "Pencocokan String Linear-Time." },
  { "en": "Apa Hasil Dari Algoritma Suffix Array?", "id": "Struktur Data Untuk Pencarian String Cepat." },
  { "en": "Apa Fungsi Algoritma Suffix Tree?", "id": "Struktur Data Pohon Untuk Operasi String." },
  { "en": "Apa Hasil Dari Algoritma Ukkonen?", "id": "Konstruksi Suffix Tree Online Linear-Time." },
  { "en": "Apa Fungsi Algoritma Manacher?", "id": "Menemukan Substring Palindrom Terpanjang." },
  { "en": "Apa Hasil Dari Algoritma Aho-Corasick?", "id": "Pencarian Beberapa String Secara Simultan." },
  { "en": "Apa Fungsi Algoritma Hopcroft-Karp?", "id": "Pencocokan Maksimum Dalam Graf Bipartit." },
  { "en": "Apa Hasil Dari Algoritma Edmonds' Blossom?", "id": "Pencocokan Maksimum Dalam Graf Umum." },
  { "en": "Apa Fungsi Algoritma Gale-Shapley?", "id": "Menemukan Pencocokan Stabil Dalam Graf." },
  { "en": "Apa Hasil Dari Algoritma Hungarian?", "id": "Solusi Masalah Penugasan Polinomial-Waktu." },
  { "en": "Apa Fungsi Algoritma Ford-Fulkerson?", "id": "Menghitung Aliran Maksimum Dalam Jaringan." },
  { "en": "Apa Hasil Dari Algoritma Edmonds-Karp?", "id": "Implementasi Ford-Fulkerson Menggunakan BFS." },
  { "en": "Apa Fungsi Algoritma Dinic?", "id": "Algoritma Aliran Maksimum Yang Efisien." },
  { "en": "Apa Hasil Dari Algoritma Push-Relabel Maximum Flow?", "id": "Algoritma Aliran Maksimum Yang Efisien." },
  { "en": "Apa Fungsi Algoritma Kosaraju?", "id": "Menemukan Komponen Terhubung Kuat (SCC)." },
  { "en": "Apa Hasil Dari Algoritma Tarjan Strongly Connected Components?", "id": "Menemukan SCC Menggunakan Pencarian DFS." },
  { "en": "Apa Fungsi Algoritma Topological Sort?", "id": "Pengurutan Linear Node Graf Berarah." },
  { "en": "Apa Hasil Dari Algoritma Floyd Cycle Detection?", "id": "Mendeteksi Siklus Dalam Urutan." },
  { "en": "Apa Fungsi Algoritma Borůvka?", "id": "Menemukan Minimum Spanning Tree Paralel." },
  { "en": "Apa Hasil Dari Algoritma Johnson?", "id": "Jarak Terpendek Semua Pasangan Graf Jarang." },
  { "en": "Apa Fungsi Algoritma SPFA (Shortest Path Faster Algorithm)?", "id": "Perbaikan Algoritma Bellman-Ford." },
  { "en": "Apa Hasil Dari Algoritma Bidirectional Search?", "id": "Pencarian Simultan Dari Awal Dan Akhir." },
  { "en": "Apa Fungsi Algoritma Iterative Deepening Depth-First Search (IDDFS)?", "id": "Pencarian Kedalaman Dengan Batas Progresif." },
  { "en": "Apa Hasil Dari Algoritma Uniform Cost Search (UCS)?", "id": "Varian Dijkstra Tanpa Heuristik." },
  { "en": "Apa Fungsi Algoritma Beam Stack Search?", "id": "Mengintegrasikan Backtracking Ke Beam Search." },
  { "en": "Apa Hasil Dari Algoritma Monte Carlo Tree Search (MCTS)?", "id": "Algoritma Pencarian Heuristik Untuk Game." },
  { "en": "Apa Fungsi Algoritma Minimax?", "id": "Pengambilan Keputusan Dalam Game Dua Pemain." },
  { "en": "Apa Hasil Dari Algoritma Alpha-Beta Pruning?", "id": "Optimasi Algoritma Minimax." },
  { "en": "Apa Fungsi Algoritma Negamax Search?", "id": "Varian Minimax Untuk Game Zero-Sum." },
  { "en": "Apa Hasil Dari Algoritma SSS* (State-Space Search)?", "id": "Algoritma Pencarian Heuristik." },
  { "en": "Apa Fungsi Algoritma Autoencoder?", "id": "Jaringan Saraf Untuk Pembelajaran Representasi." },
  { "en": "Apa Hasil Dari Algoritma Variational Autoencoder (VAE)?", "id": "Model Generatif Berbasis Autoencoder." },
  { "en": "Apa Fungsi Algoritma Denoising Autoencoder?", "id": "Membangun Kembali Input Dari Versi Rusak." },
  { "en": "Apa Hasil Dari Algoritma Sparse Autoencoder?", "id": "Autoencoder Dengan Batasan Ketersebaran." },
  { "en": "Apa Fungsi Algoritma Generative Adversarial Network (GAN)?", "id": "Model Generatif Melalui Pembelajaran Adversarial." },
  { "en": "Apa Hasil Dari Algoritma Deep Convolutional GAN (DCGAN)?", "id": "Arsitektur GAN Berbasis Konvolusi." },
  { "en": "Apa Fungsi Algoritma Wasserstein GAN (WGAN)?", "id": "Peningkatan Stabilitas Pelatihan GAN." },
  { "en": "Apa Hasil Dari Algoritma CycleGAN?", "id": "Translasi Citra-Ke-Citra Tanpa Data Berpasangan." },
  { "en": "Apa Fungsi Algoritma Transformer (Neural Network Model)?", "id": "Arsitektur Jaringan Saraf Untuk Urutan." },
  { "en": "Apa Hasil Dari Algoritma BERT (Bidirectional Encoder Representations from Transformers)?", "id": "Model Bahasa Berbasis Transformer." },
  { "en": "Apa Fungsi Algoritma GPT (Generative Pre-trained Transformer)?", "id": "Model Bahasa Generatif Berbasis Transformer." },
  { "en": "Apa Hasil Dari Algoritma ResNet (Residual Neural Network)?", "id": "Jaringan Saraf Dengan Koneksi Pintas." },
  { "en": "Apa Fungsi Algoritma U-Net?", "id": "Arsitektur Jaringan Konvolusi Untuk Segmentasi." },
  { "en": "Apa Hasil Dari Algoritma YOLO (You Only Look Once)?", "id": "Deteksi Objek Real-Time Satu Tahap." },
  { "en": "Apa Fungsi Algoritma Single Shot MultiBox Detector (SSD)?", "id": "Deteksi Objek Cepat Dalam Satu Forward Pass." },
  { "en": "Apa Hasil Dari Algoritma Region-based CNN (R-CNN)?", "id": "Deteksi Objek Dua Tahap Yang Akurat." },
  { "en": "Apa Fungsi Algoritma Fast R-CNN?", "id": "Peningkatan Kecepatan Deteksi R-CNN." },
  { "en": "Apa Hasil Dari Algoritma Faster R-CNN?", "id": "Deteksi Objek Real-Time Dengan Jaringan Proposal." },
  { "en": "Apa Fungsi Algoritma Mask R-CNN?", "id": "Ekstensi Faster R-CNN Untuk Segmentasi." },
  { "en": "Apa Hasil Dari Algoritma Feature Pyramid Network (FPN)?", "id": "Ekstraksi Fitur Multi-Skala Untuk Deteksi." },
  { "en": "Apa Fungsi Algoritma Reinforcement Learning?", "id": "Pembelajaran Melalui Interaksi Coba-Salah." },
  { "en": "Apa Hasil Dari Algoritma Q-Learning?", "id": "Algoritma Reinforcement Learning Off-Policy." },
  { "en": "Apa Fungsi Algoritma SARSA (State–Action–Reward–State–Action)?", "id": "Algoritma Reinforcement Learning On-Policy." },
  { "en": "Apa Hasil Dari Algoritma Deep Q-Network (DQN)?", "id": "Q-Learning Menggunakan Jaringan Saraf Dalam." },
  { "en": "Apa Fungsi Algoritma Policy Gradient Methods?", "id": "Optimasi Langsung Policy Dalam RL." },
  { "en": "Apa Hasil Dari Algoritma Actor-Critic Methods?", "id": "Kombinasi Metode Policy Dan Value Based." },
  { "en": "Apa Fungsi Algoritma Asynchronous Advantage Actor-Critic (A3C)?", "id": "Implementasi Paralel Asinkron Actor-Critic." },
  { "en": "Apa Hasil Dari Algoritma Proximal Policy Optimization (PPO)?", "id": "Algoritma Policy Gradient Yang Stabil." },
  { "en": "Apa Fungsi Algoritma Trust Region Policy Optimization (TRPO)?", "id": "Peningkatan Monotonik Dalam Metode Policy." },
  { "en": "Apa Hasil Dari Algoritma Deep Deterministic Policy Gradient (DDPG)?", "id": "Algoritma Actor-Critic Untuk Aksi Kontinu." },
  { "en": "Apa Fungsi Algoritma Self-Organizing Map (SOM)?", "id": "Jaringan Saraf Untuk Visualisasi Dan Clustering." },
  { "en": "Apa Hasil Dari Algoritma Neural Gas?", "id": "Varian Self-Organizing Map." },
  { "en": "Apa Fungsi Algoritma Growing Neural Gas (GNG)?", "id": "Jaringan Neural Gas Yang Tumbuh." },
  { "en": "Apa Hasil Dari Algoritma Elastic Net Regularization?", "id": "Gabungan Regularisasi L1 Dan L2." },
  { "en": "Apa Fungsi Algoritma Tikhonov Regularization (Ridge Regression)?", "id": "Teknik Regularisasi Untuk Masalah Ill-Posed." },
  { "en": "Apa Hasil Dari Algoritma LASSO (Least Absolute Shrinkage and Selection Operator)?", "id": "Metode Regresi Yang Melakukan Seleksi Fitur." },
  { "en": "Apa Fungsi Algoritma t-SNE (t-Distributed Stochastic Neighbor Embedding)?", "id": "Teknik Visualisasi Data Dimensi Tinggi." },
  { "en": "Apa Hasil Dari Algoritma UMAP (Uniform Manifold Approximation and Projection)?", "id": "Teknik Reduksi Dimensi Untuk Visualisasi." },
  { "en": "Apa Fungsi Algoritma Isolation Forest?", "id": "Algoritma Deteksi Anomali Berbasis Pohon." },
  { "en": "Apa Hasil Dari Algoritma Local Outlier Factor (LOF)?", "id": "Algoritma Deteksi Anomali Berbasis Kepadatan." },
  { "en": "Apa Fungsi Algoritma One-Class SVM?", "id": "Deteksi Anomali Menggunakan Support Vector Machine." },
  { "en": "Apa Hasil Dari Algoritma AprioriAll?", "id": "Varian Apriori Untuk Menemukan Aturan Asosiasi." },
  { "en": "Apa Fungsi Algoritma FP-Growth (Frequent Pattern Growth)?", "id": "Penambangan Itemset Sering Tanpa Kandidat." },
  { "en": "Apa Hasil Dari Algoritma Eclat?", "id": "Penambangan Itemset Sering Menggunakan Pendekatan DFS." },
  { "en": "Apa Fungsi Algoritma Sequential Pattern Mining?", "id": "Menemukan Pola Berurutan Dalam Data." },
  { "en": "Apa Hasil Dari Algoritma GSP (Generalized Sequential Patterns)?", "id": "Algoritma Penambangan Pola Sekuensial." },
  { "en": "Apa Fungsi Algoritma PageRank?", "id": "Algoritma Peringkat Halaman Web Google." },
  { "en": "Apa Hasil Dari Algoritma HITS (Hyperlink-Induced Topic Search)?", "id": "Analisis Tautan Untuk Peringkat Halaman." },
  { "en": "Apa Fungsi Algoritma Louvain Modularity?", "id": "Deteksi Komunitas Dalam Jaringan Besar." },
  { "en": "Apa Hasil Dari Algoritma Label Propagation?", "id": "Deteksi Komunitas Semi-Supervised Dalam Graf." },
  { "en": "Apa Fungsi Algoritma Girvan-Newman?", "id": "Deteksi Komunitas Berbasis Centrality." },
  { "en": "Apa Hasil Dari Algoritma Hopfield Network?", "id": "Jaringan Saraf Berulang Sebagai Memori Asosiatif." },
  { "en": "Apa Fungsi Algoritma Boltzmann Machine?", "id": "Jaringan Saraf Stokastik Dengan Unit Biner." },
  { "en": "Apa Hasil Dari Algoritma Restricted Boltzmann Machine (RBM)?", "id": "Boltzmann Machine Dengan Koneksi Terbatas." },
  { "en": "Apa Fungsi Algoritma Deep Belief Network (DBN)?", "id": "Model Grafis Generatif Tumpukan RBM." },
  { "en": "Apa Hasil Dari Algoritma Echo State Network (ESN)?", "id": "Jenis Jaringan Saraf Berulang." },
  { "en": "Apa Fungsi Algoritma Liquid State Machine (LSM)?", "id": "Komputasi Jaringan Saraf Spiking." },
  { "en": "Apa Hasil Dari Algoritma Extreme Learning Machine (ELM)?", "id": "Jaringan Saraf Umpan Maju Cepat." },
  { "en": "Apa Fungsi Algoritma Cascade Correlation?", "id": "Arsitektur Jaringan Saraf Yang Tumbuh." },
  { "en": "Apa Hasil Dari Algoritma Radial Basis Function (RBF) Network?", "id": "Jaringan Saraf Menggunakan Fungsi Basis Radial." },
  { "en": "Apa Fungsi Algoritma Learning Vector Quantization (LVQ)?", "id": "Prototipe Berbasis Jaringan Saraf Untuk Klasifikasi." },
  { "en": "Apa Hasil Dari Algoritma Floyd-Steinberg Dithering?", "id": "Algoritma Dithering Penyebaran Kesalahan." },
  { "en": "Apa Fungsi Algoritma Bresenham's Line?", "id": "Menggambar Garis Pada Raster Graphics." },
  { "en": "Apa Hasil Dari Algoritma Midpoint Circle?", "id": "Menggambar Lingkaran Pada Tampilan Piksel." },
  { "en": "Apa Fungsi Algoritma Sutherland-Hodgman?", "id": "Algoritma Kliping Poligon." },
  { "en": "Apa Hasil Dari Algoritma Weiler-Atherton?", "id": "Algoritma Kliping Poligon Umum." },
  { "en": "Apa Fungsi Algoritma Z-buffering?", "id": "Manajemen Kedalaman Dalam Grafik 3D." },
  { "en": "Apa Hasil Dari Algoritma Phong Shading?", "id": "Model Interpolasi Untuk Pencahayaan Permukaan." },
  { "en": "Apa Fungsi Algoritma Gouraud Shading?", "id": "Model Interpolasi Warna Untuk Grafika Komputer." },
  { "en": "Apa Hasil Dari Algoritma Scanline Rendering?", "id": "Render Citra Poligon Baris Demi Baris." },
  { "en": "Apa Fungsi Algoritma Ray Tracing?", "id": "Render Citra Dengan Menelusuri Jalur Cahaya." },
  { "en": "Apa Hasil Dari Algoritma Path Tracing?", "id": "Teknik Render Monte Carlo Unbiased." },
  { "en": "Apa Fungsi Algoritma Photon Mapping?", "id": "Simulasi Interaksi Cahaya Global Dua Langkah." },
  { "en": "Apa Hasil Dari Algoritma Radiosity?", "id": "Menghitung Iluminasi Global Permukaan Difus." },
  { "en": "Apa Fungsi Algoritma Marching Cubes?", "id": "Ekstraksi Mesh Poligon Dari Data Voxel." },
  { "en": "Apa Hasil Dari Algoritma Perlin Noise?", "id": "Menghasilkan Tekstur Prosedural Tampilan Natural." },
  { "en": "Apa Fungsi Algoritma Simplex Noise?", "id": "Peningkatan Algoritma Perlin Noise." },
  { "en": "Apa Hasil Dari Algoritma Worley Noise (Cellular Texturing)?", "id": "Menghasilkan Tekstur Berbasis Titik Fitur." },
  { "en": "Apa Fungsi Algoritma Space Vector Modulation (SVM)?", "id": "Kontrol Inverter Tiga Fasa." },
  { "en": "Apa Hasil Dari Algoritma Field-Oriented Control (FOC)?", "id": "Kontrol Motor AC Performa Tinggi." },
  { "en": "Apa Fungsi Algoritma Direct Torque Control (DTC)?", "id": "Kontrol Torsi Motor AC Tanpa Sensor." },
  { "en": "Apa Hasil Dari Algoritma Newton-Raphson Power Flow?", "id": "Analisis Aliran Daya Jaringan Listrik." },
  { "en": "Apa Fungsi Algoritma Gauss-Seidel Power Flow?", "id": "Analisis Aliran Daya Iteratif Sederhana." },
  { "en": "Apa Hasil Dari Algoritma Fast Decoupled Power Flow?", "id": "Varian Newton-Raphson Yang Disederhanakan." },
  { "en": "Apa Fungsi Algoritma Economic Dispatch?", "id": "Alokasi Pembangkitan Daya Paling Ekonomis." },
  { "en": "Apa Hasil Dari Algoritma Unit Commitment?", "id": "Penjadwalan Unit Pembangkit Listrik." },
  { "en": "Apa Fungsi Algoritma Swing Equation?", "id": "Model Dinamika Rotor Generator Sinkron." },
  { "en": "Apa Hasil Dari Algoritma Equal Area Criterion?", "id": "Analisis Stabilitas Transien Sistem Tenaga." },
  { "en": "Apa Fungsi Algoritma Symmetrical Components?", "id": "Analisis Gangguan Asimetris Sistem Tiga Fasa." },
  { "en": "Apa Hasil Dari Algoritma State Estimation In Power Systems?", "id": "Mengestimasi Keadaan Operasi Jaringan Listrik." },
  { "en": "Apa Fungsi Algoritma Optimal Power Flow (OPF)?", "id": "Optimasi Operasi Sistem Tenaga Listrik." },
  { "en": "Apa Hasil Dari Algoritma Contingency Analysis?", "id": "Evaluasi Keamanan Sistem Terhadap Gangguan." },
  { "en": "Apa Fungsi Algoritma Frequency Domain Analysis?", "id": "Analisis Sistem Dalam Domain Frekuensi." },
  { "en": "Apa Hasil Dari Algoritma Root Locus Analysis?", "id": "Analisis Stabilitas Sistem Kontrol Grafis." },
  { "en": "Apa Fungsi Algoritma Bode Plot Analysis?", "id": "Analisis Respon Frekuensi Sistem Linear." },
  { "en": "Apa Hasil Dari Algoritma Nyquist Stability Criterion?", "id": "Menentukan Stabilitas Sistem Loop Tertutup." },
  { "en": "Apa Fungsi Algoritma Routh-Hurwitz Stability Criterion?", "id": "Analisis Stabilitas Sistem Linear Aljabar." },
  { "en": "Apa Hasil Dari Algoritma Ziegler-Nichols Tuning Method?", "id": "Metode Heuristik Untuk Tuning Kontroler PID." },
  { "en": "Apa Fungsi Algoritma Cohen-Coon Tuning?", "id": "Metode Tuning PID Untuk Proses Orde Satu." },
  { "en": "Apa Hasil Dari Algoritma Internal Model Control (IMC)?", "id": "Paradigma Desain Sistem Kontrol." },
  { "en": "Apa Fungsi Algoritma Smith Predictor?", "id": "Kontrol Proses Dengan Waktu Tunda Lama." },
  { "en": "Apa Hasil Dari Algoritma Kalman Filter Bank?", "id": "Estimasi Sinyal Dengan Beberapa Model." },
  { "en": "Apa Fungsi Algoritma Interacting Multiple Model (IMM) Filter?", "id": "Estimasi Hibrida Untuk Sistem Beralih." },
  { "en": "Apa Hasil Dari Algoritma Covariance Intersection?", "id": "Fusi Data Tanpa Mengetahui Korelasi." },
  { "en": "Apa Fungsi Algoritma Information Filter?", "id": "Varian Kalman Filter Dalam Domain Informasi." },
  { "en": "Apa Hasil Dari Algoritma Square Root Kalman Filter?", "id": "Implementasi Kalman Filter Numerik Stabil." },
  { "en": "Apa Fungsi Algoritma Forgetting Factor RLS?", "id": "Memberi Bobot Lebih Pada Data Baru." },
  { "en": "Apa Hasil Dari Algoritma Affine Projection Algorithm (APA)?", "id": "Generalisasi Algoritma Filter Adaptif NLMS." },
  { "en": "Apa Fungsi Algoritma Natural Gradient Descent?", "id": "Optimasi Dengan Mempertimbangkan Geometri Ruang Parameter." },
  { "en": "Apa Hasil Dari Algoritma Mirror Descent?", "id": "Algoritma Optimasi Konveks Untuk Ruang Dual." },
  { "en": "Apa Fungsi Algoritma Subgradient Method?", "id": "Metode Optimasi Untuk Fungsi Non-Differentiable." },
  { "en": "Apa Hasil Dari Algoritma Proximal Gradient Method?", "id": "Metode Optimasi Untuk Masalah Komposit." },
  { "en": "Apa Fungsi Algoritma Coordinate Descent?", "id": "Optimasi Satu Koordinat Pada Satu Waktu." },
  { "en": "Apa Hasil Dari Algoritma Nelder-Mead?", "id": "Metode Pencarian Langsung Untuk Optimasi." },
  { "en": "Apa Fungsi Algoritma Differential Evolution?", "id": "Algoritma Evolusioner Untuk Optimasi Global." },
  { "en": "Apa Hasil Dari Algoritma Covariance Matrix Adaptation Evolution Strategy (CMA-ES)?", "id": "Algoritma Strategi Evolusi Stokastik." },
  { "en": "Apa Fungsi Algoritma Cross-Entropy Method?", "id": "Metode Monte Carlo Untuk Optimasi." },
  { "en": "Apa Hasil Dari Algoritma Bat?", "id": "Algoritma Optimasi Terinspirasi Kelelawar." },
  { "en": "Apa Fungsi Algoritma Cuckoo Search?", "id": "Algoritma Optimasi Metaheuristik Terinspirasi Burung." },
  { "en": "Apa Hasil Dari Algoritma Firefly?", "id": "Algoritma Metaheuristik Terinspirasi Kunang-Kunang." },
  { "en": "Apa Fungsi Algoritma Grey Wolf Optimizer (GWO)?", "id": "Algoritma Optimasi Metaheuristik Terinspirasi Serigala." },
  { "en": "Apa Hasil Dari Algoritma Whale Optimization Algorithm (WOA)?", "id": "Algoritma Optimasi Terinspirasi Paus Bungkuk." },
  { "en": "Apa Fungsi Algoritma Salp Swarm Algorithm (SSA)?", "id": "Algoritma Optimasi Terinspirasi Rantai Salp." },
  { "en": "Apa Hasil Dari Algoritma Harmony Search?", "id": "Algoritma Optimasi Terinspirasi Improvisasi Musik." },
  { "en": "Apa Fungsi Algoritma Teaching-Learning-Based Optimization (TLBO)?", "id": "Algoritma Optimasi Terinspirasi Proses Belajar Mengajar." },
  { "en": "Apa Hasil Dari Algoritma Jaya?", "id": "Algoritma Optimasi Sederhana Tanpa Parameter." },
  { "en": "Apa Fungsi Algoritma Backtracking Line Search?", "id": "Prosedur Iteratif Menentukan Ukuran Langkah." },
  { "en": "Apa Hasil Dari Algoritma Wolfe Conditions?", "id": "Kriteria Ukuran Langkah Dalam Optimasi." },
  { "en": "Apa Fungsi Algoritma BFGS (Broyden–Fletcher–Goldfarb–Shanno)?", "id": "Metode Quasi-Newton Untuk Optimasi Non-Linear." },
  { "en": "Apa Hasil Dari Algoritma L-BFGS (Limited-memory BFGS)?", "id": "Varian BFGS Untuk Penggunaan Memori Rendah." },
  { "en": "Apa Fungsi Algoritma DFP (Davidon–Fletcher–Powell) Formula?", "id": "Metode Quasi-Newton Pendahulu BFGS." },
  { "en": "Apa Hasil Dari Algoritma Trust Region?", "id": "Strategi Optimasi Dengan Wilayah Kepercayaan." },
  { "en": "Apa Fungsi Algoritma Cauchy Point?", "id": "Titik Minimal Dalam Metode Trust Region." },
  { "en": "Apa Hasil Dari Algoritma Dogleg Method?", "id": "Menyelesaikan Subproblem Trust Region." },
  { "en": "Apa Fungsi Algoritma Needleman-Wunsch?", "id": "Penjajaran Sekuens Global Dalam Bioinformatika." },
  { "en": "Apa Hasil Dari Algoritma Smith-Waterman?", "id": "Penjajaran Sekuens Lokal Dalam Bioinformatika." },
  { "en": "Apa Fungsi Algoritma BLAST (Basic Local Alignment Search Tool)?", "id": "Menemukan Wilayah Kesamaan Antar Sekuens." },
  { "en": "Apa Hasil Dari Algoritma FASTA?", "id": "Alat Pencarian Kesamaan Sekuens DNA Dan Protein." },
  { "en": "Apa Fungsi Algoritma Clustal Omega?", "id": "Penjajaran Beberapa Sekuens Progresif." },
  { "en": "Apa Hasil Dari Algoritma K-mer Counting?", "id": "Menghitung Substring Berukuran K Dalam Sekuens." },
  { "en": "Apa Fungsi Algoritma De Bruijn Graph?", "id": "Graf Untuk Merakit Genom Dari Bacaan." },
  { "en": "Apa Hasil Dari Algoritma UPGMA (Unweighted Pair Group Method with Arithmetic Mean)?", "id": "Konstruksi Pohon Filogenetik Hirarkis." },
  { "en": "Apa Fungsi Algoritma Neighbor-Joining?", "id": "Metode Bottom-Up Untuk Pohon Filogenetik." },
  { "en": "Apa Hasil Dari Algoritma Maximum Parsimony (Phylogenetics)?", "id": "Memilih Pohon Perubahan Evolusioner Minimum." },
  { "en": "Apa Fungsi Algoritma Inverse Kinematics?", "id": "Menghitung Parameter Sendi Dari Posisi End-Effector." },
  { "en": "Apa Hasil Dari Algoritma Forward Kinematics?", "id": "Menghitung Posisi End-Effector Dari Sendi." },
  { "en": "Apa Fungsi Algoritma Denavit-Hartenberg (DH) Parameters?", "id": "Konvensi Standar Representasi Sendi Robot." },
  { "en": "Apa Hasil Dari Algoritma Jacobian Matrix (Robotics)?", "id": "Menghubungkan Kecepatan Sendi Dan End-Effector." },
  { "en": "Apa Fungsi Algoritma PID Control For Robotics?", "id": "Kontrol Posisi Dan Kecepatan Sendi Robot." },
  { "en": "Apa Hasil Dari Algoritma Computed Torque Control?", "id": "Kontrol Robot Berbasis Model Dinamis." },
  { "en": "Apa Fungsi Algoritma Potential Field Method?", "id": "Perencanaan Jalur Robot Menghindari Rintangan." },
  { "en": "Apa Hasil Dari Algoritma Visibility Graph?", "id": "Perencanaan Jalur Terpendek Di Antara Rintangan." },
  { "en": "Apa Fungsi Algoritma Voronoi Diagram?", "id": "Partisi Bidang Untuk Jalur Aman Maksimal." },
  { "en": "Apa Hasil Dari Algoritma Dempster-Shafer Theory?", "id": "Teori Umum Untuk Penalaran Ketidakpastian." },
  { "en": "Apa Fungsi Algoritma Certainty Factor?", "id": "Metode Representasi Ketidakpastian Sistem Pakar." },
  { "en": "Apa Hasil Dari Algoritma Rete?", "id": "Algoritma Pencocokan Pola Efisien Sistem Pakar." },
  { "en": "Apa Fungsi Algoritma Forward Chaining?", "id": "Penalaran Berbasis Data Menuju Kesimpulan." },
  { "en": "Apa Hasil Dari Algoritma Backward Chaining?", "id": "Penalaran Berbasis Tujuan Mundur Ke Data." },
  { "en": "Apa Fungsi Algoritma Fuzzy C-Means (FCM) Clustering?", "id": "Varian K-Means Berbasis Logika Fuzzy." },
  { "en": "Apa Hasil Dari Algoritma ANFIS (Adaptive Neuro-Fuzzy Inference System)?", "id": "Sistem Inferensi Fuzzy Berbasis Jaringan Saraf." },
  { "en": "Apa Fungsi Algoritma Hamming Distance?", "id": "Ukuran Jarak Antara Dua String Biner." },
  { "en": "Apa Hasil Dari Algoritma Levenshtein Distance?", "id": "Ukuran Perbedaan Antara Dua Urutan String." },
  { "en": "Apa Fungsi Algoritma Jaro-Winkler Distance?", "id": "Ukuran Kemiripan String Untuk Nama Pendek." },
  { "en": "Apa Hasil Dari Algoritma Soundex?", "id": "Algoritma Fonetik Untuk Mengindeks Nama." },
  { "en": "Apa Fungsi Algoritma Metaphone?", "id": "Algoritma Fonetik Pengindeksan Bahasa Inggris." },
  { "en": "Apa Hasil Dari Algoritma Porter Stemmer?", "id": "Proses Menghapus Akhiran Kata." },
  { "en": "Apa Fungsi Algoritma Lancaster Stemmer?", "id": "Algoritma Stemming Yang Lebih Agresif." },
  { "en": "Apa Hasil Dari Algoritma TF-IDF (Term Frequency–Inverse Document Frequency)?", "id": "Bobot Statistik Kata Dalam Dokumen." },
  { "en": "Apa Fungsi Algoritma Bagging (Bootstrap Aggregating)?", "id": "Mengurangi Varians Dalam Pembelajaran Ensemble." },
  { "en": "Apa Hasil Dari Algoritma Stacking (Stacked Generalization)?", "id": "Menggabungkan Beberapa Model Klasifikasi Atau Regresi." },
  { "en": "Apa Fungsi Algoritma Blending?", "id": "Varian Sederhana Stacking Dengan Holdout Set." },
  { "en": "Apa Hasil Dari Algoritma Latent Dirichlet Allocation (LDA)?", "id": "Model Topik Statistik Untuk Teks." },
  { "en": "Apa Fungsi Algoritma Word2Vec?", "id": "Representasi Vektor Kata Dalam Ruang Semantik." },
  { "en": "Apa Hasil Dari Algoritma GloVe (Global Vectors for Word Representation)?", "id": "Representasi Vektor Kata Berbasis Ko-okurensi." },
  { "en": "Apa Fungsi Algoritma FastText?", "id": "Pustaka Efisien Pembelajaran Representasi Kata." },
  { "en": "Apa Hasil Dari Algoritma Tokenization?", "id": "Memecah Teks Menjadi Bagian-Bagian (Token)." },
  { "en": "Apa Fungsi Algoritma Lemmatization?", "id": "Mengubah Kata Ke Bentuk Dasar Kamus." },
  { "en": "Apa Hasil Dari Algoritma Stop Word Removal?", "id": "Menghapus Kata Umum Dari Teks." },
  { "en": "Apa Fungsi Algoritma N-gram Analysis?", "id": "Analisis Urutan N Item Berdampingan." },
  { "en": "Apa Hasil Dari Algoritma Baum-Welch?", "id": "Melatih Parameter Hidden Markov Model." },
  { "en": "Apa Fungsi Algoritma Forward-Backward?", "id": "Menghitung Probabilitas Posterior Urutan Keadaan HMM." },
  { "en": "Apa Hasil Dari Algoritma Conditional Random Field (CRF)?", "id": "Model Statistik Pelabelan Data Sekuensial." },
  { "en": "Apa Fungsi Algoritma Maximum Entropy Markov Model (MEMM)?", "id": "Model Grafis Probabilistik Informasi Sekuensial." },
  { "en": "Apa Hasil Dari Algoritma Linear-Chain CRF?", "id": "Jenis CRF Paling Umum Untuk Sekuens Linear." },
  { "en": "Apa Fungsi Algoritma Bron-Kerbosch?", "id": "Menemukan Semua Clique Maksimal Dalam Graf." },
  { "en": "Apa Hasil Dari Algoritma Tomita?", "id": "Algoritma Pencarian Clique Maksimal." },
  { "en": "Apa Fungsi Algoritma Simhash?", "id": "Teknik Hashing Sensitif-Lokalitas Untuk Duplikat." },
  { "en": "Apa Hasil Dari Algoritma MinHash?", "id": "Estimasi Kemiripan Jaccard Antar Himpunan." },
  { "en": "Apa Fungsi Algoritma Locality-Sensitive Hashing (LSH)?", "id": "Teknik Hashing Pencarian Tetangga Terdekat." },
  { "en": "Apa Hasil Dari Algoritma Quadtree?", "id": "Struktur Data Pohon Partisi Ruang 2D." },
  { "en": "Apa Fungsi Algoritma Octree?", "id": "Generalisasi Quadtree Untuk Ruang 3D." },
  { "en": "Apa Hasil Dari Algoritma R-tree?", "id": "Struktur Data Pohon Untuk Data Spasial." },
  { "en": "Apa Fungsi Algoritma Gilbert–Johnson–Keerthi (GJK)?", "id": "Menentukan Jarak Antara Dua Bentuk Konveks." },
  { "en": "Apa Hasil Dari Algoritma Expanding Polytope Algorithm (EPA)?", "id": "Menghitung Kedalaman Penetrasi Setelah Tabrakan GJK." },
  { "en": "Apa Fungsi Algoritma Sweep and Prune?", "id": "Algoritma Deteksi Tabrakan Fase Luas." },
  { "en": "Apa Hasil Dari Algoritma Fortune?", "id": "Algoritma Sweep Line Untuk Diagram Voronoi." },
  { "en": "Apa Fungsi Algoritma Delaunay Triangulation?", "id": "Triangulasi Dual Dari Diagram Voronoi." },
  { "en": "Apa Hasil Dari Algoritma Bowyer-Watson?", "id": "Membuat Triangulasi Delaunay Secara Inkremental." },
  { "en": "Apa Fungsi Algoritma Graham Scan?", "id": "Menemukan Convex Hull Himpunan Titik 2D." },
  { "en": "Apa Hasil Dari Algoritma Jarvis March (Gift Wrapping)?", "id": "Algoritma Lain Untuk Convex Hull." },
  { "en": "Apa Fungsi Algoritma Chan?", "id": "Algoritma Optimal Untuk Convex Hull 2D." },
  { "en": "Apa Hasil Dari Algoritma Quickhull?", "id": "Algoritma Convex Hull Menggunakan Divide and Conquer." },
  { "en": "Apa Fungsi Algoritma Rotating Calipers?", "id": "Menemukan Pasangan Titik Terjauh (Diameter)." },
  { "en": "Apa Hasil Dari Algoritma Shamos-Hoey?", "id": "Mendeteksi Perpotongan Segmen Garis." },
  { "en": "Apa Fungsi Algoritma Bentley-Ottmann?", "id": "Menemukan Semua Perpotongan Dalam Himpunan Segmen." },
  { "en": "Apa Hasil Dari Algoritma Vatti Clipping?", "id": "Melakukan Operasi Boolean Pada Poligon." },
  { "en": "Apa Fungsi Algoritma Melkman?", "id": "Konstruksi Convex Hull Online Poligon Sederhana." },
  { "en": "Apa Hasil Dari Algoritma Constant-Q Transform?", "id": "Transformasi Waktu-Frekuensi Dengan Resolusi Geometris." },
  { "en": "Apa Fungsi Algoritma Chroma Feature?", "id": "Representasi Fitur Audio Terkait Pitch." },
  { "en": "Apa Hasil Dari Algoritma Mel-Frequency Cepstral Coefficients (MFCCs)?", "id": "Fitur Audio Berdasarkan Persepsi Manusia." },
  { "en": "Apa Fungsi Algoritma Linear Predictive Coding (LPC)?", "id": "Representasi Sinyal Wicara Dengan Model Linear." },
  { "en": "Apa Hasil Dari Algoritma Phase Vocoder?", "id": "Analisis Dan Sintesis Sinyal Audio." },
  { "en": "Apa Fungsi Algoritma Pitch Detection Algorithm (PDA)?", "id": "Mengestimasi Frekuensi Dasar Sinyal Periodik." },
  { "en": "Apa Hasil Dari Algoritma YIN?", "id": "Algoritma Deteksi Pitch Fundamental Populer." },
  { "en": "Apa Fungsi Algoritma Dynamic Time Warping (DTW)?", "id": "Mengukur Kemiripan Antara Dua Deret Waktu." },
  { "en": "Apa Hasil Dari Algoritma WaveNet?", "id": "Model Jaringan Saraf Dalam Untuk Audio Mentah." },
  { "en": "Apa Fungsi Algoritma Griffin-Lim?", "id": "Rekonstruksi Fasa Dari Magnitudo Spektrogram." },
  { "en": "Apa Hasil Dari Algoritma Welch-Berlekamp?", "id": "Dekode Kode Reed-Solomon." },
  { "en": "Apa Fungsi Algoritma Berlekamp-Massey?", "id": "Menemukan Register Geser Umpan Balik Linear." },
  { "en": "Apa Hasil Dari Algoritma Gallager?", "id": "Dekode Probabilistik Untuk Kode LDPC." },
  { "en": "Apa Fungsi Algoritma Sum-Product (Belief Propagation)?", "id": "Algoritma Inferensi Pada Model Grafis." },
  { "en": "Apa Hasil Dari Algoritma Non-Local Means?", "id": "Algoritma Denoising Citra." },
  { "en": "Apa Fungsi Algoritma Block-Matching and 3D Filtering (BM3D)?", "id": "Algoritma Denoising Citra Performa Tinggi." },
  { "en": "Apa Hasil Dari Algoritma Bilateral Filter?", "id": "Filter Penghalus Citra Yang Mempertahankan Tepi." },
  { "en": "Apa Fungsi Algoritma Guided Image Filtering?", "id": "Filter Pelestari Tepi Seperti Bilateral Filter." },
  { "en": "Apa Hasil Dari Algoritma Seam Carving?", "id": "Perubahan Ukuran Citra Sadar Konten." },
  { "en": "Apa Fungsi Algoritma Demosaicing?", "id": "Rekonstruksi Citra Warna Penuh Dari Sensor." },
  { "en": "Apa Hasil Dari Algoritma White Balance?", "id": "Menghilangkan Warna Tidak Realistis Dari Citra." },
  { "en": "Apa Fungsi Algoritma Gamma Correction?", "id": "Mengkodekan Dan Mendekodekan Luminans Dalam Video." },
  { "en": "Apa Hasil Dari Algoritma Tone Mapping?", "id": "Memetakan Warna HDR Ke Tampilan LDR." },
  { "en": "Apa Fungsi Algoritma Histogram Of Oriented Gradients (HOG)?", "id": "Deskriptor Fitur Untuk Deteksi Objek." },
  { "en": "Apa Hasil Dari Algoritma Haar-like Features?", "id": "Fitur Deteksi Objek Dalam Algoritma Viola-Jones." },
  { "en": "Apa Fungsi Algoritma Local Binary Patterns (LBP)?", "id": "Deskriptor Tekstur Visual Sederhana." },
  { "en": "Apa Hasil Dari Algoritma Co-occurrence Matrix?", "id": "Analisis Tekstur Citra Berdasarkan Hubungan Piksel." },
  { "en": "Apa Fungsi Algoritma Cellular Automata?", "id": "Model Komputasi Diskrit." },
  { "en": "Apa Hasil Dari Algoritma L-system (Lindenmayer System)?", "id": "Sistem Penulisan Ulang Paralel Dan Jenis Tata Bahasa." },
  { "en": "Apa Fungsi Algoritma Chaos Game?", "id": "Metode Pembuatan Fraktal." },
  { "en": "Apa Hasil Dari Algoritma Iterated Function System (IFS)?", "id": "Metode Lain Untuk Membangun Fraktal." },
  { "en": "Apa Fungsi Algoritma Mandelbrot Set Generation?", "id": "Himpunan Bilangan Kompleks Untuk Fraktal." },
  { "en": "Apa Hasil Dari Algoritma Fisher-Yates Shuffle?", "id": "Menghasilkan Permutasi Acak Dari Himpunan." },
  { "en": "Apa Fungsi Algoritma Reservoir Sampling?", "id": "Memilih Sampel Acak Dari Aliran Data." },
  { "en": "Apa Hasil Dari Algoritma Metropolis-Coupled MCMC (MC³)?", "id": "Varian MCMC Untuk Distribusi Kompleks." },
  { "en": "Apa Fungsi Algoritma Nested Sampling?", "id": "Metode Komputasi Untuk Inferensi Bayesian." },
  { "en": "Apa Hasil Dari Algoritma Approximate Bayesian Computation (ABC)?", "id": "Kelas Metode Komputasi Statistik Bayesian." },
  { "en": "Apa Fungsi Algoritma Gaussian Process?", "id": "Model Probabilistik Regresi Dan Klasifikasi." },
  { "en": "Apa Hasil Dari Algoritma Dirichlet Process?", "id": "Proses Stokastik Clustering Non-Parametrik." },
  { "en": "Apa Fungsi Algoritma Chinese Restaurant Process?", "id": "Proses Stokastik Terkait Dirichlet Process." },
  { "en": "Apa Hasil Dari Algoritma Indian Buffet Process?", "id": "Proses Stokastik Matriks Fitur Biner." },
  { "en": "Apa Fungsi Algoritma Dantzig-Wolfe Decomposition?", "id": "Algoritma Pemrograman Linear Terstruktur." },
  { "en": "Apa Hasil Dari Algoritma Benders Decomposition?", "id": "Teknik Optimasi Untuk Masalah Terstruktur." },
  { "en": "Apa Fungsi Algoritma Cutting-Plane Method?", "id": "Metode Optimasi Untuk Fungsi Konveks." },
  { "en": "Apa Hasil Dari Algoritma Branch and Cut?", "id": "Kombinasi Branch and Bound Dan Cutting Plane." },
  { "en": "Apa Fungsi Algoritma Branch and Price?", "id": "Varian Branch and Bound Generasi Kolom." },
  { "en": "Apa Hasil Dari Algoritma Column Generation?", "id": "Algoritma Memecahkan Masalah Optimasi Besar." },
  { "en": "Apa Fungsi Algoritma Verlet Integration?", "id": "Integrasi Numerik Persamaan Gerak Newton." },
  { "en": "Apa Hasil Dari Algoritma Runge-Kutta?", "id": "Keluarga Metode Iteratif Aproksimasi ODE." },
  { "en": "Apa Fungsi Algoritma Leapfrog Integration?", "id": "Metode Numerik Integrasi Persamaan Diferensial." },
  { "en": "Apa Hasil Dari Algoritma Euler Method?", "id": "Metode Numerik Orde Pertama Untuk ODE." },
  { "en": "Apa Fungsi Algoritma Finite State Machine (FSM)?", "id": "Model Komputasi Matematika." },
  { "en": "Apa Hasil Dari Algoritma Pushdown Automaton?", "id": "Otomat Hingga Dengan Memori Tumpukan." },
  { "en": "Apa Fungsi Algoritma Turing Machine?", "id": "Model Komputasi Yang Mendefinisikan Algoritma." },
  { "en": "Apa Hasil Dari Algoritma Cocke-Younger-Kasami (CYK)?", "id": "Algoritma Parsing Tata Bahasa Bebas Konteks." },
  { "en": "Apa Fungsi Algoritma Earley Parser?", "id": "Algoritma Parsing Semua Tata Bahasa Bebas Konteks." },
  { "en": "Apa Hasil Dari Algoritma Recursive Descent Parser?", "id": "Parser Top-Down Berbasis Panggilan Fungsi Rekursif." },
  { "en": "Apa Fungsi Algoritma Shannon-Fano Coding?", "id": "Teknik Untuk Membuat Kode Prefiks." },
  { "en": "Apa Hasil Dari Algoritma Adaptive Huffman Coding?", "id": "Pengkodean Huffman Adaptif Yang Memperbarui Pohon." },
  { "en": "Apa Fungsi Algoritma Range Coding?", "id": "Varian Arithmetic Coding Yang Lebih Efisien." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
