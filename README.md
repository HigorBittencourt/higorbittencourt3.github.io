<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Currículo – Higor Emanuel Krause Bittencourt</title>
<style>
  :root {
    --ink: #1c2530;
    --muted: #55606c;
    --paper: #ffffff;
    --bg: #e9ecef;
    --accent: #0f5c5c;
    --amber: #f2a900;
    --line: #d3d9df;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0; padding: 32px 16px;
    background: var(--bg); color: var(--ink);
    font-family: "Segoe UI", Calibri, Arial, sans-serif;
    font-size: 15px; line-height: 1.55;
  }
  .page {
    max-width: 820px; margin: 0 auto; background: var(--paper);
    box-shadow: 0 2px 14px rgba(0,0,0,.12);
  }
  header {
    background: var(--accent); color: #fff;
    padding: 34px 44px 26px; border-bottom: 6px solid var(--amber);
  }
  h1 { margin: 0 0 6px; font-size: 27px; line-height: 1.2; letter-spacing: .3px; }
  .contact { margin: 0; font-size: 14px; }
  .contact span { display: block; }
  main { padding: 10px 44px 36px; }
  section { margin-top: 24px; }
  h2 {
    margin: 0 0 10px; padding-bottom: 5px; font-size: 16px;
    color: var(--accent); border-bottom: 2px solid var(--line);
  }
  p { margin: 0 0 8px; }
  ul { margin: 0; padding-left: 20px; }
  li { margin-bottom: 5px; }
  .job { margin-bottom: 16px; }
  .job-title { font-weight: 700; }
  .job-date { color: var(--muted); font-size: 14px; }
  h3 { margin: 14px 0 6px; font-size: 14.5px; }
  .hours { color: var(--muted); }
  @media (max-width: 600px) {
    header, main { padding-left: 22px; padding-right: 22px; }
    h1 { font-size: 22px; }
  }
  @media print {
    body { background: #fff; padding: 0; }
    .page { box-shadow: none; max-width: none; }
    header { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
    section, .job { break-inside: avoid; }
  }
</style>
</head>
<body>
<div class="page">
  <header>
    <h1>Higor Emanuel Krause Bittencourt</h1>
    <p class="contact">
      <span>15 anos – Bairro Estados, Timbó/SC</span>
      <span>higorebittencourt@gmail.com</span>
      <span>(47) 9 9125-6657</span>
    </p>
  </header>

  <main>
    <section>
      <h2>Objetivo</h2>
      <p>Busco oportunidade profissional na área de Automação, onde possa desenvolver minhas habilidades técnicas, trabalhar em equipe e contribuir para os resultados da empresa.</p>
    </section>

    <section>
      <h2>Competências</h2>
      <ul>
        <li>Instalações elétricas e processos industriais</li>
        <li>Aplicação de normas de segurança do trabalho</li>
        <li>Suporte técnico em TI (hardware e software)</li>
        <li>Trabalho em equipe, comunicação e organização</li>
      </ul>
    </section>

    <section>
      <h2>Formação técnica e cursos de automação</h2>
      <ul>
        <li>Cursando Aprendizagem Industrial de Auxiliar em Instalações Elétricas, Automação e Processos de Apoio Industrial – SENAI <span class="hours">(800 horas)</span></li>
        <li>Tecnologias da Indústria 4.0 na Automação Industrial – SENAI <span class="hours">(4 horas)</span></li>
        <li>Trilha IA na prática – SENAI/SC <span class="hours">(46 horas)</span></li>
        <li>Introdução ao Data Science – SENAI/SC <span class="hours">(20 horas)</span></li>
      </ul>
    </section>

    <section>
      <h2>Experiências profissionais</h2>
      <div class="job">
        <div class="job-title">Auxiliar de Instalação Elétrica – Aprendizagem Industrial</div>
        <div>Metisa Metalúrgica Timboense S/A</div>
        <div class="job-date">22/01/2026 – Atual</div>
        <ul>
          <li>Atuação em atividades práticas na área de instalações elétricas.</li>
          <li>Aplicação de conhecimentos técnicos, normas de segurança do trabalho e atuação em equipe.</li>
        </ul>
      </div>
      <div class="job">
        <div class="job-title">Jovem Aprendiz</div>
        <div>Supermercados Schutze LTDA</div>
        <div class="job-date">09/06/2025 – 19/12/2025</div>
        <ul>
          <li>Reposição, organização de produtos e suporte direto no atendimento aos clientes.</li>
          <li>Desenvolvimento de comunicação, responsabilidade e trabalho em equipe.</li>
        </ul>
      </div>
    </section>

    <section>
      <h2>Escolaridade</h2>
      <p>1ª série do Ensino Médio – EEB Prof. Júlio Scheidemantel<br>
      <span class="hours">Início em 2026 / Previsão de término: 2028</span></p>
    </section>

    <section>
      <h2>Outros cursos</h2>

      <h3>Tecnologia e TI</h3>
      <ul>
        <li>Segurança em tecnologia da informação – Fundação Bradesco <span class="hours">(12 horas)</span></li>
        <li>Fundamentos de TI: Hardware e Software – Fundação Bradesco <span class="hours">(7 horas)</span></li>
      </ul>

      <h3>Idiomas e outros</h3>
      <ul>
        <li>Cursando Inglês SPEED – FISK</li>
        <li>Formação do preço de venda – SEBRAE <span class="hours">(8 horas)</span></li>
        <li>Exponencial: O Desafio da Produtividade – SENAI <span class="hours">(4 horas)</span></li>
      </ul>
    </section>
  </main>
</div>
</body>
</html>
