Projeto Integrador IFA 2º Trimestre
LEONARDO DA VINCI
MONA LISA

A Mona Lisa é a pintura mais famosa de Leonardo da Vinci.

• Produzida entre 1503 e 1519.
• Está exposta no Museu do Louvre, na França.
• Conhecida pelo sorriso misterioso.
• Considerada uma das obras mais importantes da História da Arte.
Descrição:
Mulher sentada com cabelos escuros e expressão serena. Ao fundo há uma paisagem com montanhas e rios.

<h1>Leonardo da Vinci e suas Principais Obras</h1>

<div class="container">

    <!-- Card 1 -->
    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/e/ec/Mona_Lisa.jpg" alt="Mona Lisa">
        <div class="card-content">
            <h2>Mona Lisa</h2>
            <p>A pintura mais famosa do mundo.</p>
            <button onclick="mostrar(1)">Saiba mais</button>
            <div class="detalhes" id="detalhe1">
                Pintada entre 1503 e 1519, é conhecida pelo sorriso enigmático da personagem.
            </div>
        </div>
    </div>

    <!-- Card 2 -->
    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/4/4b/Leonardo_da_Vinci_-_The_Last_Supper_high_res.jpg" alt="Última Ceia">
        <div class="card-content">
            <h2>A Última Ceia</h2>
            <p>Uma das maiores obras religiosas.</p>
            <button onclick="mostrar(2)">Saiba mais</button>
            <div class="detalhes" id="detalhe2">
                Representa o momento em que Jesus anuncia que será traído por um dos apóstolos.
            </div>
        </div>
    </div>

    <!-- Card 3 -->
    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/6/6f/Da_Vinci_Vitruve_Luc_Viatour.jpg" alt="Homem Vitruviano">
        <div class="card-content">
            <h2>Homem Vitruviano</h2>
            <p>Desenho que une arte e ciência.</p>
            <button onclick="mostrar(3)">Saiba mais</button>
            <div class="detalhes" id="detalhe3">
                Estudo das proporções ideais do corpo humano baseado nos escritos de Vitrúvio.
            </div>
        </div>
    </div>

    <!-- Card 4 -->
    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/b/b0/Leonardo_da_Vinci_-_Self-Portrait.jpg" alt="Leonardo da Vinci">
        <div class="card-content">
            <h2>História</h2>
            <p>Quem foi Leonardo da Vinci?</p>
            <button onclick="mostrar(4)">Saiba mais</button>
            <div class="detalhes" id="detalhe4">
                Leonardo da Vinci nasceu em 1452 na Itália. Foi pintor, cientista, inventor, engenheiro e anatomista do Renascimento.
            </div>
        </div>
    </div>

    <!-- Card 5 -->
    <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/5/57/Leonardo_da_Vinci_helicopter.jpg" alt="Invenções">
        <div class="card-content">
            <h2>Invenções</h2>
            <p>Projetos à frente de seu tempo.</p>
            <button onclick="mostrar(5)">Saiba mais</button>
            <div class="detalhes" id="detalhe5">
                Leonardo projetou máquinas voadoras, pontes, tanques de guerra e estudos que influenciaram a engenharia moderna.
            </div>
        </div>
    </div>

</div>

<script>
function mostrar(numero){
    let detalhe = document.getElementById("detalhe" + numero);

    if(detalhe.style.display === "block"){
        detalhe.style.display = "none";
    }else{
        detalhe.style.display = "block";
    }
}
</script>

</body>
</html>
