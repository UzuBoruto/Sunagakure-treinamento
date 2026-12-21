<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#17130f">
<title>Academia de Sunagakure</title>

<style>
:root {
--bg:#17130f;
--panel:#211b15;
--panel2:#2b231a;
--sand:#d7b77a;
--gold:#bd8738;
--gold2:#edcf91;
--ink:#f4ead8;
--muted:#c6b79f;
--line:#59452d;
}

* { box-sizing:border-box; }

body {
margin:0;
background:var(--bg);
color:var(--ink);
font:16px/1.55 Arial,sans-serif;
}

header {
padding:24px 18px 18px;
text-align:center;
background:linear-gradient(180deg,#302317,var(--bg));
}

header .eyebrow {
color:var(--gold2);
font-size:.78rem;
letter-spacing:.18em;
text-transform:uppercase;
}

header h1 {
margin:6px 0 2px;
color:var(--gold2);
font-size:clamp(1.8rem,7vw,2.7rem);
}

header p { color:var(--muted); }

main {
width:min(820px,100%);
margin:auto;
padding:14px 14px 100px;
}

nav {
display:flex;
gap:7px;
overflow-x:auto;
padding:8px 2px 12px;
}

nav button {
flex:0 0 auto;
background:var(--panel2);
color:var(--muted);
border:1px solid var(--line);
border-radius:999px;
padding:9px 13px;
}

nav button[aria-current="page"] {
background:var(--gold);
color:#1b140c;
}

section { display:none; }
section.active { display:block; }

.panel {
background:var(--panel);
border:1px solid var(--line);
border-radius:16px;
padding:18px;
margin:8px 0 14px;
}

h2 {
margin:0 0 10px;
color:var(--gold2);
font-size:1.35rem;
}

h3 {
margin:18px 0 7px;
color:var(--sand);
font-size:1.05rem;
}

p { margin:8px 0; }
.muted { color:var(--muted); }

.notice {
border-left:3px solid var(--gold);
padding:10px 12px;
background:#2b241a;
border-radius:0 9px 9px 0;
margin:12px 0;
}

.stat {
display:inline-block;
background:#352919;
border:1px solid var(--line);
padding:5px 10px;
border-radius:8px;
color:var(--gold2);
font-weight:bold;
}

ul,ol { padding-left:22px; }
li { margin:6px 0; }

pre {
white-space:pre-wrap;
overflow-wrap:anywhere;
background:#15120e;
border:1px solid var(--line);
border-radius:10px;
padding:12px;
color:#f5e8d0;
font:.9rem/1.5 monospace;
}

.card-original {
background:#17130f;
border:1px solid var(--line);
border-radius:12px;
padding:13px;
margin:10px 0;
}

.card-original h3 { margin:0 0 8px; }
.card-original p { white-space:pre-wrap; }

.ps {
border-top:1px dashed var(--gold);
margin-top:12px;
padding-top:10px;
color:var(--gold2);
}

.step {
border:1px solid var(--line);
border-radius:12px;
padding:13px;
margin:10px 0;
background:#251e17;
}

.question {
padding:14px 0;
border-bottom:1px solid var(--line);
}

label {
display:block;
margin:7px 0;
padding:9px 11px;
border:1px solid var(--line);
border-radius:9px;
background:#191510;
cursor:pointer;
}

label:has(input:checked) {
border-color:var(--gold);
background:#332718;
}

input { accent-color:var(--gold); }

#quiz-result {
font-weight:bold;
margin-top:14px;
color:var(--gold2);
}

.actions {
display:flex;
gap:9px;
justify-content:space-between;
margin-top:16px;
}

.actions button,.primary {
background:var(--gold);
color:#1b140c;
border:0;
border-radius:999px;
padding:11px 17px;
font-weight:bold;
cursor:pointer;
}

.actions button:disabled {
opacity:.35;
}

footer {
text-align:center;
color:var(--muted);
font-size:.8rem;
padding:12px;
}

@media(max-width:480px) {
main { padding:8px 10px 90px; }
.panel { padding:14px; border-radius:13px; }
nav button { padding:8px 11px; font-size:.82rem; }
}
</style>
</head>

<body>

<header>
<div class="eyebrow">Treinamento básico de combate</div>
<h1>Academia de Sunagakure</h1>
<p>Shino Sensei</p>
</header>

<main>

<nav aria-label="Aulas">
<button data-page="intro" aria-current="page">Início</button>
<button data-page="atributos">Seu card</button>
<button data-page="etapas">Combate</button>
<button data-page="cards">Cards iniciais</button>
<button data-page="uso">Como utilizar</button>
<button data-page="quiz">Questionário</button>
</nav>

<section id="intro" class="active">
<div class="panel">
<h2>Academia de Sunagakure</h2>

<p>Shino vai te ensinar por aqui como se joga o nosso RPG.</p>

<p>Aqui você irá aprender o básico das batalhas: entender seu card, conhecer os cards iniciais e saber como utilizá-los durante um combate.</p>

<div class="notice">
<strong>Depois da Academia:</strong>
quando você terminar a academia, chegando na vila, você passará pelo teste dos guizos.
</div>
</div>
</section>

<section id="atributos">
<div class="panel">
<h2>Entendendo seu Card (Atributos)</h2>

<p><strong>Atk (Ataque):</strong> Define a força bruta e o dano que você causa ao oponente.</p>

<p><strong>Def (Defesa):</strong> Sua resistência pessoal; dita quanto dano você consegue mitigar ou suportar.</p>

<p><strong>Hp (Vida):</strong> Sua barra de saúde. Se chegar a zero, você está fora.</p>

<p><strong>Ag (Agilidade):</strong> Define quem ataca primeiro e sua capacidade de esquiva.</p>

<p><strong>Ck (Chakra):</strong> O combustível para seus Jutsus. Use com sabedoria para não ficar sem.</p>

<div class="notice">
<strong>HP inicial:</strong>
<span class="stat">1.000</span>
para todos os personagens.
</div>
</div>
</section>

<section id="etapas">
<div class="panel">
<h2>As 4 etapas do combate</h2>

<div class="step">
<h3>1. Apresentação</h3>

<p>É o momento de ‘dar as caras’. Todos os combatentes enviam seus cards e o juiz organiza a arena.</p>

<p><strong>Dica:</strong> Sempre envie seu card com a legenda do seu ATK atualizada.</p>

<p>Para começar, envie o card do personagem e informe somente o ATK original dele. Não some a Kunai neste momento.</p>

<pre>Atk: 1.000</pre>
</div>

<div class="step">
<h3>2. Preparação</h3>

<p>Momento estratégico. Aqui você ativa Doujutsus (Sharingan, Byakugan), Jutsus de Suporte (Sensorial) ou equipa itens.</p>

<p>Para o acadêmico, nesta etapa, as opções ensinadas são <strong>Kunai e Bunshin</strong>. Use os cards para ativar/equipar, registre os custos no Passo e informe o que ficou ativo/equipado. Ainda não ataque.</p>

<p>A ordem no combate é definida pela Agilidade. Quem é mais rápido, age antes. Porém, se tiver mesma velocidade, vai quem apresentou o card primeiro. O Boss sempre age por último.</p>

<h3>Exemplo de preparação</h3>

<pre>Atk: 1.000 (caso use kunai, ce soma os dois atk) = Atk: 2.000 (Kunai)

Passo:
Ck: 500 bunshin
Ag: 200 kunai

Restante:
Ck: 500
Ag: 800

Ativos/ equipados:
- Bunshin
- Kunai</pre>
</div>

<div class="step">
<h3>3. Combate</h3>

<p>O Combate começa, vc ataca e usa tudo que tiver e no final no resumo que vc faz no card principal você deve declarar o que está Ativo/Equipado para o juiz (geralmente é o que equipamos/ativamos na preparação).</p>

<p>Por ser acadêmico:</p>

<ul>
<li>Você tem 3 opções de ataque/contra-ataque. (Ataque com Kunai, Shuriken ou você mesmo atacar.)</li>
<li>Você tem 1 opção de desvio (Kawarimi).</li>
</ul>

<p>Se não declarar o que está usando, o juiz considerará que você está lutando sem nada, pois ele pode acabar se confundindo no meio do combate sem os ativos.</p>

<h3>Exemplo de declaração no combate</h3>

<pre>&gt; Atk: 2.000 / meu atk passa sua Def, Hp 00

&gt; Escapo do seu atk, Hp intacto</pre>

<div class="notice">
Não ataca até chegar aqui. Após aqui, você só vai mandar card de ativação uma vez, o restante vai ser só no Passo. Card novo só se for outras habilidades ou shuriken, que não pode ser ativa.
</div>
</div>

<div class="step">
<h3>4. Finalização</h3>

<p>Ocorre quando o HP de um lado zera ou quando o Chakra acaba, impossibilitando a continuidade da luta.</p>

<h3>Exemplo</h3>
<p>Se o HP de um combatente chegar a 0, a luta termina. Também termina quando o Chakra acaba e o combatente não consegue continuar.</p>
</div>

</div>
</section>
<section id="cards">
<div class="panel">
<h2>Conhecendo os cards iniciais</h2>

<p class="muted">As descrições abaixo foram mantidas como enviadas.</p>

<div class="card-original">
<h3>Kawarimi no jutsu</h3>
<p>Rank C
Ck: 400
(O usuário troca de lugar com outro objeto no instante do ataque, enganando o inimigo e criando abertura para fugir)(Velocidade 1 e soma com ag, doujutsus e sensoriais de qualquer tipo impedem o uso desse jutsu)</p>
</div>

<div class="card-original">
<h3>Bunshin no jutsu</h3>
<p>Rank C
Ck: 500p/clone
(O usuário cria imagens ilusórias de si mesmo sem corpo físico, usadas para confundir o inimigo.)(Pode criar até dois clones desta forma, esses clones não usam nada do original, doujutsus e sensoriais diferenciam os clones)</p>
</div>

<div class="card-original">
<h3>Kunai</h3>
<p>Rank C
Atk: +1.000
Ag: 200
(É uma espécie de Adaga negra com o objetivo de pressionar e esfaquear, pode também causar danos ao ser lançada, apesar de não ser esse o seu objetivo.)(Não pode ser upada, ao ser arremessada é velocidade 1, se arremessada, deve ser equipada outra caso queira continuar usando)</p>
</div>

<div class="card-original">
<h3>Shurikens</h3>
<p>Rank C
Atk: 2.000x2
Ag: 200
(Essas estrelas metálicas afiadas possuem quatro pontas e são utilizadas tanto em combates à distância.)(Pode atacar como alvo único multiplicando o dano por dois ou dividir em dois alvos o dano. Velocidade 1)</p>

<div class="ps">
<strong>PS:</strong> O ATK da Shuriken pode ser usado de duas formas: contra um único alvo, o dano é multiplicado por dois (2.000 x 2 = 4.000); ou dividido entre dois alvos (2.000 de dano em cada alvo).
</div>
</div>

</div>
</section>

<section id="uso">
<div class="panel">

<h2>Como utilizar os cards</h2>

<h3>O Passo</h3>

<p>O Passo é atualizado no card do personagem. Nele você registra os gastos de Chakra e Agilidade, o que restou e quais cards continuam ativos ou equipados.</p>

<pre>Passo:
Ck: ???
Ag: ???

Restante:
Ck: ???
Ag: ???

Ativos/ equipados:
- ???
- ???

&gt; Ação (Apenas depois)</pre>

<h3>Ativação e equipamento</h3>

<ul>
<li>Na preparação, envie o card para ativar ou equipar. A ação da Kunai é apenas para empunhar/ativar; o ataque é declarado no card do personagem.</li>

<li>A Kunai permanece equipada até ser arremessada. Depois de arremessá-la, equipe outra se quiser continuar usando.</li>

<li>O Bunshin permanece até o inimigo atacar e tirá-lo de cena.</li>

<li>Cards que ficam ativos/equipados são enviados apenas uma vez. Depois, informe-os no Passo.</li>

<li>O card do personagem é enviado sempre, pois é nele que você atualiza o Passo e declara suas ações.</li>

<li>A Shuriken não fica ativa: envie o card novamente sempre que for realizar um ataque com ela.</li>
</ul>

<h3>Declarando ataque e defesa</h3>

<p><strong>Legenda de ATK:</strong></p>

<pre>&gt; Atk: xxxx / meu atk passa sua Def, Hp 00</pre>

<p><strong>Legenda de DEF:</strong></p>

<pre>&gt; Escapo do seu atk, Hp intacto</pre>

<h3>Rivalização</h3>

<p>Quando os ataques são do mesmo tipo e têm o mesmo valor, eles podem se rivalizar e se anular.</p>

<p>Quando são do mesmo tipo e o seu ataque tem valor maior, ele anula o ataque inimigo, sobrepõe e acerta o adversário.</p>

<pre>&gt; Atk: xxxx // rivalizo contra seu atk // meu atk passa sua Def, Hp 00</pre>

<p>Exemplos de mesma propriedade/tipo: Shuriken contra Shuriken ou soco contra soco. Se uma Shuriken de 4.000 rivaliza com uma de 2.000, a maior sobrepõe a menor e atinge com seu próprio valor.</p>

</div>
</section>

<section id="quiz">
<div class="panel">

<h2>Questionário de admissão</h2>

<p class="muted">Responda às 12 questões para conferir se entendeu o básico do combate.</p>

<form id="quiz-form">
<div id="questions"></div>

<button class="primary" type="submit">Corrigir respostas</button>

<div id="quiz-result" aria-live="polite"></div>
</form>

</div>
</section>

<div class="actions">
<button id="prev" type="button" disabled>Voltar</button>
<button id="next" type="button">Avançar</button>
</div>

<footer>Academia de Sunagakure · Shino Sensei</footer>
</main>
<script>
const pages = [...document.querySelectorAll('main > section')];
const navButtons = [...document.querySelectorAll('nav button')];

let current = 0;

function showPage(index) {
current = Math.max(0, Math.min(index, pages.length - 1));

pages.forEach((page,i) => {
page.classList.toggle('active',i === current);
});

navButtons.forEach((button,i) => {
if (i === current) {
button.setAttribute('aria-current','page');
} else {
button.removeAttribute('aria-current');
}
});

document.getElementById('prev').disabled = current === 0;
document.getElementById('next').disabled = current === pages.length - 1;

window.scrollTo({top:0,behavior:'smooth'});
}

navButtons.forEach((button,i) => {
button.addEventListener('click',() => showPage(i));
});

document.getElementById('prev').addEventListener('click',() => {
showPage(current - 1);
});

document.getElementById('next').addEventListener('click',() => {
showPage(current + 1);
});

const quiz = [

["Na apresentação, o que tu manda?",
["Teu card e o valor do atk do card do personagem","Um atk inventado na hora","A shuriken primeiro"],0],

["Na preparação, o que o iniciante ativa?",
["Shuriken e kawarimi","Kunai e bunshin","Nada, já ataca"],1],

["Pra que serve a ação do card da kunai?",
["Pra atacar pelo card da kunai","Apenas pra empunhar (ativar), o atk é feito no card do personagem","Pra lançar ela fora"],1],

["Qual card tu manda sempre?",
["O da kunai","O do bunshin","O do personagem, pois precisa do Passo"],2],

["Coisa que fica ativa, onde vai depois?",
["No Passo, nos Ativos/equipados","Manda o card de novo toda vez","Não precisa declarar"],0],

["Por que a shuriken é diferente?",
["Porque ela fica ativa","Porque ela não é pra ficar ativa, tem que lançar sempre que for fazer o atk dela","Porque ela não tem atk"],1],

["Com a shuriken, o que tu pode fazer?",
["Atacar um alvo só multiplicando por 2, ou usar em dois alvos","Equipar e ficar com ela ativa","Usar como desvio"],0],

["Qual é a legenda de atk?",
["Escapo do seu atk, Hp intacto","meu atk passa sua Def, Hp 00","Rivalizo contra seu atk"],1],

["Se tu não declarar o que tá ativo/equipado, o juiz considera o quê?",
["Que tu tá com tudo equipado","Que tu tá lutando sem nada","Que tu ganhou"],1],

["Dois com a mesma Agilidade, quem age antes?",
["O Boss","Quem apresentou o card primeiro","Quem tem mais Hp"],1],

["Rivalizando com atk do mesmo tipo e maior que o do inimigo, o que acontece?",
["Tu escapa do atk","Anula o atk inimigo e sobrepõe ele, o acertando","Os dois atks somam"],1],

["Quando a luta finaliza?",
["Quando alguém apresenta o card","Quando o Hp zera ou acaba o recurso pra continuar","Quando ativa a kunai"],1]

];

const questions = document.getElementById('questions');

quiz.forEach((q,i) => {

const wrap = document.createElement('div');
wrap.className = 'question';

const title = document.createElement('strong');
title.textContent = (i+1) + '. ' + q[0];

wrap.appendChild(title);

q[1].forEach((answer,j) => {

const label = document.createElement('label');
const input = document.createElement('input');

input.type = 'radio';
input.name = 'q' + i;
input.value = j;

label.append(
input,
document.createTextNode(
' ' + String.fromCharCode(65+j) + ') ' + answer
)
);

wrap.appendChild(label);

});

questions.appendChild(wrap);

});

document.getElementById('quiz-form').addEventListener('submit',event => {

event.preventDefault();

let score = 0;
let answered = 0;

quiz.forEach((q,i) => {

const selected = document.querySelector(
'input[name="q' + i + '"]:checked'
);

if (selected) {
answered++;

if (Number(selected.value) === q[2]) {
score++;
}
}

});

const result = document.getElementById('quiz-result');

if (answered < quiz.length) {
result.textContent =
'Você respondeu ' + answered + ' de ' + quiz.length +
' questões. Complete todas para corrigir.';
return;
}

result.textContent =
'Resultado: ' + score + ' de ' + quiz.length + ' acertos.';

});

</script>
</body>
</html>
