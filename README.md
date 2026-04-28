<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal Estudiante | Inshottur Cambrils</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800;900&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #000;
            color: #fff;
            margin: 0;
            overflow: hidden;
        }

        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #000;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #1f2937;
            border-radius: 10px;
        }

        .fade-in { animation: fadeIn 0.3s ease-out forwards; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .modal-blur {
            backdrop-filter: blur(8px);
            background-color: rgba(0, 0, 0, 0.8);
        }
    </style>
</head>
<body>

    <!-- PANTALLA DE LOGIN -->
    <div id="login-screen" class="min-h-screen flex items-center justify-center p-4">
        <div class="max-w-md w-full bg-gray-900 rounded-[2.5rem] p-8 border border-gray-800 shadow-2xl relative overflow-hidden">
            <div class="absolute top-0 left-0 w-full h-1.5 bg-gradient-to-r from-blue-600 to-indigo-600"></div>
            <div class="flex justify-center mb-6">
                <div class="w-20 h-20 bg-blue-600 rounded-3xl flex items-center justify-center shadow-xl">
                    <i class="fas fa-lock text-white text-4xl"></i>
                </div>
            </div>
            <h2 class="text-2xl font-black text-center text-white mb-1 tracking-tight">Portal Inshottur</h2>
            <p class="text-gray-500 text-center mb-8 text-[10px] uppercase tracking-widest font-bold italic">Acceso Alumnos Autorizados</p>
            
            <form id="login-form" class="space-y-5">
                <div class="space-y-1">
                    <label class="text-[10px] uppercase font-black text-gray-500 ml-2">Correo Corporativo</label>
                    <input type="email" id="email-input" placeholder="alumno@inshotturcambrils.com" class="w-full bg-black border border-gray-800 rounded-2xl px-5 py-4 text-white focus:border-blue-500 outline-none transition-all" required>
                </div>
                <div class="space-y-1 relative">
                    <label class="text-[10px] uppercase font-black text-gray-500 ml-2">Contraseña</label>
                    <input type="password" id="pass-input" placeholder="••••••••" class="w-full bg-black border border-gray-800 rounded-2xl px-5 py-4 text-white focus:border-blue-500 outline-none transition-all" required>
                    <button type="button" id="toggle-pass" class="absolute right-4 top-[42px] text-gray-600 hover:text-white">
                        <i class="fas fa-eye" id="eye-icon"></i>
                    </button>
                </div>
                <div id="login-error" class="hidden text-red-400 text-xs font-bold uppercase p-3 bg-red-400/5 rounded-xl border border-red-400/20 animate-pulse"></div>
                <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-black py-4 rounded-2xl transition-all shadow-lg text-xs uppercase tracking-widest active:scale-95">
                    Iniciar Sesión
                </button>
            </form>
            <p class="text-center text-gray-600 text-[9px] mt-6 uppercase font-bold">© 2024 Escuela de Hostelería y Turismo de Cambrils</p>
        </div>
    </div>

    <!-- PANTALLA PRINCIPAL (DASHBOARD) -->
    <div id="app-screen" class="hidden flex h-screen overflow-hidden">
        
        <!-- SIDEBAR DESKTOP -->
        <aside class="w-72 bg-gray-900 border-r border-gray-800 hidden lg:flex flex-col p-6">
            <div class="flex items-center space-x-3 px-2 mb-12">
                <div class="w-10 h-10 bg-blue-600 rounded-xl flex items-center justify-center font-black text-xl italic shadow-lg">I</div>
                <span class="text-xl font-black tracking-tighter uppercase italic">Inshottur</span>
            </div>
            <nav class="flex-1 space-y-2" id="desktop-nav">
                <button onclick="navigate('dashboard')" data-tab="dashboard" class="nav-btn active w-full flex items-center gap-4 px-5 py-4 rounded-2xl transition-all font-bold text-sm">
                    <i class="fas fa-home w-6"></i> Panel Inicio
                </button>
                <button onclick="navigate('locker')" data-tab="locker" class="nav-btn w-full flex items-center gap-4 px-5 py-4 rounded-2xl transition-all font-bold text-sm text-gray-500 hover:bg-gray-800 hover:text-white">
                    <i class="fas fa-lock w-6"></i> Mi Taquilla
                </button>
                <button onclick="navigate('teachers')" data-tab="teachers" class="nav-btn w-full flex items-center gap-4 px-5 py-4 rounded-2xl transition-all font-bold text-sm text-gray-500 hover:bg-gray-800 hover:text-white">
                    <i class="fas fa-graduation-cap w-6"></i> Profesores
                </button>
                <button onclick="navigate('jobs')" data-tab="jobs" class="nav-btn w-full flex items-center gap-4 px-5 py-4 rounded-2xl transition-all font-bold text-sm text-gray-500 hover:bg-gray-800 hover:text-white">
                    <i class="fas fa-briefcase w-6"></i> Bolsa Empleo
                </button>
                <button onclick="navigate('mail')" data-tab="mail" class="nav-btn w-full flex items-center gap-4 px-5 py-4 rounded-2xl transition-all font-bold text-sm text-gray-500 hover:bg-gray-800 hover:text-white">
                    <i class="fas fa-envelope w-6"></i> Mensajería
                </button>
            </nav>
            <div class="mt-auto pt-6">
                <button onclick="openLogoutModal()" class="w-full flex items-center justify-center gap-3 py-4 bg-red-500/5 hover:bg-red-500/15 text-red-500 rounded-2xl border border-red-500/10 font-black text-[10px] uppercase tracking-widest transition-all">
                    <i class="fas fa-sign-out-alt"></i> Cerrar Sesión
                </button>
            </div>
        </aside>

        <!-- CONTENIDO PRINCIPAL -->
        <main class="flex-1 flex flex-col overflow-hidden">
            <!-- Header -->
            <header class="h-24 border-b border-gray-800 flex items-center justify-between px-8 bg-black/90 backdrop-blur-xl shrink-0 z-40">
                <div class="flex items-center gap-4">
                    <button id="mobile-menu-toggle" class="lg:hidden p-3 bg-gray-900 rounded-xl border border-gray-800 text-gray-400">
                        <i class="fas fa-bars"></i>
                    </button>
                    <h1 id="page-title" class="text-2xl font-black tracking-tight uppercase italic underline decoration-blue-600 decoration-4 underline-offset-8">Dashboard Estudiante</h1>
                </div>
                <div class="flex items-center gap-4">
                    <div class="text-right hidden sm:block">
                        <p id="user-display-name" class="text-xs font-black"></p>
                        <p id="user-display-class" class="text-[10px] text-blue-500 font-bold uppercase tracking-widest"></p>
                    </div>
                    <div id="user-avatar" class="w-11 h-11 bg-gradient-to-br from-blue-500 to-indigo-600 rounded-xl flex items-center justify-center font-black text-white border border-white/10 shadow-lg">?</div>
                </div>
            </header>

            <!-- Secciones -->
            <div id="content-area" class="flex-1 overflow-y-auto p-8 max-w-7xl mx-auto w-full custom-scrollbar">
                
                <!-- Sección Dashboard -->
                <section id="tab-dashboard" class="tab-content fade-in space-y-10">
                    <div class="bg-gradient-to-br from-blue-600 to-indigo-900 rounded-[3rem] p-12 shadow-2xl relative overflow-hidden group">
                        <div class="absolute top-0 right-0 p-8 opacity-10 group-hover:rotate-12 transition-transform duration-700">
                            <i class="fas fa-shield-alt text-[200px]"></i>
                        </div>
                        <h2 class="text-5xl font-black mb-4 tracking-tighter italic uppercase" id="welcome-msg">BIENVENIDO</h2>
                        <p class="text-blue-100/70 text-lg max-w-lg font-medium">Portal oficial de la Escuela de Hostelería de Cambrils. Todo tu progreso en un solo lugar.</p>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                        <div onclick="navigate('locker')" class="bg-gray-900 border border-gray-800 rounded-[2.5rem] p-8 hover:border-blue-500 transition-all cursor-pointer group">
                            <i class="fas fa-lock text-blue-500 mb-6 group-hover:scale-110 transition-transform text-3xl"></i>
                            <h3 class="text-xl font-black mb-1">Mi Taquilla</h3>
                            <p id="locker-summary" class="text-gray-500 text-sm">Gestiona tu espacio personal.</p>
                        </div>
                        <div onclick="navigate('teachers')" class="bg-gray-900 border border-gray-800 rounded-[2.5rem] p-8 hover:border-white/20 transition-all cursor-pointer group">
                            <i class="fas fa-graduation-cap text-white mb-6 group-hover:scale-110 transition-transform text-3xl"></i>
                            <h3 class="text-xl font-black mb-1">Profesores</h3>
                            <p class="text-gray-500 text-sm">Consulta dudas con tus docentes.</p>
                        </div>
                        <div onclick="navigate('mail')" class="bg-gray-900 border border-gray-800 rounded-[2.5rem] p-8 hover:border-indigo-500 transition-all cursor-pointer group">
                            <i class="fas fa-envelope text-indigo-500 mb-6 group-hover:scale-110 transition-transform text-3xl"></i>
                            <h3 class="text-xl font-black mb-1">Mensajería</h3>
                            <p class="text-gray-500 text-sm">Novedades de secretaría y cursos.</p>
                        </div>
                    </div>
                </section>

                <!-- Sección Taquilla -->
                <section id="tab-locker" class="tab-content hidden fade-in max-w-3xl mx-auto space-y-8">
                    <div class="bg-gray-900 border border-gray-800 rounded-[3rem] p-10 text-center">
                        <div class="w-20 h-20 bg-blue-500/10 text-blue-500 rounded-3xl flex items-center justify-center mx-auto mb-6"><i class="fas fa-lock text-4xl"></i></div>
                        <h2 id="locker-number-title" class="text-4xl font-black mb-2 tracking-tighter italic">TAQUILLA ---</h2>
                        <p class="text-gray-500 mb-8 font-bold uppercase text-[10px] tracking-[0.2em]">CÓDIGO DE ACCESO PERSONAL E INTRANSFERIBLE</p>
                        <div class="bg-black/50 border border-gray-800 p-8 rounded-3xl inline-block shadow-inner">
                            <div class="flex gap-4 mb-6" id="locker-code-display">
                                <!-- Digitos generados por JS -->
                            </div>
                            <button id="toggle-locker-code" class="px-6 py-2 bg-blue-600/10 hover:bg-blue-600/20 text-blue-500 rounded-full text-[10px] font-black uppercase tracking-widest transition-all">
                                Revelar Código
                            </button>
                        </div>
                    </div>
                    <div class="bg-blue-900/10 border border-blue-500/20 rounded-[2rem] p-8">
                        <h4 class="font-black mb-4 flex items-center gap-2 uppercase italic text-sm text-blue-400"><i class="fas fa-info-circle"></i> Protocolo de Seguridad</h4>
                        <p class="text-xs text-gray-400 leading-relaxed">
                            Esta taquilla está asignada exclusivamente a tu usuario para el curso actual. No compartas tu código. El uso indebido o el cambio de candado sin autorización será sancionado.
                        </p>
                    </div>
                </section>

                <!-- Sección Profesores -->
                <section id="tab-teachers" class="tab-content hidden fade-in space-y-8">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 border-b border-gray-800 pb-8">
                        <div>
                           <h2 class="text-3xl font-black italic">CLAUSTRO DOCENTE</h2>
                           <p class="text-gray-500 text-xs font-bold uppercase tracking-wider">Directorio oficial de contacto</p>
                        </div>
                        <div class="relative w-full sm:w-80">
                           <i class="fas fa-search absolute left-4 top-1/2 -translate-y-1/2 text-gray-600"></i>
                           <input type="text" id="prof-search" placeholder="Buscar por nombre o materia..." class="bg-gray-900 border border-gray-800 rounded-2xl pl-12 pr-4 py-4 w-full text-xs focus:border-blue-500 outline-none transition-all shadow-xl">
                        </div>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6" id="professors-grid">
                        <!-- Generado por JS -->
                    </div>
                </section>

                <!-- Sección Bolsa Empleo -->
                <section id="tab-jobs" class="tab-content hidden fade-in space-y-8">
                    <div class="bg-emerald-500/10 border border-emerald-500/20 p-8 rounded-[2.5rem] flex items-center justify-between">
                        <div>
                          <h2 class="text-3xl font-black text-emerald-500 italic uppercase">Bolsa de Empleo</h2>
                          <p class="text-emerald-500/70 text-sm font-bold">Oportunidades exclusivas para alumnos de Inshottur.</p>
                        </div>
                        <i class="fas fa-briefcase text-4xl text-emerald-500/20"></i>
                    </div>
                    <div class="space-y-4">
                        <div class="bg-gray-900 border border-gray-800 p-6 rounded-[2rem] flex flex-wrap sm:flex-nowrap items-center gap-6 group hover:border-emerald-500/50 transition-all">
                            <div class="w-16 h-16 bg-blue-500 rounded-2xl flex items-center justify-center font-black text-xl shadow-lg shrink-0">HM</div>
                            <div class="flex-1 min-w-[200px]">
                              <h4 class="font-black text-lg">Jefe de Partida</h4>
                              <p class="text-emerald-500 text-xs font-black uppercase tracking-widest">Hotel Miramar 5*</p>
                              <div class="flex gap-4 mt-2">
                                <span class="text-[10px] bg-gray-800 text-gray-400 px-2 py-1 rounded font-bold">1.800€ - 2.200€</span>
                                <span class="text-[10px] bg-gray-800 text-gray-400 px-2 py-1 rounded font-bold">Indefinido</span>
                              </div>
                            </div>
                            <button class="w-full sm:w-auto px-8 py-3 bg-white/5 hover:bg-emerald-600 rounded-xl text-[10px] font-black uppercase tracking-widest transition-all">Inscribirme</button>
                        </div>
                        <div class="bg-gray-900 border border-gray-800 p-6 rounded-[2rem] flex flex-wrap sm:flex-nowrap items-center gap-6 group hover:border-emerald-500/50 transition-all">
                            <div class="w-16 h-16 bg-emerald-500 rounded-2xl flex items-center justify-center font-black text-xl shadow-lg shrink-0">GM</div>
                            <div class="flex-1 min-w-[200px]">
                              <h4 class="font-black text-lg">Recepcionista Noche</h4>
                              <p class="text-emerald-500 text-xs font-black uppercase tracking-widest">Grand Marina Cambrils</p>
                              <div class="flex gap-4 mt-2">
                                <span class="text-[10px] bg-gray-800 text-gray-400 px-2 py-1 rounded font-bold">1.400€ - 1.600€</span>
                                <span class="text-[10px] bg-gray-800 text-gray-400 px-2 py-1 rounded font-bold">Fijo Discontinuo</span>
                              </div>
                            </div>
                            <button class="w-full sm:w-auto px-8 py-3 bg-white/5 hover:bg-emerald-600 rounded-xl text-[10px] font-black uppercase tracking-widest transition-all">Inscribirme</button>
                        </div>
                    </div>
                </section>

                <!-- Sección Mensajería -->
                <section id="tab-mail" class="tab-content hidden fade-in h-[70vh] flex bg-gray-900 border border-gray-800 rounded-[2.5rem] overflow-hidden shadow-2xl">
                    <div class="w-full md:w-80 border-r border-gray-800 flex flex-col bg-gray-900/50">
                        <div class="p-6">
                            <h3 class="font-black text-xs uppercase tracking-widest text-gray-500 mb-4">Bandeja Escolar</h3>
                            <button class="w-full bg-blue-600 hover:bg-blue-700 text-white font-black py-4 rounded-2xl text-[10px] uppercase tracking-widest flex items-center justify-center gap-2 transition-all">
                                <i class="fas fa-paper-plane"></i> Nuevo Mensaje
                            </button>
                        </div>
                        <div class="flex-1 flex flex-col items-center justify-center p-8 text-center opacity-40">
                            <i class="fas fa-envelope-open text-4xl mb-4"></i>
                            <p class="text-[10px] font-black uppercase tracking-widest">No hay notificaciones académicas nuevas</p>
                        </div>
                    </div>
                    <div class="flex-1 hidden md:flex flex-col items-center justify-center bg-black/40">
                        <i class="fas fa-inbox text-6xl text-gray-800 mb-6"></i>
                        <p class="text-xs font-black text-gray-600 uppercase tracking-[0.3em]">Selecciona un hilo académico</p>
                    </div>
                </section>
            </div>
        </main>

        <!-- MENU MOVIL OVERLAY -->
        <div id="mobile-menu" class="hidden fixed inset-0 z-[60] bg-black p-8 flex flex-col animate-in slide-in-from-left duration-300">
            <div class="flex justify-between items-center mb-12">
                <div class="flex items-center space-x-3">
                    <div class="w-10 h-10 bg-blue-600 rounded-xl flex items-center justify-center font-black text-xl italic">I</div>
                    <span class="text-xl font-black italic tracking-tighter">Inshottur</span>
                </div>
                <button id="mobile-menu-close" class="p-3 bg-gray-900 rounded-2xl border border-gray-800">
                    <i class="fas fa-times text-2xl"></i>
                </button>
            </div>
            <nav class="flex-1 space-y-4">
                <button onclick="navigate('dashboard')" class="w-full flex items-center gap-4 px-5 py-5 rounded-2xl bg-gray-900 text-white font-bold"><i class="fas fa-home w-6"></i> Dashboard</button>
                <button onclick="navigate('locker')" class="w-full flex items-center gap-4 px-5 py-5 rounded-2xl text-gray-500 font-bold"><i class="fas fa-lock w-6"></i> Mi Taquilla</button>
                <button onclick="navigate('teachers')" class="w-full flex items-center gap-4 px-5 py-5 rounded-2xl text-gray-500 font-bold"><i class="fas fa-graduation-cap w-6"></i> Profesores</button>
                <button onclick="navigate('jobs')" class="w-full flex items-center gap-4 px-5 py-5 rounded-2xl text-gray-500 font-bold"><i class="fas fa-briefcase w-6"></i> Bolsa Empleo</button>
            </nav>
            <div class="mt-auto border-t border-gray-800 pt-8">
                <button onclick="openLogoutModal()" class="w-full flex items-center justify-center gap-3 py-5 bg-red-600/10 text-red-500 rounded-2xl border border-red-500/20 font-black text-xs uppercase tracking-widest">
                    <i class="fas fa-sign-out-alt"></i> Cerrar Sesión
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL DE CIERRE DE SESIÓN -->
    <div id="logout-modal" class="hidden fixed inset-0 z-[100] flex items-center justify-center p-4">
        <div class="absolute inset-0 modal-blur"></div>
        <div class="bg-gray-900 border border-gray-800 rounded-[2.5rem] p-10 max-w-sm w-full relative shadow-2xl scale-in">
            <div id="logout-content">
                <div class="w-16 h-16 bg-red-500/10 text-red-500 rounded-2xl flex items-center justify-center mx-auto mb-6">
                    <i class="fas fa-power-off text-2xl"></i>
                </div>
                <h3 class="text-xl font-black text-center mb-2 tracking-tight uppercase">¿SALIR DEL PORTAL?</h3>
                <p class="text-gray-500 text-center text-sm mb-8 leading-relaxed">
                    Se borrará el acceso temporal a tu taquilla y correos en este dispositivo.
                </p>
                <div class="flex flex-col gap-3">
                    <button onclick="confirmLogout()" class="w-full bg-red-600 hover:bg-red-700 text-white font-black py-4 rounded-2xl text-xs uppercase tracking-widest transition-all">Confirmar Salida</button>
                    <button onclick="closeLogoutModal()" class="w-full bg-gray-800 hover:bg-gray-700 text-white font-black py-4 rounded-2xl text-xs uppercase tracking-widest transition-all">Cancelar</button>
                </div>
            </div>
            <!-- Estado cargando -->
            <div id="logout-loading" class="hidden text-center py-4">
                <i class="fas fa-circle-notch fa-spin text-blue-500 text-5xl mb-6"></i>
                <h3 class="text-xl font-black mb-2 uppercase italic tracking-tighter">Cierre Seguro</h3>
                <p class="text-gray-500 text-sm">Desconectando sesión de forma segura...</p>
            </div>
        </div>
    </div>

    <script>
        // --- CONSTANTES ---
        const MASTER_PASSWORD = "escolahoteleria.1";
        
        const ALUMNOS_DB = [
            { nombre: "Manuel Cifuentes", correo: "manuelcifuentes@inshotturcambrils.com" },
            { nombre: "Elena Rodríguez", correo: "elenarodriguez@inshotturcambrils.com" },
            { nombre: "Javier Montes", correo: "javiermontes@inshotturcambrils.com" },
            { nombre: "Lucía Villalba", correo: "luciavillalba@inshotturcambrils.com" },
            { nombre: "Ricardo Peña", correo: "ricardopena@inshotturcambrils.com" },
            { nombre: "Isabel Pardo", correo: "isabelpardo@inshotturcambrils.com" },
            { nombre: "Marcos Segura", correo: "marcossegura@inshotturcambrils.com" },
            { nombre: "Sofía Garrido", correo: "sofiagarrido@inshotturcambrils.com" },
            { nombre: "Hugo Carmona", correo: "hugocarmona@inshotturcambrils.com" },
            { nombre: "Valeria Ortiz", correo: "valeriaortiz@inshotturcambrils.com" },
            { nombre: "Adrián Ferrer", correo: "adrianferrer@inshotturcambrils.com" },
            { nombre: "Marta Beltrán", correo: "martabeltran@inshotturcambrils.com" },
            { nombre: "Álvaro Soler", correo: "alvarosoler@inshotturcambrils.com" },
            { nombre: "Paula Cano", correo: "paulacano@inshotturcambrils.com" },
            { nombre: "Sergio Ramos", correo: "sergioramos@inshotturcambrils.com" },
            { nombre: "Beatriz Luna", correo: "beatrizluna@inshotturcambrils.com" },
            { nombre: "Daniel Rojas", correo: "danielrojas@inshotturcambrils.com" },
            { nombre: "Carla Méndez", correo: "carlamendez@inshotturcambrils.com" },
            { nombre: "Fernando Sanz", correo: "fernandosanz@inshotturcambrils.com" },
            { nombre: "Sara Hidalgo", correo: "sarahidalgo@inshotturcambrils.com" },
            { nombre: "Alejandro Vaca", correo: "alejandrovaca@inshotturcambrils.com" },
            { nombre: "Natalia Ibáñez", correo: "nataliaibanez@inshotturcambrils.com" },
            { nombre: "Jorge Blanco", correo: "jorgeblanco@inshotturcambrils.com" },
            { nombre: "Claudia Prieto", correo: "claudiaprieto@inshotturcambrils.com" },
            { nombre: "Raúl Castro", correo: "raulcastro@inshotturcambrils.com" },
            { nombre: "Irene Gallego", correo: "irenegallego@inshotturcambrils.com" },
            { nombre: "Gonzalo Moya", correo: "gonzalomoya@inshotturcambrils.com" },
            { nombre: "Mónica Salvador", correo: "monicasalvador@inshotturcambrils.com" },
            { nombre: "Rubén Medina", correo: "rubenmedina@inshotturcambrils.com" },
            { nombre: "Cristina Rivas", correo: "cristinarivas@inshotturcambrils.com" },
            { nombre: "Óscar Núñez", correo: "oscarnunez@inshotturcambrils.com" },
            { nombre: "Silvia Vargas", correo: "silviavargas@inshotturcambrils.com" },
            { nombre: "Iván Cortés", correo: "ivancortes@inshotturcambrils.com" },
            { nombre: "Julia Esteban", correo: "juliaesteban@inshotturcambrils.com" },
            { nombre: "Mario Guerra", correo: "marioguerra@inshotturcambrils.com" },
            { nombre: "Lorena Bravo", correo: "lorenabravo@inshotturcambrils.com" },
            { nombre: "Andrés Cordero", correo: "andrescordero@inshotturcambrils.com" },
            { nombre: "Raquel Lozano", correo: "raquellozano@inshotturcambrils.com" },
            { nombre: "Víctor Parra", correo: "victorparra@inshotturcambrils.com" },
            { nombre: "Alicia Merino", correo: "aliciamerino@inshotturcambrils.com" },
            { nombre: "Felipe Montero", correo: "felipemontero@inshotturcambrils.com" },
            { nombre: "Verónica Lara", correo: "veronicalara@inshotturcambrils.com" },
            { nombre: "Santiago Sierra", correo: "santiagosierra@inshotturcambrils.com" },
            { nombre: "Teresa Arias", correo: "teresaarias@inshotturcambrils.com" },
            { nombre: "Joaquín Carrillo", correo: "joaquincarrillo@inshotturcambrils.com" },
            { nombre: "Marina Vicente", correo: "marinavicente@inshotturcambrils.com" },
            { nombre: "Emilio Crespo", correo: "emiliocrespo@inshotturcambrils.com" },
            { nombre: "Inés Robles", correo: "inesrobles@inshotturcambrils.com" },
            { nombre: "César Ferrero", correo: "cesarferrero@inshotturcambrils.com" },
            { nombre: "Andrea Vidal", correo: "andreavidal@inshotturcambrils.com" },
            { nombre: "Gabriel Marín", correo: "gabrielmarin@inshotturcambrils.com" },
            { nombre: "Esther Luque", correo: "estherluque@inshotturcambrils.com" },
            { nombre: "Miguel Ángel Flores", correo: "miguelangelflores@inshotturcambrils.com" },
            { nombre: "Rosa Miralles", correo: "rosamiralles@inshotturcambrils.com" },
            { nombre: "Luis Expósito", correo: "luisexposito@inshotturcambrils.com" },
            { nombre: "Nerea Redondo", correo: "nerearedondo@inshotturcambrils.com" },
            { nombre: "Pablo Maza", correo: "pablomaza@inshotturcambrils.com" },
            { nombre: "Lidia Roman", correo: "lidiaroman@inshotturcambrils.com" },
            { nombre: "Francisco Jerez", correo: "franciscojerez@inshotturcambrils.com" },
            { nombre: "Ángela Porcel", correo: "angelaporcel@inshotturcambrils.com" },
            { nombre: "Roberto Gámez", correo: "robertogamez@inshotturcambrils.com" },
            { nombre: "Ainhoa Sevilla", correo: "ainhoasevilla@inshotturcambrils.com" },
            { nombre: "Mateo Calvo", correo: "mateocalvo@inshotturcambrils.com" },
            { nombre: "Blanca Soto", correo: "blancasoto@inshotturcambrils.com" },
            { nombre: "Jaime Herrera", correo: "jaimeherrera@inshotturcambrils.com" },
            { nombre: "Noelia Roldán", correo: "noeliaroldan@inshotturcambrils.com" },
            { nombre: "Enrique Pastor", correo: "enriquepastor@inshotturcambrils.com" },
            { nombre: "Clara Camacho", correo: "claracamacho@inshotturcambrils.com" },
            { nombre: "Juan Pedro Cruz", correo: "juanpedrocruz@inshotturcambrils.com" },
            { nombre: "Gemma Benítez", correo: "gemmabenitez@inshotturcambrils.com" },
            { nombre: "Alberto Duran", correo: "albertoduran@inshotturcambrils.com" },
            { nombre: "Miriam Aguado", correo: "miriamaguado@inshotturcambrils.com" },
            { nombre: "Ignacio Salgado", correo: "ignaciosalgado@inshotturcambrils.com" },
            { nombre: "Rocío Bernabé", correo: "rociobernabe@inshotturcambrils.com" },
            { nombre: "Samuel Jurado", correo: "samueljurado@inshotturcambrils.com" },
            { nombre: "Belén Granados", correo: "belengranados@inshotturcambrils.com" },
            { nombre: "Ramón Quesada", correo: "ramonquesada@inshotturcambrils.com" },
            { nombre: "Aitana Ros", correo: "aitanaros@inshotturcambrils.com" },
            { nombre: "Rafael Fuentes", correo: "rafuentes@inshotturcambrils.com" },
            { nombre: "Eva Galán", correo: "evagalan@inshotturcambrils.com" },
            { nombre: "Diego Espinosa", correo: "diegoespinosa@inshotturcambrils.com" },
            { nombre: "Celia Aranda", correo: "celiaaranda@inshotturcambrils.com" },
            { nombre: "Manuel Solís", correo: "manuelsolis@inshotturcambrils.com" },
            { nombre: "Gloria Paredes", correo: "gloriaparedes@inshotturcambrils.com" },
            { nombre: "Tomás Ocaña", correo: "tomasocana@inshotturcambrils.com" },
            { nombre: "Almudena Rey", correo: "almudenarey@inshotturcambrils.com" },
            { nombre: "Félix Pacheco", correo: "felixpacheco@inshotturcambrils.com" },
            { nombre: "Yolanda Olmo", correo: "yolandaolmo@inshotturcambrils.com" },
            { nombre: "Cristian Morán", correo: "cristianmoran@inshotturcambrils.com" },
            { nombre: "Nuria Gracia", correo: "nuriagracia@inshotturcambrils.com" },
            { nombre: "Saúl Godoy", correo: "saulgodoy@inshotturcambrils.com" },
            { nombre: "Bárbara Cobos", correo: "barbaracobos@inshotturcambrils.com" },
            { nombre: "Arturo Cobo", correo: "arturocobo@inshotturcambrils.com" },
            { nombre: "Leticia Rueda", correo: "leticiarueda@inshotturcambrils.com" },
            { nombre: "Sebastián Amador", correo: "sebastianamador@inshotturcambrils.com" },
            { nombre: "Ariadna Baena", correo: "ariadnabaena@inshotturcambrils.com" },
            { nombre: "Eloy Collado", correo: "eloycollado@inshotturcambrils.com" },
            { nombre: "Jimena San José", correo: "jimenasanjose@inshotturcambrils.com" },
            { nombre: "Marcos Soria", correo: "marcossoria@inshotturcambrils.com" },
            { nombre: "Tamara Polo", correo: "tamarapolo@inshotturcambrils.com" }
        ];

        const PROFESORES_DB = [
            { nombre: "Alejandro Valls", correo: "alejandrovalls@prof.es", materia: "Cocina y Gastronomía" },
            { nombre: "Mónica Teruel", correo: "monicateruel@prof.es", materia: "Gestión de Banquetes" },
            { nombre: "Borja Quintero", correo: "borjaquintero@prof.es", materia: "Sumillería y Maridaje" },
            { nombre: "Lourdes Malo", correo: "lourdesmalo@prof.es", materia: "Higiene Alimentaria" },
            { nombre: "Guillermo Egea", correo: "guillermoegea@prof.es", materia: "Preelaboración en Cocina" },
            { nombre: "Vanesa Porras", correo: "vanesaporras@prof.es", materia: "Inglés para Restauración" },
            { nombre: "Iker Zapatero", correo: "ikerzapatero@prof.es", materia: "Servicio en Sala" },
            { nombre: "Rebeca Alcaraz", correo: "rebecaalcaraz@prof.es", materia: "Pastelería Creativa" },
            { nombre: "Ismael Garcés", correo: "ismaelgarces@prof.es", materia: "Bodega y Bebidas" },
            { nombre: "Sandra Barea", correo: "sandrabarea@prof.es", materia: "Atención al Cliente" }
        ];

        // --- ESTADO ---
        let currentUser = null;
        let isLockerCodeVisible = false;

        // --- FUNCIONES CORE ---
        
        function getStudentExtraData(email) {
            let hash = 0;
            for (let i = 0; i < email.length; i++) hash = email.charCodeAt(i) + ((hash << 5) - hash);
            const num = Math.abs(hash % 400) + 101;
            const floor = (hash % 2 === 0) ? "1ª Planta" : "2ª Planta";
            const code = Math.abs(hash % 9000) + 1000;
            const clases = ["1º Gestión Hotelera", "2º Cocina y Gastronomía", "1º Guía Turística", "2º DAW", "1º Restauración"];
            return {
                taquilla: { numero: `T-${num}`, piso: floor, codigo: code.toString() },
                clase: clases[Math.abs(hash % clases.length)]
            };
        }

        // Login
        document.getElementById('login-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const email = document.getElementById('email-input').value.trim().toLowerCase();
            const pass = document.getElementById('pass-input').value;
            const errorDiv = document.getElementById('login-error');

            const found = ALUMNOS_DB.find(u => u.correo.toLowerCase() === email);

            if (!found) {
                errorDiv.innerText = "Usuario no autorizado.";
                errorDiv.classList.remove('hidden');
            } else if (pass !== MASTER_PASSWORD) {
                errorDiv.innerText = "Contraseña incorrecta.";
                errorDiv.classList.remove('hidden');
            } else {
                currentUser = { ...found, ...getStudentExtraData(found.correo) };
                initApp();
            }
        });

        function initApp() {
            document.getElementById('login-screen').classList.add('hidden');
            document.getElementById('app-screen').classList.remove('hidden');
            
            document.getElementById('user-display-name').innerText = currentUser.nombre;
            document.getElementById('user-display-class').innerText = currentUser.clase;
            document.getElementById('user-avatar').innerText = currentUser.nombre.charAt(0);
            document.getElementById('welcome-msg').innerText = `HOLA, ${currentUser.nombre.split(' ')[0]}`;
            
            // Info Taquilla
            document.getElementById('locker-summary').innerText = `Ubicación: ${currentUser.taquilla.piso} (${currentUser.taquilla.numero})`;
            document.getElementById('locker-number-title').innerText = `TAQUILLA ${currentUser.taquilla.numero}`;
            renderLockerCode();
            renderProfessors();
            navigate('dashboard');
        }

        // Navegación
        function navigate(tabId) {
            // Ocultar todas
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            // Mostrar seleccionada
            document.getElementById(`tab-${tabId}`).classList.remove('hidden');
            
            // Actualizar botones sidebar
            document.querySelectorAll('.nav-btn').forEach(btn => {
                if(btn.dataset.tab === tabId) {
                    btn.classList.add('bg-blue-600', 'text-white', 'shadow-xl');
                    btn.classList.remove('text-gray-500', 'hover:bg-gray-800');
                } else {
                    btn.classList.remove('bg-blue-600', 'text-white', 'shadow-xl');
                    btn.classList.add('text-gray-500', 'hover:bg-gray-800');
                }
            });

            // Titulo Header
            const titles = {
                'dashboard': 'Dashboard Estudiante',
                'locker': 'Control Taquilla',
                'teachers': 'Claustro Docente',
                'jobs': 'Oportunidades',
                'mail': 'Buzón Académico'
            };
            document.getElementById('page-title').innerText = titles[tabId];
            
            // Cerrar menu movil si estuviera abierto
            document.getElementById('mobile-menu').classList.add('hidden');
        }

        // Taquilla
        function renderLockerCode() {
            const container = document.getElementById('locker-code-display');
            container.innerHTML = '';
            currentUser.taquilla.codigo.split('').forEach(digit => {
                const div = document.createElement('div');
                div.className = "w-14 h-20 bg-gray-900 border border-gray-800 rounded-2xl flex items-center justify-center text-4xl font-black shadow-lg";
                div.innerText = isLockerCodeVisible ? digit : "•";
                container.appendChild(div);
            });
        }

        document.getElementById('toggle-locker-code').addEventListener('click', function() {
            isLockerCodeVisible = !isLockerCodeVisible;
            this.innerText = isLockerCodeVisible ? "Ocultar Combinación" : "Revelar Código";
            renderLockerCode();
        });

        // Profesores
        function renderProfessors(filter = "") {
            const grid = document.getElementById('professors-grid');
            grid.innerHTML = "";
            const list = PROFESORES_DB.filter(p => p.nombre.toLowerCase().includes(filter.toLowerCase()) || p.materia.toLowerCase().includes(filter.toLowerCase()));
            
            list.forEach(p => {
                const card = `
                    <div class="bg-gray-900 border border-gray-800 p-6 rounded-[2.5rem] hover:border-blue-500 transition-all group">
                        <div class="w-12 h-12 bg-gray-800 rounded-2xl flex items-center justify-center mb-4 group-hover:bg-blue-600 transition-colors">
                            <i class="fas fa-graduation-cap"></i>
                        </div>
                        <h3 class="text-lg font-black tracking-tight">${p.nombre}</h3>
                        <p class="text-blue-500 text-[10px] font-black uppercase tracking-widest mb-4">${p.materia}</p>
                        <div class="text-[11px] text-gray-500 bg-black/40 p-3 rounded-xl border border-gray-800/50 flex items-center gap-2 truncate">
                            <i class="fas fa-envelope"></i> ${p.correo}
                        </div>
                    </div>
                `;
                grid.innerHTML += card;
            });
        }

        document.getElementById('prof-search').addEventListener('input', (e) => renderProfessors(e.target.value));

        // Logout
        function openLogoutModal() {
            document.getElementById('logout-modal').classList.remove('hidden');
            document.getElementById('logout-content').classList.remove('hidden');
            document.getElementById('logout-loading').classList.add('hidden');
        }

        function closeLogoutModal() {
            document.getElementById('logout-modal').classList.add('hidden');
        }

        function confirmLogout() {
            document.getElementById('logout-content').classList.add('hidden');
            document.getElementById('logout-loading').classList.remove('hidden');
            
            setTimeout(() => {
                currentUser = null;
                isLockerCodeVisible = false;
                document.getElementById('app-screen').classList.add('hidden');
                document.getElementById('login-screen').classList.remove('hidden');
                document.getElementById('logout-modal').classList.add('hidden');
                document.getElementById('login-form').reset();
                document.getElementById('login-error').classList.add('hidden');
            }, 1500);
        }

        // UI Helpers
        document.getElementById('toggle-pass').addEventListener('click', function() {
            const input = document.getElementById('pass-input');
            const icon = document.getElementById('eye-icon');
            if(input.type === "password") {
                input.type = "text";
                icon.className = "fas fa-eye-slash";
            } else {
                input.type = "password";
                icon.className = "fas fa-eye";
            }
        });

        document.getElementById('mobile-menu-toggle').addEventListener('click', () => {
            document.getElementById('mobile-menu').classList.remove('hidden');
        });

        document.getElementById('mobile-menu-close').addEventListener('click', () => {
            document.getElementById('mobile-menu').classList.add('hidden');
        });

    </script>
</body>
</html>
