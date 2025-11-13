<!--
  Landing Page de Bem-Estar (Wellness) - Totalmente Responsiva com HTML e Tailwind CSS.
  Foco em cores suaves e uma estrutura clara para Mente, Corpo e Espírito.
-->
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ações para o Auto Cuidado <br> e Disciplina</title>
    <!-- Carregamento do Tailwind CSS --><script src="https://cdn.tailwindcss.com"></script>
    <script>
      // Configuração para usar a fonte Inter e um esquema de cores calmante
      tailwind.config = {
        theme: {
          extend: {
            fontFamily: {
              sans: ['Inter', 'sans-serif'],
            },
            colors: {
              'calm-green': '#34D399', // Emerald 400
              'soft-blue': '#60A5FA',   // Blue 400
            }
          }
        }
      }
    </script>
    <style>
      /* Estilo de fundo suave */
      body {
        background-color: #f0fdf4; /* Verde muito claro para calma */
        min-height: 10vh;
        font-family: 'Inter', sans-serif;
      }
    </style>
</head>
<body class="flex flex-col min-h-screen">

    <!-- Navegação (Header) --><nav class="bg-white shadow-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex-shrink-0">
                    <span class="text-2xl font-bold text-calm-green">Ações para o Auto Cuidado <br> e Disciplina</span>
                </div>
                <!-- Menu (apenas um link para simplicidade no arquivo único) --><div class="hidden md:block">
                    <a href="#" class="text-gray-600 hover:text-calm-green px-3 py-2 rounded-md text-sm font-medium transition duration-150">Recursos</a>
                    <a href="#pilares" class="text-gray-600 hover:text-calm-green px-3 py-2 rounded-md text-sm font-medium transition duration-150">Ações</a>
                    <a href="#contato" class="text-gray-600 hover:text-calm-green px-3 py-2 rounded-md text-sm font-medium transition duration-150">Contato</a>
                </div>
                <!-- Botão Mobile (Oculto, mas pronto para ser implementado) --><button class="md:hidden text-gray-500 hover:text-calm-green focus:outline-none">
                    <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
                </button>
            </div>
        </div>
    </nav>

    <!-- Seção Principal (Hero) --><header class="bg-white py-20 px-4 sm:px-6 lg:px-8 flex-grow">
        <div class="max-w-3xl mx-auto text-center">
            <h1 class="text-5xl md:text-6xl font-extrabold text-gray-800 leading-tight">
                Você conheçe a disciplina e o auto cuidado?
            </h1>
            <p class="mt-4 text-xl text-gray-500 max-w-2xl mx-auto">
                Sua disciplina pessoal começa quando você adota uma vida saudável. Para isso, você não necessariamente precisa de uma academia, mas pequenos detalhes podem mudar a sua vida de forma mais simples. Isso tudo começa quando você tem auto cuidado.
            </p>
            <div class="mt-8">
                <button id="cta-button" class="py-3 px-8 text-lg font-semibold rounded-full bg-calm-green text-white shadow-xl hover:bg-emerald-600 transition duration-300 transform hover:scale-105 focus:outline-none focus:ring-4 focus:ring-calm-green focus:ring-opacity-50">
                    Comece Sua Jornada Sorrindo!
                </button>
            </div>
        </div>
    </header>

    <!-- NOVA SEÇÃO: O que é o auto cuidado? --><section class="py-16 px-4 sm:px-6 lg:px-8 bg-white border-b border-gray-100">
        <div class="max-w-4xl mx-auto text-center">
            <h2 class="text-3xl font-extrabold text-gray-800 mb-6">O que é o auto cuidado?</h2>
            <div class="text-left text-lg text-gray-600 space-y-4">
                <p>
                    O auto cuidado é uma forma de você se amar, tirar um tempo para você mesmo e se cuidar. Você já está se auto cuidando das seguintes formas: tomar banho, escovar os dentes, se arrumar, e até se olhando no espelho. Isso mostra que pequenas ações mudam muita coisa.
                </p>
                <p class="font-semibold text-calm-green border-t pt-4 border-calm-green/20">
                    Se você quer se manter disciplinado e ter auto cuidado, venha conhecer um pouco mais desse mundo digital sobre cuidado e disciplina.
                </p>
            </div>
        </div>
    </section>

    <!-- Seção de Pilares (Cards) --><section id="pilares" class="py-16 px-4 sm:px-6 lg:px-8 bg-gray-50">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-4xl font-bold text-center text-gray-800 mb-12">Ações Para Seu Bem-Estar</h2>

            <div class="grid md:grid-cols-3 gap-8">

                <!-- Pilar 1: Mente --><div class="bg-white p-8 rounded-2xl shadow-lg border border-calm-green/20 hover:shadow-xl transition duration-300 ease-in-out">
                    <div class="text-calm-green mb-4">
                        <svg class="w-10 h-10 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3z"></path></svg>
                    </div>
                    <h3 class="text-xl font-semibold text-gray-800 text-center mb-3">Mente Calma</h3>
                    <p class="text-gray-600 text-center text-sm">Para Ter Mente Calma e Preciso reca Pratica de relaxamento, descanso temporário, técnicas de gerenciamento de estresse para calma mental e foco.</p>
                </div>

                <!-- Pilar 2: Corpo --><div class="bg-white p-8 rounded-2xl shadow-lg border border-soft-blue/20 hover:shadow-xl transition duration-300 ease-in-out">
                    <div class="text-soft-blue mb-4">
                        <svg class="w-10 h-10 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                    </div>
                    <h3 class="text-xl font-semibold text-gray-800 text-center mb-3">Corpo Ativo</h3>
                    <p class="text-gray-600 text-center text-sm">É importante que você pratique exercícios físicos e algum esporte para melhorar o condicionamento físico. Dicas de nutrição, planos de exercícios e a importância do sono para manter a energia e a saúde física.</p>
                </div>

                <!-- Pilar 3: Espírito --><div class="bg-white p-8 rounded-2xl shadow-lg border border-purple-500/20 hover:shadow-xl transition duration-300 ease-in-out">
                    <div class="text-purple-600 mb-4">
                        <svg class="w-10 h-10 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path></svg>
                    </div>
                    <h3 class="text-xl font-semibold text-gray-800 text-center mb-3">Cuidado Interior</h3>
                    <p class="text-gray-600 text-center text-sm">Explorer o cuidado interior, cuide-se, pois não é só se cuidar o exterior, mas também o interior, pois só assim você vai se cuidar.</p>
                </div>

            </div>
        </div>
    </section>

    <!-- NOVA SEÇÃO: Mensagem de Apoio -->
    <section class="py-16 px-4 sm:px-6 lg:px-8 bg-soft-blue/10">
        <div class="max-w-4xl mx-auto text-center p-8 rounded-xl border-2 border-soft-blue shadow-lg">
            <h2 class="text-3xl font-extrabold text-soft-blue mb-6">Se você estiver precisando de ajuda...</h2>
            <p class="text-xl text-gray-700 font-medium leading-relaxed">
                Não tenha medo de falar. Cada pessoa tem a sua própria decisão, então não tenha medo de dizer o que sentia.
            </p>
        </div>
    </section>

    <!-- Rodapé (Footer) --><footer id="contato" class="bg-gray-800 text-white py-8 px-4 sm:px-6 lg:px-8 mt-auto">
        <div class="max-w-7xl mx-auto text-center">
            <!-- Mensagem de agradecimento adicionada --><p class="text-lg font-medium text-calm-green mb-4">
                Obrigado por se auto ajudar, agradecemos por você ser uma boa pessoa.
            </p>
            <p class="text-sm text-gray-400">&copy; ações para autocuidado disciplina. Todos os direitos reservados. Feito com foco e carinho. Estamos em desenvolvimento ainda.</p>
            <div class="mt-4 flex justify-center space-x-6">
                <a href="#" class="text-gray-400 hover:text-calm-green transition duration-150 text-sm">Política de Privacidade</a>
                <a href="#" class="text-gray-400 hover:text-calm-green transition duration-150 text-sm">Termos de Uso</a>
            </div>
        </div>
    </footer>

    <!-- Modal/Message Box (para o feedback do CTA) --><div id="feedback-modal" class="fixed inset-0 bg-gray-600 bg-opacity-75 hidden items-center justify-center p-4 transition-opacity duration-300">
        <div class="bg-white p-8 rounded-xl shadow-2xl max-w-sm w-full text-center space-y-4">
            <h3 class="text-2xl font-bold text-calm-green">Inscrição de Exemplo</h3>
            <p class="text-gray-700">Obrigado por iniciar sua jornada para o auto cuidado!</p>
            <button id="close-modal" class="py-2 px-6 bg-gray-200 text-gray-800 font-medium rounded-lg hover:bg-gray-300 transition duration-150">Fechar</button>
        </div>
    </div>


    <script>
      const ctaButton = document.getElementById('cta-button');
      const feedbackModal = document.getElementById('feedback-modal');
      const closeModalButton = document.getElementById('close-modal');

      // 1. Mostrar Modal ao clicar no botão CTA
      ctaButton.addEventListener('click', function() {
        feedbackModal.classList.remove('hidden');
        feedbackModal.classList.add('flex', 'opacity-100');
      });

      // 2. Fechar Modal ao clicar no botão 'Fechar'
      closeModalButton.addEventListener('click', function() {
        feedbackModal.classList.remove('flex', 'opacity-100');
        feedbackModal.classList.add('hidden');
      });

      // 3. Fechar Modal ao clicar fora do modal
      feedbackModal.addEventListener('click', function(event) {
          if (event.target === feedbackModal) {
              feedbackModal.classList.remove('flex', 'opacity-100');
              feedbackModal.classList.add('hidden');
          }
      });
    </script>
</body>
</html>


