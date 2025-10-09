<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Şenol Özcan - Girişimcilik ve Tecrübe</title>
    
    <!-- Tailwind CSS --><script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Montserrat --><link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Lucide Icons --><script src="https://unpkg.com/lucide@latest"></script>

    <style>
        body {
            font-family: 'Montserrat', sans-serif;
        }
        .content-panel {
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .nav-link.active {
            background-color: #f97316; /* Turuncu */
            color: white;
        }
        main::-webkit-scrollbar { width: 8px; }
        main::-webkit-scrollbar-track { background: #115e59; }
        main::-webkit-scrollbar-thumb { background: #f97316; border-radius: 4px; }
        .modal { transition: opacity 0.3s ease; }
        .video-modal-content { aspect-ratio: 16 / 9; }
    </style>
</head>
<body class="bg-slate-100">

    <div class="flex h-screen bg-white">
        <!-- Sol Navigasyon Paneli -->
        <aside class="w-1/4 bg-teal-900 text-white flex flex-col p-6 md:p-8 shadow-2xl">
            <div class="mb-12">
                <h2 class="text-xl font-bold uppercase tracking-wider">DERİNSUDOĞA A.Ş</h2>
                <p class="text-sm opacity-80">1938'den Günümüze Sektörde Lider</p>
            </div>
            
            <nav id="main-nav" class="flex flex-col space-y-3">
                <a href="#" data-target="home" class="nav-link active flex items-center space-x-3 p-3 rounded-lg hover:bg-orange-500 transition-colors">
                    <i data-lucide="home" class="w-5 h-5"></i><span>Ana Sayfa</span>
                </a>
                <a href="#" data-target="about" class="nav-link flex items-center space-x-3 p-3 rounded-lg hover:bg-orange-500 transition-colors">
                    <i data-lucide="user" class="w-5 h-5"></i><span>Ben Kimim?</span>
                </a>
                <a href="#" data-target="services" class="nav-link flex items-center space-x-3 p-3 rounded-lg hover:bg-orange-500 transition-colors">
                    <i data-lucide="briefcase" class="w-5 h-5"></i><span>Hizmetlerimiz</span>
                </a>
                <a href="#" data-target="projects" class="nav-link flex items-center space-x-3 p-3 rounded-lg hover:bg-orange-500 transition-colors">
                    <i data-lucide="building-2" class="w-5 h-5"></i><span>Projelerim</span>
                </a>
                <a href="#" data-target="testimonials" class="nav-link flex items-center space-x-3 p-3 rounded-lg hover:bg-orange-500 transition-colors">
                    <i data-lucide="thumbs-up" class="w-5 h-5"></i><span>Referanslar</span>
                </a>
                <a href="#" data-target="faq" class="nav-link flex items-center space-x-3 p-3 rounded-lg hover:bg-orange-500 transition-colors">
                    <i data-lucide="help-circle" class="w-5 h-5"></i><span>SSS</span>
                </a>
                <a href="#" data-target="career" class="nav-link flex items-center space-x-3 p-3 rounded-lg hover:bg-orange-500 transition-colors">
                    <i data-lucide="award" class="w-5 h-5"></i><span>Kariyer</span>
                </a>
                <a href="#" data-target="blog" class="nav-link flex items-center space-x-3 p-3 rounded-lg hover:bg-orange-500 transition-colors">
                    <i data-lucide="pen-square" class="w-5 h-5"></i><span>Yazılarım</span>
                </a>
                <a href="#" data-target="contact" class="nav-link flex items-center space-x-3 p-3 rounded-lg hover:bg-orange-500 transition-colors">
                    <i data-lucide="mail" class="w-5 h-5"></i><span>İletişim</span>
                </a>
            </nav>

            <div class="mt-auto text-center text-xs opacity-60">
                <p>&copy; 2025 Şenol Özcan</p>
                <p>Tüm Hakları Saklıdır.</p>
            </div>
        </aside>

        <!-- Sağ İçerik Paneli -->
        <main id="main-content" class="w-3/4 h-screen overflow-y-auto relative">
            
            <!-- Ana Sayfa (Hero) -->
            <div id="home" class="content-panel h-full flex flex-col justify-center items-center text-center text-white relative">
                <div class="absolute inset-0 bg-black z-0">
                    <img src="https://images.unsplash.com/photo-1542370285-b8eb8317691c?q=80&w=2070&auto=format&fit=crop" alt="Şehir Silüeti" class="w-full h-full object-cover opacity-50">
                </div>
                <div class="relative z-10 px-4">
                    <h1 class="font-bold leading-tight mb-4">
                        <span class="block text-5xl md:text-7xl uppercase">Şenol Özcan</span>
                        <span class="block text-orange-400 text-3xl md:text-5xl mt-2">Girişimcilik ve Tecrübenin Buluşma Noktası</span>
                    </h1>
                    <p class="text-lg md:text-xl max-w-3xl mx-auto mb-8">
                        İnşaattan yatırıma, fikirden başarıya... Deneyimle büyüyen bir vizyon.
                    </p>
                </div>
            </div>

            <!-- Diğer Bölümler -->
            <div id="about" class="content-panel hidden p-8 md:p-12">
                <h2 class="text-4xl font-bold text-teal-900">Ben Kimim?</h2>
                <div class="w-24 h-1 bg-orange-500 mt-4 mb-8"></div>
                <div class="text-lg text-slate-700 space-y-4">
                    <p>Merhaba, ben Şenol Özcan. Yıllarımı inşaat sektöründe, sağlam temeller atmaya ve vizyoner projeler geliştirmeye adadım. Müteahhitlik serüvenim, bana sadece binalar inşa etmeyi değil, aynı zamanda fikirleri hayata geçirme disiplinini, kriz anlarında çözüm üretme yeteneğini ve en önemlisi, insanlarla güvene dayalı ilişkiler kurmayı öğretti.</p>
                    <p>Ancak benim için girişimcilik, tek bir sektörle sınırlı kalmadı. İnşaat alanındaki tecrübelerimi, ekonomi, yatırım stratejileri, liderlik ve kişisel gelişim gibi farklı alanlarda edindiğim bilgilerle birleştirdim. Amacım, sahip olduğum bu bütüncül bakış açısını ve deneyimleri, yeni fikirlere ilham vermek ve geleceğin girişimcilerine yol göstermek için paylaşmaktır.</p>
                </div>
            </div>

            <div id="services" class="content-panel hidden p-8 md:p-12">
                 <h2 class="text-4xl font-bold text-teal-900">Hizmetlerimiz</h2>
                 <div class="w-24 h-1 bg-orange-500 mt-4 mb-8"></div>
                 <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <div class="text-center p-8 bg-slate-50 rounded-lg hover:shadow-xl transition-shadow duration-300">
                        <div class="inline-block p-4 bg-orange-500 text-white rounded-full mb-4"><i data-lucide="key"></i></div>
                        <h3 class="text-xl font-bold text-teal-900 mb-2">Anahtar Teslim Projeler</h3>
                        <p class="text-slate-600">Fikirden teslime kadar tüm inşaat süreçlerini sizin için yönetiyoruz.</p>
                    </div>
                    <div class="text-center p-8 bg-slate-50 rounded-lg hover:shadow-xl transition-shadow duration-300">
                        <div class="inline-block p-4 bg-orange-500 text-white rounded-full mb-4"><i data-lucide="home"></i></div>
                        <h3 class="text-xl font-bold text-teal-900 mb-2">Kentsel Dönüşüm</h3>
                        <p class="text-slate-600">Riskli yapılarınızı, modern ve güvenli yaşam alanlarına dönüştürüyoruz.</p>
                    </div>
                    <div class="text-center p-8 bg-slate-50 rounded-lg hover:shadow-xl transition-shadow duration-300">
                        <div class="inline-block p-4 bg-orange-500 text-white rounded-full mb-4"><i data-lucide="clipboard-check"></i></div>
                        <h3 class="text-xl font-bold text-teal-900 mb-2">Proje Yönetimi</h3>
                        <p class="text-slate-600">Projelerinizin bütçe ve zaman hedeflerine uygun ilerlemesini sağlıyoruz.</p>
                    </div>
                 </div>
            </div>

            <div id="projects" class="content-panel hidden p-8 md:p-12">
                <h2 class="text-4xl font-bold text-teal-900">Projelerim</h2>
                <div class="w-24 h-1 bg-orange-500 mt-4 mb-8"></div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:-translate-y-2 transition-transform duration-300">
                        <img src="https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?q=80&w=2070&auto=format&fit=crop" class="w-full h-48 object-cover">
                        <div class="p-4">
                            <h3 class="font-semibold text-teal-900">Özcan İnşaat - M.Paşa</h3>
                            <button data-project-id="7" class="project-details-btn text-orange-600 text-sm font-semibold hover:underline mt-2">Detayları Gör →</button>
                        </div>
                    </div>
                     <div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:-translate-y-2 transition-transform duration-300">
                        <img src="https://images.unsplash.com/photo-1580587771525-78b9dba3b914?q=80&w=1974&auto=format&fit=crop" class="w-full h-48 object-cover">
                        <div class="p-4">
                            <h3 class="font-semibold text-teal-900">Amasya Yeşil Vadi</h3>
                            <button data-project-id="1" class="project-details-btn text-orange-600 text-sm font-semibold hover:underline mt-2">Detayları Gör →</button>
                        </div>
                    </div>
                    <div class="bg-white rounded-lg shadow-lg overflow-hidden transform hover:-translate-y-2 transition-transform duration-300">
                        <img src="https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=2070&auto=format&fit=crop" class="w-full h-48 object-cover">
                        <div class="p-4">
                            <h3 class="font-semibold text-teal-900">Merzifon Sanayi Sitesi</h3>
                            <button data-project-id="3" class="project-details-btn text-orange-600 text-sm font-semibold hover:underline mt-2">Detayları Gör →</button>
                        </div>
                    </div>
                </div>
            </div>

            <div id="testimonials" class="content-panel hidden p-8 md:p-12">
                <h2 class="text-4xl font-bold text-teal-900">Referanslar</h2>
                <div class="w-24 h-1 bg-orange-500 mt-4 mb-8"></div>
                <div class="space-y-6">
                    <div class="bg-slate-50 p-6 rounded-lg shadow-sm">
                        <p class="text-slate-600 italic">"Kentsel dönüşüm sürecinde bize verdikleri destek için minnettarız. Yeni evimiz hem çok güvenli hem de modern."</p>
                        <p class="font-bold text-teal-900 text-right mt-2">- Ahmet Yılmaz</p>
                    </div>
                    <div class="bg-slate-50 p-6 rounded-lg shadow-sm">
                        <p class="text-slate-600 italic">"Söz verdiği tarihte ve kalitede projemizi teslim ettiler. Profesyonel ekipleri sayesinde tüm süreç sorunsuz ilerledi."</p>
                        <p class="font-bold text-teal-900 text-right mt-2">- Fatma Kaya</p>
                    </div>
                </div>
            </div>

            <div id="faq" class="content-panel hidden p-8 md:p-12">
                <h2 class="text-4xl font-bold text-teal-900">Sıkça Sorulan Sorular</h2>
                <div class="w-24 h-1 bg-orange-500 mt-4 mb-8"></div>
                 <div class="space-y-4">
                    <div class="faq-item bg-white border border-slate-200 rounded-lg">
                        <button class="faq-question flex justify-between items-center w-full p-5 text-left font-semibold text-teal-900 text-lg">
                            <span>Kentsel dönüşüm süreci nasıl işliyor?</span>
                            <i data-lucide="chevron-down" class="transition-transform duration-300"></i>
                        </button>
                        <div class="faq-answer max-h-0 overflow-hidden transition-all duration-500 ease-in-out">
                            <p class="p-5 pt-0 text-slate-600">Süreç, binanızın risk tespitiyle başlar, anlaşmalar yapılır, yıkım sonrası modern binanızın inşaatına başlanır. Tüm süreçte size rehberlik ediyoruz.</p>
                        </div>
                    </div>
                     <div class="faq-item bg-white border border-slate-200 rounded-lg">
                        <button class="faq-question flex justify-between items-center w-full p-5 text-left font-semibold text-teal-900 text-lg">
                            <span>Ödeme seçenekleriniz nelerdir?</span>
                             <i data-lucide="chevron-down" class="transition-transform duration-300"></i>
                        </button>
                        <div class="faq-answer max-h-0 overflow-hidden transition-all duration-500 ease-in-out">
                            <p class="p-5 pt-0 text-slate-600">Projelerimize özel kişiye özel ödeme planları ve anlaşmalı bankalar aracılığıyla avantajlı konut kredisi imkanları sunuyoruz.</p>
                        </div>
                    </div>
                </div>
            </div>

            <div id="career" class="content-panel hidden p-8 md:p-12">
                <h2 class="text-4xl font-bold text-teal-900">Kariyer</h2>
                <div class="w-24 h-1 bg-orange-500 mt-4 mb-8"></div>
                <p class="text-lg text-slate-700 mb-8">Başarımızın arkasındaki en büyük gücün yetenekli ekibimiz olduğuna inanıyoruz. Siz de bu ailenin bir parçası olmak isterseniz bize ulaşın.</p>
                 <a href="mailto:ik@derinsudoga.com.tr" class="bg-teal-900 text-white font-semibold py-3 px-8 rounded-lg hover:bg-teal-800 transition-colors text-lg">Genel Başvuru Yap</a>
            </div>

            <div id="blog" class="content-panel hidden p-8 md:p-12">
                 <h2 class="text-4xl font-bold text-teal-900">Yazılarım</h2>
                <div class="w-24 h-1 bg-orange-500 mt-4 mb-8"></div>
                <div class="space-y-6">
                    <div class="bg-white p-6 rounded-lg shadow-md flex items-start gap-6 hover:shadow-xl transition-shadow">
                        <div class="text-orange-500 bg-teal-100 p-3 rounded-full"><i data-lucide="lightbulb"></i></div>
                        <div>
                            <h3 class="font-semibold text-teal-900">Girişimcilikte İlk Adım</h3>
                            <button data-post-id="1" class="blog-details-btn text-sm font-semibold text-orange-600 hover:underline">Okumaya devam et...</button>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-md flex items-start gap-6 hover:shadow-xl transition-shadow">
                        <div class="text-orange-500 bg-teal-100 p-3 rounded-full"><i data-lucide="line-chart"></i></div>
                        <div>
                            <h3 class="font-semibold text-teal-900">Yatırımları Koruma Stratejileri</h3>
                            <button data-post-id="2" class="blog-details-btn text-sm font-semibold text-orange-600 hover:underline">Okumaya devam et...</button>
                        </div>
                    </div>
                </div>
            </div>
            
            <div id="contact" class="content-panel hidden p-8 md:p-12">
                <h2 class="text-4xl font-bold text-teal-900">İletişim</h2>
                <div class="w-24 h-1 bg-orange-500 mt-4 mb-8"></div>
                <form action="#" method="POST">
                    <div class="mb-4">
                        <label for="name" class="block mb-2 text-sm font-medium text-slate-700">Ad Soyad</label>
                        <input type="text" id="name" class="bg-slate-50 border border-slate-300 text-slate-900 text-sm rounded-lg focus:ring-orange-500 focus:border-orange-500 block w-full p-2.5" required>
                    </div>
                    <div class="mb-4">
                        <label for="email" class="block mb-2 text-sm font-medium text-slate-700">E-posta</label>
                        <input type="email" id="email" class="bg-slate-50 border border-slate-300 text-slate-900 text-sm rounded-lg focus:ring-orange-500 focus:border-orange-500 block w-full p-2.5" required>
                    </div>
                    <div class="mb-4">
                        <label for="message" class="block mb-2 text-sm font-medium text-slate-700">Mesajınız</label>
                        <textarea id="message" rows="3" class="block p-2.5 w-full text-sm text-slate-900 bg-slate-50 rounded-lg border border-slate-300 focus:ring-orange-500 focus:border-orange-500"></textarea>
                    </div>
                    <button type="submit" class="w-full text-white bg-orange-500 hover:bg-orange-600 font-medium rounded-lg text-sm px-5 py-3 text-center">Gönder</button>
                </form>
            </div>

        </main>
    </div>

    <!-- Modal -->
    <div id="project-modal" class="modal fixed inset-0 bg-black bg-opacity-70 z-50 flex justify-center items-center p-4 hidden opacity-0">
        <div id="modal-content" class="bg-white rounded-lg shadow-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto transform scale-95 transition-transform duration-300">
            <!-- Modal İçeriği Javascript ile doldurulacak -->
        </div>
    </div>


    <script>
        // İkonları başlat
        lucide.createIcons();

        // Veri Setleri
        const projectsData = {"7":{title:"Özcan İnşaat - Mahmutşevket Paşa",image:"https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?q=80&w=2070&auto=format&fit=crop",status:"Devam Ediyor",statusColor:"sky",longDescription:"İstanbul'un merkezi lokasyonlarından Şişli, Mahmutşevket Paşa Mahallesi'nde kentsel dönüşüm vizyonuyla hayata geçirilen projemiz, modern mimarisi ve yüksek inşaat kalitesiyle öne çıkmaktadır.",details:{"Konum":"İstanbul, Şişli","Proje Tipi":"Kentsel Dönüşüm","Tahmini Bitiş":"2026 Sonu"}},"1":{title:"Amasya Yeşil Vadi Konakları",image:"https://images.unsplash.com/photo-1580587771525-78b9dba3b914?q=80&w=1974&auto=format&fit=crop",status:"Tamamlandı",statusColor:"emerald",longDescription:"Amasya'nın gelişen yüzü olan Yeşil Vadi'de, modern yaşamın tüm gereksinimlerini karşılayan bu proje, 4 blok ve 120 daireden oluşmaktadır.",details:{"Konum":"Amasya, Merkez","Daire Sayısı":"120","Bitiş Tarihi":"Aralık 2023"}},"3":{title:"Merzifon Modern Sanayi Sitesi",image:"https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=2070&auto=format&fit=crop",status:"Devam Ediyor",statusColor:"sky",longDescription:"Merzifon'un sanayi potansiyelini desteklemek amacıyla geliştirilen bu proje, 80 adet atölye ve dükkan içermektedir.",details:{"Konum":"Amasya, Merzifon","Dükkan Sayısı":"80","Tahmini Bitiş":"2026 Ortası"}}};
        const blogPostsData = {"1":{title:"Girişimcilikte İlk Adım: Fikirden Eyleme Nasıl Geçilir?",content:"<p>Birçok parlak fikir, eyleme geçirilmediği için potansiyeline asla ulaşamaz. Yolculuğun en zorlu kısmı ilk adımı atmaktır. Pazar araştırması, iş planı ve minimum uygulanabilir ürün (MVP) ile fikrinizi hayata geçirebilirsiniz.</p>"},"2":{title:"Ekonomik Dalgalanmalarda Yatırımlarınızı Nasıl Korursunuz?",content:"<p>Ekonomik belirsizlik dönemleri endişe verici olabilir. Portföyünüzü çeşitlendirmek, uzun vadeli düşünmek ve nakit akışını güçlendirmek, yatırımlarınızı korumak için en temel stratejilerdir.</p>"}};

        // Navigasyon ve İçerik Değiştirme
        const navLinks = document.querySelectorAll('.nav-link');
        const contentPanels = document.querySelectorAll('.content-panel');

        navLinks.forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const targetId = link.getAttribute('data-target');

                // Tüm panelleri gizle
                contentPanels.forEach(panel => {
                    panel.classList.add('hidden');
                });

                // Hedef paneli göster
                document.getElementById(targetId).classList.remove('hidden');

                // Aktif link stilini ayarla
                navLinks.forEach(navLink => {
                    navLink.classList.remove('active');
                });
                link.classList.add('active');
            });
        });
        
        // Modal İşlevselliği
        const modal = document.getElementById('project-modal');
        const modalContent = document.getElementById('modal-content');
        const projectDetailButtons = document.querySelectorAll('.project-details-btn');
        const blogDetailButtons = document.querySelectorAll('.blog-details-btn');

        const openProjectModal = (project) => {
            let detailsHtml = '';
            for (const [key, value] of Object.entries(project.details)) {
                detailsHtml += `<div class="flex justify-between py-2 border-b"><span class="font-semibold text-slate-600">${key}:</span><span class="text-slate-800">${value}</span></div>`;
            }

            modalContent.innerHTML = `
                <div class="relative"><img src="${project.image}" class="w-full h-64 object-cover rounded-t-lg"></div>
                <div class="p-6 md:p-8">
                    <h3 class="text-3xl font-bold text-teal-900 pr-4">${project.title}</h3>
                    <p class="text-slate-700 my-4">${project.longDescription}</p>
                    <div class="space-y-2 text-sm">${detailsHtml}</div>
                </div>
            `;
            showModal();
        };

        const openBlogModal = (post) => {
            modalContent.innerHTML = `
                <div class="relative p-6 md:p-8">
                    <h3 class="text-3xl font-bold text-teal-900 pr-4 mb-4">${post.title}</h3>
                    <div class="text-slate-700 prose max-w-none">${post.content}</div>
                </div>
            `;
            showModal();
        }

        const showModal = () => {
            modal.classList.remove('hidden');
            setTimeout(() => modal.classList.remove('opacity-0'), 10);
        };

        const closeModal = () => {
            modal.classList.add('opacity-0');
            setTimeout(() => modal.classList.add('hidden'), 300);
        };

        projectDetailButtons.forEach(b => b.addEventListener('click', () => openProjectModal(projectsData[b.dataset.projectId])));
        blogDetailButtons.forEach(b => b.addEventListener('click', () => openBlogModal(blogPostsData[b.dataset.postId])));
        
        modal.addEventListener('click', (e) => { if (e.target === modal) closeModal(); });
        document.addEventListener('keydown', (e) => { if (e.key === 'Escape') closeModal(); });


        // SSS (FAQ) Akordiyon İşlevselliği
        document.querySelectorAll('.faq-question').forEach(button => {
            button.addEventListener('click', () => {
                const answer = button.nextElementSibling;
                const icon = button.querySelector('svg');
                answer.style.maxHeight ? answer.style.maxHeight = null : answer.style.maxHeight = answer.scrollHeight + 'px';
                icon.classList.toggle('rotate-180');
            });
        });

    </script>
</body>
</html>

