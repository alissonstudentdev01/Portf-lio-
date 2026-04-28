Meu portfólio!
<!DOCTYPE html>
<html lang="pt-BR">

<head>
  <meta charset="UTF-8" />
  <title>Francisco Alisson - Portfólio</title>

  <!-- Aqui eu começo o CSS — é aqui que eu mudei as cores, tamanhos, etc -->
  <style>

    /* Isso aqui afeta o CORPO inteiro da página */
    body {
      background-color: #0f0f0f;   /* cor de fundo escura */
      color: #ffffff;               /* cor do texto: branco */
      font-family: Arial, sans-serif; /* tipo da letra */
      margin: 0;                    /* tira o espaço padrão das bordas */
      padding: 0;
    }

    /* ===== CABEÇALHO (topo da página) ===== */
    header {
      background-color: #1a1a1a;   /* fundo um pouco mais claro que o body */
      text-align: center;           /* centraliza o texto */
      padding: 60px 20px;           /* espaço interno: 60px em cima/baixo, 20px nas laterais */
    }

    header h1 {
      font-size: 42px;              /* tamanho do nome */
      color: #00ff9d;               /* cor verde neon */
      margin-bottom: 10px;          /* espaço abaixo do nome */
    }

    header p {
      font-size: 18px;
      color: #aaaaaa;               /* cinza claro */
    }

    /* ===== SEÇÕES (blocos de conteúdo) ===== */
    section {
      padding: 50px 20px;           /* espaço interno em cada seção */
      max-width: 800px;             /* largura máxima (não estica demais) */
      margin: 0 auto;               /* centraliza a seção na página */
    }

    section h2 {
      font-size: 28px;
      color: #00ff9d;               /* título de cada seção em verde */
      border-bottom: 1px solid #333; /* linha embaixo do título */
      padding-bottom: 10px;
      margin-bottom: 20px;
    }

    section p {
      font-size: 16px;
      color: #cccccc;               /* texto cinza claro */
      line-height: 1.8;             /* espaçamento entre linhas */
    }

    /* ===== LISTA DE SKILLS ===== */
    .skills-lista {
      list-style: none;             /* tira os pontos da lista */
      padding: 0;
      display: flex;                /* coloca os itens um do lado do outro */
      flex-wrap: wrap;              /* quebra linha se não couber */
      gap: 12px;                    /* espaço entre cada item */
    }

    .skills-lista li {
      background-color: #1a1a1a;   /* fundo do item */
      color: #00ff9d;               /* texto verde */
      padding: 10px 20px;           /* espaço interno */
      border: 1px solid #00ff9d;   /* borda verde */
      border-radius: 4px;           /* cantos levemente arredondados */
      font-size: 14px;
    }

    /* ===== CARDS DE PROJETOS ===== */
    .projetos-grid {
      display: flex;                /* coloca os cards lado a lado */
      flex-wrap: wrap;              /* quebra linha se não couber */
      gap: 20px;                    /* espaço entre os cards */
    }

    .card {
      background-color: #1a1a1a;   /* fundo do card */
      border: 1px solid #333;       /* borda discreta */
      border-radius: 6px;           /* cantos arredondados */
      padding: 20px;
      width: 100%;                  /* ocupa a largura disponível */
    }

    .card h3 {
      color: #ffffff;
      margin-bottom: 8px;
      font-size: 18px;
    }

    .card p {
      color: #aaaaaa;
      font-size: 14px;
      line-height: 1.6;
    }

    .card a {
      display: inline-block;        /* faz o link virar um bloco */
      margin-top: 12px;
      color: #00ff9d;
      text-decoration: none;        /* tira o sublinhado */
      font-size: 14px;
      border-bottom: 1px solid #00ff9d; /* sublinhado manual em verde */
    }

    /* ===== SEÇÃO DE CONTATO ===== */
    #contato {
      text-align: center;           /* centraliza tudo */
    }

    #contato a {
      color: #00ff9d;
      font-size: 20px;
      text-decoration: none;
    }

    /* ===== RODAPÉ ===== */
    footer {
      text-align: center;
      padding: 30px;
      color: #555555;               /* cinza escuro */
      font-size: 13px;
      border-top: 1px solid #222;
    }

  </style>
</head>

<body>

  <!-- CABEÇALHO: nome e profissão -->
  <header>
    <h1>Francisco Alisson Vasconcelos</h1>
    <p>Desenvolvedor em formação · Apaixonado por tecnologia</p>
  </header>

  <!-- SEÇÃO: Sobre mim -->
  <section id="sobre">
    <h2>Sobre mim</h2>
    <p>
      Olá! Meu nome é Alisson, estou aprendendo programação e me apaixonei pela área.
      Atualmente estudo HTML, CSS e JavaScript, e estou construindo meus primeiros projetos.
      Adoro resolver problemas e criar coisas novas com código.
    </p>
  </section>

  <!-- SEÇÃO: Skills (habilidades) -->
  <section id="skills">
    <h2>Habilidades</h2>
    <!-- Lista com cada tecnologia que você conhece -->
    <ul class="skills-lista">
      <li>HTML</li>
      <li>CSS (aprendendo)</li>
      <li>JavaScript (aprendendo)</li>
      <li>Git (aprendendo)</li>
    </ul>
  </section>

  <!-- SEÇÃO: Projetos -->
  <section id="projetos">
    <h2>Projetos</h2>
    <div class="projetos-grid">

      <!-- Card de projeto 1 -->
      <div class="card">
        <h3>Meu primeiro site</h3>
        <p>Uma página simples feita com HTML e CSS. Foi o meu primeiro projeto e aprendi muito com ele.</p>
        <a href="#">Ver projeto →</a>
      </div>

      <!-- Card de projeto 2 -->
      <div class="card">
        <h3>Portfólio pessoal</h3>
        <p>Este portfólio que você está vendo agora! Feito com HTML e CSS do zero, com um notbook fraco e um celular simples A70.</p>
        <a href="#">Ver projeto →</a>
      </div>

    </div>
  </section>

  <!-- SEÇÃO: Contato -->
  <section id="contato">
    <h2>Contato</h2>
    <p>Quer trocar uma ideia? Me manda um e-mail:</p>
    <a href="mailto:alisson.nerd.01@gmail.com">alisson.nerd.01@gmail.com</a>
  </section>

  <!-- RODAPÉ -->
  <footer>
    <p>Feito por: Francisco Alisson Vasconcelos · 2026</p>
  </footer>

</body>
</html>
