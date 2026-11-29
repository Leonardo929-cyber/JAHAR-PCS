<!DOCTYPE html>
<html lang="pt-MZ">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>JAHAR TIPSTER | Calculadora de Gestão de Banca</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #09090b;
      color: #fafafa;
    }
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    .tab-active {
      background-color: #ffffff;
      color: #09090b;
    }
    .tab-inactive {
      background-color: #18181b;
      color: #a1a1aa;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between antialiased selection:bg-white selection:text-black">

  <!-- HEADER -->
  <header class="border-b border-zinc-800 bg-zinc-950/90 sticky top-0 z-20 backdrop-blur">
    <div class="max-w-2xl mx-auto px-4 py-4 flex items-center justify-between">
      <div>
        <div class="flex items-center gap-2">
          <span class="inline-block w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
          <h1 class="text-lg font-extrabold tracking-tight uppercase">JAHAR TIPSTER</h1>
        </div>
        <p class="text-xs text-zinc-400">Calculadora Oficial de Gestão &bull; Moçambique (MT)</p>
      </div>
      <span class="text-[11px] font-semibold uppercase tracking-wider px-2.5 py-1 rounded border border-zinc-700 text-zinc-300">
        Método Empates
      </span>
    </div>
  </header>

  <!-- MAIN CONTAINER -->
  <main class="max-w-2xl w-full mx-auto px-4 py-6 space-y-6">

    <!-- MODE SWITCHER -->
    <div class="grid grid-cols-2 gap-2 p-1 bg-zinc-900 rounded-xl border border-zinc-800">
      <button id="btn-tab-unidades" onclick="switchTab('unidades')" class="tab-active py-2.5 px-3 rounded-lg text-xs sm:text-sm font-bold transition">
        1. Gestão por Unidades
      </button>
      <button id="btn-tab-progressao" onclick="switchTab('progressao')" class="tab-inactive py-2.5 px-3 rounded-lg text-xs sm:text-sm font-bold transition">
        2. Ciclos de Empate
      </button>
    </div>

    <!-- ========================================== -->
    <!-- TAB 1: GESTÃO POR UNIDADES (FLAT STAKING)  -->
    <!-- ========================================== -->
    <section id="tab-unidades" class="space-y-5">
      <div class="bg-zinc-900/70 border border-zinc-800 rounded-2xl p-5 space-y-4">
        <div>
          <h2 class="text-base font-bold text-white">Divisão de Banca Blindada</h2>
          <p class="text-xs text-zinc-400 mt-0.5">Calcula o valor exato da sua entrada para proteger a banca contra sequências negativas.</p>
        </div>

        <!-- Banca Input -->
        <div>
          <label for="u-banca" class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">
            Valor da Sua Banca Atual (MT)
          </label>
          <div class="relative">
            <input id="u-banca" type="number" value="2000" min="50" step="50" oninput="calcUnidades()"
              class="w-full bg-zinc-950 border border-zinc-700 focus:border-white rounded-xl px-4 py-3 text-lg font-bold text-white outline-none transition" />
            <span class="absolute right-4 top-1/2 -translate-y-1/2 text-xs font-bold text-zinc-500">MT</span>
          </div>
          <!-- Quick presets -->
          <div class="flex flex-wrap gap-2 mt-2">
            <button type="button" onclick="setBancaUnidades(500)" class="text-xs px-2.5 py-1 rounded-md bg-zinc-800 hover:bg-zinc-700 text-zinc-300 font-medium">500 MT</button>
            <button type="button" onclick="setBancaUnidades(1000)" class="text-xs px-2.5 py-1 rounded-md bg-zinc-800 hover:bg-zinc-700 text-zinc-300 font-medium">1.000 MT</button>
            <button type="button" onclick="setBancaUnidades(2500)" class="text-xs px-2.5 py-1 rounded-md bg-zinc-800 hover:bg-zinc-700 text-zinc-300 font-medium">2.500 MT</button>
            <button type="button" onclick="setBancaUnidades(5000)" class="text-xs px-2.5 py-1 rounded-md bg-zinc-800 hover:bg-zinc-700 text-zinc-300 font-medium">5.000 MT</button>
            <button type="button" onclick="setBancaUnidades(10000)" class="text-xs px-2.5 py-1 rounded-md bg-zinc-800 hover:bg-zinc-700 text-zinc-300 font-medium">10.000 MT</button>
          </div>
        </div>

        <!-- Perfil & Odd -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label for="u-perfil" class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">
              Perfil de Risco
            </label>
            <select id="u-perfil" onchange="calcUnidades()"
              class="w-full bg-zinc-950 border border-zinc-700 focus:border-white rounded-xl px-3.5 py-3 text-sm font-semibold text-white outline-none">
              <option value="0.025">Conservador (2,5% &bull; 40 unid.)</option>
              <option value="0.05" selected>Moderado (5,0% &bull; 20 unid.)</option>
              <option value="0.10">Agressivo (10% &bull; 10 unid.)</option>
            </select>
          </div>

          <div>
            <label for="u-odd" class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">
              Odd Média do Empate
            </label>
            <input id="u-odd" type="number" value="3.30" min="1.20" step="0.05" oninput="calcUnidades()"
              class="w-full bg-zinc-950 border border-zinc-700 focus:border-white rounded-xl px-4 py-3 text-sm font-bold text-white outline-none" />
          </div>
        </div>
      </div>

      <!-- RESULTS CARDS -->
      <div class="grid grid-cols-2 gap-3">
        <div class="bg-white text-zinc-950 rounded-2xl p-4 col-span-2 flex items-center justify-between">
          <div>
            <span class="text-[11px] font-bold uppercase tracking-wider text-zinc-600">Valor da Sua Entrada (1 Unidade)</span>
            <p id="res-u-stake" class="text-3xl font-extrabold tracking-tight mt-0.5">100,00 MT</p>
            <p id="res-u-sub" class="text-xs text-zinc-600 mt-1">Banca dividida em 20 entradas iguais</p>
          </div>
          <div class="text-right">
            <span class="inline-block px-2.5 py-1 rounded-full bg-zinc-950 text-white text-xs font-bold">
              Entrada Segura
            </span>
          </div>
        </div>

        <div class="bg-zinc-900 border border-zinc-800 rounded-2xl p-4">
          <span class="text-[11px] font-semibold uppercase tracking-wider text-zinc-400">Lucro Líquido / Green</span>
          <p id="res-u-profit" class="text-xl font-extrabold text-emerald-400 mt-1">+230,00 MT</p>
          <p id="res-u-return" class="text-[11px] text-zinc-500 mt-0.5">Retorno total: 330,00 MT</p>
        </div>

        <div class="bg-zinc-900 border border-zinc-800 rounded-2xl p-4">
          <span class="text-[11px] font-semibold uppercase tracking-wider text-zinc-400">Stop-Loss Diário</span>
          <p id="res-u-stoploss" class="text-xl font-extrabold text-rose-400 mt-1">-200,00 MT</p>
          <p class="text-[11px] text-zinc-500 mt-0.5">Máximo 2 reds seguidos/dia</p>
        </div>
      </div>

      <!-- PROJECTION BOX -->
      <div class="bg-zinc-900/50 border border-zinc-800 rounded-2xl p-4 space-y-2">
        <h3 class="text-xs font-bold uppercase tracking-wider text-zinc-300">Por que este método funciona nos empates?</h3>
        <p id="res-u-insight" class="text-xs text-zinc-400 leading-relaxed">
          Com odd média de 3.30, você precisa acertar apenas <strong class="text-white">1 a cada 3 jogos (33%)</strong> para já estar no lucro. Com 20 unidades na banca, você tem margem total para operar com calma sem quebrar por ansiedade.
        </p>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- TAB 2: CICLOS DE EMPATE (PROGRESSÃO)       -->
    <!-- ========================================== -->
    <section id="tab-progressao" class="hidden space-y-5">
      <div class="bg-zinc-900/70 border border-zinc-800 rounded-2xl p-5 space-y-4">
        <div>
          <h2 class="text-base font-bold text-white">Progressão Matemática para Empates</h2>
          <p class="text-xs text-zinc-400 mt-0.5">Como os empates pagam acima de 3.00, não é preciso dobrar a aposta. Ao acertar 1 jogo no ciclo, você recupera os anteriores e sai com lucro.</p>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="p-banca" class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">
              Banca Total (MT)
            </label>
            <input id="p-banca" type="number" value="3000" min="100" step="100" oninput="calcProgressao()"
              class="w-full bg-zinc-950 border border-zinc-700 focus:border-white rounded-xl px-3.5 py-2.5 text-sm font-bold text-white outline-none" />
          </div>

          <div>
            <label for="p-odd" class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">
              Odd Média Empate
            </label>
            <input id="p-odd" type="number" value="3.20" min="2.10" step="0.05" oninput="calcProgressao()"
              class="w-full bg-zinc-950 border border-zinc-700 focus:border-white rounded-xl px-3.5 py-2.5 text-sm font-bold text-white outline-none" />
          </div>

          <div>
            <label for="p-passos" class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">
              Nº de Jogos no Ciclo
            </label>
            <select id="p-passos" onchange="calcProgressao()"
              class="w-full bg-zinc-950 border border-zinc-700 focus:border-white rounded-xl px-3.5 py-2.5 text-sm font-bold text-white outline-none">
              <option value="4">4 Entradas</option>
              <option value="5" selected>5 Entradas (Recomendado)</option>
              <option value="6">6 Entradas</option>
            </select>
          </div>

          <div>
            <label for="p-lucro" class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">
              Lucro Alvo / Ciclo (MT)
            </label>
            <input id="p-lucro" type="number" value="150" min="10" step="10" oninput="calcProgressao()"
              class="w-full bg-zinc-950 border border-zinc-700 focus:border-white rounded-xl px-3.5 py-2.5 text-sm font-bold text-white outline-none" />
          </div>
        </div>

        <!-- Alert Banner -->
        <div id="p-alerta" class="hidden rounded-xl p-3 text-xs font-medium bg-rose-950/70 border border-rose-800 text-rose-200">
          Atenção: O lucro alvo está alto demais para esta banca. Reduza o lucro alvo por ciclo para caber dentro do seu saldo total.
        </div>
      </div>

      <!-- TABLE -->
      <div class="bg-zinc-900 border border-zinc-800 rounded-2xl overflow-hidden">
        <div class="px-4 py-3 border-b border-zinc-800 flex items-center justify-between">
          <span class="text-xs font-bold uppercase tracking-wider text-zinc-300">Plano de Entradas do Ciclo</span>
          <span id="p-total-uso" class="text-xs font-semibold text-emerald-400">Uso: 0% da banca</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="border-b border-zinc-800 text-[11px] uppercase tracking-wider text-zinc-400 bg-zinc-950/50">
                <th class="py-2.5 px-3">Jogo</th>
                <th class="py-2.5 px-3">Apostar</th>
                <th class="py-2.5 px-3">Acumulado</th>
                <th class="py-2.5 px-3 text-right">Lucro Real</th>
              </tr>
            </thead>
            <tbody id="p-tabela-corpo" class="divide-y divide-zinc-800/70 text-xs sm:text-sm">
              <!-- Filled by JS -->
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- CTA / AFFILIATE & COMMUNITY CARD           -->
    <!-- ========================================== -->
    <section class="bg-zinc-900 border border-zinc-800 rounded-2xl p-5 space-y-3">
      <div class="flex items-start justify-between gap-3">
        <div>
          <span class="text-[10px] font-bold uppercase tracking-widest text-emerald-400">Operação Oficial</span>
          <h3 class="text-base font-bold text-white mt-0.5">Receba as Análises de Empates Diárias</h3>
          <p class="text-xs text-zinc-400 mt-1">
            Aplique esta calculadora nos bilhetes selecionados pela equipa <strong class="text-zinc-200">JAHAR TIPSTER</strong> e opere com gestão profissional via M-Pesa e e-Mola.
          </p>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
        <a href="https://whatsapp.com/channel/0029Vb7ypK86BIEmOweKJP2u" target="_blank" rel="noopener"
          class="flex items-center justify-center gap-2 bg-white hover:bg-zinc-200 text-zinc-950 font-bold text-xs sm:text-sm py-3 px-4 rounded-xl transition">
          Entrar no Canal Oficial WhatsApp
        </a>
        <a href="https://go.aff.nicebetpartners.com/6clmvdd1" target="_blank" rel="noopener"
          class="flex items-center justify-center gap-2 bg-zinc-800 hover:bg-zinc-700 text-white border border-zinc-700 font-bold text-xs sm:text-sm py-3 px-4 rounded-xl transition">
          Criar Conta Oficial (Nicebet)
        </a>
      </div>
    </section>

  </main>

  <!-- FOOTER -->
  <footer class="border-t border-zinc-900 py-5 px-4 text-center text-[11px] text-zinc-500">
    <p class="font-semibold text-zinc-400">JAHAR TIPSTER &copy; 2026 &bull; Todos os direitos reservados</p>
    <p class="mt-1">Ferramenta educativa de gestão financeira. Aposte com responsabilidade (+18).</p>
  </footer>

  <!-- SCRIPT -->
  <script>
    function formatMT(valor) {
      return valor.toLocaleString('pt-MZ', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      }) + ' MT';
    }

    function switchTab(tab) {
      const tabUnidades = document.getElementById('tab-unidades');
      const tabProgressao = document.getElementById('tab-progressao');
      const btnUnidades = document.getElementById('btn-tab-unidades');
      const btnProgressao = document.getElementById('btn-tab-progressao');

      if (tab === 'unidades') {
        tabUnidades.classList.remove('hidden');
        tabProgressao.classList.add('hidden');
        btnUnidades.className = 'tab-active py-2.5 px-3 rounded-lg text-xs sm:text-sm font-bold transition';
        btnProgressao.className = 'tab-inactive py-2.5 px-3 rounded-lg text-xs sm:text-sm font-bold transition';
      } else {
        tabUnidades.classList.add('hidden');
        tabProgressao.classList.remove('hidden');
        btnProgressao.className = 'tab-active py-2.5 px-3 rounded-lg text-xs sm:text-sm font-bold transition';
        btnUnidades.className = 'tab-inactive py-2.5 px-3 rounded-lg text-xs sm:text-sm font-bold transition';
        calcProgressao();
      }
    }

    function setBancaUnidades(valor) {
      document.getElementById('u-banca').value = valor;
      calcUnidades();
    }

    function calcUnidades() {
      const banca = parseFloat(document.getElementById('u-banca').value) || 0;
      const pct = parseFloat(document.getElementById('u-perfil').value) || 0.05;
      const odd = parseFloat(document.getElementById('u-odd').value) || 3.30;

      const stake = banca * pct;
      const numUnidades = Math.round(1 / pct);
      const retornoBruto = stake * odd;
      const lucroLiquido = retornoBruto - stake;
      const stopLoss = stake * 2;
      const breakevenPct = odd > 0 ? ((1 / odd) * 100).toFixed(1) : '0';

      document.getElementById('res-u-stake').textContent = formatMT(stake);
      document.getElementById('res-u-sub').textContent = `Banca dividida em ${numUnidades} entradas iguais (${(pct * 100).toFixed(1)}%)`;
      document.getElementById('res-u-profit').textContent = '+' + formatMT(lucroLiquido);
      document.getElementById('res-u-return').textContent = 'Retorno total: ' + formatMT(retornoBruto);
      document.getElementById('res-u-stoploss').textContent = '-' + formatMT(stopLoss);

      document.getElementById('res-u-insight').innerHTML =
        `Com odd média de <strong class="text-white">${odd.toFixed(2)}</strong>, você precisa acertar apenas <strong class="text-white">${breakevenPct}% dos jogos</strong> para empatar o investimento. Acima disso já é lucro líquido na sua banca.`;
    }

    function calcProgressao() {
      const banca = parseFloat(document.getElementById('p-banca').value) || 0;
      const odd = parseFloat(document.getElementById('p-odd').value) || 3.20;
      const passos = parseInt(document.getElementById('p-passos').value) || 5;
      const lucroAlvo = parseFloat(document.getElementById('p-lucro').value) || 100;

      const tbody = document.getElementById('p-tabela-corpo');
      const alerta = document.getElementById('p-alerta');
      const totalUsoLabel = document.getElementById('p-total-uso');

      tbody.innerHTML = '';

      if (odd <= 1.05) return;

      let acumuladoPerdido = 0;

      for (let i = 1; i <= passos; i++) {
        const stake = (acumuladoPerdido + lucroAlvo) / (odd - 1);
        const totalInvestido = acumuladoPerdido + stake;
        const retornoBruto = stake * odd;
        const lucroReal = retornoBruto - totalInvestido;

        const tr = document.createElement('tr');
        tr.className = totalInvestido > banca ? 'bg-rose-950/30 text-rose-300' : 'hover:bg-zinc-800/40';

        tr.innerHTML = `
          <td class="py-3 px-3 font-bold text-white">${i}º Jogo</td>
          <td class="py-3 px-3 font-bold text-white">${formatMT(stake)}</td>
          <td class="py-3 px-3 text-zinc-400">${formatMT(totalInvestido)}</td>
          <td class="py-3 px-3 text-right font-bold text-emerald-400">+${formatMT(lucroReal)}</td>
        `;
        tbody.appendChild(tr);

        acumuladoPerdido = totalInvestido;
      }

      const pctBanca = banca > 0 ? ((acumuladoPerdido / banca) * 100).toFixed(1) : 100;
      totalUsoLabel.textContent = `Risco total do ciclo: ${pctBanca}% da banca`;

      if (acumuladoPerdido > banca) {
        alerta.classList.remove('hidden');
        totalUsoLabel.className = 'text-xs font-bold text-rose-400';
      } else {
        alerta.classList.add('hidden');
        totalUsoLabel.className = 'text-xs font-semibold text-emerald-400';
      }
    }

    calcUnidades();
    calcProgressao();
  </script>
</body>
</html>

