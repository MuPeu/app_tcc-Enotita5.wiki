<header>
  <nav>
    <ul>
      <li><a href="Home.html">Home</a></li>
      <li><a href="Códigos.html">Códigos</a></li>
      <li><a href="Imagens.html">Imagens</a></li>
      <li><a href="Vídeo.html">Vídeo</a></li>
    </ul>
  </nav>
</header>

<main>
  <section>
    <h2>Estrutura do Projeto</h2>
    <pre>
lib/
│── main.dart
│
│── screens/
│     ├── home.dart
│     ├── fase1.dart
│     ├── fase2.dart
│     ├── fase3.dart
│     └── fase4.dart
│
│── theme/
│     └── app_theme.dart
│
│── utils/
│     └── responsive_wrapper.dart
│
│── widgets/
      ├── fase_card.dart
      ├── hamburguer.dart
      ├── header.dart
      └── section_title.dart
    </pre>
  </section>

  <section>
    <h2>main.dart (ponto de entrada)</h2>
    <pre>
import 'package:flutter/material.dart';
import 'theme/app_theme.dart';
import 'screens/home.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: AppTheme.theme,
      home: const Home(),
    );
  }
}
    </pre>
  </section>

  <section>
    <h2>Exemplo de uso de Widget — fase_card.dart</h2>
    <pre>
class FaseCard extends StatelessWidget {
  final String titulo;
  final String descricao;
  final String imagemUrl;
  final VoidCallback? onTap;

  const FaseCard({
    super.key,
    required this.titulo,
    required this.descricao,
    required this.imagemUrl,
    this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: SizedBox(
        width: 372,
        height: 100,
        child: Stack(
          children: [
            // Fundo do card
            Positioned.fill(
              child: Container(
                decoration: const BoxDecoration(
                  color: AppTheme.cardColor,
                ),
              ),
            ),

            // Imagem lateral
            Positioned(
              left: 10,
              top: 20,
              child: SizedBox(
                width: 60,
                height: 60,
                child: DecoratedBox(
                  decoration: BoxDecoration(
                    image: DecorationImage(
                      image: AssetImage(imagemUrl),
                      fit: BoxFit.fill,
                    ),
                  ),
                ),
              ),
            ),

            // Título da fase
            Positioned(
              left: 85,
              top: 3,
              child: Text(
                titulo,
                style: const TextStyle(
                  color: AppTheme.accentColor,
                  fontSize: 40,
                  fontFamily: 'Lavishly Yours',
                  fontWeight: FontWeight.w400,
                ),
              ),
            ),

            // Descrição
            Positioned(
              left: 85,
              top: 45,
              child: SizedBox(
                width: 270,
                child: Text(
                  descricao,
                  style: const TextStyle(
                    color: Colors.white,
                    fontSize: 10,
                    fontFamily: 'Arial',
                  ),
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
    </pre>
  </section>
</main>