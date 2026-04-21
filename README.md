# Mayer-in-Aja
<!doctype html>
<html lang="id" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mayer-in Aja - E-Learning Designer</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="/_sdk/data_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; }
    html, body { height: 100%; overflow: hidden; }
    body { font-family: 'Plus Jakarta Sans', sans-serif; }
    #app-wrapper { height: 100%; overflow: auto; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    .fade-in { animation: fadeIn 0.3s ease; }
  </style>
  <style>body { box-sizing: border-box; }</style>
 </head>
 <body class="h-full bg-gradient-to-b from-orange-50 via-white to-amber-50/30">
  <div id="app-wrapper" class="h-full w-full">
   <!-- HEADER -->
   <header class="sticky top-0 z-40 bg-white border-b border-orange-200/40 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 py-4 flex items-center justify-between">
     <div class="flex items-center gap-3">
      <div class="w-10 h-10 rounded-full bg-gradient-to-br from-orange-400 to-amber-500 flex items-center justify-center shadow-md">
       <i data-lucide="book-heart" style="width:20px;height:20px;color:#fff;"></i>
      </div>
      <div>
       <h1 id="site-title" class="text-xl font-bold text-orange-900">Mayer-in Aja</h1>
       <p id="site-tagline" class="text-xs text-orange-600">Your Smart Guide to Designing Impactful Online Courses</p>
      </div>
     </div>
     <div class="hidden md:flex items-center gap-4">
      <button onclick="showSection('dashboard')" class="px-4 py-2 rounded-lg text-sm font-medium text-orange-700 hover:bg-orange-100 transition"> Dashboard </button> <button onclick="showSection('create')" class="px-4 py-2 rounded-lg bg-gradient-to-r from-orange-400 to-amber-500 text-white font-medium text-sm hover:from-orange-500 hover:to-amber-600 transition shadow-md"> <i data-lucide="plus" style="width:16px;height:16px;display:inline;margin-right:4px;"></i>Buat Course </button>
     </div>
    </div>
   </header><!-- MAIN CONTENT -->
   <main class="max-w-7xl mx-auto px-4 py-8">
    <!-- HERO SECTION -->
    <section id="hero" class="mb-12 fade-in">
     <div class="rounded-2xl bg-gradient-to-r from-cyan-500/10 to-blue-500/10 border border-cyan-500/20 p-8 md:p-12">
      <div class="max-w-2xl">
       <h2 class="text-3xl md:text-4xl font-extrabold text-white mb-4">Desain Course Berbasis Teori Mayer</h2>
       <p class="text-base md:text-lg text-slate-300 mb-6">Platform cerdas yang memandu Anda menciptakan online course yang tidak hanya menarik, tapi juga menghasilkan pembelajaran bermakna dengan prinsip Multimedia Learning dari Mayer.</p><button onclick="showSection('create')" class="px-6 py-3 bg-gradient-to-r from-cyan-500 to-blue-500 text-white font-semibold rounded-lg hover:from-cyan-600 hover:to-blue-600 transition flex items-center gap-2"> <i data-lucide="rocket" style="width:18px;height:18px;"></i>Mulai Membuat Course </button>
      </div>
     </div>
    </section><!-- DASHBOARD SECTION -->
    <section id="dashboard-section" class="fade-in">
     <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-bold text-white">Course Saya</h2><button onclick="showSection('create')" class="px-4 py-2 bg-cyan-500 text-white rounded-lg font-medium text-sm hover:bg-cyan-600 transition"> <i data-lucide="plus" style="width:16px;height:16px;display:inline;margin-right:4px;"></i>Baru </button>
     </div>
     <div id="course-list" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-8">
      <!-- Course cards appear here -->
     </div>
     <div id="empty-state" class="text-center py-12">
      <i data-lucide="book-open" style="width:48px;height:48px;" class="mx-auto text-slate-500 mb-4"></i>
      <p class="text-slate-400 mb-4">Belum ada course. Mari buat yang pertama!</p><button onclick="showSection('create')" class="px-6 py-2 bg-cyan-500 text-white rounded-lg font-medium hover:bg-cyan-600 transition"> Buat Course Baru </button>
     </div>
    </section><!-- CREATE COURSE SECTION -->
    <section id="create-section" class="hidden fade-in">
     <div class="max-w-3xl mx-auto">
      <div class="mb-6">
       <button onclick="showSection('dashboard')" class="text-cyan-300 hover:text-cyan-200 flex items-center gap-2 mb-4"> <i data-lucide="arrow-left" style="width:18px;height:18px;"></i>Kembali </button>
       <h2 class="text-2xl font-bold text-white">Buat Course Baru</h2>
      </div>
      <div class="bg-slate-800/50 border border-slate-700 rounded-xl p-8">
       <form id="course-form" onsubmit="handleCreateCourse(event)">
        <!-- Nama Course -->
        <div class="mb-6">
         <label class="block text-sm font-semibold text-white mb-2">Nama Course</label> <input type="text" id="form-name" placeholder="cth: Introduction to Web Design" required class="w-full px-4 py-2 bg-slate-700 border border-slate-600 rounded-lg text-white placeholder-slate-400 focus:outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500/30">
        </div><!-- Topik -->
        <div class="mb-6">
         <label class="block text-sm font-semibold text-white mb-2">Topik Pembelajaran</label> <input type="text" id="form-topic" placeholder="cth: Web Development, Desain UX/UI" required class="w-full px-4 py-2 bg-slate-700 border border-slate-600 rounded-lg text-white placeholder-slate-400 focus:outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500/30">
        </div><!-- Target Audience -->
        <div class="mb-6">
         <label class="block text-sm font-semibold text-white mb-2">Target Audience</label> <input type="text" id="form-audience" placeholder="cth: Pemula, Pelajar usia 18-25 tahun" required class="w-full px-4 py-2 bg-slate-700 border border-slate-600 rounded-lg text-white placeholder-slate-400 focus:outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500/30">
        </div><!-- Learning Objectives -->
        <div class="mb-6">
         <label class="block text-sm font-semibold text-white mb-2">Tujuan Pembelajaran</label> <textarea id="form-objectives" placeholder="cth: Setelah mengikuti kursus, peserta dapat:
- Memahami konsep desain responsif
- Membuat website dari nol" required class="w-full px-4 py-2 bg-slate-700 border border-slate-600 rounded-lg text-white placeholder-slate-400 focus:outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500/30 resize-none h-24"></textarea>
        </div><!-- Course Structure -->
        <div class="mb-8">
         <label class="block text-sm font-semibold text-white mb-2">Struktur Course (Modul)</label> <textarea id="form-structure" placeholder="cth:
Modul 1: Dasar Web Design
Modul 2: Layout &amp; Responsif
Modul 3: Praktik Membuat Website" required class="w-full px-4 py-2 bg-slate-700 border border-slate-600 rounded-lg text-white placeholder-slate-400 focus:outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500/30 resize-none h-28"></textarea>
        </div><!-- Action Buttons -->
        <div id="form-loading" class="hidden text-center mb-4">
         <div class="inline-flex items-center gap-2 px-4 py-2 bg-cyan-500/20 border border-cyan-500/30 rounded-lg">
          <div class="w-4 h-4 border-2 border-cyan-500 border-t-transparent rounded-full animate-spin"></div><span class="text-cyan-300 text-sm">Menyimpan course...</span>
         </div>
        </div>
        <div id="form-error" class="hidden mb-4 p-3 bg-red-500/20 border border-red-500/30 rounded-lg text-red-300 text-sm"></div>
        <div class="flex gap-3">
         <button type="submit" class="flex-1 px-6 py-3 bg-gradient-to-r from-cyan-500 to-blue-500 text-white font-semibold rounded-lg hover:from-cyan-600 hover:to-blue-600 transition"> <i data-lucide="save" style="width:18px;height:18px;display:inline;margin-right:8px;"></i>Simpan Course </button> <button type="button" onclick="showSection('dashboard')" class="px-6 py-3 bg-slate-700 text-white font-medium rounded-lg hover:bg-slate-600 transition"> Batal </button>
        </div>
       </form>
      </div>
     </div>
    </section><!-- COURSE DETAIL SECTION -->
    <section id="detail-section" class="hidden fade-in">
     <div class="mb-6">
      <button onclick="showSection('dashboard')" class="text-cyan-300 hover:text-cyan-200 flex items-center gap-2 mb-4"> <i data-lucide="arrow-left" style="width:18px;height:18px;"></i>Kembali </button>
     </div>
     <div id="course-detail" class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <!-- Detail Content -->
      <div class="lg:col-span-2">
       <div class="bg-slate-800/50 border border-slate-700 rounded-xl p-8">
        <div class="mb-8">
         <div class="flex items-start justify-between mb-4">
          <h2 id="detail-name" class="text-2xl font-bold text-white"></h2>
          <div class="flex gap-2">
           <button id="btn-edit" onclick="editCourse()" class="p-2 hover:bg-slate-700 rounded-lg text-slate-300 hover:text-cyan-300 transition" title="Edit"> <i data-lucide="edit-2" style="width:18px;height:18px;"></i> </button> <button id="btn-delete" onclick="deleteCourseConfirm()" class="p-2 hover:bg-slate-700 rounded-lg text-slate-300 hover:text-red-400 transition" title="Hapus"> <i data-lucide="trash-2" style="width:18px;height:18px;"></i> </button>
          </div>
         </div>
         <div class="flex flex-wrap gap-3">
          <span class="px-3 py-1 bg-cyan-500/20 border border-cyan-500/30 rounded-full text-xs text-cyan-300"> <i data-lucide="tag" style="width:12px;height:12px;display:inline;margin-right:4px;"></i><span id="detail-topic"></span> </span> <span class="px-3 py-1 bg-blue-500/20 border border-blue-500/30 rounded-full text-xs text-blue-300"> <i data-lucide="users" style="width:12px;height:12px;display:inline;margin-right:4px;"></i><span id="detail-audience"></span> </span>
         </div>
        </div>
        <div class="space-y-6">
         <div>
          <h3 class="text-sm font-semibold text-slate-300 uppercase tracking-wide mb-3">Tujuan Pembelajaran</h3>
          <p id="detail-objectives" class="text-slate-300 whitespace-pre-wrap text-sm leading-relaxed"></p>
         </div>
         <div>
          <h3 class="text-sm font-semibold text-slate-300 uppercase tracking-wide mb-3">Struktur Course</h3>
          <div id="detail-structure" class="space-y-2 text-sm text-slate-300 whitespace-pre-wrap leading-relaxed"></div>
         </div>
         <div>
          <h3 class="text-sm font-semibold text-slate-300 uppercase tracking-wide mb-3">Prinsip Mayer yang Diterapkan</h3>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
           <div class="p-3 bg-cyan-500/10 border border-cyan-500/20 rounded-lg">
            <p class="font-semibold text-cyan-300 text-sm">Coherence</p>
            <p class="text-xs text-slate-400 mt-1">Hindari informasi berlebih</p>
           </div>
           <div class="p-3 bg-blue-500/10 border border-blue-500/20 rounded-lg">
            <p class="font-semibold text-blue-300 text-sm">Signaling</p>
            <p class="text-xs text-slate-400 mt-1">Tekankan informasi penting</p>
           </div>
           <div class="p-3 bg-purple-500/10 border border-purple-500/20 rounded-lg">
            <p class="font-semibold text-purple-300 text-sm">Multimedia</p>
            <p class="text-xs text-slate-400 mt-1">Kombinasi teks &amp; visual</p>
           </div>
          </div>
         </div>
        </div>
       </div>
      </div><!-- Sidebar -->
      <div class="space-y-4">
       <div class="bg-slate-800/50 border border-slate-700 rounded-xl p-6">
        <h3 class="text-sm font-semibold text-white mb-4 flex items-center gap-2"><i data-lucide="info" style="width:18px;height:18px;color:#63E1BE;"></i>Informasi Course</h3>
        <div class="space-y-3 text-sm">
         <div>
          <p class="text-slate-400">Dibuat pada</p>
          <p id="detail-date" class="text-white font-medium"></p>
         </div>
         <div>
          <p class="text-slate-400">Status</p>
          <p class="text-cyan-300 font-medium">✓ Siap Digunakan</p>
         </div>
        </div>
       </div>
       <div class="bg-gradient-to-br from-cyan-500/10 to-blue-500/10 border border-cyan-500/20 rounded-xl p-6">
        <h3 class="text-sm font-semibold text-white mb-3">Tips Desain</h3>
        <ul class="space-y-2 text-xs text-slate-300">
         <li class="flex gap-2"><span class="text-cyan-300">✓</span> Pisahkan materi menjadi modul kecil</li>
         <li class="flex gap-2"><span class="text-cyan-300">✓</span> Gunakan visual untuk setiap konsep</li>
         <li class="flex gap-2"><span class="text-cyan-300">✓</span> Tambahkan aktivitas interaktif</li>
         <li class="flex gap-2"><span class="text-cyan-300">✓</span> Buat evaluasi di akhir modul</li>
        </ul>
       </div>
      </div>
     </div>
    </section>
   </main><!-- DELETE CONFIRMATION MODAL -->
   <div id="delete-modal" class="hidden fixed inset-0 bg-black/50 flex items-center justify-center z-50 p-4">
    <div class="bg-slate-800 border border-slate-700 rounded-xl p-6 max-w-sm fade-in">
     <h3 class="text-lg font-bold text-white mb-2">Hapus Course?</h3>
     <p class="text-slate-300 text-sm mb-6">Course ini akan dihapus secara permanen. Tindakan ini tidak dapat dibatalkan.</p>
     <div id="delete-loading" class="hidden text-center mb-4">
      <div class="inline-flex items-center gap-2 px-4 py-2 bg-red-500/20 border border-red-500/30 rounded-lg">
       <div class="w-4 h-4 border-2 border-red-500 border-t-transparent rounded-full animate-spin"></div><span class="text-red-300 text-sm">Menghapus...</span>
      </div>
     </div>
     <div class="flex gap-3">
      <button onclick="confirmDelete()" class="flex-1 px-4 py-2 bg-red-500 text-white font-medium rounded-lg hover:bg-red-600 transition"> Hapus </button> <button onclick="cancelDelete()" class="flex-1 px-4 py-2 bg-slate-700 text-white font-medium rounded-lg hover:bg-slate-600 transition"> Batal </button>
     </div>
    </div>
   </div>
  </div>
  <script>
    const defaultConfig = {
      site_title: 'Mayer-in Aja',
      site_tagline: 'Your Smart Guide to Designing Impactful Online Courses',
      background_color: '#0f172a',
      accent_color: '#06b6d4',
      text_color: '#ffffff',
      font_family: 'Plus Jakarta Sans',
      font_size: 16
    };

    let allCourses = [];
    let currentDetailId = null;
    let pendingDeleteId = null;

    // DATA SDK HANDLER
    const dataHandler = {
      onDataChanged(data) {
        allCourses = data;
        renderCourseList();
        if (currentDetailId) {
          const course = allCourses.find(c => c.__backendId === currentDetailId);
          if (course) renderCourseDetail(course);
          else showSection('dashboard');
        }
      }
    };

    async function initDataSDK() {
      const result = await window.dataSdk.init(dataHandler);
      if (!result.isOk) console.error('Failed to init Data SDK');
    }

    // UI FUNCTIONS
    function showSection(section) {
      document.getElementById('dashboard-section').classList.toggle('hidden', section !== 'dashboard');
      document.getElementById('create-section').classList.toggle('hidden', section !== 'create');
      document.getElementById('detail-section').classList.toggle('hidden', section !== 'detail');
      if (section === 'create') {
        document.getElementById('course-form').reset();
        document.getElementById('form-loading').classList.add('hidden');
        document.getElementById('form-error').classList.add('hidden');
      }
    }

    function renderCourseList() {
      const container = document.getElementById('course-list');
      const emptyState = document.getElementById('empty-state');

      if (allCourses.length === 0) {
        container.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');
      const existing = new Map([...container.children].map(el => [el.dataset.courseId, el]));

      allCourses.forEach(course => {
        if (existing.has(course.__backendId)) {
          updateCourseCard(existing.get(course.__backendId), course);
          existing.delete(course.__backendId);
        } else {
          container.appendChild(createCourseCard(course));
        }
      });

      existing.forEach(el => el.remove());
    }

    function createCourseCard(course) {
      const card = document.createElement('div');
      card.dataset.courseId = course.__backendId;
      card.className = 'bg-slate-800/50 border border-slate-700 rounded-xl p-6 hover:border-cyan-500/30 transition cursor-pointer fade-in';
      card.onclick = () => viewCourse(course.__backendId);
      card.innerHTML = `
        <h3 class="text-lg font-bold text-white mb-2">${course.name}</h3>
        <p class="text-sm text-slate-400 mb-3 line-clamp-2">${course.topic}</p>
        <div class="flex items-center gap-2 mb-4">
          <span class="px-2 py-1 bg-cyan-500/20 border border-cyan-500/30 rounded text-xs text-cyan-300">${course.target_audience}</span>
        </div>
        <div class="pt-3 border-t border-slate-700 flex items-center justify-between">
          <span class="text-xs text-slate-400">Klik untuk lihat detail</span>
          <i data-lucide="arrow-right" style="width:16px;height:16px;color:#06b6d4;"></i>
        </div>
      `;
      return card;
    }

    function updateCourseCard(cardEl, course) {
      const nameEl = cardEl.querySelector('h3');
      const topicEl = cardEl.querySelector('p');
      const audienceEl = cardEl.querySelector('[class*="cyan-500"]');
      
      nameEl.textContent = course.name;
      topicEl.textContent = course.topic;
      audienceEl.textContent = course.target_audience;
    }

    async function handleCreateCourse(e) {
      e.preventDefault();
      
      if (allCourses.length >= 999) {
        document.getElementById('form-error').textContent = 'Batas maksimal 999 course tercapai.';
        document.getElementById('form-error').classList.remove('hidden');
        return;
      }

      const loading = document.getElementById('form-loading');
      const error = document.getElementById('form-error');
      loading.classList.remove('hidden');
      error.classList.add('hidden');

      const courseData = {
        name: document.getElementById('form-name').value,
        topic: document.getElementById('form-topic').value,
        target_audience: document.getElementById('form-audience').value,
        learning_objectives: document.getElementById('form-objectives').value,
        course_structure: document.getElementById('form-structure').value,
        created_at: new Date().toISOString()
      };

      const result = await window.dataSdk.create(courseData);
      loading.classList.add('hidden');

      if (result.isOk) {
        showSection('dashboard');
      } else {
        error.textContent = 'Gagal menyimpan course. Coba lagi.';
        error.classList.remove('hidden');
      }
    }

    function viewCourse(id) {
      currentDetailId = id;
      const course = allCourses.find(c => c.__backendId === id);
      if (course) {
        renderCourseDetail(course);
        showSection('detail');
      }
    }

    function renderCourseDetail(course) {
      document.getElementById('detail-name').textContent = course.name;
      document.getElementById('detail-topic').textContent = course.topic;
      document.getElementById('detail-audience').textContent = course.target_audience;
      document.getElementById('detail-objectives').textContent = course.learning_objectives;
      document.getElementById('detail-structure').textContent = course.course_structure;
      
      const date = new Date(course.created_at);
      document.getElementById('detail-date').textContent = date.toLocaleDateString('id-ID', {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      });

      lucide.createIcons();
    }

    function editCourse() {
      const course = allCourses.find(c => c.__backendId === currentDetailId);
      if (!course) return;

      document.getElementById('form-name').value = course.name;
      document.getElementById('form-topic').value = course.topic;
      document.getElementById('form-audience').value = course.target_audience;
      document.getElementById('form-objectives').value = course.learning_objectives;
      document.getElementById('form-structure').value = course.course_structure;

      // TODO: Implement proper edit flow
      showSection('create');
    }

    function deleteCourseConfirm() {
      pendingDeleteId = currentDetailId;
      document.getElementById('delete-modal').classList.remove('hidden');
    }

    function cancelDelete() {
      document.getElementById('delete-modal').classList.add('hidden');
      pendingDeleteId = null;
    }

    async function confirmDelete() {
      const deleteLoading = document.getElementById('delete-loading');
      deleteLoading.classList.remove('hidden');

      const course = allCourses.find(c => c.__backendId === pendingDeleteId);
      if (course) {
        const result = await window.dataSdk.delete(course);
        deleteLoading.classList.add('hidden');

        if (result.isOk) {
          document.getElementById('delete-modal').classList.add('hidden');
          showSection('dashboard');
        }
      }
    }

    // ELEMENT SDK
    window.elementSdk.init({
      defaultConfig,
      onConfigChange: async (config) => {
        const title = config.site_title || defaultConfig.site_title;
        const tagline = config.site_tagline || defaultConfig.site_tagline;

        document.getElementById('site-title').textContent = title;
        document.getElementById('site-tagline').textContent = tagline;
      },
      mapToCapabilities: (config) => ({
        recolorables: [
          { get: () => config.background_color || defaultConfig.background_color, set: v => { config.background_color = v; window.elementSdk.setConfig({ background_color: v }); } },
          { get: () => config.accent_color || defaultConfig.accent_color, set: v => { config.accent_color = v; window.elementSdk.setConfig({ accent_color: v }); } },
          { get: () => config.text_color || defaultConfig.text_color, set: v => { config.text_color = v; window.elementSdk.setConfig({ text_color: v }); } }
        ],
        borderables: [],
        fontEditable: { get: () => config.font_family || defaultConfig.font_family, set: v => { config.font_family = v; window.elementSdk.setConfig({ font_family: v }); } },
        fontSizeable: { get: () => config.font_size || defaultConfig.font_size, set: v => { config.font_size = v; window.elementSdk.setConfig({ font_size: v }); } }
      }),
      mapToEditPanelValues: (config) => new Map([
        ['site_title', config.site_title || defaultConfig.site_title],
        ['site_tagline', config.site_tagline || defaultConfig.site_tagline]
      ])
    });

    // INIT
    initDataSDK();
    showSection('dashboard');
    lucide.createIcons();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9efb40b602bfb4ac',t:'MTc3Njc2MjU5Ny4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
