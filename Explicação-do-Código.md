<h2>📄 home.dart</h2>
<p>
A Home monta a estrutura inicial do aplicativo:
</p>
<ul>
  <li>Chama o <strong>Header</strong></li>
  <li>Exibe quatro <strong>FaseCard</strong></li>
  <li>Cada card chama uma tela diferente com Navigator.push</li>
</ul>

<h2>📄 fase_card.dart</h2>
<p>Widget personalizado que monta um card com título e ação.  
Ele evita repetição na Home e dá consistência visual.</p>

<h2>📄 header.dart</h2>
<p>Responsável pelo topo da aplicação, incluindo o título e o menu hamburguer.</p>

<h2>📄 app_theme.dart</h2>
<p>Define as cores e o estilo de texto usados em todo o app.  
Isso centraliza o estilo e facilita alterações visuais.</p>

<h2>📄 responsive_wrapper.dart</h2>
<p>
Fornece funções para adaptar tamanhos, garantindo que o layout funcione em vários tamanhos de tela.
</p>

<h2>📄 fases (1 a 4)</h2>
<p>Cada fase reutiliza:
</p>
<ul>
  <li>Header</li>
  <li>SectionTitle</li>
  <li>Textos organizados</li>
</ul>

<p>O padrão repetido facilita a leitura e mantém a identidade visual.</p>