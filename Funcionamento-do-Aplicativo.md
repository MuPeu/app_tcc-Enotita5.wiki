<p>O aplicativo funciona de forma simples e intuitiva: o usuário inicia na tela Home e escolhe uma das quatro fases disponíveis.</p>

<h2>🏠 Tela Home</h2>
<p>A Home apresenta um cabeçalho e quatro cards, cada um representando uma fase.  
Ao tocar em um card, o usuário é levado para a tela correspondente.</p>

<h2>🎮 Fases (1 a 4)</h2>
<p>
Cada fase exibe:
</p>
<ul>
  <li>Um título</li>
  <li>Um texto explicativo</li>
  <li>Imagens do Jogo</li>
  <li>Guia da Fase</li>
  <li>Inspiração</li>
  <li>Botão (BACK)</li>
</ul>

<p>O design de cada fase mantém consistência visual seguindo o tema definido.</p>

<h2>🧭 Navegação</h2>
<p>
A navegação é feita através do <strong>Navigator.push</strong>, o mecanismo padrão do Flutter para troca de telas.  
A Home importa todas as fases e direciona o usuário de acordo com o card selecionado.
</p>

<h2>📱 Responsividade</h2>
<p>
O arquivo <strong>responsive_wrapper.dart</strong> ajusta tamanhos e espaçamentos de acordo com a tela do dispositivo, garantindo boa visualização em celulares e telas maiores.
</p>