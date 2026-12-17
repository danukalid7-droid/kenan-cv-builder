```html
<!-- ... existing code ... -->
    <!-- Google Fonts (Cairo for Arabic, Inter for English, Noto Sans Ethiopic for UI) -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Ethiopic:wght@400;600;700&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Noto Sans Ethiopic', 'Inter', sans-serif;
            background-color: #f3f4f6;
        }
        
        .cv-font {
            font-family: 'Inter', 'Cairo', sans-serif;
        }

        .arabic-font {
            font-family: 'Cairo', sans-serif;
            direction: rtl;
        }

        /* ለህትመት (PDF ማውረጃ) የሚሆን ልዩ ቅንብር */
        @media print {
            body * {
                visibility: hidden;
            }
            #cv-preview-container, #cv-preview-container * {
                visibility: visible;
            }
            #cv-preview-container {
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
                margin: 0;
                padding: 0;
                box-shadow: none !important;
                border: none !important;
            }
            .page-break {
                page-break-before: always;
            }
            @page {
                size: A4;
                margin: 8mm;
            }
        }

        /* የCV ወረቀት መጠን (A4 Aspect Ratio) */
        .a4-sheet {
            background: white;
            width: 100%;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
        }

        /* የሰንጠረዥ ቅርጽ (Recruitment CV Table Style) */
        .cv-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 11px;
        }
        .cv-table th, .cv-table td {
            border: 1px solid #475569;
            padding: 3px 6px;
            text-align: center;
            vertical-align: middle;
        }
        .cv-header-blue {
            background-color: #dbeafe;
            color: #1e3a8a;
            font-weight: 700;
        }
        .cv-label-red {
            color: #b91c1c;
            font-weight: 700;
        }
        .cv-value-dark {
            color: #0f172a;
            font-weight: 800;
            text-transform: uppercase;
        }
    </style>
</head>
<body class="text-gray-800 antialiased">

    <!-- 1. የአድሚን መግቢያ ገጽ (Admin Login Screen) -->
    <div id="admin-login-screen" class="min-h-screen flex items-center justify-center bg-gradient-to-br from-sky-900 via-sky-800 to-indigo-950 p-4">
        <div class="bg-white w-full max-w-md rounded-2xl shadow-2xl p-6 sm:p-8 border border-sky-100">
            <div class="text-center mb-6">
                <div class="w-16 h-16 bg-sky-100 text-sky-700 rounded-2xl flex items-center justify-center mx-auto mb-3 shadow-inner">
                    <i class="fas fa-user-shield text-3xl"></i>
                </div>
                <h1 class="text-xl sm:text-2xl font-extrabold text-gray-900">የአድሚን መግቢያ (Admin Login)</h1>
                <p class="text-xs sm:text-sm text-gray-500 mt-1">የውጭ ሀገር የስራ ቅጥር CV ሲስተም መቆጣጠሪያ</p>
            </div>

            <form onsubmit="handleAdminLogin(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold text-gray-700 mb-1">የተጠቃሚ ስም (Username)</label>
                    <div class="relative">
                        <span class="absolute inset-y-0 left-0 pl-3 flex items-center text-gray-400">
                            <i class="fas fa-user"></i>
                        </span>
                        <input type="text" id="login-username" required value="admin" placeholder="admin" class="w-full pl-9 pr-3 py-2.5 text-sm border border-gray-300 rounded-xl focus:ring-2 focus:ring-sky-600 focus:border-sky-600 outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-700 mb-1">የይለፍ ቃል (Password)</label>
                    <div class="relative">
                        <span class="absolute inset-y-0 left-0 pl-3 flex items-center text-gray-400">
                            <i class="fas fa-lock"></i>
                        </span>
                        <input type="password" id="login-password" required value="admin123" placeholder="••••••••" class="w-full pl-9 pr-3 py-2.5 text-sm border border-gray-300 rounded-xl focus:ring-2 focus:ring-sky-600 focus:border-sky-600 outline-none">
                    </div>
                </div>

                <div id="login-error" class="hidden p-2.5 bg-red-50 border border-red-200 text-red-700 text-xs rounded-lg text-center font-semibold">
                    የተጠቃሚ ስም ወይም የይለፍ ቃል ተሳስቷል!
                </div>

                <button type="submit" class="w-full py-2.5 bg-sky-700 hover:bg-sky-800 text-white font-bold text-sm rounded-xl shadow-md transition flex items-center justify-center gap-2">
                    <i class="fas fa-sign-in-alt"></i> ወደ ሲስተሙ ግባ (Login)
                </button>
            </form>

            <div class="mt-5 pt-4 border-t border-gray-100 text-center">
                <p class="text-[11px] text-gray-500">ነባሪ መግቢያ (Default): <span class="font-bold text-gray-700">admin</span> / <span class="font-bold text-gray-700">admin123</span></p>
                <p class="text-[11px] text-sky-700 mt-1">ከገቡ በኋላ በ "ቅንብር (Settings)" ውስጥ የይለፍ ቃል መቀየር ይችላሉ።</p>
            </div>
        </div>
    </div>

    <!-- 2. ዋናው ሲስተም (Main App Wrapper - Hidden until logged in) -->
    <div id="main-app-wrapper" class="hidden">

    <!-- የላይኛው ማውጫ (Navbar) -->
    <header class="bg-white shadow-sm sticky top-0 z-50 border-b border-gray-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-2">
            <div class="flex items-center space-x-3 space-x-reverse">
                <div class="bg-sky-700 text-white p-2 rounded-lg shrink-0">
                    <i class="fas fa-globe text-xl"></i>
                </div>
                <div>
                    <h1 id="nav-agency-title" class="text-sm sm:text-lg font-bold text-gray-900 leading-tight">Kenan Recruitment Admin</h1>
                    <p class="text-[11px] text-gray-500 hidden sm:block">CV መስሪያ እና መዝገብ መቆጣጠሪያ</p>
                </div>
            </div>
            
            <!-- የገጽ መቀያየሪያ ቁልፎች (Navigation Tabs) -->
            <div class="flex items-center gap-1.5 sm:gap-2">
                <button id="tab-btn-builder" onclick="switchTab('builder')" class="px-3 py-2 text-xs sm:text-sm font-bold text-white bg-sky-700 rounded-lg transition flex items-center gap-1.5">
                    <i class="fas fa-file-medical"></i>
                    <span>አዲስ CV</span>
                </button>

                <button id="tab-btn-dashboard" onclick="switchTab('dashboard')" class="px-3 py-2 text-xs sm:text-sm font-semibold text-gray-700 bg-gray-100 hover:bg-gray-200 rounded-lg transition flex items-center gap-1.5">
                    <i class="fas fa-folder-open text-sky-700"></i>
                    <span>የተመዘገቡ CVዎች</span>
                    <span id="saved-count-badge" class="bg-sky-700 text-white text-[10px] px-1.5 py-0.5 rounded-full">0</span>
                </button>

                <button id="tab-btn-settings" onclick="switchTab('settings')" class="px-3 py-2 text-xs sm:text-sm font-semibold text-gray-700 bg-gray-100 hover:bg-gray-200 rounded-lg transition flex items-center gap-1.5">
                    <i class="fas fa-cog text-gray-600"></i>
                    <span class="hidden md:inline">ቅንብር (Settings)</span>
                </button>

                <button onclick="handleAdminLogout()" title="ውጣ (Logout)" class="px-2.5 py-2 text-xs sm:text-sm font-semibold text-red-600 bg-red-50 hover:bg-red-100 rounded-lg transition">
                    <i class="fas fa-sign-out-alt"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- ገጽ A: የCV መስሪያ ገጽ (CV Builder View) -->
    <main id="view-builder" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-5">
        
        <!-- የCV መስሪያ ንዑስ አሞሌ (Action Bar) -->
        <div class="bg-white p-3 rounded-xl shadow-sm border border-gray-200 mb-5 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2">
                <span id="editing-status-badge" class="px-2.5 py-1 bg-sky-50 text-sky-800 border border-sky-200 rounded-lg text-xs font-bold">
                    <i class="fas fa-plus-circle"></i> አዲስ CV በመስራት ላይ
                </span>
                <button onclick="startNewCV()" class="px-3 py-1.5 text-xs font-semibold text-gray-700 bg-gray-100 hover:bg-gray-200 rounded-lg transition">
                    <i class="fas fa-file"></i> አዲስ ገጽ ክፈት
                </button>
                <button onclick="fillSampleData()" class="px-3 py-1.5 text-xs font-semibold text-gray-700 bg-gray-100 hover:bg-gray-200 rounded-lg transition">
                    <i class="fas fa-magic text-sky-600"></i> ናሙና ሙላ
                </button>
            </div>

            <div class="flex items-center gap-2">
                <!-- ወደ መዝገብ ማስቀመጫ ቁልፍ (Save to Admin Database) -->
                <button onclick="saveCurrentCV()" class="px-4 py-2 text-xs sm:text-sm font-bold text-white bg-emerald-600 hover:bg-emerald-700 rounded-lg shadow-sm transition flex items-center gap-1.5">
                    <i class="fas fa-save"></i>
                    <span>በመዝገብ አስቀምጥ (Save)</span>
                </button>

                <!-- ወደ PDF ማውረጃ ቁልፍ -->
                <button onclick="window.print()" class="px-4 py-2 text-xs sm:text-sm font-bold text-white bg-sky-700 hover:bg-sky-800 rounded-lg shadow-sm transition flex items-center gap-1.5">
                    <i class="fas fa-print"></i>
                    <span>PDF አውርድ / አትም</span>
                </button>
            </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            
            <!-- በግራ በኩል፡ መረጃ መሙያ ቅጽ (Form Section) -->
            <div class="lg:col-span-5 space-y-5 h-[calc(100vh-110px)] overflow-y-auto pr-1">
                
                <!-- 0. ፓስፖርት በመጫን በራስ-ሰር መሙያ (AI Passport Scanner) -->
                <div class="bg-gradient-to-r from-sky-50 to-blue-50 p-5 rounded-2xl shadow-sm border border-sky-200">
                    <h2 class="text-base font-bold text-sky-900 mb-1 flex items-center gap-2">
                        <i class="fas fa-passport text-sky-600"></i> 1. ፓስፖርት በመጫን በራስ-ሰር ሙላ (AI Scan)
                    </h2>
                    <p class="text-xs text-sky-700 mb-3">የፓስፖርት ፎቶ ይጫኑ፤ መረጃውን አንብቦ ይሞላል፣ እንዲሁም 2ኛ ገጽ ላይ የፓስፖርት ኮፒውን ያስቀምጣል።</p>
                    
                    <label for="passport-upload" class="flex flex-col items-center justify-center w-full h-24 border-2 border-sky-300 border-dashed rounded-xl cursor-pointer bg-white/80 hover:bg-white transition">
                        <div id="passport-upload-prompt" class="flex flex-col items-center justify-center text-center px-2">
                            <i class="fas fa-cloud-upload-alt text-xl text-sky-600 mb-1"></i>
                            <p class="text-xs font-semibold text-gray-700">የፓስፖርት ፎቶ እዚህ ይጫኑ (Auto-Fill & Attach)</p>
                        </div>
                        <div id="passport-loading" class="hidden flex-col items-center justify-center">
                            <i class="fas fa-spinner fa-spin text-xl text-sky-600 mb-1"></i>
                            <p class="text-xs font-semibold text-sky-700">ፓስፖርቱ እየተነበበ ነው...</p>
                        </div>
                        <input id="passport-upload" type="file" accept="image/*" class="hidden" onchange="handlePassportUpload(event)" />
                    </label>
                </div>

                <!-- 1. የድርጅት (Agency) መረጃ -->
                <div class="bg-white p-5 rounded-2xl shadow-sm border border-gray-200">
                    <h2 class="text-base font-bold text-gray-800 mb-3 flex items-center gap-2">
                        <i class="fas fa-building text-sky-600"></i> 2. የድርጅት መረጃ (Agency Header)
                    </h2>
                    <div class="space-y-3">
                        <div class="flex items-center gap-3">
                            <div id="agency-logo-form-preview" class="w-14 h-14 rounded-xl bg-sky-50 border border-sky-200 flex items-center justify-center overflow-hidden shrink-0">
                                <i class="fas fa-globe-asia text-2xl text-sky-700"></i>
                            </div>
                            <div class="flex-1">
                                <label for="logo-upload" class="inline-flex items-center gap-1.5 px-3 py-1.5 bg-sky-50 hover:bg-sky-100 text-sky-800 text-xs font-semibold rounded-lg cursor-pointer transition">
                                    <i class="fas fa-image"></i> የድርጅት አርማ (Logo) ቀይር
                                </label>
                                <input id="logo-upload" type="file" accept="image/*" class="hidden" onchange="handleLogoUpload(event)">
                            </div>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">የድርጅት ስም (በአረብኛ)</label>
                                <input type="text" id="input-agency-ar" oninput="updateCV()" value="مكتب كنان للإستقدام" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg text-right arabic-font">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">የድርጅት ስም (በእንግሊዝኛ)</label>
                                <input type="text" id="input-agency-en" oninput="updateCV()" value="Kenan Recruitment office" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg">
                            </div>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">ስልክ ቁጥር (Phone Numbers)</label>
                                <input type="text" id="input-agency-phone" oninput="updateCV()" value="+966503263667/+966500564505" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">መለያ ቁጥር (REF.NO)</label>
                                <input type="text" id="input-ref-no" oninput="updateCV()" value="KBDF-265" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg">
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 2. ፎቶዎች (ፓስፖርት ሳይዝ እና የቁም ፎቶ) -->
                <div class="bg-white p-5 rounded-2xl shadow-sm border border-gray-200">
                    <h2 class="text-base font-bold text-gray-800 mb-3 flex items-center gap-2">
                        <i class="fas fa-camera text-sky-600"></i> 3. የአመልካች ፎቶዎች (Applicant Photos)
                    </h2>
                    <div class="grid grid-cols-2 gap-3">
                        <!-- ፓስፖርት ሳይዝ ፎቶ -->
                        <div class="p-3 bg-gray-50 rounded-xl border border-gray-200 text-center">
                            <p class="text-xs font-bold text-gray-700 mb-2">ፓስፖርት ሳይዝ ፎቶ</p>
                            <div id="form-face-preview" class="w-16 h-20 mx-auto mb-2 bg-white border border-gray-300 rounded flex items-center justify-center overflow-hidden">
                                <i class="fas fa-user text-gray-400 text-xl"></i>
                            </div>
                            <label for="face-upload" class="inline-block px-2.5 py-1 bg-sky-600 text-white text-[11px] font-semibold rounded cursor-pointer hover:bg-sky-700">
                                ፎቶ ጫን
                            </label>
                            <input id="face-upload" type="file" accept="image/*" class="hidden" onchange="handleFacePhotoUpload(event)">
                        </div>

                        <!-- የቁም ፎቶ -->
                        <div class="p-3 bg-gray-50 rounded-xl border border-gray-200 text-center">
                            <p class="text-xs font-bold text-gray-700 mb-2">ሙሉ የቁም ፎቶ (Full Body)</p>
                            <div id="form-full-preview" class="w-16 h-20 mx-auto mb-2 bg-white border border-gray-300 rounded flex items-center justify-center overflow-hidden">
                                <i class="fas fa-standing text-gray-400 text-xl fas fa-person"></i>
                            </div>
                            <label for="full-upload" class="inline-block px-2.5 py-1 bg-sky-600 text-white text-[11px] font-semibold rounded cursor-pointer hover:bg-sky-700">
                                የቁም ፎቶ ጫን
                            </label>
                            <input id="full-upload" type="file" accept="image/*" class="hidden" onchange="handleFullPhotoUpload(event)">
                        </div>
                    </div>
                </div>

                <!-- 3. የግል መረጃ እና ዝርዝሮች -->
                <div class="bg-white p-5 rounded-2xl shadow-sm border border-gray-200">
                    <h2 class="text-base font-bold text-gray-800 mb-3 flex items-center gap-2">
                        <i class="fas fa-id-card text-sky-600"></i> 4. የግል መረጃ (Details of Application)
                    </h2>
                    <div class="space-y-3">
                        <div>
                            <label class="block text-xs font-semibold text-gray-600 mb-1">ሙሉ ስም (FULL NAME)</label>
                            <input type="text" id="input-name" oninput="updateCV()" placeholder="ZENA ABERA AJAMO" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg uppercase">
                        </div>
                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">የስራ መደብ (Position Applied)</label>
                                <input type="text" id="input-position" oninput="updateCV()" value="HOUSEMAID" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg uppercase">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">ወርሃዊ ደመወዝ (Monthly Salary)</label>
                                <input type="text" id="input-salary" oninput="updateCV()" value="1000" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg">
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-2">
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">ሃይማኖት (Religion)</label>
                                <select id="input-religion" onchange="updateCV()" class="w-full px-2 py-1.5 text-xs border border-gray-300 rounded-lg">
                                    <option value="MUSLIM">MUSLIM</option>
                                    <option value="NON MUSLIM" selected>NON MUSLIM</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">ቁመት (Height)</label>
                                <input type="text" id="input-height" oninput="updateCV()" value="161.3CM" class="w-full px-2.5 py-1.5 text-xs border border-gray-300 rounded-lg">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">ክብደት (Weight)</label>
                                <input type="text" id="input-weight" oninput="updateCV()" value="60 KG" class="w-full px-2.5 py-1.5 text-xs border border-gray-300 rounded-lg">
                            </div>
                        </div>
                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">የፓስፖርት ቁጥር (Passport No.)</label>
                                <input type="text" id="input-passport" oninput="updateCV()" placeholder="EP8625769" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg uppercase">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">ዜግነት (Nationality)</label>
                                <input type="text" id="input-nationality" oninput="updateCV()" value="ETHIOPIAN" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg uppercase">
                            </div>
                        </div>
                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">መኖሪያ አድራሻ (Address)</label>
                                <input type="text" id="input-address" oninput="updateCV()" value="ADDIS ABABA" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg uppercase">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">የትውልድ ቀን (Date of Birth)</label>
                                <input type="text" id="input-dob" oninput="updateCV()" placeholder="19 JUL 1993" class="w-full px-3 py-1.5 text-sm border border-gray-300 rounded-lg uppercase">
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-2">
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">የትውልድ ቦታ (POB)</label>
                                <input type="text" id="input-pob" oninput="updateCV()" placeholder="BATU" class="w-full px-2.5 py-1.5 text-xs border border-gray-300 rounded-lg uppercase">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">የጋብቻ ሁኔታ</label>
                                <select id="input-marital" onchange="updateCV()" class="w-full px-2 py-1.5 text-xs border border-gray-300 rounded-lg">
                                    <option value="SINGLE">SINGLE</option>
                                    <option value="MARRIED">MARRIED</option>
                                    <option value="DIVORCED">DIVORCED</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">የልጆች ብዛት</label>
                                <input type="text" id="input-children" oninput="updateCV()" value="NO" class="w-full px-2.5 py-1.5 text-xs border border-gray-300 rounded-lg uppercase">
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 4. ቋንቋ፣ ትምህርት እና የውጭ ሀገር ልምድ -->
                <div class="bg-white p-5 rounded-2xl shadow-sm border border-gray-200">
                    <h2 class="text-base font-bold text-gray-800 mb-3 flex items-center gap-2">
                        <i class="fas fa-language text-sky-600"></i> 5. ቋንቋ፣ ትምህርት እና ልምድ
                    </h2>
                    <div class="space-y-3">
                        <div class="grid grid-cols-3 gap-2">
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">English</label>
                                <select id="input-english" onchange="updateCV()" class="w-full px-2 py-1.5 text-xs border border-gray-300 rounded-lg">
                                    <option value="">(ባዶ)</option>
                                    <option value="POOR">POOR</option>
                                    <option value="FAIR">FAIR</option>
                                    <option value="GOOD">GOOD</option>
                                    <option value="FLUENT">FLUENT</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">Arabic</label>
                                <select id="input-arabic" onchange="updateCV()" class="w-full px-2 py-1.5 text-xs border border-gray-300 rounded-lg">
                                    <option value="">(ባዶ)</option>
                                    <option value="POOR">POOR</option>
                                    <option value="FAIR">FAIR</option>
                                    <option value="GOOD">GOOD</option>
                                    <option value="FLUENT">FLUENT</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">Education</label>
                                <input type="text" id="input-education" oninput="updateCV()" placeholder="GRADE 10" class="w-full px-2.5 py-1.5 text-xs border border-gray-300 rounded-lg uppercase">
                            </div>
                        </div>

                        <div class="border-t pt-2">
                            <p class="text-xs font-bold text-gray-700 mb-1.5">የውጭ ሀገር የስራ ልምድ (Previous Employment Abroad)</p>
                            <div class="grid grid-cols-3 gap-1.5 mb-1.5">
                                <input type="text" id="exp1-period" oninput="updateCV()" placeholder="Period (e.g. 2 YRS)" class="px-2 py-1 text-xs border rounded">
                                <input type="text" id="exp1-pos" oninput="updateCV()" placeholder="Position" class="px-2 py-1 text-xs border rounded">
                                <input type="text" id="exp1-country" oninput="updateCV()" placeholder="Country" class="px-2 py-1 text-xs border rounded">
                            </div>
                            <div class="grid grid-cols-3 gap-1.5">
                                <input type="text" id="exp2-period" oninput="updateCV()" placeholder="Period" class="px-2 py-1 text-xs border rounded">
                                <input type="text" id="exp2-pos" oninput="updateCV()" placeholder="Position" class="px-2 py-1 text-xs border rounded">
                                <input type="text" id="exp2-country" oninput="updateCV()" placeholder="Country" class="px-2 py-1 text-xs border rounded">
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 5. ክህሎቶች (Skills & Experience) -->
                <div class="bg-white p-5 rounded-2xl shadow-sm border border-gray-200">
                    <h2 class="text-base font-bold text-gray-800 mb-3 flex items-center gap-2">
                        <i class="fas fa-tasks text-sky-600"></i> 6. ክህሎቶች (Skills & Experience)
                    </h2>
                    <div class="grid grid-cols-2 gap-2.5 text-xs">
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>Ironing (الكوي)</span>
                            <input type="checkbox" id="skill-ironing" onchange="updateCV()" class="w-4 h-4 accent-sky-600">
                        </label>
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>Baby Sitting (عناية الرضيع)</span>
                            <input type="checkbox" id="skill-babysitting" onchange="updateCV()" checked class="w-4 h-4 accent-sky-600">
                        </label>
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>Cooking (الطبخ)</span>
                            <input type="checkbox" id="skill-cooking" onchange="updateCV()" class="w-4 h-4 accent-sky-600">
                        </label>
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>Children Care (عناية الأطفال)</span>
                            <input type="checkbox" id="skill-childrencare" onchange="updateCV()" checked class="w-4 h-4 accent-sky-600">
                        </label>
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>Arabic Cooking (الطبخ)</span>
                            <input type="checkbox" id="skill-arabiccooking" onchange="updateCV()" class="w-4 h-4 accent-sky-600">
                        </label>
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>Tutoring (تعليم الأطفال)</span>
                            <input type="checkbox" id="skill-tutoring" onchange="updateCV()" checked class="w-4 h-4 accent-sky-600">
                        </label>
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>Sewing (الخياطة)</span>
                            <input type="checkbox" id="skill-sewing" onchange="updateCV()" class="w-4 h-4 accent-sky-600">
                        </label>
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>CLEANING (التنظيف)</span>
                            <input type="checkbox" id="skill-cleaning" onchange="updateCV()" checked class="w-4 h-4 accent-sky-600">
                        </label>
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>Computer (إستخدام الكمبيوتر)</span>
                            <input type="checkbox" id="skill-computer" onchange="updateCV()" class="w-4 h-4 accent-sky-600">
                        </label>
                        <label class="flex items-center justify-between p-2 bg-gray-50 rounded-lg border">
                            <span>WASHING (الغسيل)</span>
                            <input type="checkbox" id="skill-washing" onchange="updateCV()" checked class="w-4 h-4 accent-sky-600">
                        </label>
                    </div>
                    <div class="mt-3 space-y-2">
                        <div>
                            <label class="block text-xs font-semibold text-gray-600 mb-1">ተጨማሪ ክህሎት (Other Skills)</label>
                            <input type="text" id="input-other-skills" oninput="updateCV()" class="w-full px-3 py-1.5 text-xs border border-gray-300 rounded-lg uppercase">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-gray-600 mb-1">ማሳሰቢያ (REMARKS)</label>
                            <input type="text" id="input-remarks" oninput="updateCV()" value="SHE IS READY TO FOR KSA" class="w-full px-3 py-1.5 text-xs border border-gray-300 rounded-lg uppercase">
                        </div>
                    </div>
                </div>

            </div>

            <!-- በቀኝ በኩል፡ የCV ቀጥታ እይታ (Live Recruitment CV Preview) -->
            <div class="lg:col-span-7">
                <div class="flex items-center justify-between mb-2 px-1">
                    <span class="text-xs font-bold text-gray-600 flex items-center gap-2">
                        <span class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></span> ቀጥታ እይታ (A4 Recruitment CV + Passport Copy)
                    </span>
                    <button onclick="clearForm()" class="text-xs text-red-600 hover:underline font-semibold">
                        <i class="fas fa-trash-alt"></i> ቅጹን አጽዳ
                    </button>
                </div>

                <!-- የCV ወረቀት መያዣ -->
                <div id="cv-preview-container" class="space-y-6">
                    
                    <!-- ገጽ 1፡ ዋናው የCV ሰንጠረዥ (Page 1: Bilingual CV) -->
                    <div class="a4-sheet p-5 sm:p-7 border border-gray-300 cv-font">
                        
                        <!-- የድርጅቱ ራስጌ (Agency Header with Globe Logo, Arabic/English Name & Phone) -->
                        <div class="text-center mb-3">
                            <div id="preview-logo-wrap" class="flex justify-center mb-1">
                                <!-- ነባሪ ሉል አርማ (Default Globe SVG Logo matching the sample) -->
                                <svg id="default-globe-svg" class="w-28 h-10" viewBox="0 0 140 50" fill="none" xmlns="http://www.w3.org/2000/svg">
                                    <ellipse cx="70" cy="25" rx="34" ry="18" fill="url(#globeGrad)" stroke="#0369a1" stroke-width="1.5"/>
                                    <path d="M45 18C52 14 65 13 78 16C88 18 95 22 98 26C90 31 76 34 62 32C50 30 43 24 45 18Z" fill="#ffffff" fill-opacity="0.75"/>
                                    <path d="M55 12C63 10 77 10 86 14C81 17 70 18 60 16C55 15 53 13 55 12Z" fill="#0284c7"/>
                                    <path d="M36 25C50 35 90 35 104 25" stroke="#0c4a6e" stroke-width="1.5" stroke-linecap="round"/>
                                    <defs>
                                        <linearGradient id="globeGrad" x1="36" y1="7" x2="104" y2="43" gradientUnits="userSpaceOnUse">
                                            <stop stop-color="#38bdf8"/>
                                            <stop offset="0.5" stop-color="#0284c7"/>
                                            <stop offset="1" stop-color="#1e3a8a"/>
                                        </linearGradient>
                                    </defs>
                                </svg>
                                <img id="custom-logo-img" src="" alt="Agency Logo" class="hidden h-12 object-contain">
                            </div>
                            <h2 id="preview-agency-ar" class="text-xl sm:text-2xl font-extrabold text-sky-900 arabic-font leading-tight">مكتب كنان للإستقدام</h2>
                            <p id="preview-agency-en" class="text-sm sm:text-base font-bold text-sky-600 tracking-wide">Kenan Recruitment office</p>
                            <p id="preview-agency-phone" class="text-xs sm:text-sm font-extrabold text-indigo-950 mt-0.5">+966503263667/+966500564505</p>
                            <p class="text-xs sm:text-sm font-extrabold text-indigo-950">REF.NO <span id="preview-ref-no">KBDF-265</span></p>
                        </div>

                        <!-- ሙሉ ስም ሳጥን (FULL NAME BAR) -->
                        <div class="border border-slate-600 px-2.5 py-1 mb-2 bg-white">
                            <span class="text-xs sm:text-sm font-extrabold text-gray-900">FULL NAME : <span id="preview-name">ZENA ABERA AJAMO</span></span>
                        </div>

                        <!-- ዋናው ሰንጠረዥ (Main Structured Table) -->
                        <table class="cv-table">
                            <!-- ረድፍ 1፡ Religion, Height, Weight, Position, Salary -->
                            <tr class="cv-header-blue">
                                <th style="width: 18%;">Religion</th>
                                <th style="width: 14%;">Height</th>
                                <th style="width: 14%;">Weight</th>
                                <th style="width: 20%;">Position Applied</th>
                                <th style="width: 18%;" class="bg-blue-100 text-black font-extrabold" id="preview-position">HOUSEMAID</th>
                                <th style="width: 16%;"></th>
                            </tr>
                            <tr>
                                <td class="cv-value-dark" id="preview-religion">NON MUSLIM</td>
                                <td class="cv-value-dark" id="preview-height">161.3CM</td>
                                <td class="cv-value-dark" id="preview-weight">60 KG</td>
                                <td class="cv-label-red">Monthly Salary</td>
                                <td class="cv-value-dark" id="preview-salary">1000</td>
                                <td class="cv-label-red arabic-font">الراتب الشهري</td>
                            </tr>
                            <!-- ረድፍ 2፡ Passport No -->
                            <tr>
                                <td class="cv-label-red">Passport No.</td>
                                <td colspan="2" class="cv-value-dark" id="preview-passport">EP8625769</td>
                                <td class="cv-label-red arabic-font">رقم جواز السفر</td>
                                <td colspan="2" rowspan="11" class="p-2 align-top bg-white">
                                    <!-- የፎቶዎች ማሳያ ክፍል (Passport Photo + Full Standing Photo Side by Side) -->
                                    <div class="flex items-start justify-center gap-2 pt-1">
                                        <!-- ትንሹ ፓስፖርት ሳይዝ ፎቶ -->
                                        <div class="w-16 h-20 border border-gray-400 bg-gray-50 flex items-center justify-center overflow-hidden shrink-0">
                                            <img id="preview-face-img" src="" alt="Passport Photo" class="hidden w-full h-full object-cover">
                                            <span id="preview-face-placeholder" class="text-[9px] text-gray-400 text-center px-1">Face Photo</span>
                                        </div>
                                        <!-- ረጅሙ የቁም ፎቶ -->
                                        <div class="w-28 h-56 border border-gray-300 bg-gray-50 flex items-center justify-center overflow-hidden shrink-0">
                                            <img id="preview-full-img" src="" alt="Full Body Photo" class="hidden w-full h-full object-cover object-top">
                                            <span id="preview-full-placeholder" class="text-[10px] text-gray-400 text-center px-1">Full Standing Photo<br>(የቁም ፎቶ)</span>
                                        </div>
                                    </div>
                                </td>
                            </tr>
                            <!-- Details of Application ራስጌ -->
                            <tr class="cv-header-blue">
                                <td colspan="4" class="font-bold text-blue-900">Details of Application</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Nationality</td>
                                <td colspan="2" class="cv-value-dark" id="preview-nationality">ETHIOPIAN</td>
                                <td class="cv-label-red arabic-font">الجنسية</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Complete Address</td>
                                <td colspan="2" class="cv-value-dark" id="preview-address">ADDIS ABABA</td>
                                <td class="cv-label-red arabic-font">مكان السكن</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Date of Birth</td>
                                <td colspan="2" class="cv-value-dark" id="preview-dob">19 JUL 1993</td>
                                <td class="cv-label-red arabic-font">تاريخ الميلاد</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Place of Birth</td>
                                <td colspan="2" class="cv-value-dark" id="preview-pob">BATU</td>
                                <td class="cv-label-red arabic-font">مكان الميلاد</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Marital Status</td>
                                <td colspan="2" class="cv-value-dark" id="preview-marital">SINGLE</td>
                                <td class="cv-label-red arabic-font">الحالة الإجتماعية</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">No. of Children</td>
                                <td colspan="2" class="cv-value-dark" id="preview-children">NO</td>
                                <td class="cv-label-red arabic-font">عدد الأطفال</td>
                            </tr>
                            <!-- Languages & Education -->
                            <tr class="cv-header-blue">
                                <td colspan="2" class="font-bold text-blue-900">Languages & Education</td>
                                <td colspan="2" class="font-bold text-blue-900 arabic-font">اللغة والتعليم</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">English</td>
                                <td colspan="2" class="cv-value-dark" id="preview-english"></td>
                                <td class="cv-label-red arabic-font">الإنجليزية</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Arabic</td>
                                <td colspan="2" class="cv-value-dark" id="preview-arabic"></td>
                                <td class="cv-label-red arabic-font">العربية</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Education</td>
                                <td colspan="2" class="cv-value-dark" id="preview-education"></td>
                                <td class="cv-label-red arabic-font">المستوى التعليمي</td>
                                <td colspan="2" class="border-t-0"></td>
                            </tr>
                            <!-- Previous Employment Abroad -->
                            <tr class="cv-header-blue">
                                <td colspan="2" class="font-bold text-blue-900">Previous Employment Abroad</td>
                                <td colspan="2" class="font-bold text-blue-900 arabic-font">خبرة خارج البلاد</td>
                                <td colspan="2" class="bg-white border-t-0 border-b-0"></td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Period</td>
                                <td colspan="2" class="cv-label-red">Position</td>
                                <td class="cv-label-red">Country</td>
                                <td colspan="2" class="bg-white border-t-0 border-b-0"></td>
                            </tr>
                            <tr class="h-5">
                                <td class="cv-value-dark" id="preview-exp1-period"></td>
                                <td colspan="2" class="cv-value-dark" id="preview-exp1-pos"></td>
                                <td class="cv-value-dark" id="preview-exp1-country"></td>
                                <td colspan="2" class="bg-white border-t-0 border-b-0"></td>
                            </tr>
                            <tr class="h-5">
                                <td class="cv-value-dark" id="preview-exp2-period"></td>
                                <td colspan="2" class="cv-value-dark" id="preview-exp2-pos"></td>
                                <td class="cv-value-dark" id="preview-exp2-country"></td>
                                <td colspan="2" class="bg-white border-t-0 border-b-0"></td>
                            </tr>
                            <tr class="h-5">
                                <td></td>
                                <td colspan="2"></td>
                                <td></td>
                                <td colspan="2" class="bg-white border-t-0"></td>
                            </tr>

                            <!-- Skills & Experience ራስጌ -->
                            <tr class="cv-header-blue">
                                <td colspan="3" class="font-bold text-blue-900 arabic-font">خبرة العمل</td>
                                <td colspan="3" class="font-bold text-blue-900">Skills & Experience</td>
                            </tr>
                            <!-- የክህሎቶች ዝርዝር (Skills Grid) -->
                            <tr>
                                <td class="cv-label-red">Ironing</td>
                                <td class="cv-value-dark" id="prev-skill-ironing"></td>
                                <td class="cv-label-red arabic-font">الكوي</td>
                                <td class="cv-label-red">Baby Sitting</td>
                                <td class="cv-value-dark" id="prev-skill-babysitting">YES</td>
                                <td class="cv-label-red arabic-font">عناية الرضيع</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Cooking</td>
                                <td class="cv-value-dark" id="prev-skill-cooking"></td>
                                <td class="cv-label-red arabic-font">الطبخ</td>
                                <td class="cv-label-red">Children Care</td>
                                <td class="cv-value-dark" id="prev-skill-childrencare">YES</td>
                                <td class="cv-label-red arabic-font">عناية الأطفال</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Arabic Cooking</td>
                                <td class="cv-value-dark" id="prev-skill-arabiccooking"></td>
                                <td class="cv-label-red arabic-font">الطبخ</td>
                                <td class="cv-label-red">Tutoring</td>
                                <td class="cv-value-dark" id="prev-skill-tutoring">YES</td>
                                <td class="cv-label-red arabic-font">تعليم الأطفال</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Sewing</td>
                                <td class="cv-value-dark" id="prev-skill-sewing"></td>
                                <td class="cv-label-red arabic-font">الخياطة</td>
                                <td class="cv-label-red">CLEANING</td>
                                <td class="cv-value-dark" id="prev-skill-cleaning">YES</td>
                                <td class="cv-label-red arabic-font">التنظيف</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Computer</td>
                                <td class="cv-value-dark" id="prev-skill-computer"></td>
                                <td class="cv-label-red arabic-font">إستخدام الكمبيوتر</td>
                                <td class="cv-label-red">WASHING</td>
                                <td class="cv-value-dark" id="prev-skill-washing">YES</td>
                                <td class="cv-label-red arabic-font">الغسيل</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">Other Skills</td>
                                <td colspan="4" class="cv-value-dark text-left px-2" id="preview-other-skills"></td>
                                <td class="cv-label-red arabic-font">خبرات أخرى</td>
                            </tr>
                            <tr>
                                <td class="cv-label-red">REMARKS :</td>
                                <td colspan="5" class="cv-value-dark text-left px-2" id="preview-remarks">SHE IS READY TO FOR KSA</td>
                            </tr>
                        </table>
                    </div>

                    <!-- ገጽ 2፡ የፓስፖርት ኮፒ ገጽ (Page 2: Passport Copy Attachment) -->
                    <div id="passport-copy-page" class="a4-sheet p-6 sm:p-8 border border-gray-300 cv-font page-break">
                        <!-- የድርጅቱ ራስጌ በ2ኛው ገጽ ላይ -->
                        <div class="text-center mb-6">
                            <div id="preview-logo-wrap-p2" class="flex justify-center mb-1">
                                <svg id="default-globe-svg-p2" class="w-28 h-10" viewBox="0 0 140 50" fill="none" xmlns="http://www.w3.org/2000/svg">
                                    <ellipse cx="70" cy="25" rx="34" ry="18" fill="url(#globeGrad2)" stroke="#0369a1" stroke-width="1.5"/>
                                    <path d="M45 18C52 14 65 13 78 16C88 18 95 22 98 26C90 31 76 34 62 32C50 30 43 24 45 18Z" fill="#ffffff" fill-opacity="0.75"/>
                                    <path d="M55 12C63 10 77 10 86 14C81 17 70 18 60 16C55 15 53 13 55 12Z" fill="#0284c7"/>
                                    <path d="M36 25C50 35 90 35 104 25" stroke="#0c4a6e" stroke-width="1.5" stroke-linecap="round"/>
                                    <defs>
                                        <linearGradient id="globeGrad2" x1="36" y1="7" x2="104" y2="43" gradientUnits="userSpaceOnUse">
                                            <stop stop-color="#38bdf8"/>
                                            <stop offset="0.5" stop-color="#0284c7"/>
                                            <stop offset="1" stop-color="#1e3a8a"/>
                                        </linearGradient>
                                    </defs>
                                </svg>
                                <img id="custom-logo-img-p2" src="" alt="Agency Logo" class="hidden h-12 object-contain">
                            </div>
                            <h2 id="preview-agency-ar-p2" class="text-xl sm:text-2xl font-extrabold text-sky-900 arabic-font leading-tight">مكتب كنان للإستقدام</h2>
                            <p id="preview-agency-en-p2" class="text-sm sm:text-base font-bold text-sky-600 tracking-wide">Kenan Recruitment office</p>
                        </div>

                        <!-- የፓስፖርት ኮፒ ማሳያ ሳጥን -->
                        <div class="flex flex-col items-center justify-center min-h-[420px] border-2 border-dashed border-gray-200 rounded-xl p-4 bg-gray-50/50">
                            <img id="preview-passport-doc-img" src="" alt="Passport Copy" class="hidden max-w-full max-h-[520px] object-contain rounded shadow-sm border border-gray-300">
                            <div id="preview-passport-doc-placeholder" class="text-center text-gray-400">
                                <i class="fas fa-passport text-4xl mb-2"></i>
                                <p class="text-xs font-semibold">የፓስፖርት ፎቶ ሲጭኑ እዚህ ገጽ ላይ በራስ-ሰር ይታያል</p>
                            </div>
                        </div>
                    </div>

                </div>
            </div>

        </div>
    </main>

    <!-- ገጽ B: የአድሚን ዳሽቦርድ - የተመዘገቡ CVዎች ዝርዝር (Admin Dashboard View) -->
    <section id="view-dashboard" class="hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
        <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-5 sm:p-6">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-5 border-b border-gray-200">
                <div>
                    <h2 class="text-lg sm:text-xl font-extrabold text-gray-900 flex items-center gap-2">
                        <i class="fas fa-users text-sky-700"></i> የተመዘገቡ የአመልካቾች CVዎች (Saved Records)
                    </h2>
                    <p class="text-xs text-gray-500 mt-0.5">የተሰሩ CVዎችን እዚህ መፈለግ፣ ማስተካከል (Edit) እና PDF ማውረድ ይችላሉ።</p>
                </div>

                <div class="flex flex-wrap items-center gap-2">
                    <div class="relative">
                        <span class="absolute inset-y-0 left-0 pl-3 flex items-center text-gray-400">
                            <i class="fas fa-search text-xs"></i>
                        </span>
                        <input type="text" id="dashboard-search" oninput="renderDashboard()" placeholder="በስም፣ በፓስፖርት ወይም REF.NO ፈልግ..." class="pl-8 pr-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-xl w-64 focus:ring-2 focus:ring-sky-600 outline-none">
                    </div>
                    <button onclick="exportAllBackup()" class="px-3 py-2 text-xs font-semibold text-sky-800 bg-sky-50 hover:bg-sky-100 border border-sky-200 rounded-xl transition flex items-center gap-1.5">
                        <i class="fas fa-download"></i> ባክአፕ አውርድ (Backup)
                    </button>
                </div>
            </div>

            <!-- የሰንጠረዥ ዝርዝር -->
            <div class="overflow-x-auto mt-4">
                <table class="w-full text-left border-collapse">
                    <thead>
                        <tr class="bg-gray-50 border-b border-gray-200 text-xs font-bold text-gray-600 uppercase">
                            <th class="py-3 px-4">ፎቶ</th>
                            <th class="py-3 px-4">REF.NO</th>
                            <th class="py-3 px-4">ሙሉ ስም (Full Name)</th>
                            <th class="py-3 px-4">ፓስፖርት ቁጥር</th>
                            <th class="py-3 px-4">የስራ መደብ</th>
                            <th class="py-3 px-4">የተመዘገበበት ቀን</th>
                            <th class="py-3 px-4 text-right">እርምጃ (Actions)</th>
                        </tr>
                    </thead>
                    <tbody id="dashboard-table-body" class="divide-y divide-gray-200 text-sm">
                        <!-- በJS ይሞላል -->
                    </tbody>
                </table>
            </div>

            <div id="dashboard-empty-state" class="hidden text-center py-12">
                <div class="w-16 h-16 bg-gray-100 text-gray-400 rounded-full flex items-center justify-center mx-auto mb-3">
                    <i class="fas fa-folder-open text-2xl"></i>
                </div>
                <p class="text-sm font-bold text-gray-700">እስካሁን የተመዘገበ CV የለም</p>
                <p class="text-xs text-gray-500 mt-1">"አዲስ CV" የሚለውን በመጫን CV ካዘጋጁ በኋላ "በመዝገብ አስቀምጥ" የሚለውን ይጫኑ።</p>
                <button onclick="switchTab('builder')" class="mt-4 px-4 py-2 bg-sky-700 text-white text-xs font-bold rounded-xl hover:bg-sky-800 transition">
                    + አዲስ CV ፍጠር
                </button>
            </div>
        </div>
    </section>

    <!-- ገጽ C: የአድሚን ቅንብር (Admin Settings View) -->
    <section id="view-settings" class="hidden max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
        <div class="space-y-6">
            
            <!-- 1. ነባሪ የድርጅት መረጃ (Default Agency Branding) -->
            <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
                <h2 class="text-base sm:text-lg font-extrabold text-gray-900 mb-1 flex items-center gap-2">
                    <i class="fas fa-building text-sky-700"></i> 1. የድርጅት ቋሚ መረጃ (Default Agency Branding)
                </h2>
                <p class="text-xs text-gray-500 mb-4">እዚህ አንድ ጊዜ ሴቭ ካደረጉት በኋላ አዲስ CV በከፈቱ ቁጥር የድርጅትዎ አርማ፣ ስም እና ስልክ ቁጥር በራስ-ሰር ይሞላል።</p>

                <div class="space-y-4">
                    <div class="flex items-center gap-4">
                        <div id="settings-logo-preview" class="w-16 h-16 rounded-xl bg-sky-50 border border-sky-200 flex items-center justify-center overflow-hidden shrink-0">
                            <i class="fas fa-globe text-2xl text-sky-700"></i>
                        </div>
                        <div>
                            <label for="settings-logo-upload" class="inline-flex items-center gap-2 px-3.5 py-2 bg-sky-700 hover:bg-sky-800 text-white text-xs font-bold rounded-xl cursor-pointer transition">
                                <i class="fas fa-upload"></i> ቋሚ የድርጅት አርማ (Logo) ጫን
                            </label>
                            <input id="settings-logo-upload" type="file" accept="image/*" class="hidden" onchange="handleSettingsLogoUpload(event)">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-bold text-gray-700 mb-1">የድርጅት ስም (በአረብኛ)</label>
                            <input type="text" id="set-agency-ar" value="مكتب كنان للإستقدام" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl text-right arabic-font">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-700 mb-1">የድርጅት ስም (በእንግሊዝኛ)</label>
                            <input type="text" id="set-agency-en" value="Kenan Recruitment office" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-700 mb-1">ስልክ ቁጥሮች (Phone Numbers)</label>
                            <input type="text" id="set-agency-phone" value="+966503263667/+966500564505" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-700 mb-1">የመለያ ቁጥር ቅድመ-ቅጥያ (REF Prefix)</label>
                            <input type="text" id="set-ref-prefix" value="KBDF-" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl uppercase">
                        </div>
                    </div>
                </div>
            </div>

            <!-- 2. የአድሚን መግቢያ የይለፍ ቃል እና Gemini API Key -->
            <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
                <h2 class="text-base sm:text-lg font-extrabold text-gray-900 mb-1 flex items-center gap-2">
                    <i class="fas fa-key text-sky-700"></i> 2. የደህንነት እና የAI ፓስፖርት አንባቢ ቅንብር
                </h2>
                <p class="text-xs text-gray-500 mb-4">በራስዎ ዶሜይን ሲጠቀሙ የአድሚን የይለፍ ቃልዎን እና የGoogle Gemini API Key እዚህ ማስገባት ይችላሉ።</p>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">የአድሚን የተጠቃሚ ስም (Admin Username)</label>
                        <input type="text" id="set-admin-user" value="admin" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">አዲስ የይለፍ ቃል (Admin Password)</label>
                        <input type="text" id="set-admin-pass" value="admin123" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-bold text-gray-700 mb-1">Google Gemini API Key (ለራስዎ ዶሜይን ፓስፖርት አንባቢ)</label>
                        <input type="password" id="set-gemini-key" placeholder="AIzaSy... (በራስዎ ዶሜይን ሲሰቅሉ ከGoogle AI Studio ያገኙትን ያስገቡ)" class="w-full px-3 py-2 text-sm border border-gray-300 rounded-xl">
                    </div>
                </div>

                <div class="mt-5 flex justify-end">
                    <button onclick="saveAdminSettings()" class="px-5 py-2.5 bg-sky-700 hover:bg-sky-800 text-white text-sm font-bold rounded-xl shadow-sm transition flex items-center gap-2">
                        <i class="fas fa-check-circle"></i> ቅንብሮችን አስቀምጥ (Save Settings)
                    </button>
                </div>
            </div>

        </div>
    </section>

    </div> <!-- End of main-app-wrapper -->

    <!-- ማሳወቂያ መልዕክት (Toast Notification) -->
    <div id="toast" class="fixed bottom-5 right-5 bg-gray-900 text-white px-4 py-3 rounded-xl shadow-lg text-sm font-medium transform translate-y-20 opacity-0 transition-all duration-300 z-50">
        መረጃው ተዘምኗል!
    </div>

    <script>
        // የሲስተም ዳታ መያዣ (In-Memory State + Session persistence)
        let savedCVs = [];
        let currentEditingId = null;
        let currentFaceDataUrl = "";
        let currentFullDataUrl = "";
        let currentPassportDocUrl = "";
        let agencySettings = {
            arName: "مكتب كنان للإستقدام",
            enName: "Kenan Recruitment office",
            phone: "+966503263667/+966500564505",
            refPrefix: "KBDF-",
            logoUrl: "",
            adminUser: "admin",
            adminPass: "admin123",
            geminiApiKey: ""
        };

        window.onload = function() {
            loadStoredSystemData();
            applyAgencySettingsToForm();
            updateCV();
            renderDashboard();
        };

        // መረጃዎችን ከብራውዘር ማስታወሻ መጫን (ለአድሚን ሙከራ)
        function loadStoredSystemData() {
            try {
                const storedSettings = sessionStorage.getItem('rec_admin_settings');
                if (storedSettings) {
                    agencySettings = { ...agencySettings, ...JSON.parse(storedSettings) };
                }
                const storedCVs = sessionStorage.getItem('rec_saved_cvs');
                if (storedCVs) {
                    savedCVs = JSON.parse(storedCVs);
                }
                if (sessionStorage.getItem('rec_admin_logged_in') === 'true') {
                    document.getElementById('admin-login-screen').classList.add('hidden');
                    document.getElementById('main-app-wrapper').classList.remove('hidden');
                }
            } catch (e) {}

            // ቅንብር ገጹን መሙላት
            document.getElementById('set-agency-ar').value = agencySettings.arName;
            document.getElementById('set-agency-en').value = agencySettings.enName;
            document.getElementById('set-agency-phone').value = agencySettings.phone;
            document.getElementById('set-ref-prefix').value = agencySettings.refPrefix;
            document.getElementById('set-admin-user').value = agencySettings.adminUser;
            document.getElementById('set-admin-pass').value = agencySettings.adminPass;
            document.getElementById('set-gemini-key').value = agencySettings.geminiApiKey;
            document.getElementById('nav-agency-title').textContent = agencySettings.enName + ' (Admin)';
        }

        function persistSystemData() {
            try {
                sessionStorage.setItem('rec_admin_settings', JSON.stringify(agencySettings));
                sessionStorage.setItem('rec_saved_cvs', JSON.stringify(savedCVs));
            } catch (e) {}
        }

        // የአድሚን መግቢያ (Admin Login)
        function handleAdminLogin(e) {
            e.preventDefault();
            const user = document.getElementById('login-username').value.trim();
            const pass = document.getElementById('login-password').value.trim();
            const errEl = document.getElementById('login-error');

            if (user === agencySettings.adminUser && pass === agencySettings.adminPass) {
                errEl.classList.add('hidden');
                document.getElementById('admin-login-screen').classList.add('hidden');
                document.getElementById('main-app-wrapper').classList.remove('hidden');
                try { sessionStorage.setItem('rec_admin_logged_in', 'true'); } catch (e) {}
                showToast('እንኳን በደህና መጡ አድሚን!');
            } else {
                errEl.classList.remove('hidden');
            }
        }

        // ከአድሚን መውጫ (Logout)
        function handleAdminLogout() {
            try { sessionStorage.removeItem('rec_admin_logged_in'); } catch (e) {}
            document.getElementById('main-app-wrapper').classList.add('hidden');
            document.getElementById('admin-login-screen').classList.remove('hidden');
        }

        // ገጾችን መቀያየሪያ (Builder / Dashboard / Settings)
        function switchTab(tabName) {
            const views = ['builder', 'dashboard', 'settings'];
            views.forEach(v => {
                document.getElementById('view-' + v).classList.add('hidden');
                const btn = document.getElementById('tab-btn-' + v);
                btn.classList.remove('bg-sky-700', 'text-white');
                btn.classList.add('bg-gray-100', 'text-gray-700');
            });

            document.getElementById('view-' + tabName).classList.remove('hidden');
            const activeBtn = document.getElementById('tab-btn-' + tabName);
            activeBtn.classList.remove('bg-gray-100', 'text-gray-700');
            activeBtn.classList.add('bg-sky-700', 'text-white');

            if (tabName === 'dashboard') {
                renderDashboard();
            }
        }

        // የቅንብር ገጽ አርማ መጫኛ
        function handleSettingsLogoUpload(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                agencySettings.logoUrl = e.target.result;
                document.getElementById('settings-logo-preview').innerHTML = `<img src="${agencySettings.logoUrl}" class="w-full h-full object-contain">`;
                showToast('አርማው ተመርጧል፤ "ቅንብሮችን አስቀምጥ" የሚለውን ይጫኑ።');
            };
            reader.readAsDataURL(file);
        }

        // የአድሚን ቅንብሮችን ማስቀመጫ
        function saveAdminSettings() {
            agencySettings.arName = document.getElementById('set-agency-ar').value;
            agencySettings.enName = document.getElementById('set-agency-en').value;
            agencySettings.phone = document.getElementById('set-agency-phone').value;
            agencySettings.refPrefix = document.getElementById('set-ref-prefix').value;
            agencySettings.adminUser = document.getElementById('set-admin-user').value.trim() || 'admin';
            agencySettings.adminPass = document.getElementById('set-admin-pass').value.trim() || 'admin123';
            agencySettings.geminiApiKey = document.getElementById('set-gemini-key').value.trim();

            document.getElementById('nav-agency-title').textContent = agencySettings.enName + ' (Admin)';
            persistSystemData();
            applyAgencySettingsToForm();
            updateCV();
            showToast('የድርጅት እና የአድሚን ቅንብሮች ተቀምጠዋል!');
        }

        function applyAgencySettingsToForm() {
            document.getElementById('input-agency-ar').value = agencySettings.arName;
            document.getElementById('input-agency-en').value = agencySettings.enName;
            document.getElementById('input-agency-phone').value = agencySettings.phone;
            if (!currentEditingId) {
                const nextNum = 265 + savedCVs.length;
                document.getElementById('input-ref-no').value = agencySettings.refPrefix + nextNum;
            }
            if (agencySettings.logoUrl) {
                setLogoImages(agencySettings.logoUrl);
                document.getElementById('settings-logo-preview').innerHTML = `<img src="${agencySettings.logoUrl}" class="w-full h-full object-contain">`;
            }
        }

        function setLogoImages(url) {
            document.getElementById('agency-logo-form-preview').innerHTML = `<img src="${url}" class="w-full h-full object-contain">`;
            document.getElementById('default-globe-svg').classList.add('hidden');
            const img1 = document.getElementById('custom-logo-img');
            img1.src = url;
            img1.classList.remove('hidden');

            document.getElementById('default-globe-svg-p2').classList.add('hidden');
            const img2 = document.getElementById('custom-logo-img-p2');
            img2.src = url;
            img2.classList.remove('hidden');
        }

        // የድርጅት አርማ መቀየሪያ
        function handleLogoUpload(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const url = e.target.result;
                setLogoImages(url);
                showToast('የድርጅት አርማ ተቀይሯል!');
            };
            reader.readAsDataURL(file);
        }

        // ፓስፖርት ሳይዝ ፎቶ መጫኛ
        function handleFacePhotoUpload(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                currentFaceDataUrl = e.target.result;
                document.getElementById('form-face-preview').innerHTML = `<img src="${currentFaceDataUrl}" class="w-full h-full object-cover">`;
                
                const prevImg = document.getElementById('preview-face-img');
                prevImg.src = currentFaceDataUrl;
                prevImg.classList.remove('hidden');
                document.getElementById('preview-face-placeholder').classList.add('hidden');
                showToast('ፓስፖርት ሳይዝ ፎቶ ተጨምሯል!');
            };
            reader.readAsDataURL(file);
        }

        // የቁም ፎቶ መጫኛ
        function handleFullPhotoUpload(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                currentFullDataUrl = e.target.result;
                document.getElementById('form-full-preview').innerHTML = `<img src="${currentFullDataUrl}" class="w-full h-full object-cover object-top">`;
                
                const prevImg = document.getElementById('preview-full-img');
                prevImg.src = currentFullDataUrl;
                prevImg.classList.remove('hidden');
                document.getElementById('preview-full-placeholder').classList.add('hidden');
                showToast('የቁም ፎቶው በCVው ላይ ተጨምሯል!');
            };
            reader.readAsDataURL(file);
        }

        // ፓስፖርት በመጫን መረጃን በራስ-ሰር መሙያ እና 2ኛ ገጽ ላይ ማያያዝ (Gemini AI OCR)
        async function handlePassportUpload(event) {
            const file = event.target.files[0];
            if (!file) return;

            // 1. ወዲያውኑ የፓስፖርቱን ፎቶ 2ኛው ገጽ ላይ ማሳየት
            const previewReader = new FileReader();
            previewReader.onload = function(e) {
                currentPassportDocUrl = e.target.result;
                const docImg = document.getElementById('preview-passport-doc-img');
                docImg.src = currentPassportDocUrl;
                docImg.classList.remove('hidden');
                document.getElementById('preview-passport-doc-placeholder').classList.add('hidden');
            };
            previewReader.readAsDataURL(file);

            const promptEl = document.getElementById('passport-upload-prompt');
            const loadingEl = document.getElementById('passport-loading');
            promptEl.classList.add('hidden');
            loadingEl.classList.remove('hidden');
            loadingEl.classList.add('flex');

            try {
                const base64Data = await fileToBase64(file);
                const mimeType = file.type || 'image/jpeg';

                const apiKey = (agencySettings.geminiApiKey || "").trim();
                if (!apiKey) {
                    throw new Error("እባክዎ መጀመሪያ በቅንብር (Settings) ውስጥ Google Gemini API Key ያስገቡ!");
                }

                // Gemini 2.5 Flash ወይም 1.5 Flash በነጻ API Key በፍጥነት ይሰራሉ
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${apiKey}`;

                const systemPrompt = "You are an expert passport OCR system for an international recruitment agency. Extract exact details in uppercase English from the passport image.";
                const userPrompt = "Extract the applicant's full name (Given names + Surname in standard order), passport number, nationality (e.g., ETHIOPIAN), date of birth (formatted like 19 JUL 1993), and place of birth (e.g., BATU or ADDIS ABABA) from this passport image. Return ONLY valid JSON with keys: fullName, passportNumber, nationality, dateOfBirth, placeOfBirth.";

                const payload = {
                    contents: [{
                        role: "user",
                        parts: [
                            { text: userPrompt },
                            {
                                inlineData: {
                                    mimeType: mimeType,
                                    data: base64Data
                                }
                            }
                        ]
                    }],
                    systemInstruction: {
                        parts: [{ text: systemPrompt }]
                    },
                    generationConfig: {
                        responseMimeType: "application/json"
                    }
                };

                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                if (!response.ok) {
                    const errText = await response.text();
                    console.error("Gemini API Error:", errText);
                    throw new Error("API ስህተት: " + response.status);
                }

                const result = await response.json();
                const textResponse = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                
                if (textResponse) {
                    const cleanJson = textResponse.replace(/```json|```/g, '').trim();
                    const data = JSON.parse(cleanJson);
                    if (data.fullName) document.getElementById('input-name').value = data.fullName.toUpperCase();
                    if (data.passportNumber) document.getElementById('input-passport').value = data.passportNumber.toUpperCase();
                    if (data.nationality) document.getElementById('input-nationality').value = data.nationality.toUpperCase();
                    if (data.dateOfBirth) document.getElementById('input-dob').value = data.dateOfBirth.toUpperCase();
                    if (data.placeOfBirth) document.getElementById('input-pob').value = data.placeOfBirth.toUpperCase();

                    updateCV();
                    showToast('የፓስፖርት መረጃው ተነብቦ ቅጹ ተሞልቷል!');
                } else {
                    throw new Error("ምንም መረጃ አልተገኘም");
                }
            } catch (error) {
                console.error("Passport Scan Error:", error);
                showToast('ስህተት: ' + error.message);
            } finally {
                promptEl.classList.remove('hidden');
                loadingEl.classList.add('hidden');
                loadingEl.classList.remove('flex');
                event.target.value = '';
            }
        }

        // አሁን የተሰራውን CV ወደ አድሚን መዝገብ ማስቀመጫ (Save CV Record)
        function saveCurrentCV() {
            const fullName = document.getElementById('input-name').value.trim().toUpperCase();
            if (!fullName) {
                showToast('እባክዎ መጀመሪያ የአመልካቹን ሙሉ ስም ያስገቡ!');
                return;
            }

            const cvRecord = {
                id: currentEditingId || 'cv_' + Date.now(),
                updatedAt: new Date().toLocaleDateString('en-GB', { day: '2-digit', month: 'short', year: 'numeric' }),
                agencyAr: document.getElementById('input-agency-ar').value,
                agencyEn: document.getElementById('input-agency-en').value,
                agencyPhone: document.getElementById('input-agency-phone').value,
                refNo: document.getElementById('input-ref-no').value,
                name: fullName,
                position: document.getElementById('input-position').value,
                salary: document.getElementById('input-salary').value,
                religion: document.getElementById('input-religion').value,
                height: document.getElementById('input-height').value,
                weight: document.getElementById('input-weight').value,
                passport: document.getElementById('input-passport').value.toUpperCase(),
                nationality: document.getElementById('input-nationality').value,
                address: document.getElementById('input-address').value,
                dob: document.getElementById('input-dob').value,
                pob: document.getElementById('input-pob').value,
                marital: document.getElementById('input-marital').value,
                children: document.getElementById('input-children').value,
                english: document.getElementById('input-english').value,
                arabic: document.getElementById('input-arabic').value,
                education: document.getElementById('input-education').value,
                exp1Period: document.getElementById('exp1-period').value,
                exp1Pos: document.getElementById('exp1-pos').value,
                exp1Country: document.getElementById('exp1-country').value,
                exp2Period: document.getElementById('exp2-period').value,
                exp2Pos: document.getElementById('exp2-pos').value,
                exp2Country: document.getElementById('exp2-country').value,
                skills: {
                    ironing: document.getElementById('skill-ironing').checked,
                    babysitting: document.getElementById('skill-babysitting').checked,
                    cooking: document.getElementById('skill-cooking').checked,
                    childrencare: document.getElementById('skill-childrencare').checked,
                    arabiccooking: document.getElementById('skill-arabiccooking').checked,
                    tutoring: document.getElementById('skill-tutoring').checked,
                    sewing: document.getElementById('skill-sewing').checked,
                    cleaning: document.getElementById('skill-cleaning').checked,
                    computer: document.getElementById('skill-computer').checked,
                    washing: document.getElementById('skill-washing').checked
                },
                otherSkills: document.getElementById('input-other-skills').value,
                remarks: document.getElementById('input-remarks').value,
                facePhoto: currentFaceDataUrl,
                fullPhoto: currentFullDataUrl,
                passportDoc: currentPassportDocUrl
            };

            const existingIndex = savedCVs.findIndex(item => item.id === cvRecord.id);
            if (existingIndex > -1) {
                savedCVs[existingIndex] = cvRecord;
                showToast('የ' + fullName + ' መረጃ ተሻሽሎ ተቀምጧል!');
            } else {
                savedCVs.unshift(cvRecord);
                currentEditingId = cvRecord.id;
                showToast('የ' + fullName + ' CV በአድሚን መዝገብ ውስጥ ተቀምጧል!');
            }

            document.getElementById('editing-status-badge').innerHTML = `<i class="fas fa-edit"></i> በማስተካከል ላይ: ${fullName}`;
            persistSystemData();
            renderDashboard();
        }

        // የዳሽቦርድ ሰንጠረዥን ማሳያ
        function renderDashboard() {
            const tbody = document.getElementById('dashboard-table-body');
            const emptyState = document.getElementById('dashboard-empty-state');
            const badge = document.getElementById('saved-count-badge');
            const query = (document.getElementById('dashboard-search')?.value || '').toLowerCase().trim();

            badge.textContent = savedCVs.length;

            const filtered = savedCVs.filter(cv => 
                cv.name.toLowerCase().includes(query) ||
                cv.passport.toLowerCase().includes(query) ||
                cv.refNo.toLowerCase().includes(query)
            );

            if (filtered.length === 0) {
                tbody.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');
            tbody.innerHTML = filtered.map(cv => `
                <tr class="hover:bg-sky-50/50 transition">
                    <td class="py-3 px-4">
                        <div class="w-10 h-12 rounded bg-gray-100 border border-gray-300 overflow-hidden flex items-center justify-center">
                            ${cv.facePhoto ? `<img src="${cv.facePhoto}" class="w-full h-full object-cover">` : `<i class="fas fa-user text-gray-400"></i>`}
                        </div>
                    </td>
                    <td class="py-3 px-4 font-bold text-sky-800 text-xs">${cv.refNo}</td>
                    <td class="py-3 px-4 font-extrabold text-gray-900 text-xs sm:text-sm">${cv.name}</td>
                    <td class="py-3 px-4 font-mono text-xs text-gray-700">${cv.passport || '-'}</td>
                    <td class="py-3 px-4 text-xs font-semibold text-gray-700">${cv.position}</td>
                    <td class="py-3 px-4 text-xs text-gray-500">${cv.updatedAt}</td>
                    <td class="py-3 px-4 text-right space-x-1 space-x-reverse">
                        <button onclick="loadCVForEdit('${cv.id}')" class="px-2.5 py-1.5 bg-sky-100 hover:bg-sky-200 text-sky-800 rounded-lg text-xs font-bold transition" title="ክፈት / አስተካክል">
                            <i class="fas fa-edit"></i> ክፈት
                        </button>
                        <button onclick="deleteCVRecord('${cv.id}')" class="px-2.5 py-1.5 bg-red-50 hover:bg-red-100 text-red-600 rounded-lg text-xs font-bold transition" title="ሰርዝ">
                            <i class="fas fa-trash"></i>
                        </button>
                    </td>
                </tr>
            `).join('');
        }

        // የተመዘገበ CVን መልሶ ለማስተካከል ወይም PDF ለማውረድ መክፈት
        function loadCVForEdit(id) {
            const cv = savedCVs.find(item => item.id === id);
            if (!cv) return;

            currentEditingId = cv.id;
            document.getElementById('editing-status-badge').innerHTML = `<i class="fas fa-edit"></i> በማስተካከል ላይ: ${cv.name}`;

            document.getElementById('input-agency-ar').value = cv.agencyAr;
            document.getElementById('input-agency-en').value = cv.agencyEn;
            document.getElementById('input-agency-phone').value = cv.agencyPhone;
            document.getElementById('input-ref-no').value = cv.refNo;
            document.getElementById('input-name').value = cv.name;
            document.getElementById('input-position').value = cv.position;
            document.getElementById('input-salary').value = cv.salary;
            document.getElementById('input-religion').value = cv.religion;
            document.getElementById('input-height').value = cv.height;
            document.getElementById('input-weight').value = cv.weight;
            document.getElementById('input-passport').value = cv.passport;
            document.getElementById('input-nationality').value = cv.nationality;
            document.getElementById('input-address').value = cv.address;
            document.getElementById('input-dob').value = cv.dob;
            document.getElementById('input-pob').value = cv.pob;
            document.getElementById('input-marital').value = cv.marital;
            document.getElementById('input-children').value = cv.children;
            document.getElementById('input-english').value = cv.english;
            document.getElementById('input-arabic').value = cv.arabic;
            document.getElementById('input-education').value = cv.education;
            document.getElementById('exp1-period').value = cv.exp1Period;
            document.getElementById('exp1-pos').value = cv.exp1Pos;
            document.getElementById('exp1-country').value = cv.exp1Country;
            document.getElementById('exp2-period').value = cv.exp2Period;
            document.getElementById('exp2-pos').value = cv.exp2Pos;
            document.getElementById('exp2-country').value = cv.exp2Country;

            if (cv.skills) {
                Object.keys(cv.skills).forEach(k => {
                    const el = document.getElementById('skill-' + k);
                    if (el) el.checked = cv.skills[k];
                });
            }
            document.getElementById('input-other-skills').value = cv.otherSkills || '';
            document.getElementById('input-remarks').value = cv.remarks || '';

            // ፎቶዎችን መመለስ
            currentFaceDataUrl = cv.facePhoto || '';
            if (currentFaceDataUrl) {
                document.getElementById('form-face-preview').innerHTML = `<img src="${currentFaceDataUrl}" class="w-full h-full object-cover">`;
                const prevImg = document.getElementById('preview-face-img');
                prevImg.src = currentFaceDataUrl;
                prevImg.classList.remove('hidden');
                document.getElementById('preview-face-placeholder').classList.add('hidden');
            }

            currentFullDataUrl = cv.fullPhoto || '';
            if (currentFullDataUrl) {
                document.getElementById('form-full-preview').innerHTML = `<img src="${currentFullDataUrl}" class="w-full h-full object-cover object-top">`;
                const prevImg = document.getElementById('preview-full-img');
                prevImg.src = currentFullDataUrl;
                prevImg.classList.remove('hidden');
                document.getElementById('preview-full-placeholder').classList.add('hidden');
            }

            currentPassportDocUrl = cv.passportDoc || '';
            if (currentPassportDocUrl) {
                const docImg = document.getElementById('preview-passport-doc-img');
                docImg.src = currentPassportDocUrl;
                docImg.classList.remove('hidden');
                document.getElementById('preview-passport-doc-placeholder').classList.add('hidden');
            }

            updateCV();
            switchTab('builder');
            showToast('የ' + cv.name + ' CV ተከፍቷል!');
        }

        function deleteCVRecord(id) {
            savedCVs = savedCVs.filter(item => item.id !== id);
            if (currentEditingId === id) {
                currentEditingId = null;
                document.getElementById('editing-status-badge').innerHTML = `<i class="fas fa-plus-circle"></i> አዲስ CV በመስራት ላይ`;
            }
            persistSystemData();
            renderDashboard();
            showToast('መዝገቡ ተሰርዟል!');
        }

        function exportAllBackup() {
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(savedCVs, null, 2));
            const downloadAnchor = document.createElement('a');
            downloadAnchor.setAttribute("href", dataStr);
            downloadAnchor.setAttribute("download", "recruitment_cvs_backup.json");
            document.body.appendChild(downloadAnchor);
            downloadAnchor.click();
            downloadAnchor.remove();
            showToast('ሙሉ የCV መዝገብ ባክአፕ ወርዷል!');
        }

        function startNewCV() {
            currentEditingId = null;
            document.getElementById('editing-status-badge').innerHTML = `<i class="fas fa-plus-circle"></i> አዲስ CV በመስራት ላይ`;
            clearForm();
            applyAgencySettingsToForm();
            updateCV();
        }

        // የCV ቀጥታ እይታን ማዘመኛ
        function updateCV() {
            // Agency Header
            const arName = document.getElementById('input-agency-ar').value;
            const enName = document.getElementById('input-agency-en').value;
            document.getElementById('preview-agency-ar').textContent = arName;
            document.getElementById('preview-agency-en').textContent = enName;
            document.getElementById('preview-agency-ar-p2').textContent = arName;
            document.getElementById('preview-agency-en-p2').textContent = enName;

            document.getElementById('preview-agency-phone').textContent = document.getElementById('input-agency-phone').value;
            document.getElementById('preview-ref-no').textContent = document.getElementById('input-ref-no').value;

            // Personal Details
            document.getElementById('preview-name').textContent = document.getElementById('input-name').value || 'FULL NAME';
            document.getElementById('preview-position').textContent = document.getElementById('input-position').value;
            document.getElementById('preview-salary').textContent = document.getElementById('input-salary').value;
            document.getElementById('preview-religion').textContent = document.getElementById('input-religion').value;
            document.getElementById('preview-height').textContent = document.getElementById('input-height').value;
            document.getElementById('preview-weight').textContent = document.getElementById('input-weight').value;
            document.getElementById('preview-passport').textContent = document.getElementById('input-passport').value;
            document.getElementById('preview-nationality').textContent = document.getElementById('input-nationality').value;
            document.getElementById('preview-address').textContent = document.getElementById('input-address').value;
            document.getElementById('preview-dob').textContent = document.getElementById('input-dob').value;
            document.getElementById('preview-pob').textContent = document.getElementById('input-pob').value;
            document.getElementById('preview-marital').textContent = document.getElementById('input-marital').value;
            document.getElementById('preview-children').textContent = document.getElementById('input-children').value;

            // Languages & Education
            document.getElementById('preview-english').textContent = document.getElementById('input-english').value;
            document.getElementById('preview-arabic').textContent = document.getElementById('input-arabic').value;
            document.getElementById('preview-education').textContent = document.getElementById('input-education').value;

            // Previous Employment Abroad
            document.getElementById('preview-exp1-period').textContent = document.getElementById('exp1-period').value;
            document.getElementById('preview-exp1-pos').textContent = document.getElementById('exp1-pos').value;
            document.getElementById('preview-exp1-country').textContent = document.getElementById('exp1-country').value;
            document.getElementById('preview-exp2-period').textContent = document.getElementById('exp2-period').value;
            document.getElementById('preview-exp2-pos').textContent = document.getElementById('exp2-pos').value;
            document.getElementById('preview-exp2-country').textContent = document.getElementById('exp2-country').value;

            // Skills Checkboxes
            const skills = [
                'ironing', 'babysitting', 'cooking', 'childrencare',
                'arabiccooking', 'tutoring', 'sewing', 'cleaning',
                'computer', 'washing'
            ];
            skills.forEach(s => {
                const checked = document.getElementById('skill-' + s).checked;
                document.getElementById('prev-skill-' + s).textContent = checked ? 'YES' : '';
            });

            document.getElementById('preview-other-skills').textContent = document.getElementById('input-other-skills').value;
            document.getElementById('preview-remarks').textContent = document.getElementById('input-remarks').value;
        }

        // ናሙና መረጃ መሙያ (ልክ በፎቶው ላይ እንዳለው የZena Abera Ajamo ናሙና)
        function fillSampleData() {
            document.getElementById('input-agency-ar').value = 'مكتب كنان للإستقدام';
            document.getElementById('input-agency-en').value = 'Kenan Recruitment office';
            document.getElementById('input-agency-phone').value = '+966503263667/+966500564505';
            document.getElementById('input-ref-no').value = 'KBDF-265';

            document.getElementById('input-name').value = 'ZENA ABERA AJAMO';
            document.getElementById('input-position').value = 'HOUSEMAID';
            document.getElementById('input-salary').value = '1000';
            document.getElementById('input-religion').value = 'NON MUSLIM';
            document.getElementById('input-height').value = '161.3CM';
            document.getElementById('input-weight').value = '60 KG';
            document.getElementById('input-passport').value = 'EP8625769';
            document.getElementById('input-nationality').value = 'ETHIOPIAN';
            document.getElementById('input-address').value = 'ADDIS ABABA';
            document.getElementById('input-dob').value = '19 JUL 1993';
            document.getElementById('input-pob').value = 'BATU';
            document.getElementById('input-marital').value = 'SINGLE';
            document.getElementById('input-children').value = 'NO';

            document.getElementById('skill-ironing').checked = false;
            document.getElementById('skill-cooking').checked = false;
            document.getElementById('skill-arabiccooking').checked = false;
            document.getElementById('skill-sewing').checked = false;
            document.getElementById('skill-computer').checked = false;

            document.getElementById('skill-babysitting').checked = true;
            document.getElementById('skill-childrencare').checked = true;
            document.getElementById('skill-tutoring').checked = true;
            document.getElementById('skill-cleaning').checked = true;
            document.getElementById('skill-washing').checked = true;

            document.getElementById('input-remarks').value = 'SHE IS READY TO FOR KSA';

            updateCV();
            showToast('የናሙና መረጃ (Zena Abera) ተሞልቷል!');
        }

        // ቅጹን ማጽጃ
        function clearForm() {
            const textInputs = [
                'input-name', 'input-passport', 'input-dob', 'input-pob',
                'input-education', 'exp1-period', 'exp1-pos', 'exp1-country',
                'exp2-period', 'exp2-pos', 'exp2-country', 'input-other-skills'
            ];
            textInputs.forEach(id => document.getElementById(id).value = '');
            
            currentFaceDataUrl = "";
            currentFullDataUrl = "";
            currentPassportDocUrl = "";

            document.getElementById('preview-face-img').classList.add('hidden');
            document.getElementById('preview-face-placeholder').classList.remove('hidden');
            document.getElementById('form-face-preview').innerHTML = `<i class="fas fa-user text-gray-400 text-xl"></i>`;

            document.getElementById('preview-full-img').classList.add('hidden');
            document.getElementById('preview-full-placeholder').classList.remove('hidden');
            document.getElementById('form-full-preview').innerHTML = `<i class="fas fa-person text-gray-400 text-xl"></i>`;

            document.getElementById('preview-passport-doc-img').classList.add('hidden');
            document.getElementById('preview-passport-doc-placeholder').classList.remove('hidden');

            updateCV();
            showToast('ቅጹ ጸድቷል!');
        }

        function fileToBase64(file) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = () => resolve(reader.result.split(',')[1]);
                reader.onerror = reject;
                reader.readAsDataURL(file);
            });
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.remove('translate-y-20', 'opacity-0');
            setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 2500);
        }
    </script>
</body>
</html>
```
