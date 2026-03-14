<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>J3 Ecossistema Growth - Onboarding</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <!-- Chosen Palette: Slate (Neutrals) & Emerald (Growth/Accent) -->
    <!-- Application Structure Plan: The SPA is structured as a professional dashboard/presentation. A persistent sidebar (or bottom nav on mobile) allows random access to any section, while "Next/Previous" buttons inside the content area facilitate a linear presentation flow, ideal for a guided meeting. The content is broken down exactly into the requested tabs to maintain the logical sequence of the J3 onboarding process. -->
    <!-- Visualization & Content Choices: 
         - Goal Section -> Chart.js Line Chart -> Shows hypothetical "With J3" vs "Without J3" growth to visually anchor the value proposition. Justification: Visualizing growth is more impactful than stating it.
         - Timeline Section -> HTML/Tailwind vertical timeline -> Illustrates the "How it works" steps sequentially. Justification: Clear process visualization reduces client anxiety.
         - Interactive elements -> CSS hover states and JS view swapping -> Keeps the UI clean and focused on the active topic. NO SVG/Mermaid used.
    -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->

    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc; /* slate-50 */
            color: #1e293b; /* slate-800 */
        }
        
        /* Custom Scrollbar for sidebar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }

        /* Chart Container Rules */
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 450px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 400px;
            }
        }

        /* Animations */
        .fade-in {
            animation: fadeIn 0.4s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Nav Item Active State */
        .nav-item.active {
            background-color: #10b981; /* emerald-500 */
            color: white;
            font-weight: 600;
        }
        .nav-item.active .icon-container {
            background-color: rgba(255,255,255,0.2);
        }

        /* Timeline styles */
        .timeline-dot {
            width: 1rem;
            height: 1rem;
            background-color: #10b981;
            border-radius: 50%;
            position: absolute;
            left: -0.5rem;
            top: 1.5rem;
            border: 4px solid #f8fafc;
        }
    </style>
</head>
<body class="h-screen flex overflow-hidden selection:bg-emerald-200 selection:text-emerald-900">

    <!-- Sidebar Navigation -->
    <aside class="w-72 bg-slate-900 text-slate-300 flex flex-col h-full shadow-2xl z-20 transition-all duration-300 flex-shrink-0" id="sidebar">
        <div class="p-6 border-b border-slate-800 flex items-center gap-3">
            <div class="w-10 h-10 bg-emerald-500 rounded-lg flex items-center justify-center text-white font-bold text-xl shadow-lg shadow-emerald-500/30">
                J3
            </div>
            <div>
                <h1 class="font-bold text-white text-lg leading-tight">Ecossistema</h1>
                <span class="text-emerald-400 text-sm font-medium tracking-widest uppercase">Growth</span>
            </div>
        </div>

        <div class="p-4 text-xs font-semibold text-slate-500 uppercase tracking-wider">
            Roteiro de Onboarding
        </div>

        <nav class="flex-1 overflow-y-auto px-3 pb-6 space-y-1" id="nav-container">
            <!-- Nav items injected by JS -->
        </nav>

        <div class="p-4 border-t border-slate-800 text-center text-xs text-slate-500">
            Apresentação de Alinhamento
        </div>
    </aside>

    <!-- Main Content Area -->
    <main class="flex-1 h-full overflow-y-auto bg-slate-50 relative flex flex-col" id="main-content">
        <!-- Content gets injected here -->
        <div id="view-container" class="flex-1 p-8 md:p-12 lg:p-16 max-w-6xl mx-auto w-full">
            <!-- Dynamic Content -->
        </div>
        
        <!-- Presentation Controls (Bottom) -->
        <div class="bg-white border-t border-slate-200 px-8 py-4 flex justify-between items-center sticky bottom-0 z-10 shadow-[0_-10px_15px_-3px_rgba(0,0,0,0.05)]">
            <button id="btn-prev" class="px-5 py-2.5 text-slate-600 font-medium hover:bg-slate-100 rounded-lg transition-colors flex items-center gap-2 opacity-50 cursor-not-allowed">
                &#8592; Anterior
            </button>
            <div class="text-sm text-slate-400 font-medium" id="progress-indicator">
                Passo 1 de 9
            </div>
            <button id="btn-next" class="px-5 py-2.5 bg-emerald-500 hover:bg-emerald-600 text-white font-medium rounded-lg transition-colors shadow-lg shadow-emerald-500/20 flex items-center gap-2">
                Próximo &#8594;
            </button>
        </div>
    </main>

    <!-- Data and Logic -->
    <script>
        // --- DATA STRUCTURE ---
        const onboardingData = [
            {
                id: 'welcome',
                icon: '🚀',
                title: 'Seja bem-vindo(a)',
                navLabel: 'Boas-vindas',
                render: () => `
                    <div class="fade-in h-full flex flex-col justify-center items-center text-center max-w-3xl mx-auto py-10">
                        <div class="w-24 h-24 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center text-5xl mb-8 shadow-inner">
                            &#128640;
                        </div>
                        <h1 class="text-4xl md:text-5xl font-bold text-slate-900 mb-6 tracking-tight">
                            Seja bem-vindo(a) à nossa operação de <span class="text-emerald-500">Growth</span>
                        </h1>
                        <p class="text-xl text-slate-600 mb-10 leading-relaxed">
                            A partir de agora, a J3 atua como a extensão estratégica do seu negócio. Nossa missão não é apenas prestar um serviço, mas construir um motor de crescimento previsível e escalável para a sua empresa.
                        </p>
                        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 w-full text-left">
                            <h3 class="font-semibold text-slate-800 mb-2 flex items-center gap-2">
                                <span class="text-emerald-500">&#10003;</span> O que esperar desta reunião?
                            </h3>
                            <ul class="text-slate-600 space-y-2 ml-6 list-disc marker:text-emerald-400">
                                <li>Alinhamento de expectativas.</li>
                                <li>Apresentação do cronograma do primeiro mês.</li>
                                <li>Definição clara de papéis (o que nós fazemos e o que precisamos de você).</li>
                            </ul>
                        </div>
                    </div>
                `
            },
            {
                id: 'goal',
                icon: '🤝',
                title: 'Nosso objetivo é crescer juntos',
                navLabel: 'Nosso Objetivo',
                render: () => `
                    <div class="fade-in">
                        <header class="mb-10">
                            <h2 class="text-sm font-bold tracking-widest text-emerald-500 uppercase mb-2">Visão de Futuro</h2>
                            <h1 class="text-3xl md:text-4xl font-bold text-slate-900">Nosso objetivo é crescer juntos</h1>
                            <p class="text-lg text-slate-600 mt-4 max-w-2xl">
                                O sucesso do nosso ecossistema está intrinsecamente ligado ao aumento do seu faturamento e domínio de mercado. Entendemos Growth como um processo científico, baseado em dados e experimentação.
                            </p>
                        </header>
                        
                        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 md:p-8 mb-8">
                            <h3 class="text-xl font-bold text-slate-800 mb-6 text-center">Projeção Conceitual de Crescimento</h3>
                            <div class="chart-container">
                                <canvas id="growthChart"></canvas>
                            </div>
                            <p class="text-sm text-center text-slate-500 mt-4 italic">
                                *Gráfico ilustrativo representando a diferença entre o crescimento orgânico e a aceleração com as alavancas estruturadas pela J3.
                            </p>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                            <div class="bg-slate-100 p-6 rounded-xl border border-slate-200">
                                <div class="text-2xl mb-3">&#128200;</div>
                                <h4 class="font-bold text-slate-800 mb-2">Previsibilidade</h4>
                                <p class="text-sm text-slate-600">Construir canais de aquisição que tragam leads e vendas de forma constante, saindo da dependência de indicações.</p>
                            </div>
                            <div class="bg-slate-100 p-6 rounded-xl border border-slate-200">
                                <div class="text-2xl mb-3">&#9881;&#65039;</div>
                                <h4 class="font-bold text-slate-800 mb-2">Escalabilidade</h4>
                                <p class="text-sm text-slate-600">Otimizar os processos para que, ao aumentarmos o investimento, o retorno acompanhe sem quebrar a operação.</p>
                            </div>
                            <div class="bg-slate-100 p-6 rounded-xl border border-slate-200">
                                <div class="text-2xl mb-3">&#128181;</div>
                                <h4 class="font-bold text-slate-800 mb-2">Lucratividade</h4>
                                <p class="text-sm text-slate-600">Foco incansável na redução do Custo de Aquisição (CAC) e aumento do Lifetime Value (LTV) dos seus clientes.</p>
                            </div>
                        </div>
                    </div>
                `,
                postRender: () => {
                    initGrowthChart();
                }
            },
            {
                id: 'timeline',
                icon: '🗓️',
                title: 'COMO VAI FUNCIONAR?',
                navLabel: 'Como vai funcionar',
                render: () => `
                    <div class="fade-in max-w-4xl mx-auto">
                        <header class="mb-10 text-center">
                            <h2 class="text-sm font-bold tracking-widest text-emerald-500 uppercase mb-2">Cronograma</h2>
                            <h1 class="text-3xl font-bold text-slate-900">A Jornada do Primeiro Mês</h1>
                            <p class="text-slate-600 mt-3">Para garantirmos a excelência, seguimos um processo de implementação rigoroso. Veja onde estamos e os próximos passos.</p>
                        </header>

                        <div class="relative border-l-2 border-slate-200 ml-4 md:ml-8 pl-8 space-y-12 pb-8">
                            
                            <!-- Step 1 -->
                            <div class="relative group">
                                <div class="timeline-dot !bg-slate-300"></div>
                                <div class="text-sm text-slate-400 font-bold mb-1">Passo Concluído</div>
                                <h3 class="text-xl font-bold text-slate-400 line-through">Consultoria Gratuita & Contrato</h3>
                            </div>

                            <!-- Step 2 (Current) -->
                            <div class="relative group">
                                <div class="timeline-dot !bg-emerald-500 shadow-[0_0_0_4px_rgba(16,185,129,0.2)]"></div>
                                <div class="text-sm text-emerald-500 font-bold mb-1">Hoje</div>
                                <h3 class="text-xl font-bold text-slate-900 mb-2">Reunião de Onboarding (Estamos Aqui)</h3>
                                <p class="text-slate-600 bg-white p-4 rounded-xl shadow-sm border border-slate-100">Alinhamento total da estratégia, repasse de acessos e definição dos KPIs iniciais.</p>
                            </div>

                            <!-- Step 3 -->
                            <div class="relative group">
                                <div class="timeline-dot !bg-white !border-emerald-300"></div>
                                <div class="text-sm text-slate-500 font-bold mb-1">Semana 1 e 2</div>
                                <h3 class="text-xl font-bold text-slate-800 mb-2">Organograma & Implementação</h3>
                                <p class="text-slate-600">Configuração de ferramentas, mapeamento de público, criação de copys e subida das primeiras campanhas.</p>
                            </div>

                            <!-- Step 4 -->
                            <div class="relative group">
                                <div class="timeline-dot !bg-white !border-slate-300"></div>
                                <div class="text-sm text-slate-500 font-bold mb-1">Semana 3</div>
                                <h3 class="text-xl font-bold text-slate-800 mb-2">Triagem & Treinamento Comercial</h3>
                                <p class="text-slate-600">Primeiros leads chegando. Acompanhamos o atendimento da sua equipe e ajustamos a qualificação das campanhas.</p>
                            </div>

                            <!-- Step 5 -->
                            <div class="relative group">
                                <div class="timeline-dot !bg-white !border-slate-300"></div>
                                <div class="text-sm text-slate-500 font-bold mb-1">Fim do Mês 1</div>
                                <h3 class="text-xl font-bold text-slate-800 mb-2">Reunião de Direcionamento</h3>
                                <p class="text-slate-600">Apresentação dos primeiros resultados, aprendizados e plano de ação para escalar no Mês 2.</p>
                            </div>

                        </div>
                    </div>
                `
            },
            {
                id: 'ads',
                icon: '🎯',
                title: 'Implementação dos anúncios',
                navLabel: 'Anúncios',
                render: () => `
                    <div class="fade-in">
                        <header class="mb-10">
                            <h2 class="text-sm font-bold tracking-widest text-emerald-500 uppercase mb-2">Tráfego Pago</h2>
                            <h1 class="text-3xl md:text-4xl font-bold text-slate-900">Como vamos atrair clientes</h1>
                            <p class="text-lg text-slate-600 mt-4 max-w-3xl">
                                Nossas campanhas não são baseadas em "achismos". Construímos uma máquina de atração focada em mapear onde o seu cliente ideal está e abordá-lo com a mensagem certa.
                            </p>
                        </header>

                        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                            <!-- Meta Ads Panel -->
                            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:border-blue-300 transition-colors cursor-pointer group" onclick="toggleAdDetails('meta')">
                                <div class="flex items-center gap-4 mb-6">
                                    <div class="w-12 h-12 bg-blue-100 text-blue-600 rounded-xl flex items-center justify-center text-2xl font-bold">
                                        &#128241;
                                    </div>
                                    <h3 class="text-2xl font-bold text-slate-800">Meta Ads</h3>
                                </div>
                                <p class="text-slate-600 mb-6">Facebook e Instagram. Foco em criar desejo e capturar a atenção do usuário no meio da sua jornada de navegação.</p>
                                
                                <div id="meta-details" class="hidden space-y-3 pt-4 border-t border-slate-100">
                                    <div class="flex items-start gap-2"><span class="text-emerald-500 mt-1">&#10003;</span> <span class="text-sm text-slate-600">Segmentação avançada por interesses e comportamentos.</span></div>
                                    <div class="flex items-start gap-2"><span class="text-emerald-500 mt-1">&#10003;</span> <span class="text-sm text-slate-600">Retargeting agressivo para quem já engajou.</span></div>
                                    <div class="flex items-start gap-2"><span class="text-emerald-500 mt-1">&#10003;</span> <span class="text-sm text-slate-600">Testes criativos semanais (Vídeos vs Imagens).</span></div>
                                </div>
                                <button class="text-blue-500 text-sm font-semibold mt-4 group-hover:underline focus:outline-none">Clique para ver estratégia</button>
                            </div>

                            <!-- Google Ads Panel -->
                            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:border-red-300 transition-colors cursor-pointer group" onclick="toggleAdDetails('google')">
                                <div class="flex items-center gap-4 mb-6">
                                    <div class="w-12 h-12 bg-red-100 text-red-600 rounded-xl flex items-center justify-center text-2xl font-bold">
                                        &#128269;
                                    </div>
                                    <h3 class="text-2xl font-bold text-slate-800">Google Ads</h3>
                                </div>
                                <p class="text-slate-600 mb-6">Rede de Pesquisa e YouTube. Foco em capturar a demanda existente, pessoas que já estão buscando pela sua solução.</p>
                                
                                <div id="google-details" class="hidden space-y-3 pt-4 border-t border-slate-100">
                                    <div class="flex items-start gap-2"><span class="text-emerald-500 mt-1">&#10003;</span> <span class="text-sm text-slate-600">Mapeamento de palavras-chave de fundo de funil.</span></div>
                                    <div class="flex items-start gap-2"><span class="text-emerald-500 mt-1">&#10003;</span> <span class="text-sm text-slate-600">Otimização de índice de qualidade para baixar o CPC.</span></div>
                                    <div class="flex items-start gap-2"><span class="text-emerald-500 mt-1">&#10003;</span> <span class="text-sm text-slate-600">Negativação diária de termos ruins.</span></div>
                                </div>
                                <button class="text-red-500 text-sm font-semibold mt-4 group-hover:underline focus:outline-none">Clique para ver estratégia</button>
                            </div>
                        </div>
                        
                        <div class="mt-8 bg-slate-800 text-white p-6 rounded-xl flex flex-col sm:flex-row items-center justify-between gap-4">
                            <div>
                                <h4 class="font-bold mb-1">O que precisamos de você agora:</h4>
                                <p class="text-slate-300 text-sm">Acesso aos Gerenciadores de Negócios e liberação do cartão de crédito nas plataformas.</p>
                            </div>
                            <div class="text-3xl">&#128273;</div>
                        </div>
                    </div>
                `
            },
            {
                id: 'training',
                icon: '📞',
                title: 'Treinamento comercial',
                navLabel: 'Treinamento',
                render: () => `
                    <div class="fade-in">
                        <header class="mb-10 text-center">
                            <h2 class="text-sm font-bold tracking-widest text-emerald-500 uppercase mb-2">Conversão</h2>
                            <h1 class="text-3xl font-bold text-slate-900">De nada adianta o Lead se o fechamento falhar</h1>
                            <p class="text-slate-600 mt-4 max-w-2xl mx-auto">
                                O tráfego gera oportunidades, mas é o comercial que coloca dinheiro no caixa. Vamos atuar lado a lado com sua equipe de vendas.
                            </p>
                        </header>

                        <div class="flex flex-col lg:flex-row gap-8 items-center">
                            <!-- Visual Element -->
                            <div class="w-full lg:w-1/2 bg-white p-8 rounded-3xl shadow-sm border border-slate-200 flex flex-col items-center justify-center text-center">
                                <div class="flex justify-center items-center gap-4 mb-8 w-full">
                                    <div class="w-24 h-24 rounded-full bg-slate-100 border-4 border-slate-200 flex flex-col items-center justify-center relative">
                                        <span class="text-2xl">&#128101;</span>
                                        <span class="text-[10px] font-bold mt-1 text-slate-500">MARKETING</span>
                                    </div>
                                    <div class="h-1 flex-1 bg-gradient-to-r from-slate-200 to-emerald-400 relative">
                                        <div class="absolute -top-3 right-1/2 transform translate-x-1/2 text-2xl">&#10145;&#65039;</div>
                                    </div>
                                    <div class="w-24 h-24 rounded-full bg-emerald-100 border-4 border-emerald-400 flex flex-col items-center justify-center relative shadow-lg shadow-emerald-200">
                                        <span class="text-2xl">&#128188;</span>
                                        <span class="text-[10px] font-bold mt-1 text-emerald-700">COMERCIAL</span>
                                    </div>
                                </div>
                                <h3 class="font-bold text-xl text-slate-800 mb-2">Alinhamento Perfeito</h3>
                                <p class="text-sm text-slate-500">Garantindo que o lead gerado seja o mesmo perfil que a sua equipe tem facilidade em fechar.</p>
                            </div>

                            <!-- Content List -->
                            <div class="w-full lg:w-1/2 space-y-6">
                                <div class="flex gap-4">
                                    <div class="w-10 h-10 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center font-bold flex-shrink-0">1</div>
                                    <div>
                                        <h4 class="font-bold text-slate-800 text-lg">Triagem de Leads (SLA)</h4>
                                        <p class="text-slate-600 text-sm mt-1">Definição clara do que é um "Lead Qualificado". Tempo de resposta máximo e quantidade de tentativas de contato.</p>
                                    </div>
                                </div>
                                <div class="flex gap-4">
                                    <div class="w-10 h-10 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center font-bold flex-shrink-0">2</div>
                                    <div>
                                        <h4 class="font-bold text-slate-800 text-lg">Ajuste de Script</h4>
                                        <p class="text-slate-600 text-sm mt-1">Revisão das mensagens de abordagem (WhatsApp/Ligação) para quebrar o gelo gerado pela origem digital do lead.</p>
                                    </div>
                                </div>
                                <div class="flex gap-4">
                                    <div class="w-10 h-10 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center font-bold flex-shrink-0">3</div>
                                    <div>
                                        <h4 class="font-bold text-slate-800 text-lg">Feedback Contínuo</h4>
                                        <p class="text-slate-600 text-sm mt-1">Processo onde seu comercial nos informa diariamente sobre a qualidade dos leads para otimizarmos as campanhas.</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                `
            },
            {
                id: 'levers',
                icon: '⚙️',
                title: 'Alavancas de aquisição',
                navLabel: 'Alavancas',
                render: () => `
                    <div class="fade-in">
                        <header class="mb-10">
                            <h2 class="text-sm font-bold tracking-widest text-emerald-500 uppercase mb-2">Ecossistema</h2>
                            <h1 class="text-3xl font-bold text-slate-900">Mapeando suas Alavancas de Aquisição</h1>
                            <p class="text-lg text-slate-600 mt-4 max-w-3xl">
                                Não dependemos de uma única fonte. Estruturamos um sistema onde várias engrenagens trabalham juntas para sustentar o crescimento.
                            </p>
                        </header>

                        <!-- Conceptual HTML Grid Diagram -->
                        <div class="bg-white p-6 md:p-10 rounded-2xl shadow-sm border border-slate-200">
                            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-center">
                                
                                <!-- Input Levers -->
                                <div class="space-y-4">
                                    <div class="text-center font-bold text-slate-400 mb-4 text-sm tracking-widest">AQUISIÇÃO (TRAÇÃO)</div>
                                    <div class="bg-blue-50 border border-blue-200 p-4 rounded-xl text-center shadow-sm">
                                        <div class="font-bold text-blue-800">Tráfego Pago</div>
                                        <div class="text-xs text-blue-600 mt-1">Google Ads / Meta Ads</div>
                                    </div>
                                    <div class="bg-purple-50 border border-purple-200 p-4 rounded-xl text-center shadow-sm">
                                        <div class="font-bold text-purple-800">Conteúdo Orgânico</div>
                                        <div class="text-xs text-purple-600 mt-1">SEO / Redes Sociais</div>
                                    </div>
                                    <div class="bg-orange-50 border border-orange-200 p-4 rounded-xl text-center shadow-sm">
                                        <div class="font-bold text-orange-800">Prospecção Ativa</div>
                                        <div class="text-xs text-orange-600 mt-1">Outbound / Cold Call</div>
                                    </div>
                                </div>

                                <!-- Central Core -->
                                <div class="flex flex-col items-center justify-center relative py-10 md:py-0">
                                    <div class="hidden md:block absolute w-full h-1 bg-slate-200 top-1/2 -translate-y-1/2 -z-10"></div>
                                    <div class="w-32 h-32 bg-slate-900 rounded-full flex flex-col items-center justify-center text-white shadow-xl z-10 border-8 border-white">
                                        <span class="text-3xl mb-1">&#128260;</span>
                                        <span class="text-xs font-bold tracking-widest">MOTOR J3</span>
                                    </div>
                                </div>

                                <!-- Output Levers -->
                                <div class="space-y-4">
                                    <div class="text-center font-bold text-slate-400 mb-4 text-sm tracking-widest">CONVERSÃO (RECEPÇÃO)</div>
                                    <div class="bg-emerald-50 border border-emerald-200 p-4 rounded-xl text-center shadow-sm">
                                        <div class="font-bold text-emerald-800">Landing Pages</div>
                                        <div class="text-xs text-emerald-600 mt-1">Otimizadas para CRO</div>
                                    </div>
                                    <div class="bg-emerald-50 border border-emerald-200 p-4 rounded-xl text-center shadow-sm">
                                        <div class="font-bold text-emerald-800">Time Comercial</div>
                                        <div class="text-xs text-emerald-600 mt-1">Scripts e Follow-up</div>
                                    </div>
                                    <div class="bg-emerald-500 text-white p-4 rounded-xl text-center shadow-lg shadow-emerald-500/30 transform scale-105">
                                        <div class="font-bold text-lg">&#128176; Vendas / Clientes</div>
                                    </div>
                                </div>

                            </div>
                            <div class="mt-8 text-center text-sm text-slate-500 bg-slate-50 p-4 rounded-lg">
                                Nosso foco inicial será calibrar o <strong>Tráfego Pago</strong> conectado às <strong>Landing Pages</strong> e ao seu <strong>Time Comercial</strong>.
                            </div>
                        </div>
                    </div>
                `
            },
            {
                id: 'content',
                icon: '✍️',
                title: 'Conteúdo e posicionamento',
                navLabel: 'Conteúdo',
                render: () => `
                    <div class="fade-in">
                        <header class="mb-10">
                            <h2 class="text-sm font-bold tracking-widest text-emerald-500 uppercase mb-2">Autoridade</h2>
                            <h1 class="text-3xl font-bold text-slate-900">Como você é visto pelo mercado?</h1>
                            <p class="text-lg text-slate-600 mt-4 max-w-3xl">
                                Anúncios trazem a pessoa até você, mas é o seu conteúdo e posicionamento que passam a credibilidade necessária para ela abrir a carteira.
                            </p>
                        </header>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                            <div class="space-y-6">
                                <div class="bg-white p-6 rounded-2xl border-l-4 border-emerald-500 shadow-sm">
                                    <h3 class="font-bold text-lg text-slate-800 mb-2">Alinhamento de Identidade</h3>
                                    <p class="text-sm text-slate-600">Sua comunicação visual e verbal deve refletir o valor do seu produto/serviço. Vamos analisar se a vitrine atual ajuda ou atrapalha as vendas.</p>
                                </div>
                                <div class="bg-white p-6 rounded-2xl border-l-4 border-emerald-500 shadow-sm">
                                    <h3 class="font-bold text-lg text-slate-800 mb-2">Linha Editorial Estratégica</h3>
                                    <p class="text-sm text-slate-600">Não é sobre fazer "dancinha". É sobre produzir conteúdo que quebra objeções, educa o cliente e mostra seus diferenciais competitivos.</p>
                                </div>
                                <div class="bg-white p-6 rounded-2xl border-l-4 border-emerald-500 shadow-sm">
                                    <h3 class="font-bold text-lg text-slate-800 mb-2">Diretrizes de Criação</h3>
                                    <p class="text-sm text-slate-600">Forneceremos orientações sobre quais tipos de fotos, vídeos e materiais precisamos que você produza para alimentar nossas campanhas.</p>
                                </div>
                            </div>

                            <div class="bg-slate-900 rounded-3xl p-8 text-white flex flex-col justify-center items-center text-center relative overflow-hidden">
                                <div class="absolute top-0 right-0 w-32 h-32 bg-emerald-500 rounded-full opacity-20 blur-3xl transform translate-x-1/2 -translate-y-1/2"></div>
                                <div class="text-6xl mb-6">&#128248;</div>
                                <h3 class="text-2xl font-bold mb-4">O Acordo do Conteúdo</h3>
                                <p class="text-slate-300 text-sm mb-6 leading-relaxed">
                                    Nós cuidamos da distribuição, da inteligência de dados e da estratégia. Mas a <strong>matéria-prima</strong> (fotos do produto, vídeos da equipe, conhecimento técnico) precisa vir de você, o especialista do negócio.
                                </p>
                                <button class="px-6 py-2 bg-emerald-500 hover:bg-emerald-600 rounded-full text-sm font-bold transition-colors">
                                    Combinado! &#129309;
                                </button>
                            </div>
                        </div>
                    </div>
                `
            },
            {
                id: 'landing',
                icon: '💻',
                title: 'Landing Page e otimização',
                navLabel: 'Landing Pages',
                render: () => `
                    <div class="fade-in">
                        <header class="mb-10 text-center">
                            <h2 class="text-sm font-bold tracking-widest text-emerald-500 uppercase mb-2">Sua Vitrine Digital</h2>
                            <h1 class="text-3xl font-bold text-slate-900">Landing Page e Otimização de Conversão (CRO)</h1>
                            <p class="text-slate-600 mt-4 max-w-2xl mx-auto">
                                Se o anúncio é o convite, a Landing Page é a loja. Ela precisa estar preparada para receber o visitante e convencê-lo a agir rapidamente.
                            </p>
                        </header>

                        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden mb-8">
                            <div class="bg-slate-100 px-6 py-3 border-b border-slate-200 flex items-center gap-2">
                                <div class="flex gap-1.5">
                                    <div class="w-3 h-3 rounded-full bg-red-400"></div>
                                    <div class="w-3 h-3 rounded-full bg-yellow-400"></div>
                                    <div class="w-3 h-3 rounded-full bg-green-400"></div>
                                </div>
                                <div class="bg-white px-3 py-1 rounded text-xs text-slate-500 font-mono ml-4 w-64 border border-slate-200">suaempresa.com.br/oferta</div>
                            </div>
                            
                            <div class="p-8 grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                                <div>
                                    <h3 class="text-2xl font-bold text-slate-800 mb-4">O que analisamos e criamos:</h3>
                                    <ul class="space-y-4">
                                        <li class="flex gap-3">
                                            <div class="text-emerald-500 font-bold">&#10003;</div>
                                            <div>
                                                <strong class="text-slate-700 block">Velocidade de Carregamento</strong>
                                                <span class="text-xs text-slate-500">Páginas lentas matam conversões antes mesmo de serem lidas.</span>
                                            </div>
                                        </li>
                                        <li class="flex gap-3">
                                            <div class="text-emerald-500 font-bold">&#10003;</div>
                                            <div>
                                                <strong class="text-slate-700 block">Promessa Clara (Headline)</strong>
                                                <span class="text-xs text-slate-500">O visitante deve entender o que você vende em 3 segundos.</span>
                                            </div>
                                        </li>
                                        <li class="flex gap-3">
                                            <div class="text-emerald-500 font-bold">&#10003;</div>
                                            <div>
                                                <strong class="text-slate-700 block">Fricção Reduzida</strong>
                                                <span class="text-xs text-slate-500">Botões visíveis (CTAs), formulários curtos e navegação intuitiva.</span>
                                            </div>
                                        </li>
                                        <li class="flex gap-3">
                                            <div class="text-emerald-500 font-bold">&#10003;</div>
                                            <div>
                                                <strong class="text-slate-700 block">Prova Social</strong>
                                                <span class="text-xs text-slate-500">Depoimentos, selos de segurança e cases de sucesso visíveis.</span>
                                            </div>
                                        </li>
                                    </ul>
                                </div>
                                <div class="bg-slate-50 p-6 rounded-xl border border-slate-200 text-center">
                                    <div class="text-4xl mb-4">&#128202;</div>
                                    <div class="text-3xl font-bold text-slate-900 mb-1">CRO Contínuo</div>
                                    <p class="text-sm text-slate-600 mb-4">Conversion Rate Optimization</p>
                                    <p class="text-xs text-slate-500 text-left">Nós implementamos mapas de calor (heatmaps) e testes A/B para entender o comportamento do usuário e modificar a página buscando sempre aumentar a taxa de conversão.</p>
                                </div>
                            </div>
                        </div>
                    </div>
                `
            },
            {
                id: 'final-meeting',
                icon: '📊',
                title: 'Reunião de direcionamento',
                navLabel: 'Próximos Passos',
                render: () => `
                    <div class="fade-in flex flex-col items-center justify-center text-center h-full max-w-3xl mx-auto py-10">
                        <div class="w-20 h-20 bg-slate-900 text-white rounded-2xl flex items-center justify-center text-4xl mb-8 rotate-12 shadow-xl shadow-slate-900/20">
                            &#128197;
                        </div>
                        <h2 class="text-sm font-bold tracking-widest text-emerald-500 uppercase mb-2">Fechamento do Ciclo</h2>
                        <h1 class="text-4xl font-bold text-slate-900 mb-6">Reunião de Direcionamento ao Fim do Mês</h1>
                        
                        <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                            O Onboarding é apenas o começo. Ao final dos primeiros 30 dias de campanhas rodando, realizaremos nossa primeira grande <strong>Reunião de Direcionamento</strong>.
                        </p>

                        <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 w-full text-left grid grid-cols-1 md:grid-cols-2 gap-6 relative overflow-hidden">
                            <div class="absolute w-2 h-full bg-emerald-500 left-0 top-0"></div>
                            <div>
                                <h3 class="font-bold text-slate-800 mb-4 flex items-center gap-2">
                                    <span class="text-xl">&#128269;</span> O que veremos:
                                </h3>
                                <ul class="text-slate-600 space-y-3 text-sm ml-2">
                                    <li>&bull; Apresentação do <strong>Dashboard de Resultados</strong>.</li>
                                    <li>&bull; Análise do Custo por Lead (CPL) e CAC.</li>
                                    <li>&bull; Feedback cruzado (Marketing &#8596; Vendas).</li>
                                </ul>
                            </div>
                            <div>
                                <h3 class="font-bold text-slate-800 mb-4 flex items-center gap-2">
                                    <span class="text-xl">&#128640;</span> Próximos Passos:
                                </h3>
                                <ul class="text-slate-600 space-y-3 text-sm ml-2">
                                    <li>&bull; Otimização de campanhas vencedoras.</li>
                                    <li>&bull; Corte de canais ineficientes.</li>
                                    <li>&bull; Planejamento estratégico para escalabilidade no Mês 2.</li>
                                </ul>
                            </div>
                        </div>

                        <div class="mt-12">
                            <p class="font-bold text-slate-900 text-xl mb-4">Dúvidas? Podemos começar a acelerar?</p>
                            <button class="px-8 py-4 bg-slate-900 hover:bg-slate-800 text-white font-bold rounded-xl shadow-lg transition-transform transform hover:scale-105 flex items-center gap-3 mx-auto">
                                Iniciar Operação Growth <span class="text-emerald-400">&#10004;</span>
                            </button>
                        </div>
                    </div>
                `
            }
        ];

        // --- STATE MANAGEMENT ---
        let currentStepIndex = 0;
        let chartInstance = null;

        // --- DOM ELEMENTS ---
        const navContainer = document.getElementById('nav-container');
        const viewContainer = document.getElementById('view-container');
        const btnPrev = document.getElementById('btn-prev');
        const btnNext = document.getElementById('btn-next');
        const progressIndicator = document.getElementById('progress-indicator');

        // --- INITIALIZATION ---
        function init() {
            renderNav();
            renderView(currentStepIndex);
            updateControls();
        }

        // --- RENDER LOGIC ---
        function renderNav() {
            navContainer.innerHTML = onboardingData.map((step, index) => `
                <button 
                    onclick="goToStep(${index})"
                    class="nav-item w-full text-left px-4 py-3 rounded-xl flex items-center gap-3 transition-all duration-200 text-sm hover:bg-slate-800 hover:text-white group focus:outline-none ${index === currentStepIndex ? 'active' : 'text-slate-400'}"
                >
                    <div class="icon-container w-8 h-8 rounded-lg bg-slate-800 flex items-center justify-center text-base group-hover:bg-slate-700 transition-colors">
                        ${step.icon}
                    </div>
                    <span>${step.navLabel}</span>
                </button>
            `).join('');
        }

        function renderView(index) {
            const step = onboardingData[index];
            
            // Clear content and chart if exists
            viewContainer.innerHTML = '';
            if (chartInstance) {
                chartInstance.destroy();
                chartInstance = null;
            }

            // Inject new HTML
            viewContainer.innerHTML = step.render();

            // Run post-render scripts (like charts)
            if (step.postRender) {
                setTimeout(() => step.postRender(), 50); // Small delay to ensure DOM is ready
            }

            // Update Nav Highlighting
            renderNav();
        }

        function updateControls() {
            progressIndicator.innerText = `Passo ${currentStepIndex + 1} de ${onboardingData.length}`;
            
            // Prev Button
            if (currentStepIndex === 0) {
                btnPrev.classList.add('opacity-50', 'cursor-not-allowed');
                btnPrev.disabled = true;
            } else {
                btnPrev.classList.remove('opacity-50', 'cursor-not-allowed');
                btnPrev.disabled = false;
            }

            // Next Button
            if (currentStepIndex === onboardingData.length - 1) {
                btnNext.innerHTML = 'Finalizar &#10004;';
                btnNext.classList.remove('bg-emerald-500', 'hover:bg-emerald-600');
                btnNext.classList.add('bg-slate-900', 'hover:bg-slate-800');
            } else {
                btnNext.innerHTML = 'Próximo &#8594;';
                btnNext.classList.add('bg-emerald-500', 'hover:bg-emerald-600');
                btnNext.classList.remove('bg-slate-900', 'hover:bg-slate-800');
            }
        }

        // --- EVENT HANDLERS ---
        function goToStep(index) {
            if (index >= 0 && index < onboardingData.length) {
                currentStepIndex = index;
                renderView(currentStepIndex);
                updateControls();
            }
        }

        btnPrev.addEventListener('click', () => goToStep(currentStepIndex - 1));
        btnNext.addEventListener('click', () => {
            if (currentStepIndex < onboardingData.length - 1) {
                goToStep(currentStepIndex + 1);
            } else {
                alert('Apresentação finalizada! Excelente reunião.');
            }
        });

        // --- INTERACTIVE COMPONENTS LOGIC ---

        // Chart.js initialization for Goal section
        function initGrowthChart() {
            const ctx = document.getElementById('growthChart').getContext('2d');
            
            // Configuração para garantir que o chart respeite o container
            Chart.defaults.maintainAspectRatio = false;
            Chart.defaults.font.family = "'Inter', sans-serif";
            Chart.defaults.color = '#64748b'; // slate-500

            const labels = ['Mês 1', 'Mês 2', 'Mês 3', 'Mês 4', 'Mês 5', 'Mês 6'];
            const dataOrganic = [100, 105, 110, 115, 120, 125];
            const dataJ3 = [100, 115, 140, 180, 240, 320];

            chartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: labels,
                    datasets: [
                        {
                            label: 'Crescimento Tradicional',
                            data: dataOrganic,
                            borderColor: '#cbd5e1', // slate-300
                            backgroundColor: 'rgba(203, 213, 225, 0.2)',
                            borderWidth: 2,
                            borderDash: [5, 5],
                            tension: 0.4,
                            fill: true
                        },
                        {
                            label: 'Aceleração J3 Growth',
                            data: dataJ3,
                            borderColor: '#10b981', // emerald-500
                            backgroundColor: 'rgba(16, 185, 129, 0.1)',
                            borderWidth: 3,
                            pointBackgroundColor: '#fff',
                            pointBorderColor: '#10b981',
                            pointBorderWidth: 2,
                            pointRadius: 4,
                            pointHoverRadius: 6,
                            tension: 0.4,
                            fill: true
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'top',
                            labels: {
                                usePointStyle: true,
                                padding: 20
                            }
                        },
                        tooltip: {
                            mode: 'index',
                            intersect: false,
                            backgroundColor: 'rgba(15, 23, 42, 0.9)', // slate-900
                            titleFont: { size: 14, family: "'Inter', sans-serif" },
                            bodyFont: { size: 13, family: "'Inter', sans-serif" },
                            padding: 12,
                            cornerRadius: 8,
                            callbacks: {
                                label: function(context) {
                                    let label = context.dataset.label || '';
                                    if (label) { label += ': '; }
                                    if (context.parsed.y !== null) {
                                        label += 'Índice ' + context.parsed.y;
                                    }
                                    return label;
                                }
                            }
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: false,
                            grid: { color: '#f1f5f9' }, // slate-100
                            ticks: { display: false } // Hide numbers to keep it conceptual
                        },
                        x: {
                            grid: { display: false }
                        }
                    },
                    interaction: {
                        mode: 'nearest',
                        axis: 'x',
                        intersect: false
                    }
                }
            });
        }

        // Toggle logic for Ads Section
        window.toggleAdDetails = function(type) {
            const metaDetails = document.getElementById('meta-details');
            const googleDetails = document.getElementById('google-details');
            
            if (type === 'meta') {
                metaDetails.classList.toggle('hidden');
            } else if (type === 'google') {
                googleDetails.classList.toggle('hidden');
            }
        };

        // Start App
        init();

    </script>
</body>
</html>
