<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>NovaTech</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

  <style>

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:Arial, Helvetica, sans-serif;
    }

    body{
      background:#050816;
      color:white;
      overflow-x:hidden;
    }

    /* FUNDO */
    body::before{
      content:"";
      position:fixed;
      width:100%;
      height:100%;
      background:
      radial-gradient(circle at top left,#00f7ff33,transparent 30%),
      radial-gradient(circle at bottom right,#7b00ff33,transparent 30%);
      z-index:-1;
    }

    /* HEADER */

    header{
      width:100%;
      padding:25px 10%;
      display:flex;
      justify-content:space-between;
      align-items:center;
      position:fixed;
      top:0;
      left:0;
      backdrop-filter:blur(10px);
      background:rgba(0,0,0,0.2);
      border-bottom:1px solid rgba(255,255,255,0.1);
      z-index:1000;
    }

    .logo{
      font-size:28px;
      font-weight:bold;
      color:#00f7ff;
      letter-spacing:2px;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin-left:30px;
      transition:0.3s;
      font-size:15px;
    }

    nav a:hover{
      color:#00f7ff;
    }

    /* HERO */

    .hero{
      min-height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      text-align:center;
      padding:120px 10%;
    }

    .hero-content{
      max-width:900px;
    }

    .hero h1{
      font-size:75px;
      line-height:1.1;
      margin-bottom:25px;
      background:linear-gradient(90deg,#00f7ff,#7b00ff);
      -webkit-background-clip:text;
      -webkit-text-fill-color:transparent;
    }

    .hero p{
      font-size:22px;
      color:#bdbdbd;
      line-height:1.7;
      margin-bottom:40px;
    }

    .buttons{
      display:flex;
      justify-content:center;
      gap:20px;
      flex-wrap:wrap;
    }

    .btn{
      padding:16px 35px;
      border-radius:50px;
      text-decoration:none;
      font-weight:bold;
      transition:0.3s;
    }

    .btn-primary{
      background:linear-gradient(90deg,#00f7ff,#7b00ff);
      color:white;
      box-shadow:0 0 25px #00f7ff55;
    }

    .btn-primary:hover{
      transform:translateY(-5px);
      box-shadow:0 0 35px #00f7ff99;
    }

    .btn-secondary{
      border:1px solid #00f7ff;
      color:#00f7ff;
    }

    .btn-secondary:hover{
      background:#00f7ff;
      color:#000;
    }

    /* CARDS */

    .features{
      padding:100px 10%;
    }

    .section-title{
      text-align:center;
      font-size:45px;
      margin-bottom:70px;
      color:white;
    }

    .cards{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
      gap:30px;
    }

    .card{
      background:rgba(255,255,255,0.05);
      border:1px solid rgba(255,255,255,0.1);
      backdrop-filter:blur(10px);
      padding:40px;
      border-radius:25px;
      transition:0.4s;
    }

    .card:hover{
      transform:translateY(-10px);
      border-color:#00f7ff;
      box-shadow:0 0 30px #00f7ff22;
    }

    .card h3{
      font-size:24px;
      margin-bottom:20px;
      color:#00f7ff;
    }

    .card p{
      color:#cfcfcf;
      line-height:1.7;
    }

    /* SOBRE */

    .about{
      padding:100px 10%;
      display:flex;
      gap:60px;
      align-items:center;
      flex-wrap:wrap;
    }

    .about-text{
      flex:1;
    }

    .about-text h2{
      font-size:50px;
      margin-bottom:25px;
    }

    .about-text p{
      color:#cfcfcf;
      line-height:1.8;
      font-size:18px;
    }

    .about-image{
      flex:1;
      display:flex;
      justify-content:center;
    }

    .circle{
      width:350px;
      height:350px;
      border-radius:50%;
      background:linear-gradient(135deg,#00f7ff,#7b00ff);
      filter:blur(0px);
      box-shadow:0 0 60px #00f7ff66;
    }

    /* FOOTER */

    footer{
      padding:40px;
      text-align:center;
      border-top:1px solid rgba(255,255,255,0.1);
      color:#999;
    }

    /* RESPONSIVO */

    @media(max-width:768px){

      header{
        padding:20px;
      }

      nav{
        display:none;
      }

      .hero h1{
        font-size:48px;
      }

      .hero p{
        font-size:18px;
      }

      .section-title{
        font-size:35px;
      }

      .about-text h2{
        font-size:38px;
      }

      .circle{
        width:250px;
        height:250px;
      }

    }

  </style>
</head>

<body>

  <header>
    <div class="logo">NOVATECH</div>

    <nav>
      <a href="#">Início</a>
      <a href="#">Tecnologia</a>
      <a href="#">Soluções</a>
      <a href="#">Startup</a>
      <a href="#">Contato</a>
    </nav>
  </header>

  <!-- HERO -->

  <section class="hero">

    <div class="hero-content">

      <h1>
        O Futuro da Tecnologia Começa Agora
      </h1>

      <p>
        Criamos soluções digitais inteligentes para startups,
        empresas inovadoras e negócios do futuro.
      </p>

      <div class="buttons">
        <a href="#" class="btn btn-primary">Começar Agora</a>

        <a href="#" class="btn btn-secondary">Ver Projetos</a>
      </div>

    </div>

  </section>

  <!-- FEATURES -->

  <section class="features">

    <h2 class="section-title">
      Soluções Tecnológicas
    </h2>

    <div class="cards">

      <div class="card">
        <h3>Inteligência Artificial</h3>

        <p>
          Sistemas inteligentes para automação,
          análise de dados e crescimento exponencial.
        </p>
      </div>

      <div class="card">
        <h3>Cloud Computing</h3>

        <p>
          Infraestrutura moderna em nuvem
          com segurança e escalabilidade.
        </p>
      </div>

      <div class="card">
        <h3>Cyber Security</h3>

        <p>
          Proteção avançada para empresas digitais
          e aplicações modernas.
        </p>
      </div>

    </div>

  </section>

  <!-- ABOUT -->

  <section class="about">

    <div class="about-text">

      <h2>
        Startup Moderna Para o Mundo Digital
      </h2>

      <p>
        Desenvolvemos plataformas futuristas com foco em inovação,
        design moderno e tecnologia de ponta para empresas
        que desejam crescer no mercado digital.
      </p>

    </div>

    <div class="about-image">
      <div class="circle"></div>
    </div>

  </section>

  <!-- FOOTER -->

  <footer>
    © 2026 NovaTech — Tecnologia • Inovação • Futuro
  </footer>

</body>
</html>
