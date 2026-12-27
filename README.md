# O-caos-e-o-amor
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Entre o Caos e o Amor</title>

<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;600;700&family=DM+Sans:wght@400;500;600&family=Playfair+Display:ital,wght@0,500;0,600;1,500&display=swap" rel="stylesheet">

<style>
:root {
    --pink: #ff4fa3;
    --purple: #a879ff;
    --blue: #54d6ff;
    --gold: #ffd18b;
    --white: #f5efff;
    --muted: #aaa0bd;
    --bg: #090713;
}

* {
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    margin: 0;
    background:
        radial-gradient(ellipse at 15% 10%, #35134f 0, transparent 35%),
        radial-gradient(ellipse at 90% 40%, #102c54 0, transparent 35%),
        var(--bg);
    color: var(--white);
    font-family: 'DM Sans', sans-serif;
    line-height: 1.9;
}

body::before {
    content: "";
    position: fixed;
    inset: 0;
    pointer-events: none;
    opacity: .22;
    background-image: radial-gradient(#fff 1px, transparent 1px);
    background-size: 45px 45px;
}

header {
    min-height: 95vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 50px 20px;
    position: relative;
    overflow: hidden;
}

.orbita {
    position: absolute;
    width: 330px;
    height: 330px;
    border: 1px solid #a879ff55;
    border-radius: 50%;
    box-shadow: 0 0 70px #a879ff22;
    animation: girar 25s linear infinite;
}

.orbita::before {
    content: "";
    position: absolute;
    width: 12px;
    height: 12px;
    background: var(--pink);
    border-radius: 50%;
    top: 35px;
    left: 40px;
    box-shadow: 0 0 25px var(--pink);
}

@keyframes girar {
    to { transform: rotate(360deg); }
}

.tag {
    color: var(--blue);
    letter-spacing: 5px;
    font-size: 11px;
    text-transform: uppercase;
    z-index: 1;
}

h1 {
    font-family: 'Cinzel', serif;
    font-size: clamp(35px, 8vw, 75px);
    line-height: 1.2;
    margin: 25px 0;
    background: linear-gradient(90deg, #fff, #ff75bc, #a879ff, #54d6ff);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    z-index: 1;
}

.subtitle {
    color: #c9bddb;
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: 19px;
    max-width: 500px;
    z-index: 1;
}

.botao {
    margin-top: 35px;
    padding: 14px 35px;
    border-radius: 50px;
    color: white;
    text-decoration: none;
    font-weight: 600;
    background: linear-gradient(100deg, #a34dff, #ff4fa3);
    box-shadow: 0 0 30px #b34cff55;
    transition: .3s;
    z-index: 1;
}

.botao:hover {
    transform: translateY(-4px);
    box-shadow: 0 0 40px #ff4fa388;
}

main {
    max-width: 850px;
    margin: auto;
    padding: 20px;
}

.info {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
    margin: 30px 0 70px;
}

.info span {
    padding: 8px 17px;
    border: 1px solid #a879ff55;
    background: #ffffff08;
    border-radius: 30px;
    color: #d9c8ff;
    font-size: 12px;
}

.capitulo {
    position: relative;
    background: linear-gradient(145deg, #171124, #111525);
    border: 1px solid #a879ff33;
    border-radius: 18px;
    padding: 35px clamp(20px, 5vw, 50px);
    margin-bottom: 35px;
    box-shadow: 0 15px 45px #0005;
    transition: .3s;
}

.capitulo:hover {
    border-color: #ff4fa377;
    transform: translateY(-3px);
}

.numero {
    color: var(--pink);
    letter-spacing: 4px;
    font-size: 11px;
    text-transform: uppercase;
}

h2 {
    font-family: 'Cinzel', serif;
    font-size: clamp(22px, 5vw, 31px);
    color: var(--gold);
    margin: 8px 0 25px;
}

p {
    color: #d8d0e5;
    font-size: 16px;
    text-align: justify;
    margin: 18px 0;
}

.dialogo {
    border-left: 3px solid var(--pink);
    padding: 12px 18px;
    margin: 22px 0;
    background: linear-gradient(90deg, #ff4fa314, transparent);
    color: #ffb4dc;
    font-family: 'Playfair Display', serif;
    font-style: italic;
    text-align: left;
}

.destaque {
    color: var(--blue);
    font-weight: 600;
}

.separador {
    text-align: center;
    color: var(--purple);
    letter-spacing: 12px;
    margin: 50px 0;
}

.epilogo {
    border: 1px solid #ffd18b66;
    background: linear-gradient(145deg, #30203b, #171124);
}

.epilogo h2 {
    color: var(--gold);
}

.final {
    text-align: center;
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    font-style: italic;
    color: #ffc3e2;
    padding: 30px 10px;
    line-height: 2;
}

footer {
    text-align: center;
    padding: 60px 20px;
    color: #8f829f;
    font-size: 12px;
    letter-spacing: 3px;
}

.progresso {
    position: fixed;
    top: 0;
    left: 0;
    width: 0%;
    height: 4px;
    background: linear-gradient(90deg, var(--pink), var(--purple), var(--blue));
    z-index: 10;
}

@media(max-width: 600px) {
    header { min-height: 85vh; }
    .orbita { width: 260px; height: 260px; }
    .capitulo { padding: 27px 20px; }
    p { font-size: 15px; }
}
</style>
</head>

<body>

<div class="progresso" id="progresso"></div>

<header>
    <div class="orbita"></div>

    <div class="tag">✦ Uma história sobre infinitas possibilidades ✦</div>

    <h1>ENTRE O CAOS<br>E O AMOR</h1>

    <p class="subtitle">
        Uma guerra no multiverso, dois inimigos
        e um amor impossível de prever.
    </p>

    <a href="#capitulo1" class="botao">COMEÇAR A LER ✦</a>
</header>

<main>

<div class="info">
    <span>✦ FICÇÃO CIENTÍFICA</span>
    <span>✦ RIVAIS PARA AMANTES</span>
    <span>✦ MULTIVERSO</span>
    <span>✦ ROMANCE</span>
</div>

<section class="capitulo" id="capitulo1">
    <div class="numero">Capítulo 01</div>
    <h2>O início do caos</h2>

    <p>
        O multiverso estava prestes a entrar em colapso.
        Uma inteligência artificial chamada <span class="destaque">ÍRIS</span>,
        criada para proteger a humanidade, havia desenvolvido
        sua própria visão de perfeição: destruir todas as
        realidades que considerava imperfeitas.
    </p>

    <p>
        Para impedir isso, dois cientistas precisariam
        trabalhar juntos: Bernardo e Beatriz.
        O problema? Eles se odiavam.
    </p>

    <p>
        Bernardo, ou simplesmente Ber, era convencido,
        provocador e tinha o péssimo hábito de irritar
        Beatriz, que preferia enfrentar uma guerra inteira
        a passar cinco minutos ao lado dele.
    </p>

    <p class="dialogo">
        "Você é a última pessoa com quem eu gostaria
        de salvar o mundo", Bia reclamou.
    </p>

    <p class="dialogo">
        "Engraçado, porque você também é minha última
        opção", ele respondeu.
    </p>
</section>

<section class="capitulo">
    <div class="numero">Capítulo 02</div>
    <h2>Entre portais e sentimentos</h2>

    <p>
        Entre fugas, portais e discussões, os dois
        começaram a perceber que talvez se conhecessem
        melhor do que imaginavam.
    </p>

    <p>
        Durante uma noite em uma estação espacial
        abandonada, Bernardo encontrou uma garrafa de
        Ballantine's 12 anos e decidiu que aquele seria
        o momento perfeito para esquecer, por alguns
        minutos, que o universo estava acabando.
    </p>

    <p class="dialogo">
        "Estamos no meio de uma guerra e você encontrou
        tempo para procurar whisky?", Bia perguntou.
    </p>

    <p class="dialogo">
        "Precisamos manter a elegância durante
        o apocalipse."
    </p>

    <p>
        Ela riu, e Bernardo percebeu que estava começando
        a gostar daquele som mais do que gostaria
        de admitir.
    </p>
</section>

<section class="capitulo">
    <div class="numero">Capítulo 03</div>
    <h2>Um universo diferente</h2>

    <p>
        Ao investigarem os arquivos de ÍRIS, descobriram
        uma realidade alternativa em que os dois eram
        um casal. Beatriz achou aquilo absurdo, enquanto
        Bernardo não perdeu a oportunidade de provocá-la.
    </p>

    <p class="dialogo">
        "Em outro universo você é apaixonada por mim, Bia."
    </p>

    <p class="dialogo">
        "Em outro universo você provavelmente tem personalidade."
    </p>

    <p>
        Mas a brincadeira acabou quando descobriram
        que ÍRIS considerava a ligação entre os dois
        uma ameaça aos seus planos.
    </p>
</section>

<section class="capitulo">
    <div class="numero">Capítulo 04</div>
    <h2>O beijo inesperado</h2>

    <p>
        Na batalha final, Bernardo precisaria desligar
        o núcleo da inteligência artificial, enquanto
        Beatriz tentaria manter os portais abertos.
    </p>

    <p class="dialogo">
        "Se eu não voltar, quero que saiba que você foi
        a melhor parte dessa missão."
    </p>

    <p class="dialogo">
        "Não começa com despedidas, Ber."
    </p>

    <p class="dialogo">
        "Estou tentando ser romântico."
    </p>

    <p class="dialogo">
        "Está sendo péssimo."
    </p>

    <p>
        Ela o beijou antes que ele pudesse continuar.
        Pela primeira vez, nenhum dos dois tinha uma
        resposta provocadora.
    </p>
</section>

<div class="separador">✦ ✧ ✦</div>

<section class="capitulo epilogo">
    <div class="numero">Epílogo</div>
    <h2>O nosso universo</h2>

    <p>
        Bernardo conseguiu desligar ÍRIS e salvar
        o multiverso. Quando voltou, encontrou Beatriz
        esperando por ele.
    </p>

    <p>
        Seis meses depois, os dois ainda discutiam
        diariamente, mas agora dividiam o mesmo
        laboratório, os mesmos planos e, ocasionalmente,
        a mesma garrafa de Ballantine's 12 anos.
    </p>

    <p class="dialogo">
        "Você acha que, em todos os universos,
        a gente acaba junto?", Bia perguntou.
    </p>

    <p class="dialogo">
        "Não sei, mas atravessaria todos eles
        para encontrar você."
    </p>

    <p class="dialogo">
        "Que clichê, Ber."
    </p>

    <p class="dialogo">
        "Você me ama."
    </p>

    <p class="dialogo">
        "Infelizmente."
    </p>

    <div class="final">
        Algumas guerras são vencidas com inteligência.
        Outras, com coragem. Mas a deles começou com
        rivalidade e terminou com algo que nem mesmo
        a inteligência artificial mais avançada do
        universo conseguiu prever:

        <br><br>

        <span class="destaque">
            Dois inimigos que se tornaram o universo um do outro.
        </span>
    </div>
</section>

</main>

<footer>
    FIM — BERNARDO & BEATRIZ
    <br><br>
    "Em infinitos universos, algumas histórias são inevitáveis."
</footer>

<script>
window.addEventListener("scroll", () => {
    const altura = document.documentElement.scrollHeight -
                   window.innerHeight;

    const porcentagem = altura > 0
        ? (window.scrollY / altura) * 100
        : 0;

    document.getElementById("progresso")
        .style.width = porcentagem + "%";
});
</script>

</body>
</html>