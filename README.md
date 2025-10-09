<html lang="tr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Şenol Özcan - Girişimcilik ve Tecrübe</title>
    
    <!-- Tailwind CSS --><script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Poppins --><link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Lucide Icons --><script src="https://unpkg.com/lucide@latest"></script>

    <style>
        body {
            font-family: 'Poppins', sans-serif;
            background-color: #FFFFFF;
            color: #001F3F; /* Koyu Lacivert */
        }
        .bg-navy { background-color: #001F3F; }
        .text-navy { color: #001F3F; }
        .bg-gold { background-color: #D4AF37; }
        .text-gold { color: #D4AF37; }
        .border-gold { border-color: #D4AF37; }

        /* Scroll animasyonu için */
        .reveal {
            position: relative;
            transform: translateY(100px);
            opacity: 0;
            transition: all 1s ease;
        }
        .reveal.active {
            transform: translateY(0px);
            opacity: 1;
        }
        
        /* Hero section video arka planı */
        .hero-video-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            z-index: -1;
        }
        #hero-video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .hero-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 31, 63, 0.6); /* Koyu lacivert %60 şeffaflık */
        }
        /* Modal Stilleri */
        .modal {
            transition: opacity 0.3s ease;
        }
        .video-modal-content {
            aspect-ratio: 16 / 9;
        }
    </style>
</head>
<body class="bg-white">

    <!-- Header / Navigasyon --><header id="header" class="bg-transparent fixed top-0 left-0 w-full z-50 transition-all duration-300">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div>
                <span class="text-white font-semibold text-sm md:text-base uppercase tracking-wider block">1938'den Günümüze Sektörde Lider</span>
                <span class="text-white text-sm md:text-base tracking-wide uppercase">DERİNSUDOĞA A.Ş</span>
            </div>
            <nav class="hidden md:flex space-x-6">
                <a href="#about" class="text-white hover:text-gold transition-colors">Ben Kimim?</a>
                <a href="#services" class="text-white hover:text-gold transition-colors">Hizmetlerimiz</a>
                <a href="#projects" class="text-white hover:text-gold transition-colors">Projelerim</a>
                <a href="#testimonials" class="text-white hover:text-gold transition-colors">Referanslar</a>
                <a href="#faq" class="text-white hover:text-gold transition-colors">SSS</a>
                <a href="#career" class="text-white hover:text-gold transition-colors">Kariyer</a>
                <a href="#blog" class="text-white hover:text-gold transition-colors">Yazılarım</a>
                <a href="#contact" class="text-white hover:text-gold transition-colors">İletişim</a>
            </nav>
            <button id="mobile-menu-button" class="md:hidden text-white">
                <i data-lucide="menu"></i>
            </button>
        </div>
        <!-- Mobil Menü --><div id="mobile-menu" class="hidden md:hidden bg-navy">
            <a href="#about" class="block text-center text-white py-2 hover:bg-gold hover:text-navy transition-colors">Ben Kimim?</a>
            <a href="#services" class="block text-center text-white py-2 hover:bg-gold hover:text-navy transition-colors">Hizmetlerimiz</a>
            <a href="#projects" class="block text-center text-white py-2 hover:bg-gold hover:text-navy transition-colors">Projelerim</a>
            <a href="#testimonials" class="block text-center text-white py-2 hover:bg-gold hover:text-navy transition-colors">Referanslar</a>
            <a href="#faq" class="block text-center text-white py-2 hover:bg-gold hover:text-navy transition-colors">SSS</a>
            <a href="#career" class="block text-center text-white py-2 hover:bg-gold hover:text-navy transition-colors">Kariyer</a>
            <a href="#blog" class="block text-center text-white py-2 hover:bg-gold hover:text-navy transition-colors">Yazılarım</a>
            <a href="#contact" class="block text-center text-white py-2 hover:bg-gold hover:text-navy transition-colors">İletişim</a>
        </div>
    </header>

    <!-- Ana Sayfa (Hero Section) --><section id="home" class="h-screen w-full relative flex items-center justify-center text-white text-center">
        <div class="hero-video-container">
            <!-- Arka plan olarak video yerine görsel kullanıldı. İstenirse video eklenebilir. --><img src="https://images.unsplash.com/photo-1542370285-b8eb8317691c?q=80&w=2070&auto=format&fit=crop" 
                 alt="Şehir silüeti"
                 class="w-full h-full object-cover">
        </div>
        <div class="hero-overlay"></div>
        <div class="relative z-10 px-4">
            <h1 class="font-bold leading-tight mb-4">
                <span class="block text-5xl md:text-7xl uppercase">Şenol Özcan</span>
                <span class="block text-gold text-3xl md:text-5xl mt-2">Girişimcilik ve Tecrübenin Buluşma Noktası</span>
            </h1>
            <p class="text-lg md:text-xl max-w-3xl mx-auto mb-8">
                İnşaattan yatırıma, fikirden başarıya... Deneyimle büyüyen bir vizyon.
            </p>
        </div>
    </section>

    <!-- Ben Kimim Bölümü --><section id="about" class="py-20 bg-gray-50">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12 reveal">
                <h2 class="text-4xl font-bold text-navy">Ben Kimim?</h2>
                <div class="w-24 h-1 bg-gold mx-auto mt-4"></div>
            </div>
            <div class="flex flex-col md:flex-row items-center gap-12">
                <div class="w-full text-lg text-gray-700 space-y-4 reveal">
                    <p>Merhaba, ben Şenol Özcan. Yıllarımı inşaat sektöründe, sağlam temeller atmaya ve vizyoner projeler geliştirmeye adadım. Müteahhitlik serüvenim, bana sadece binalar inşa etmeyi değil, aynı zamanda fikirleri hayata geçirme disiplinini, kriz anlarında çözüm üretme yeteneğini ve en önemlisi, insanlarla güvene dayalı ilişkiler kurmayı öğretti.</p>
                    <p>Ancak benim için girişimcilik, tek bir sektörle sınırlı kalmadı. İnşaat alanındaki tecrübelerimi, ekonomi, yatırım stratejileri, liderlik ve kişisel gelişim gibi farklı alanlarda edindiğim bilgilerle birleştirdim. Amacım, sahip olduğum bu bütüncül bakış açısını ve deneyimleri, yeni fikirlere ilham vermek ve geleceğin girişimcilerine yol göstermek için paylaşmaktır.</p>
                    <p>Bu platform, hem tamamladığım projelerin bir vitrini hem de bilgi ve tecrübelerimi paylaştığım bir köşe olarak tasarlandı. İster bir yatırım fırsatı arıyor olun, ister kendi girişimcilik yolculuğunuzda ilham arayın, burada size değer katacak bir şeyler bulacağınıza inanıyorum.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Hizmetlerimiz Bölümü --><section id="services" class="py-20 bg-white">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12 reveal">
                <h2 class="text-4xl font-bold text-navy">Hizmetlerimiz</h2>
                <div class="w-24 h-1 bg-gold mx-auto mt-4"></div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="text-center p-6 border-2 border-gray-100 rounded-lg hover:shadow-xl hover:border-gold transition-all duration-300 reveal">
                    <div class="inline-block p-4 bg-gold text-navy rounded-full mb-4">
                        <i data-lucide="key"></i>
                    </div>
                    <h3 class="text-xl font-bold text-navy mb-2">Anahtar Teslim Projeler</h3>
                    <p class="text-gray-600">Fikirden teslime kadar tüm inşaat süreçlerini sizin için yönetiyor, hayallerinizdeki projeleri gerçeğe dönüştürüyoruz.</p>
                </div>
                <div class="text-center p-6 border-2 border-gray-100 rounded-lg hover:shadow-xl hover:border-gold transition-all duration-300 reveal">
                    <div class="inline-block p-4 bg-gold text-navy rounded-full mb-4">
                        <i data-lucide="home"></i>
                    </div>
                    <h3 class="text-xl font-bold text-navy mb-2">Kentsel Dönüşüm Danışmanlığı</h3>
                    <p class="text-gray-600">Riskli yapılarınızı, modern ve güvenli yaşam alanlarına dönüştürmek için hukuki ve teknik süreçlerde size yol gösteriyoruz.</p>
                </div>
                <div class="text-center p-6 border-2 border-gray-100 rounded-lg hover:shadow-xl hover:border-gold transition-all duration-300 reveal">
                    <div class="inline-block p-4 bg-gold text-navy rounded-full mb-4">
                        <i data-lucide="clipboard-check"></i>
                    </div>
                    <h3 class="text-xl font-bold text-navy mb-2">Proje Yönetimi ve Kontrol</h3>
                    <p class="text-gray-600">Projelerinizin bütçe, zaman ve kalite hedeflerine uygun şekilde ilerlemesi için profesyonel yönetim hizmetleri sunuyoruz.</p>
                </div>
                <div class="text-center p-6 border-2 border-gray-100 rounded-lg hover:shadow-xl hover:border-gold transition-all duration-300 reveal">
                    <div class="inline-block p-4 bg-gold text-navy rounded-full mb-4">
                        <i data-lucide="trending-up"></i>
                    </div>
                    <h3 class="text-xl font-bold text-navy mb-2">Gayrimenkul Yatırım Danışmanlığı</h3>
                    <p class="text-gray-600">Piyasa analizleri ve tecrübelerimizle, en doğru ve kârlı gayrimenkul yatırımını yapmanız için size özel stratejiler geliştiriyoruz.</p>
                </div>
                <div class="text-center p-6 border-2 border-gray-100 rounded-lg hover:shadow-xl hover:border-gold transition-all duration-300 reveal">
                    <div class="inline-block p-4 bg-gold text-navy rounded-full mb-4">
                        <i data-lucide="pencil-ruler"></i>
                    </div>
                    <h3 class="text-xl font-bold text-navy mb-2">Mimari Tasarım ve Uygulama</h3>
                    <p class="text-gray-600">Estetik ve fonksiyonelliği bir araya getiren özgün mimari tasarımlar hazırlıyor ve uygulamasını titizlikle gerçekleştiriyoruz.</p>
                </div>
                <div class="text-center p-6 border-2 border-gray-100 rounded-lg hover:shadow-xl hover:border-gold transition-all duration-300 reveal">
                    <div class="inline-block p-4 bg-gold text-navy rounded-full mb-4">
                        <i data-lucide="building"></i>
                    </div>
                    <h3 class="text-xl font-bold text-navy mb-2">Gayrimenkul Geliştirme</h3>
                    <p class="text-gray-600">Arsa aşamasından başlayarak, lokasyonun potansiyelini en üst düzeye çıkaran, katma değeri yüksek projeler geliştiriyoruz.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Projelerim Bölümü --><section id="projects" class="py-20 bg-gray-50">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12 reveal">
                <h2 class="text-4xl font-bold text-navy">Projelerim</h2>
                <div class="w-24 h-1 bg-gold mx-auto mt-4"></div>
            </div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- YENİ PROJE KARTI --><div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:-translate-y-2 transition-transform duration-300 reveal">
                    <img src="https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?q=80&w=2070&auto=format&fit=crop" alt="Mahmutşevket Paşa Mahallesi Özcan İnşaat" class="w-full h-56 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="text-xl font-semibold text-navy pr-2">Özcan İnşaat - Mahmutşevket Paşa</h3>
                            <span class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-sky-600 bg-sky-200 whitespace-nowrap">Devam Ediyor</span>
                        </div>
                        <p class="text-gray-600 mb-4 text-sm">İstanbul Şişli'nin kalbinde, kentsel dönüşüm kapsamında modern ve güvenli bir yaşam alanı inşa ediliyor. Aileler için ideal bir yatırım.</p>
                        <button data-project-id="7" class="project-details-btn text-gold font-semibold hover:underline">Detaylar →</button>
                    </div>
                </div>
                <!-- Proje Kartı 1 --><div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:-translate-y-2 transition-transform duration-300 reveal">
                    <img src="https://images.unsplash.com/photo-1580587771525-78b9dba3b914?q=80&w=1974&auto=format&fit=crop" alt="Amasya Yeşil Vadi Konakları" class="w-full h-56 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="text-xl font-semibold text-navy pr-2">Amasya Yeşil Vadi Konakları</h3>
                            <span class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-emerald-600 bg-emerald-200 whitespace-nowrap">Tamamlandı</span>
                        </div>
                        <p class="text-gray-600 mb-4 text-sm">Amasya'nın tarihi dokusuyla modern mimariyi birleştiren, 120 dairelik lüks konut projesi. Yeşil alanları ve sosyal donatıları ile aileler için huzurlu bir yaşam sunuyor.</p>
                        <button data-project-id="1" class="project-details-btn text-gold font-semibold hover:underline">Detaylar →</button>
                    </div>
                </div>
                <!-- Proje Kartı 3 --><div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:-translate-y-2 transition-transform duration-300 reveal">
                    <img src="https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=2070&auto=format&fit=crop" alt="Merzifon Modern Sanayi Sitesi" class="w-full h-56 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="text-xl font-semibold text-navy pr-2">Merzifon Modern Sanayi Sitesi</h3>
                            <span class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-sky-600 bg-sky-200 whitespace-nowrap">Devam Ediyor</span>
                        </div>
                        <p class="text-gray-600 mb-4 text-sm">KOBİ'ler için tasarlanmış, toplam 80 adet atölye ve dükkandan oluşan, altyapısı tamamlanmış modern sanayi sitesi projesi.</p>
                        <button data-project-id="3" class="project-details-btn text-gold font-semibold hover:underline">Detaylar →</button>
                    </div>
                </div>
                 <!-- Diğer Proje Kartları --><div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:-translate-y-2 transition-transform duration-300 reveal">
                    <img src="https://images.unsplash.com/photo-1480074568708-e7b720bb3f09?q=80&w=2070&auto=format&fit=crop" alt="Yalıboyu Konakları Restorasyonu" class="w-full h-56 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="text-xl font-semibold text-navy pr-2">Yalıboyu Konakları Restorasyonu</h3>
                             <span class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-emerald-600 bg-emerald-200 whitespace-nowrap">Tamamlandı</span>
                        </div>
                        <p class="text-gray-600 mb-4 text-sm">Amasya'nın simgesi olan tarihi Yalıboyu Evleri'nden üç tanesinin aslına uygun olarak restore edilerek butik otele dönüştürülmesi projesi.</p>
                        <button data-project-id="4" class="project-details-btn text-gold font-semibold hover:underline">Detaylar →</button>
                    </div>
                </div>
                <div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:-translate-y-2 transition-transform duration-300 reveal">
                    <img src="https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?q=80&w=2070&auto=format&fit=crop" alt="Gümüşhacıköy İş ve Yaşam Merkezi" class="w-full h-56 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="text-xl font-semibold text-navy pr-2">Gümüşhacıköy İş ve Yaşam Merkezi</h3>
                            <span class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-sky-600 bg-sky-200 whitespace-nowrap">Devam Ediyor</span>
                        </div>
                        <p class="text-gray-600 mb-4 text-sm">İlçe merkezinde, altında dükkanlar, üst katlarında ise modern ofis ve konutların bulunduğu karma kullanım konseptli bir proje.</p>
                        <button data-project-id="5" class="project-details-btn text-gold font-semibold hover:underline">Detaylar →</button>
                    </div>
                </div>
                <div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:-translate-y-2 transition-transform duration-300 reveal">
                    <img src="https://images.unsplash.com/photo-1613977257365-aaae5a9817ff?q=80&w=1974&auto=format&fit=crop" alt="Çorum Eko-Turizm Çiftliği" class="w-full h-56 object-cover">
                    <div class="p-6">
                         <div class="flex justify-between items-start mb-2">
                            <h3 class="text-xl font-semibold text-navy pr-2">Çorum Eko-Turizm Çiftliği</h3>
                            <span class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-amber-600 bg-amber-200 whitespace-nowrap">Planlama</span>
                        </div>
                        <p class="text-gray-600 mb-4 text-sm">Sürdürülebilir tarım ve turizmi bir araya getiren, bungalov evler ve organik tarım alanlarından oluşan yenilikçi bir eko-turizm tesisi.</p>
                        <button data-project-id="6" class="project-details-btn text-gold font-semibold hover:underline">Detaylar →</button>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Müşteri Yorumları Bölümü --><section id="testimonials" class="py-20 bg-white">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12 reveal">
                <h2 class="text-4xl font-bold text-navy">Müşteri Yorumları</h2>
                <div class="w-24 h-1 bg-gold mx-auto mt-4"></div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="bg-gray-50 p-8 rounded-lg shadow-lg reveal">
                    <p class="text-gray-600 italic mb-4">"Kentsel dönüşüm sürecinde başından sonuna kadar bize verdikleri destek ve şeffaf iletişimleri için minnettarız. Yeni evimiz hem çok güvenli hem de çok modern."</p>
                    <div class="flex items-center">
                        <img class="w-12 h-12 rounded-full mr-4" src="https://placehold.co/100x100/E2E8F0/4A5568?text=A.Y." alt="Avatar">
                        <div>
                            <p class="font-bold text-navy">Ahmet Yılmaz</p>
                            <p class="text-sm text-gray-500">Mahmutşevket Paşa Projesi</p>
                        </div>
                    </div>
                </div>
                <div class="bg-gray-50 p-8 rounded-lg shadow-lg reveal">
                    <p class="text-gray-600 italic mb-4">"DERİNSUDOĞA A.Ş, söz verdiği tarihte ve kalitede projemizi teslim etti. Profesyonel ekipleri sayesinde tüm süreç sorunsuz ilerledi. Kesinlikle tavsiye ederim."</p>
                    <div class="flex items-center">
                        <img class="w-12 h-12 rounded-full mr-4" src="https://placehold.co/100x100/E2E8F0/4A5568?text=F.K." alt="Avatar">
                        <div>
                            <p class="font-bold text-navy">Fatma Kaya</p>
                            <p class="text-sm text-gray-500">Yeşil Vadi Konakları</p>
                        </div>
                    </div>
                </div>
                <div class="bg-gray-50 p-8 rounded-lg shadow-lg reveal">
                    <p class="text-gray-600 italic mb-4">"Sanayi sitemizdeki yeni dükkanımız için yaptıkları yatırım, işimizi büyütmemizde kilit rol oynadı. Modern ve kullanışlı bir iş yeri oldu."</p>
                    <div class="flex items-center">
                        <img class="w-12 h-12 rounded-full mr-4" src="https://placehold.co/100x100/E2E8F0/4A5568?text=M.D." alt="Avatar">
                        <div>
                            <p class="font-bold text-navy">Mustafa Demir</p>
                            <p class="text-sm text-gray-500">Merzifon Sanayi Sitesi</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- YENİ: Sıkça Sorulan Sorular (SSS) Bölümü --><section id="faq" class="py-20 bg-gray-50">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12 reveal">
                <h2 class="text-4xl font-bold text-navy">Sıkça Sorulan Sorular</h2>
                <div class="w-24 h-1 bg-gold mx-auto mt-4"></div>
            </div>
            <div class="max-w-3xl mx-auto space-y-4">
                <div class="faq-item bg-white border border-gray-200 rounded-lg reveal">
                    <button class="faq-question flex justify-between items-center w-full p-5 text-left font-semibold text-navy text-lg">
                        <span>Kentsel dönüşüm süreci nasıl işliyor?</span>
                        <i data-lucide="chevron-down" class="transition-transform duration-300"></i>
                    </button>
                    <div class="faq-answer max-h-0 overflow-hidden transition-all duration-500 ease-in-out">
                        <p class="p-5 pt-0 text-gray-600">Süreç, binanızın risk tespitiyle başlar. Anlaşma sağlanan mülk sahipleriyle sözleşmeler imzalanır, ardından tahliye ve yıkım işlemleri gerçekleştirilir. Son olarak, modern ve güvenli yeni binanızın inşaatına başlanır. Tüm bu hukuki ve teknik süreçlerde size rehberlik ediyoruz.</p>
                    </div>
                </div>
                 <div class="faq-item bg-white border border-gray-200 rounded-lg reveal">
                    <button class="faq-question flex justify-between items-center w-full p-5 text-left font-semibold text-navy text-lg">
                        <span>Yatırım için hangi bölgeleri öneriyorsunuz?</span>
                        <i data-lucide="chevron-down" class="transition-transform duration-300"></i>
                    </button>
                    <div class="faq-answer max-h-0 overflow-hidden transition-all duration-500 ease-in-out">
                        <p class="p-5 pt-0 text-gray-600">Yatırım tavsiyelerimiz, bütçeniz ve beklentilerinize göre kişiselleştirilir. Genellikle gelişim potansiyeli yüksek, ulaşım akslarına yakın ve kentsel dönüşümün yoğunlaştığı bölgeleri önceliklendiriyoruz. Detaylı analiz için bizimle iletişime geçebilirsiniz.</p>
                    </div>
                </div>
                 <div class="faq-item bg-white border border-gray-200 rounded-lg reveal">
                    <button class="faq-question flex justify-between items-center w-full p-5 text-left font-semibold text-navy text-lg">
                        <span>Projelerinizde kullanılan malzemelerin kalitesi nedir?</span>
                        <i data-lucide="chevron-down" class="transition-transform duration-300"></i>
                    </button>
                    <div class="faq-answer max-h-0 overflow-hidden transition-all duration-500 ease-in-out">
                        <p class="p-5 pt-0 text-gray-600">Tüm projelerimizde, TSE standartlarına uygun, A sınıfı ve uzun ömürlü malzemeler kullanmayı taahhüt ediyoruz. Kalite, güvenliğin ve konforun temelidir ve bu konuda asla taviz vermiyoruz.</p>
                    </div>
                </div>
                <div class="faq-item bg-white border border-gray-200 rounded-lg reveal">
                    <button class="faq-question flex justify-between items-center w-full p-5 text-left font-semibold text-navy text-lg">
                        <span>Ödeme seçenekleri ve kredi olanakları hakkında bilgi alabilir miyim?</span>
                        <i data-lucide="chevron-down" class="transition-transform duration-300"></i>
                    </button>
                    <div class="faq-answer max-h-0 overflow-hidden transition-all duration-500 ease-in-out">
                        <p class="p-5 pt-0 text-gray-600">Projelerimize özel olarak kişiye özel ödeme planları sunuyoruz. Ayrıca, anlaşmalı olduğumuz bankalar aracılığıyla avantajlı faiz oranlarıyla konut kredisi kullanma imkanı sağlıyoruz. Size en uygun çözümü bulmak için satış ofisimize bekleriz.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Kariyer Bölümü --><section id="career" class="py-20 bg-white">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12 reveal">
                <h2 class="text-4xl font-bold text-navy">Kariyer</h2>
                <div class="w-24 h-1 bg-gold mx-auto mt-4"></div>
            </div>
            <div class="max-w-4xl mx-auto text-center">
                <p class="text-lg text-gray-700 mb-8 reveal">DERİNSUDOĞA A.Ş olarak, başarımızın arkasındaki en büyük gücün yetenekli ve tutkulu ekibimiz olduğuna inanıyoruz. Sürekli öğrenmeyi, gelişimi ve yeniliği destekleyen bir çalışma ortamı sunuyoruz. Siz de bu dinamik ailenin bir parçası olmak isterseniz, açık pozisyonlarımızı inceleyebilir veya genel başvuru yapabilirsiniz.</p>
                
                <div class="text-left bg-gray-50 p-8 rounded-lg shadow-lg mb-8 reveal">
                    <h3 class="text-2xl font-bold text-navy mb-6">Açık Pozisyonlar</h3>
                    <div class="space-y-4">
                        <div class="flex justify-between items-center pb-4 border-b">
                            <div>
                                <h4 class="font-semibold text-lg text-navy">Proje Müdürü</h4>
                                <p class="text-gray-600">Amasya / Merkez Ofis</p>
                            </div>
                            <a href="#contact" class="bg-gold text-navy font-semibold py-2 px-4 rounded-lg hover:bg-yellow-400 transition-colors">Başvur</a>
                        </div>
                        <div class="flex justify-between items-center pb-4 border-b">
                             <div>
                                <h4 class="font-semibold text-lg text-navy">Şantiye Şefi</h4>
                                <p class="text-gray-600">İstanbul / Şişli Projesi</p>
                            </div>
                            <a href="#contact" class="bg-gold text-navy font-semibold py-2 px-4 rounded-lg hover:bg-yellow-400 transition-colors">Başvur</a>
                        </div>
                         <div class="flex justify-between items-center">
                             <div>
                                <h4 class="font-semibold text-lg text-navy">Satış Danışmanı</h4>
                                <p class="text-gray-600">Amasya / Merkez Ofis</p>
                            </div>
                            <a href="#contact" class="bg-gold text-navy font-semibold py-2 px-4 rounded-lg hover:bg-yellow-400 transition-colors">Başvur</a>
                        </div>
                    </div>
                </div>

                <div class="reveal">
                    <p class="text-gray-700 mb-4">Size uygun bir pozisyon bulamadınız mı?</p>
                    <a href="mailto:ik@derinsudoga.com.tr" class="bg-navy text-white font-semibold py-3 px-8 rounded-lg hover:bg-gray-800 transition-colors text-lg">Genel Başvuru Yap</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Yazılarım / Bilgi Köşesi --><section id="blog" class="py-20 bg-gray-50">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12 reveal">
                <h2 class="text-4xl font-bold text-navy">Yazılarım / Bilgi Köşesi</h2>
                <div class="w-24 h-1 bg-gold mx-auto mt-4"></div>
            </div>
            <div class="max-w-4xl mx-auto space-y-8">
                <!-- Blog Yazısı 1 --><div class="bg-white p-6 rounded-lg shadow-md flex items-start gap-6 hover:shadow-xl transition-shadow reveal">
                    <div class="text-gold bg-navy p-3 rounded-full"><i data-lucide="lightbulb"></i></div>
                    <div>
                        <h3 class="text-2xl font-semibold text-navy mb-2">Girişimcilikte İlk Adım: Fikirden Eyleme Nasıl Geçilir?</h3>
                        <p class="text-gray-600 mb-3">Harika bir fikre sahip olmak yeterli değil. Onu hayata geçirmek için gereken adımları ve stratejileri bu yazıda bulabilirsiniz.</p>
                        <button data-post-id="1" class="blog-details-btn font-semibold text-gold hover:underline">Okumaya devam et...</button>
                    </div>
                </div>
                <!-- Blog Yazısı 2 --><div class="bg-white p-6 rounded-lg shadow-md flex items-start gap-6 hover:shadow-xl transition-shadow reveal">
                    <div class="text-gold bg-navy p-3 rounded-full"><i data-lucide="line-chart"></i></div>
                    <div>
                        <h3 class="text-2xl font-semibold text-navy mb-2">Ekonomik Dalgalanmalarda Yatırımlarınızı Nasıl Korursunuz?</h3>
                        <p class="text-gray-600 mb-3">Piyasalardaki belirsizlikler karşısında doğru yatırım kararları almak, riskleri minimize etmek ve fırsatları görmek için ipuçları.</p>
                        <button data-post-id="2" class="blog-details-btn font-semibold text-gold hover:underline">Okumaya devam et...</button>
                    </div>
                </div>
                <!-- Blog Yazısı 3 --><div class="bg-white p-6 rounded-lg shadow-md flex items-start gap-6 hover:shadow-xl transition-shadow reveal">
                    <div class="text-gold bg-navy p-3 rounded-full"><i data-lucide="gem"></i></div>
                    <div>
                        <h3 class="text-2xl font-semibold text-navy mb-2">Liderlik Sadece Yönetmek Değildir: İlham Vermenin Gücü</h3>
                        <p class="text-gray-600 mb-3">İyi bir lider, ekibini hedeflere ulaştıran kişidir. Gerçek lider ise onlara ilham vererek potenjellerini ortaya çıkarır.</p>
                        <button data-post-id="3" class="blog-details-btn font-semibold text-gold hover:underline">Okumaya devam et...</button>
                    </div>
                </div>
                 <!-- Blog Yazısı 4 --><div class="bg-white p-6 rounded-lg shadow-md flex items-start gap-6 hover:shadow-xl transition-shadow reveal">
                    <div class="text-gold bg-navy p-3 rounded-full"><i data-lucide="building-2"></i></div>
                    <div>
                        <h3 class="text-2xl font-semibold text-navy mb-2">İnşaat Sektöründe Başarının 5 Altın Kuralı</h3>
                        <p class="text-gray-600 mb-3">Yılların tecrübesiyle sabit: Proje yönetiminden müşteri ilişkilerine, sektörde fark yaratan temel prensipler.</p>
                        <button data-post-id="4" class="blog-details-btn font-semibold text-gold hover:underline">Okumaya devam et...</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- İletişim Bölümü --><section id="contact" class="py-20 bg-white relative">
        <div class="absolute inset-0 bg-fixed" style="background-image: url('https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?q=80&w=1974&auto=format&fit=crop'); opacity: 0.05; background-position: center;"></div>
        <div class="container mx-auto px-6 relative z-10">
            <div class="text-center mb-12 reveal">
                <h2 class="text-4xl font-bold text-navy">İletişim</h2>
                <div class="w-24 h-1 bg-gold mx-auto mt-4"></div>
            </div>
            <div class="max-w-2xl mx-auto bg-white p-8 rounded-lg shadow-2xl reveal">
                <form action="#" method="POST">
                    <div class="mb-5">
                        <label for="name" class="block mb-2 text-sm font-medium text-gray-900">Ad Soyad</label>
                        <input type="text" id="name" class="bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-gold focus:border-gold block w-full p-2.5" placeholder="Adınız ve Soyadınız" required>
                    </div>
                    <div class="mb-5">
                        <label for="email" class="block mb-2 text-sm font-medium text-gray-900">E-posta</label>
                        <input type="email" id="email" class="bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-gold focus:border-gold block w-full p-2.5" placeholder="email@adresiniz.com" required>
                    </div>
                    <div class="mb-5">
                        <label for="message" class="block mb-2 text-sm font-medium text-gray-900">Mesajınız</label>
                        <textarea id="message" rows="4" class="block p-2.5 w-full text-sm text-gray-900 bg-gray-50 rounded-lg border border-gray-300 focus:ring-gold focus:border-gold" placeholder="Mesajınızı buraya yazın..."></textarea>
                    </div>
                    <button type="submit" class="w-full text-navy bg-gold hover:bg-yellow-400 focus:ring-4 focus:outline-none focus:ring-yellow-300 font-medium rounded-lg text-sm px-5 py-3 text-center transition-colors">Mesajı Gönder</button>
                </form>
                <div class="text-center mt-8">
                    <p class="text-navy mb-4">Sosyal Medyada Takip Edin</p>
                    <div class="flex justify-center space-x-6">
                        <a href="#" class="text-gray-500 hover:text-navy transition-colors"><i data-lucide="linkedin" class="w-8 h-8"></i></a>
                        <a href="#" class="text-gray-500 hover:text-navy transition-colors"><i data-lucide="youtube" class="w-8 h-8"></i></a>
                        <a href="#" class="text-gray-500 hover:text-navy transition-colors"><i data-lucide="instagram" class="w-8 h-8"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer --><footer class="bg-navy text-white py-6">
        <div class="container mx-auto px-6 text-center">
            <p>&copy; 2025 Şenol Özcan | Tüm Hakları Saklıdır.</p>
        </div>
    </footer>

    <!-- Proje Detay Modalı -->
    <div id="project-modal" class="modal fixed inset-0 bg-black bg-opacity-70 z-50 flex justify-center items-center p-4 hidden opacity-0">
        <div id="modal-content" class="bg-white rounded-lg shadow-2xl w-full max-w-3xl max-h-[90vh] overflow-y-auto transform scale-95 transition-transform duration-300">
            <!-- Modal İçeriği Javascript ile doldurulacak -->
        </div>
    </div>


    <script>
        // Lucide ikonlarını başlat
        lucide.createIcons();

        // Proje Verileri
        const projectsData = {
            "7": {
                title: "Özcan İnşaat - Mahmutşevket Paşa",
                image: "https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?q=80&w=2070&auto=format&fit=crop",
                status: "Devam Ediyor",
                statusColor: "sky",
                longDescription: "İstanbul'un merkezi lokasyonlarından Şişli, Mahmutşevket Paşa Mahallesi'nde kentsel dönüşüm vizyonuyla hayata geçirilen projemiz, modern mimarisi ve yüksek inşaat kalitesiyle öne çıkmaktadır. Deprem yönetmeliğine uygun, sağlam ve güvenli yapılar sunan projemiz, hem yatırımcılar hem de oturum amaçlı alıcılar için kaçırılmayacak bir fırsattır.",
                details: {
                    "Konum": "İstanbul, Şişli, Mahmutşevket Paşa Mah.",
                    "Proje Tipi": "Kentsel Dönüşüm Konut Projesi",
                    "Daire Sayısı": "40",
                    "Proje Durumu": "İnşaat Devam Ediyor",
                    "Tahmini Bitiş": "2026 Sonu",
                }
            },
            "1": {
                title: "Amasya Yeşil Vadi Konakları",
                image: "https://images.unsplash.com/photo-1580587771525-78b9dba3b914?q=80&w=1974&auto=format&fit=crop",
                status: "Tamamlandı",
                statusColor: "emerald",
                longDescription: "Amasya'nın gelişen yüzü olan Yeşil Vadi'de, modern yaşamın tüm gereksinimlerini karşılayan bu proje, 4 blok ve 120 daireden oluşmaktadır. Geniş peyzaj alanları, çocuk oyun parkları, kapalı otopark ve 7/24 güvenlik hizmetleri ile sakinlerine ayrıcalıklı bir yaşam sunmaktadır. Proje, şehrin ana arterlerine yakınlığı ile de ulaşım kolaylığı sağlamaktadır.",
                details: {
                    "Konum": "Amasya, Merkez",
                    "Proje Alanı": "15.000 m²",
                    "Daire Sayısı": "120",
                    "Başlangıç Tarihi": "Mart 2022",
                    "Bitiş Tarihi": "Aralık 2023",
                }
            },
            "3": {
                title: "Merzifon Modern Sanayi Sitesi",
                image: "https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=2070&auto=format&fit=crop",
                status: "Devam Ediyor",
                statusColor: "sky",
                longDescription: "Merzifon'un sanayi potansiyelini desteklemek amacıyla geliştirilen bu proje, farklı büyüklüklerde 80 adet atölye ve dükkan içermektedir. KOBİ'lerin üretim ve depolama ihtiyaçları göz önünde bulundurularak tasarlanan site, modern altyapısı, geniş yolları ve ortak sosyal alanları ile bölge esnafına çağdaş bir çalışma ortamı sunmayı hedeflemektedir.",
                details: {
                    "Konum": "Amasya, Merzifon",
                    "Dükkan Sayısı": "80",
                    "Proje Durumu": "İnşaat %70 seviyesinde",
                    "Tahmini Bitiş": "2026 Ortası",
                    "Özellikler": "Geniş otopark, güvenlik, fiber altyapı",
                }
            },
            "4": {
                title: "Yalıboyu Konakları Restorasyonu",
                image: "https://images.unsplash.com/photo-1480074568708-e7b720bb3f09?q=80&w=2070&auto=format&fit=crop",
                status: "Tamamlandı",
                statusColor: "emerald",
                longDescription: "Amasya'nın kültürel mirası olan tarihi Yalıboyu Evleri'nden üç tanesi, bu proje kapsamında aslına sadık kalınarak titizlikle restore edilmiştir. Geleneksel ahda p işçiliği ve mimari özellikler korunarak modern konforla birleştirilen konaklar, butik otel olarak turizme kazandırılmıştır. Bu proje, şehrin tarihi dokusunun korunmasına yönelik önemli bir adımdır.",
                details: {
                    "Konum": "Amasya, Yalıboyu",
                    "Proje Tipi": "Restorasyon ve Butik Otel",
                    "Oda Sayısı": "Toplam 25",
                    "Restorasyon Süresi": "18 Ay",
                    "Hizmete Açılış": "Mayıs 2024",
                }
            },
            "5": {
                title: "Gümüşhacıköy İş ve Yaşam Merkezi",
                image: "https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?q=80&w=2070&auto=format&fit=crop",
                status: "Devam Ediyor",
                statusColor: "sky",
                longDescription: "Gümüşhacıköy ilçe merkezinin çehresini değiştirecek olan bu karma kullanım projesi, zemin katlarda ticari dükkanlar, üst katlarda ise modern ve ferah ofisler ile 1+1 ve 2+1 konseptli konutlardan oluşmaktadır. Proje, hem bir ticaret merkezi hem de konforlu bir yaşam alanı olarak tasarlanmıştır.",
                details: {
                    "Konum": "Amasya, Gümüşhacıköy",
                    "Proje Tipi": "Karma Kullanım (Dükkan + Ofis + Konut)",
                    "Bağımsız Bölüm": "45 Adet",
                    "Proje Durumu": "Temel ve kaba inşaat tamamlandı",
                    "Tahmini Bitiş": "2026 Sonu",
                }
            },
            "6": {
                title: "Çorum Eko-Turizm Çiftliği",
                image: "https://images.unsplash.com/photo-1613977257365-aaae5a9817ff?q=80&w=1974&auto=format&fit=crop",
                status: "Planlama",
                statusColor: "amber",
                longDescription: "Doğal yaşam ve sürdürülebilirlik ilkeleri üzerine kurulu bu vizyoner proje, Çorum'un verimli arazilerinde hayata geçirilecektir. Proje kapsamında, organik tarım alanları, hayvan çiftliği, yöresel ürünlerin satılacağı bir pazar yeri ve misafirlerin konaklayabileceği ahda p bungalov evler yer alacaktır. Amaç, hem yerel ekonomiyi desteklemek hem de doğa ile iç içe bir tatil deneyimi sunmaktır.",
                details: {
                    "Konum": "Çorum",
                    "Proje Tipi": "Eko-Turizm Tesisi",
                    "Arazi Büyüklüğü": "120.000 m²",
                    "Planlananlar": "Organik tarım, hayvan çiftliği, konaklama",
                    "Proje Durumu": "Arazi alımı ve konsept tasarımı tamamlandı.",
                }
            }
        };

        // Blog Yazısı Verileri
        const blogPostsData = {
            "1": {
                title: "Girişimcilikte İlk Adım: Fikirden Eyleme Nasıl Geçilir?",
                content: `<p class="mb-4">Birçok parlak fikir, eyleme geçirilmediği için potansiyeline asla ulaşamaz. Girişimcilik yolculuğunun en zorlu kısmı genellikle ilk adımı atmaktır. Peki, bir fikri somut bir işe dönüştürmek için nereden başlamalı?</p>
                          <p class="mb-4"><b>1. Pazar Araştırması Yapın:</b> Fikrinizin piyasada bir karşılığı var mı? Hedef kitleniz kim? Rakipleriniz ne yapıyor? Bu soruların cevapları, yol haritanızı belirlemenize yardımcı olacaktır.</p>
                          <p class="mb-4"><b>2. İş Planı Oluşturun:</b> Finansal hedefleriniz, pazarlama stratejiniz ve operasyonel süreçleriniz gibi konuları içeren detaylı bir iş planı, hem size yol gösterir hem de potansiyel yatırımcıları ikna etmenizi sağlar.</p>
                          <p class="mb-4"><b>3. Minimum Uygulanabilir Ürün (MVP) Geliştirin:</b> Mükemmel ürünü beklemek yerine, temel özellikleri barındıran bir versiyonla piyasaya çıkın. Bu, size gerçek kullanıcı geri bildirimi toplama ve ürününüzü bu geri bildirimlere göre geliştirme fırsatı sunar.</p>
                          <p>Unutmayın, en uzun yolculuklar bile tek bir adımla başlar. Cesur olun ve fikrinize inanın.</p>`
            },
            "2": {
                title: "Ekonomik Dalgalanmalarda Yatırımlarınızı Nasıl Korursunuz?",
                content: `<p class="mb-4">Ekonomik belirsizlik dönemleri, yatırımcılar için endişe verici olabilir. Ancak doğru stratejilerle, bu dalgalanmalardan en az hasarla çıkmak ve hatta fırsatlar yaratmak mümkündür.</p>
                          <p class="mb-4"><b>1. Portföyünüzü Çeşitlendirin:</b> "Bütün yumurtaları aynı sepete koymayın" ilkesi burada devreye girer. Yatırımlarınızı farklı varlık sınıflarına (gayrimenkul, döviz, hisse senedi vb.) dağıtarak riski azaltabilirsiniz.</p>
                          <p class="mb-4"><b>2. Uzun Vadeli Düşünün:</b> Kısa vadeli panik satışları genellikle en büyük hatalardandır. Yatırım hedeflerinizi hatırlayın ve piyasanın uzun vadede toparlanma eğiliminde olduğunu unutmayın.</p>
                          <p class="mb-4"><b>3. Nakit Akışını Güçlendirin:</b> Özellikle gayrimenkul gibi somut varlıklar, kriz dönemlerinde düzenli kira geliri sağlayarak nakit akışınızı güvence altına alabilir ve finansal esneklik sunar.</p>
                          <p>Soğukkanlı kalmak ve stratejik düşünmek, fırtınalı havalarda geminizi limana güvenle yanaştırmanızı sağlar.</p>`
            },
            "3": {
                title: "Liderlik Sadece Yönetmek Değildir: İlham Vermenin Gücü",
                content: `<p class="mb-4">Yöneticiler görevleri tamamlatır, liderler ise insanları hedeflere inanmaya teşvik eder. Gerçek liderlik, bir unvandan çok daha fazlasıdır; bir etki yaratma sanatıdır.</p>
                          <p class="mb-4"><b>1. Vizyon Sahibi Olun:</b> Ekibinize nereye gittiğinizi ve neden gittiğinizi net bir şekilde anlatın. Ortak bir vizyon, insanları bir amaç etrafında birleştirir.</p>
                          <p class="mb-4"><b>2. Empati Kurun ve Dinleyin:</b> Ekip üyelerinizin fikirlerine ve endişelerine değer verdiğinizi gösterin. Anlaşıldığını hisseden bir ekip, daha motive ve üretken olur.</p>
                          <p class="mb-4"><b>3. Yetki Verin ve Güvenin:</b> Mikro yönetimden kaçının. Ekibinize sorumluluk verin ve onlara güvendiğinizi hissettirin. Bu, hem onların gelişimini sağlar hem de sizin stratejik konulara odaklanmanıza olanak tanır.</p>
                          <p>Unutmayın, bir liderin en büyük başarısı, kendi yokluğunda bile işlerin mükemmel bir şekilde devam etmesini sağlayan bir kültür ve sistem inşa etmektir.</p>`
            },
            "4": {
                title: "İnşaat Sektöründe Başarının 5 Altın Kuralı",
                content: `<p class="mb-4">İnşaat, yüksek risk ve yüksek potansiyel barındıran karmaşık bir sektördür. Yılların tecrübesiyle gördüm ki, başarıyı getiren bazı temel prensipler asla değişmiyor.</p>
                          <p class="mb-4"><b>1. Doğru Lokasyon ve Proje:</b> Her şey doğru arsayı bulmak ve o lokasyonun ihtiyacına uygun bir proje geliştirmekle başlar. Pazar analizi bu aşamada hayati önem taşır.</p>
                          <p class="mb-4"><b>2. Sağlam Finansal Planlama:</b> Beklenmedik maliyetlere karşı her zaman bir B planınız olmalı. Nakit akışını doğru yönetmek, projenin hayatta kalması için kritiktir.</p>
                          <p class="mb-4"><b>3. Kaliteden Ödün Vermemek:</b> Hem malzeme seçiminde hem de işçilikte kaliteden ödün vermek, uzun vadede size daha pahalıya patlayacaktır. İtibarınız, inşa ettiğiniz binaların sağlamlığına bağlıdır.</p>
                          <p class="mb-4"><b>4. Etkin Proje Yönetimi:</b> Zamanında teslimat ve bütçeye sadakat, profesyonelliğin göstergesidir. İyi bir şantiye yönetimi ve tedarik zinciri, projenin başarısını doğrudan etkiler.</p>
                          <p class="mb-4"><b>5. Güçlü Müşteri İlişkileri:</b> Müşteri memnuniyeti en iyi reklamdır. Satış öncesi ve sonrası süreçlerde şeffaf ve güvene dayalı bir iletişim kurmak, sizi rakiplerinizden ayırır.</p>`
            }
        };


        // Mobil menü toggle
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Scroll'da Header rengini değiştirme
        const header = document.getElementById('header');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                header.classList.remove('bg-transparent');
                header.classList.add('bg-navy', 'shadow-lg');
            } else {
                header.classList.add('bg-transparent');
                header.classList.remove('bg-navy', 'shadow-lg');
            }
        });

        // Kaydırma (scroll) animasyonu
        function reveal() {
            var reveals = document.querySelectorAll('.reveal');
            for (var i = 0; i < reveals.length; i++) {
                var windowHeight = window.innerHeight;
                var elementTop = reveals[i].getBoundingClientRect().top;
                var elementVisible = 150;
                if (elementTop < windowHeight - elementVisible) {
                    reveals[i].classList.add('active');
                }
            }
        }
        window.addEventListener('scroll', reveal);
        // Sayfa ilk yüklendiğinde de kontrol et
        reveal();
        
        // Menü linklerine tıklandığında menüyü kapat
        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', () => {
                 mobileMenu.classList.add('hidden');
            });
        });

        // Modal İşlevselliği
        const modal = document.getElementById('project-modal');
        const modalContent = document.getElementById('modal-content');
        const projectDetailButtons = document.querySelectorAll('.project-details-btn');
        const blogDetailButtons = document.querySelectorAll('.blog-details-btn');
        const videoThumbnails = document.querySelectorAll('.video-thumbnail');

        const colorMap = {
            emerald: { text: 'text-emerald-800', bg: 'bg-emerald-100' },
            sky: { text: 'text-sky-800', bg: 'bg-sky-100' },
            amber: { text: 'text-amber-800', bg: 'bg-amber-100' }
        };

        const openProjectModal = (project) => {
            if (!project || !project.details) {
                console.error("Proje verisi veya detayları bulunamadı!", project);
                return;
            }
            const statusColors = colorMap[project.statusColor] || { text: 'text-gray-800', bg: 'bg-gray-100' };

            let detailsHtml = '';
            for (const [key, value] of Object.entries(project.details)) {
                detailsHtml += `
                    <div class="flex justify-between py-2 border-b">
                        <span class="font-semibold text-gray-600">${key}:</span>
                        <span class="text-gray-800">${value}</span>
                    </div>
                `;
            }

            modalContent.innerHTML = `
                <div class="relative">
                    <img src="${project.image}" alt="${project.title}" class="w-full h-64 object-cover rounded-t-lg">
                    <button id="modal-close-btn" class="absolute top-4 right-4 bg-white rounded-full p-2 hover:bg-gray-200 transition-colors">
                        <i data-lucide="x" class="w-6 h-6 text-navy"></i>
                    </button>
                </div>
                <div class="p-6 md:p-8">
                    <div class="flex justify-between items-start mb-3">
                        <h3 class="text-3xl font-bold text-navy pr-4">${project.title}</h3>
                        <span class="text-sm font-semibold inline-block py-1 px-3 uppercase rounded-full ${statusColors.text} ${statusColors.bg} whitespace-nowrap">${project.status}</span>
                    </div>
                    <p class="text-gray-700 mb-6">${project.longDescription}</p>
                    <h4 class="text-xl font-semibold text-navy mb-3">Proje Detayları</h4>
                    <div class="space-y-2 text-sm">
                        ${detailsHtml}
                    </div>
                </div>
            `;
            
            showModal();
        };

        const openBlogModal = (post) => {
             if (!post) {
                console.error("Yazı verisi bulunamadı!", post);
                return;
            }
            modalContent.innerHTML = `
                <div class="relative p-6 md:p-8">
                     <button id="modal-close-btn" class="absolute top-4 right-4 bg-gray-100 rounded-full p-2 hover:bg-gray-200 transition-colors">
                        <i data-lucide="x" class="w-6 h-6 text-navy"></i>
                    </button>
                    <h3 class="text-3xl font-bold text-navy pr-4 mb-4">${post.title}</h3>
                    <div class="text-gray-700 prose max-w-none">${post.content}</div>
                </div>
            `;
            showModal();
        }

        const openVideoModal = (videoId) => {
            modalContent.innerHTML = `
                <div class="relative video-modal-content w-full bg-black">
                    <button id="modal-close-btn" class="absolute -top-10 right-0 bg-transparent rounded-full p-2">
                        <i data-lucide="x" class="w-8 h-8 text-white"></i>
                    </button>
                    <iframe class="w-full h-full" src="https://www.youtube.com/embed/${videoId}?autoplay=1" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
                </div>
            `;
            showModal(true);
        };

        const showModal = (isVideo = false) => {
             // Yeni eklenen kapatma butonu için iconu tekrar oluştur
            lucide.createIcons();
            
            if (isVideo) {
                 modalContent.classList.add("bg-transparent", "shadow-none");
            } else {
                 modalContent.classList.remove("bg-transparent", "shadow-none");
            }

            modal.classList.remove('hidden');
            setTimeout(() => {
                modal.classList.remove('opacity-0');
                modalContent.classList.remove('scale-95');
                document.body.style.overflow = 'hidden'; // Arka plan kaymasını engelle
            }, 10);

            // Kapatma butonuna event listener ekle
            document.getElementById('modal-close-btn').addEventListener('click', closeModal);
        }

        const closeModal = () => {
            modal.classList.add('opacity-0');
            modalContent.classList.add('scale-95');
            document.body.style.overflow = ''; // Kaydırmayı geri aç
            setTimeout(() => {
                modal.classList.add('hidden');
                modalContent.innerHTML = ''; // Videonun arkada oynamasını engelle
            }, 300); // animasyonun bitmesini bekle
        };

        projectDetailButtons.forEach(button => {
            button.addEventListener('click', () => {
                const projectId = button.dataset.projectId;
                const projectData = projectsData[projectId];
                if (projectData) {
                    openProjectModal(projectData);
                }
            });
        });
        
        blogDetailButtons.forEach(button => {
            button.addEventListener('click', () => {
                const postId = button.dataset.postId;
                const postData = blogPostsData[postId];
                if (postData) {
                    openBlogModal(postData);
                }
            });
        });

        videoThumbnails.forEach(thumb => {
            thumb.addEventListener('click', () => {
                const videoId = thumb.dataset.videoId;
                if(videoId) {
                    openVideoModal(videoId);
                }
            });
        });

        // SSS (FAQ) Akordiyon İşlevselliği
        const faqItems = document.querySelectorAll('.faq-item');

        faqItems.forEach(item => {
            const question = item.querySelector('.faq-question');
            const answer = item.querySelector('.faq-answer');
            
            question.addEventListener('click', () => {
                const icon = question.querySelector('svg'); // Select the svg after it's created
                const isOpen = answer.style.maxHeight && answer.style.maxHeight !== '0px';

                // Close all other items for a classic accordion effect
                faqItems.forEach(otherItem => {
                    if (otherItem !== item) {
                        const otherAnswer = otherItem.querySelector('.faq-answer');
                        const otherIcon = otherItem.querySelector('.faq-question svg');
                        if (otherAnswer) {
                           otherAnswer.style.maxHeight = '0px';
                        }
                        if (otherIcon) {
                            otherIcon.classList.remove('rotate-180');
                        }
                    }
                });

                // Open or close the clicked item
                if (isOpen) {
                    answer.style.maxHeight = '0px';
                    if (icon) {
                       icon.classList.remove('rotate-180');
                    }
                } else {
                    answer.style.maxHeight = answer.scrollHeight + 'px';
                    if (icon) {
                       icon.classList.add('rotate-180');
                    }
                }
            });
        });

        // Dışarı tıklayınca kapat
        modal.addEventListener('click', (e) => {
            if (e.target === modal) {
                closeModal();
            }
        });

        // ESC tuşu ile kapat
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && !modal.classList.contains('hidden')) {
                closeModal();
            }
        });

    </script>
</body>
</html>

