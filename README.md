# oficina-git[exercicio.html](https://github.com/user-attachments/files/22597535/exercicio.html)
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Lista de Exercícios JavaScript - Interativo</title>
  <style>
    :root{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;margin:0}
    body{margin:0;padding:20px;background:#f7fafc;color:#0f172a}
    header{display:flex;gap:12px;align-items:center;margin-bottom:18px}
    h1{font-size:20px;margin:0}
    .container{max-width:1000px;margin:0 auto}
    nav{display:flex;gap:8px;flex-wrap:wrap}
    button, .link-btn{background:#0ea5a4;border:0;color:white;padding:8px 12px;border-radius:8px;cursor:pointer}
    .link-btn{display:inline-block;text-decoration:none}
    section{background:white;border-radius:10px;padding:16px;margin:14px 0;box-shadow:0 6px 18px rgba(2,6,23,0.06)}
    .question{margin-bottom:12px}
    label{display:block;margin:6px 0;font-weight:600}
    input[type=text], input[type=number], select{padding:8px;border-radius:6px;border:1px solid #e6eef5;width:100%;box-sizing:border-box}
    .controls{display:flex;gap:8px;margin-top:8px}
    .console{background:#0b1220;color:#d1fae5;padding:10px;border-radius:6px;height:120px;overflow:auto;font-family:monospace;font-size:13px}
    .console.small{height:80px}
    .row{display:grid;grid-template-columns:1fr 320px;gap:16px}
    .full{grid-column:1/-1}
    .muted{color:#64748b;font-size:13px}
    footer{margin-top:18px;color:#475569}
    .section-title{display:flex;justify-content:space-between;align-items:center}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>Lista de Exercícios JavaScript — Interativo</h1>
        <div class="muted">Use os botões "Executar" abaixo de cada questão. Há um console local para cada questão e um console global no fim.</div>
      </div>
      <nav style="margin-left:auto">
        <button id="btnStart">Ir para a primeira página</button>
        <button id="btnNext">Próxima página</button>
        <button id="btnPrev">Página anterior</button>
        <button id="btnRunAll">Executar tudo (console global)</button>
      </nav>
    </header>

    <section data-page="0" class="page">
      <div class="section-title"><strong>Página Inicial</strong><span class="muted">Redireciona para as outras páginas uma por vez</span></div>
      <p>Esta página inicial guia você pelas páginas (seções) dos exercícios. Use <strong>Próxima página</strong> para avançar ou clique no botão abaixo para ir direto ao primeiro exercício.</p>
      <div class="controls">
        <button onclick="goToPage(1)">Ir ao primeiro exercício (Parte 1)</button>
      </div>
    </section>

    <!-- Parte 1: Declaração de Variáveis -->
    <section data-page="1" class="page">
      <div class="section-title"><strong>Parte 1 – Declaração de Variáveis</strong><span class="muted">(exercícios 1 a 4)</span></div>

      <div class="question" id="q1">
        <label>1. Declaração com let: (mostra dois valores)</label>
        <div class="controls">
          <input id="idadeInput" type="number" placeholder="Digite sua idade (ex: 25)" />
          <button onclick="exec1()">Executar</button>
        </div>
        <div class="console" id="console1"></div>
      </div>

      <div class="question" id="q2">
        <label>2. Uso de const:</label>
        <div class="muted">a) Tente reatribuir PI e veja a mensagem de erro (capturada).</div>
        <div class="controls" style="margin-top:8px">
          <button onclick="exec2a()">Executar teste PI</button>
          <button onclick="exec2b()">Testar SemanasDoAno</button>
        </div>
        <div class="console" id="console2"></div>
      </div>

      <div class="question" id="q3">
        <label>3. Concatenação de Strings:</label>
        <input id="nome" type="text" placeholder="Nome" />
        <input id="sobrenome" type="text" placeholder="Sobrenome" />
        <input id="anoNasc" type="number" placeholder="Ano de nascimento" />
        <div class="controls">
          <button onclick="exec3()">Executar</button>
        </div>
        <div class="console" id="console3"></div>
      </div>

      <div class="question" id="q4">
        <label>4. Diferença de Escopo:</label>
        <div class="controls">
          <button onclick="exec4()">Executar</button>
        </div>
        <div class="console" id="console4"></div>
      </div>

    </section>

    <!-- Parte 2 -->
    <section data-page="2" class="page">
      <div class="section-title"><strong>Parte 2 – Estruturas Condicionais</strong><span class="muted">(exercícios 5 a 8)</span></div>

      <div class="question" id="q5">
        <label>5. Verificação de Idade (formulário)</label>
        <input id="idadeForm" type="number" placeholder="Digite sua idade" />
        <div class="controls"><button onclick="exec5()">Executar</button></div>
        <div class="console" id="console5"></div>
      </div>

      <div class="question" id="q6">
        <label>6. Número Par ou Ímpar</label>
        <input id="numParImpar" type="number" placeholder="Digite um número" />
        <div class="controls"><button onclick="exec6()">Executar</button></div>
        <div class="console" id="console6"></div>
      </div>

      <div class="question" id="q7">
        <label>7. Nota de Aluno</label>
        <input id="notaAluno" type="number" min="0" max="10" step="0.1" placeholder="Nota 0-10" />
        <div class="controls"><button onclick="exec7()">Executar</button></div>
        <div class="console" id="console7"></div>
      </div>

      <div class="question" id="q8">
        <label>8. Operador Ternário</label>
        <input id="numPosNeg" type="number" placeholder="Digite um número" />
        <div class="controls"><button onclick="exec8()">Executar</button></div>
        <div class="console" id="console8"></div>
      </div>

    </section>

    <!-- Parte 3 -->
    <section data-page="3" class="page">
      <div class="section-title"><strong>Parte 3 – Laços de Repetição</strong><span class="muted">(exercícios 9 a 12)</span></div>

      <div class="question" id="q9">
        <label>9. Tabuada com for</label>
        <input id="tabNum" type="number" placeholder="Número para tabuada" />
        <div class="controls"><button onclick="exec9()">Executar</button></div>
        <div class="console" id="console9"></div>
      </div>

      <div class="question" id="q10">
        <label>10. Contagem Regressiva com while</label>
        <div class="controls"><button onclick="exec10()">Executar</button></div>
        <div class="console" id="console10"></div>
      </div>

      <div class="question" id="q11">
        <label>11. Percorrendo Objetos com for...in</label>
        <div class="controls"><button onclick="exec11()">Executar</button></div>
        <div class="console" id="console11"></div>
      </div>

      <div class="question" id="q12">
        <label>12. Percorrendo Arrays com for...of</label>
        <div class="controls"><button onclick="exec12()">Executar</button></div>
        <div class="console" id="console12"></div>
      </div>
    </section>

    <!-- Parte 4 -->
    <section data-page="4" class="page">
      <div class="section-title"><strong>Parte 4 – Objetos</strong><span class="muted">(exercícios 13 a 15)</span></div>

      <div class="question" id="q13">
        <label>13. Criação de Objeto (carro)</label>
        <div class="controls"><button onclick="exec13()">Executar</button></div>
        <div class="console" id="console13"></div>
      </div>

      <div class="question" id="q14">
        <label>14. Método em Objeto (descricao)</label>
        <div class="controls"><button onclick="exec14()">Executar</button></div>
        <div class="console" id="console14"></div>
      </div>

      <div class="question" id="q15">
        <label>15. Manipulação de Propriedades (livro)</label>
        <div class="controls"><button onclick="exec15()">Executar</button></div>
        <div class="console" id="console15"></div>
      </div>

    </section>

    <!-- Parte 5 -->
    <section data-page="5" class="page">
      <div class="section-title"><strong>Parte 5 – Arrays (map, filter, sort)</strong><span class="muted">(exercícios 16 a 19 + 20)</span></div>

      <div class="question" id="q16">
        <label>16. Dobrar Valores (map)</label>
        <div class="controls"><button onclick="exec16()">Executar</button></div>
        <div class="console" id="console16"></div>
      </div>

      <div class="question" id="q17">
        <label>17. Filtrar Números Pares (filter)</label>
        <div class="controls"><button onclick="exec17()">Executar</button></div>
        <div class="console" id="console17"></div>
      </div>

      <div class="question" id="q18">
        <label>18. Ordenação (sort)</label>
        <div class="controls"><button onclick="exec18()">Executar</button></div>
        <div class="console" id="console18"></div>
      </div>

      <div class="question" id="q19">
        <label>19. Encadeando Métodos</label>
        <div class="controls"><button onclick="exec19()">Executar</button></div>
        <div class="console" id="console19"></div>
      </div>

    </section>

    <!-- Parte 6 - Fila de Atendimento -->
    <section data-page="6" class="page">
      <div class="section-title"><strong>Parte 6 – Controle de Fila de Atendimento</strong><span class="muted">(exercício 21)</span></div>

      <div class="row">
        <div>
          <label>Nome para entrar na fila</label>
          <input id="filaNome" type="text" placeholder="Nome da pessoa" />
          <div class="controls" style="margin-top:8px">
            <button onclick="entrarFila()">Entrar na fila</button>
            <button onclick="atender()">Atender próximo</button>
          </div>

          <div style="margin-top:12px">
            <strong>Fila atual (nomes):</strong>
            <div class="console small" id="filaConsole"></div>
          </div>
        </div>

        <div>
          <strong>Log completo de atendimentos:</strong>
          <div class="console" id="atendConsole"></div>
        </div>
      </div>

    </section>

    <!-- Console global / Run All -->
    <section data-page="7" class="page">
      <div class="section-title"><strong>Console Global</strong><span class="muted">Saída de "Executar tudo"</span></div>
      <div class="controls"><button onclick="runAll()">Executar todas as funções (1 a 21)</button></div>
      <div class="console" id="consoleGlobal"></div>
    </section>

    <footer>
      <small>Feito para exercício — se quiser que eu gere versões separadas em arquivos HTML individuais, me avise.</small>
    </footer>
  </div>

<script>

const pages = Array.from(document.querySelectorAll('.page'));
let currentPage = 0;
function showPage(i){
  pages.forEach(p=>p.style.display='none');
  const page = pages[i];
  if(!page) return;
  page.style.display='block';
  currentPage = i;
}
function goToPage(i){ showPage(i); }
document.getElementById('btnStart').addEventListener('click', ()=> goToPage(1));
document.getElementById('btnNext').addEventListener('click', ()=> goToPage(Math.min(currentPage+1,pages.length-1)));
document.getElementById('btnPrev').addEventListener('click', ()=> goToPage(Math.max(currentPage-1,0)));
showPage(0);

// --- helpers para consoles ---
function writeConsole(id, ...msgs){
  const c = document.getElementById(id);
  msgs.forEach(m=>{
    const el = document.createElement('div');
    el.textContent = (typeof m === 'object') ? JSON.stringify(m) : String(m);
    c.appendChild(el);
  });
  c.scrollTop = c.scrollHeight;
}
function clearConsole(id){ document.getElementById(id).innerHTML = ''; }

// -------------------- Parte 1 --------------------
function exec1(){
  clearConsole('console1');
  const idadeEl = document.getElementById('idadeInput');
  let idade = Number(idadeEl.value);
  if(Number.isNaN(idade)) { writeConsole('console1','Informe uma idade válida.'); return; }
  writeConsole('console1',`Minha idade hoje é ${idade} e daqui a 5 anos será ${idade+5}`);
}

function exec2a(){
  clearConsole('console2');
  try{
    const PI = 3.14159;
   
    Object.defineProperty(window,'PI',{value:PI,writable:false});
    // agora tentar reatribuir
    try{ window.PI = 3.14; writeConsole('console2','Reatribuição executada (não deveria acontecer). Valor atual: '+window.PI); }
    catch(e){ writeConsole('console2','Erro ao reatribuir PI: '+e.message); }
    writeConsole('console2','Explicação: uma constante não pode ser reatribuída porque foi definida como não-writable.');
  }catch(e){ writeConsole('console2','Erro demonstrando comportamento de const: '+e.message); }
}
function exec2b(){
  clearConsole('console2');
  try{
    // em JS, ao declarar const sem inicializador ocorre SyntaxError — mas só no código fonte. Para demonstrar, mostramos explicação.
    writeConsole('console2','Se tentar: const SemanasDoAno; e depois SemanasDoAno = 52; — isso lança um erro de sintaxe porque const exige inicialização no momento da declaração.');
  }catch(e){ writeConsole('console2',e.message); }
}

function exec3(){
  clearConsole('console3');
  const nome = document.getElementById('nome').value || '';
  const sobrenome = document.getElementById('sobrenome').value || '';
  const ano = document.getElementById('anoNasc').value || '';
  if(!nome || !sobrenome || !ano){ writeConsole('console3','Preencha nome, sobrenome e ano de nascimento.'); return; }
  const nomeCompleto = nome + ' ' + sobrenome;
  writeConsole('console3',`Olá, meu nome é ${nomeCompleto} e eu nasci em ${ano}`);
}

function exec4(){
  clearConsole('console4');
  let numero = 10;
  writeConsole('console4',`fora do bloco: numero = ${numero}`);
  {
    let numero = 20;
    writeConsole('console4',`dentro do bloco: numero = ${numero}`);
  }
  writeConsole('console4',`de novo fora do bloco: numero = ${numero}`);
}

// -------------------- Parte 2 --------------------
function exec5(){
  clearConsole('console5');
  const idade = Number(document.getElementById('idadeForm').value);
  if(Number.isNaN(idade)) { writeConsole('console5','Informe uma idade válida.'); return; }
  if(idade<12) writeConsole('console5','Criança');
  else if(idade>=12 && idade<=17) writeConsole('console5','Adolescente');
  else writeConsole('console5','Adulto');
}

function exec6(){
  clearConsole('console6');
  const n = Number(document.getElementById('numParImpar').value);
  if(Number.isNaN(n)) { writeConsole('console6','Digite um número válido.'); return; }
  writeConsole('console6', (n % 2 === 0) ? 'Par' : 'Ímpar');
}

function exec7(){
  clearConsole('console7');
  const nota = Number(document.getElementById('notaAluno').value);
  if(Number.isNaN(nota) || nota<0 || nota>10){ writeConsole('console7','Informe uma nota entre 0 e 10.'); return; }
  if(nota >= 7) writeConsole('console7','Aprovado');
  else if(nota >=5) writeConsole('console7','Recuperação');
  else writeConsole('console7','Reprovado');
}

function exec8(){
  clearConsole('console8');
  const n = Number(document.getElementById('numPosNeg').value);
  if(Number.isNaN(n)) { writeConsole('console8','Digite um número válido.'); return; }
  const res = n>0 ? 'Positivo' : (n<0 ? 'Negativo' : 'Zero');
  writeConsole('console8',res);
}

// -------------------- Parte 3 --------------------
function exec9(){
  clearConsole('console9');
  const n = Number(document.getElementById('tabNum').value);
  if(Number.isNaN(n)){ writeConsole('console9','Digite um número válido.'); return; }
  for(let i=1;i<=10;i++) writeConsole('console9',`${n} x ${i} = ${n*i}`);
}

function exec10(){
  clearConsole('console10');
  let c = 10;
  while(c>=1){ writeConsole('console10',c); c--; }
}

function exec11(){
  clearConsole('console11');
  const pessoa = {nome:'Ana',idade:28,cidade:'São Paulo'};
  for(const prop in pessoa){ writeConsole('console11',`${prop}: ${pessoa[prop]}`); }
}

function exec12(){
  clearConsole('console12');
  const frutas = ['Maçã','Banana','Laranja','Uva'];
  for(const f of frutas) writeConsole('console12',f);
}

// -------------------- Parte 4 --------------------
function exec13(){
  clearConsole('console13');
  const carro = {marca:'Volkswagen',modelo:'Fusca',ano:1979};
  writeConsole('console13','Marca: '+carro.marca);
  writeConsole('console13','Modelo: '+carro.modelo);
  writeConsole('console13','Ano: '+carro.ano);
}

function exec14(){
  clearConsole('console14');
  const carro = {marca:'Chevrolet',modelo:'Opala',ano:1978};
  carro.descricao = function(){ return `Marca: ${this.marca}, Modelo: ${this.modelo}, Ano: ${this.ano}`; };
  writeConsole('console14',carro.descricao());
}

function exec15(){
  clearConsole('console15');
  const livro = {titulo:'Título Antigo',autor:'Autor X'};
  // adicionar dinamicamente ano
  livro.ano = 1995;
  // alterar título
  livro.titulo = 'Título Novo';
  // excluir autor
  delete livro.autor;
  writeConsole('console15',livro);
}

// -------------------- Parte 5 --------------------
function exec16(){ clearConsole('console16'); const arr=[1,2,3,4,5]; const dobrado = arr.map(x=>x*2); writeConsole('console16','Original: '+JSON.stringify(arr),'Dobrado: '+JSON.stringify(dobrado)); }
function exec17(){ clearConsole('console17'); const arr=[10,15,20,25,30]; const pares=arr.filter(x=>x%2===0); writeConsole('console17','Pares: '+JSON.stringify(pares)); }
function exec18(){ clearConsole('console18'); const arr=[5,1,9,3,7]; arr.sort((a,b)=>a-b); writeConsole('console18','Ordenado: '+JSON.stringify(arr)); }
function exec19(){ clearConsole('console19'); const arr=[2,5,8,11,14]; const res = arr.filter(x=>x>5).map(x=>x*2); writeConsole('console19','Resultado: '+JSON.stringify(res)); }

// -------------------- Parte 6 - Fila --------------------
const filaNomes = []; // guarda nomes
const filaHoras = []; // guarda timestamps
const atendidos = []; // guarda registros completos
function formatTS(ts){
  return new Intl.DateTimeFormat('pt-BR',{dateStyle:'short',timeStyle:'medium'}).format(new Date(ts));
}
function entrarFila(){
  clearConsole('filaConsole');
  const nome = document.getElementById('filaNome').value.trim();
  if(!nome){ alert('Digite um nome para entrar na fila'); return; }
  const ts = Date.now();
  filaNomes.push(nome);
  filaHoras.push(ts);
  // mostrar fila atual
  writeConsole('filaConsole',...filaNomes.map((n,i)=>`${i+1}. ${n} (entrada: ${formatTS(filaHoras[i])})`));
  // também atualizar log parcial
  writeConsole('atendConsole',`Entrou na fila: ${nome} — ${formatTS(ts)}`);
}
function atender(){
  clearConsole('filaConsole');
  if(filaNomes.length===0){ writeConsole('atendConsole','Fila vazia — nada para atender.'); return; }
  const nome = filaNomes.shift();
  const tsEntrada = filaHoras.shift();
  const tsAtendido = Date.now();
  const durMs = tsAtendido - tsEntrada;
  const dur = msToTime(durMs);
  const registro = {nome,entrada:formatTS(tsEntrada),atendimento:formatTS(tsAtendido),tempoAtendimento:dur};
  atendidos.push(registro);
  // atualizar displays
  writeConsole('atendConsole',`Atendido: ${registro.nome} | entrou: ${registro.entrada} | atendido: ${registro.atendimento} | demorou: ${registro.tempoAtendimento}`);
  // atualizar fila atual
  if(filaNomes.length===0) writeConsole('filaConsole','(vazia)');
  else writeConsole('filaConsole',...filaNomes.map((n,i)=>`${i+1}. ${n} (entrada: ${formatTS(filaHoras[i])})`));
}
function msToTime(duration) {
  const seconds = Math.floor((duration / 1000) % 60);
  const minutes = Math.floor((duration / (1000 * 60)) % 60);
  const hours = Math.floor((duration / (1000 * 60 * 60)) % 24);
  return `${hours}h ${minutes}m ${seconds}s`;
}


function runAll(){
  clearConsole('consoleGlobal');
 
  try{
    exec1(); writeConsole('consoleGlobal','Exec1 ok');
    exec2a(); writeConsole('consoleGlobal','Exec2 ok');
    exec3(); writeConsole('consoleGlobal','Exec3 ok');
    exec4(); writeConsole('consoleGlobal','Exec4 ok');
    exec5(); writeConsole('consoleGlobal','Exec5 ok');
    exec6(); writeConsole('consoleGlobal','Exec6 ok');
    exec7(); writeConsole('consoleGlobal','Exec7 ok');
    exec8(); writeConsole('consoleGlobal','Exec8 ok');
    exec9(); writeConsole('consoleGlobal','Exec9 ok');
    exec10(); writeConsole('consoleGlobal','Exec10 ok');
    exec11(); writeConsole('consoleGlobal','Exec11 ok');
    exec12(); writeConsole('consoleGlobal','Exec12 ok');
    exec13(); writeConsole('consoleGlobal','Exec13 ok');
    exec14(); writeConsole('consoleGlobal','Exec14 ok');
    exec15(); writeConsole('consoleGlobal','Exec15 ok');
    exec16(); writeConsole('consoleGlobal','Exec16 ok');
    exec17(); writeConsole('consoleGlobal','Exec17 ok');
    exec18(); writeConsole('consoleGlobal','Exec18 ok');
    exec19(); writeConsole('consoleGlobal','Exec19 ok');
    writeConsole('consoleGlobal','RunAll finalizado. Alguns testes requerem campos preenchidos — verifique consoles individuais.');
  }catch(e){ writeConsole('consoleGlobal','Erro em runAll: '+e.message); }
}

// Hook run all top button to global runAll
document.getElementById('btnRunAll').addEventListener('click', ()=> runAll());

</script>
</body>
</html>
