# pameladawane.github.io
<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
    <title>Pâmela Rocha | Portfólio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
      @import url("https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap");

      body {
        font-family: "Poppins", sans-serif;
        scroll-behavior: smooth;
      }

      .gradient-text {
        background: linear-gradient(90deg, #4f46e5, #9333ea);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
      }

      .skill-card:hover {
        transform: translateY(-5px);
        box-shadow: 0 10px 25px -5px rgba(79, 70, 229, 0.2);
      }

      .bg-fixed-image {
        background-attachment: fixed;
      }
    </style>
  </head>
  <body class="bg-gray-50 text-gray-800">
    <!-- Header/Navigation -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
      <nav
        class="container mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center"
      >
        <div class="text-2xl font-bold gradient-text">Pâmela Dawane</div>
        <div class="hidden md:flex space-x-8">
          <a href="#home" class="hover:text-indigo-600 transition">Home</a>
          <a href="#about" class="hover:text-indigo-600 transition">Sobre</a>
          <a href="#skills" class="hover:text-indigo-600 transition"
            >Habilidades</a
          >
          <a href="#education" class="hover:text-indigo-600 transition"
            >Formação</a
          >
          <a href="#contact" class="hover:text-indigo-600 transition"
            >Contato</a
          >
        </div>
        <button class="md:hidden" id="menu-toggle">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="h-6 w-6"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 6h16M4 12h16M4 18h16"
            />
          </svg>
        </button>
      </nav>
      <!-- Mobile Menu -->
      <div
        class="md:hidden hidden bg-white w-full px-4 sm:px-6 lg:px-8 py-3 shadow-md"
        id="mobile-menu"
      >
        <a href="#home" class="block py-2 hover:text-indigo-600 transition"
          >Home</a
        >
        <a href="#about" class="block py-2 hover:text-indigo-600 transition"
          >Sobre</a
        >
        <a href="#skills" class="block py-2 hover:text-indigo-600 transition"
          >Habilidades</a
        >
        <a href="#education" class="block py-2 hover:text-indigo-600 transition"
          >Formação</a
        >
        <a href="#contact" class="block py-2 hover:text-indigo-600 transition"
          >Contato</a
        >
      </div>
    </header>

    <!-- Hero Section -->
    <section
      id="home"
      class="min-h-screen flex items-center bg-fixed-image"
      style="
        background-image: linear-gradient(
            rgba(255, 255, 255, 0.9),
            rgba(255, 255, 255, 0.9)
          ),
          url('https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/c0eabd11-f0b7-45c9-b430-5735b3a14721.png');
      "
    >
      <div
        class="container mx-auto px-4 sm:px-6 lg:px-8 py-16 flex flex-col md:flex-row items-center"
      >
        <div class="md:flex-1 mb-10 md:mb-0">
          <img
            src="https://i.imgur.com/cjhmGD5.jpeg"
            alt="Retrato profissional de Pamela Rocha, jovem mulher de 20 anos com sorriso confiante, em estilo minimalista"
            class="rounded-lg shadow-xl w-full w-full max-w-lg mx-auto"
          />
        </div>
        <div class="md:flex-1 md:pl-12">
          <h6 class="text-indigo-600 font-medium mb-2">OLÁ, EU SOU</h6>
          <h1 class="text-4xl md:text-5xl font-bold mb-4">
            <span class="gradient-text">Pâmela Dawane Silva Rocha</span>
          </h1>
          <h2 class="text-xl md:text-2xl text-gray-600 mb-6">
            Cientista de Dados & Desenvolvedora Full Stack
          </h2>
          <p class="text-gray-700 mb-8 leading-relaxed">
            Estudante de Ciência de Dados e IA na UNISO, em constante evolução
            para me tornar uma desenvolvedora full stack competente. Apaixonada
            por transformar dados em insights e código em soluções impactantes.
          </p>
          <div class="flex space-x-4">
            <a
              href="#contact"
              class="bg-gradient-to-r from-indigo-600 to-purple-600 text-white px-4 sm:px-6 lg:px-8 py-3 rounded-lg font-medium hover:opacity-90 transition shadow-lg"
            >
              Entre em Contato
            </a>
            <a
              href="#education"
              class="border border-indigo-600 text-indigo-600 px-4 sm:px-6 lg:px-8 py-3 rounded-lg font-medium hover:bg-indigo-50 transition"
            >
              Minha Jornada
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-white">
      <div class="container mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-3xl font-bold mb-3">
            Sobre <span class="gradient-text">Mim</span>
          </h2>
          <div class="w-20 h-1 bg-indigo-600 mx-auto"></div>
        </div>

        <div class="flex flex-col md:flex-row items-center">
          <div class="md:flex-1 mb-10 md:mb-0 md:pr-12">
       
          </div>
          <div class="md:flex-1">
            <h3 class="text-2xl font-semibold mb-5">Quem sou eu?</h3>
            <p class="text-gray-700 mb-6 leading-relaxed">
              Sou uma profissional em formação, com 20 anos, dedicada ao estudo
              de Ciência de Dados e Inteligência Artificial na Universidade de
              Sorocaba (UNISO). Atualmente estou expandindo meus conhecimentos
              para me tornar uma desenvolvedora full stack, combinando
              habilidades em backend e frontend.
            </p>
            <p class="text-gray-700 mb-6 leading-relaxed">
              Acredito no poder da tecnologia para resolver problemas complexos
              e melhorar a vida das pessoas. Minha abordagem mescla análise de
              dados rigorosa com a criatividade necessária para desenvolver
              soluções inovadoras.
            </p>
            <div class="flex flex-wrap gap-4 mt-8">
              <div class="bg-gray-100 px-4 py-2 rounded-lg">
                <span class="font-medium">Nome:</span> Pamela Dawane Silva Rocha
              </div>
              <div class="bg-gray-100 px-4 py-2 rounded-lg">
                <span class="font-medium">Idade:</span> 20 anos
              </div>
              <div class="bg-gray-100 px-4 py-2 rounded-lg">
                <span class="font-medium">Formação:</span> Ciência de Dados e IA
              </div>
              <div class="bg-gray-100 px-4 py-2 rounded-lg">
                <span class="font-medium">Objetivo:</span> Desenvolvedora Full
                Stack
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="py-20 bg-gray-50">
      <div class="container mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-3xl font-bold mb-3">
            Minhas <span class="gradient-text">Habilidades</span>
          </h2>
          <div class="w-20 h-1 bg-indigo-600 mx-auto"></div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <!-- Data Science -->
          <div
            class="skill-card bg-white p-6 rounded-xl shadow-md transition duration-300"
          >
            <div class="text-indigo-600 mb-4">
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="h-12 w-12"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"
                />
              </svg>
            </div>
            <h3 class="text-xl font-semibold mb-3">Ciência de Dados</h3>
            <ul class="space-y-2 text-gray-700">
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                Análise de dados
              </li>
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                Machine Learning
              </li>
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                Visualização de dados
              </li>
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                Python (Pandas, NumPy, SciKit-Learn)
              </li>
            </ul>
          </div>

          <!-- Frontend -->
          <div
            class="skill-card bg-white p-6 rounded-xl shadow-md transition duration-300"
          >
            <div class="text-indigo-600 mb-4">
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="h-12 w-12"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
                />
              </svg>
            </div>
            <h3 class="text-xl font-semibold mb-3">Frontend</h3>
            <ul class="space-y-2 text-gray-700">
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                HTML5 & CSS3
              </li>
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                JavaScript (ES6+)
              </li>
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                React.js (em aprendizado)
              </li>
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                Tailwind CSS
              </li>
            </ul>
          </div>

          <!-- Backend/Database -->
          <div
            class="skill-card bg-white p-6 rounded-xl shadow-md transition duration-300"
          >
            <div class="text-indigo-600 mb-4">
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="h-12 w-12"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4"
                />
              </svg>
            </div>
            <h3 class="text-xl font-semibold mb-3">
              Backend & Bancos de Dados
            </h3>
            <ul class="space-y-2 text-gray-700">
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                Node.js (em aprendizado)
              </li>
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                SQL
              </li>
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                MongoDB
              </li>
              <li class="flex items-center">
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 text-indigo-600 mr-2"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
                    clip-rule="evenodd"
                  />
                </svg>
                API REST
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

   <!-- Education Timeline -->
<section id="education" class="py-20 bg-white">
  <div class="container mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <h2 class="text-3xl font-bold mb-3">
        Minha <span class="gradient-text">Jornada</span>
      </h2>
      <div class="w-20 h-1 bg-indigo-600 mx-auto"></div>
    </div>

    <div class="relative">
      <!-- Timeline Line -->
      <div class="hidden md:block absolute left-1/2 top-0 transform -translate-x-1/2 h-full w-1 bg-gradient-to-b from-indigo-500 to-purple-500"></div>

      <!-- Timeline Items -->
      <div class="space-y-12">
        <!-- Item 1 -->
        <div class="relative flex flex-col md:flex-row items-center">
          <!-- Left content -->
          <div class="hidden md:flex md:flex-1 justify-end pr-12">
            <div class="text-right">
              <h3 class="text-xl font-semibold">Graduação em Ciência de Dados e IA</h3>
              <p class="text-gray-600">UNISO - Universidade de Sorocaba</p>
              <p class="text-sm text-gray-500">2022 - Atual</p>
            </div>
          </div>

          <!-- Circle -->
          <div class="flex justify-center md:justify-start w-full md:w-auto">
            <div class="w-6 h-6 rounded-full bg-indigo-600 border-4 border-white z-10 relative"></div>
          </div>

          <!-- Right content -->
          <div class="hidden md:flex md:flex-1 pl-12">
            <!-- Empty for alternation -->
          </div>

          <!-- Mobile View -->
          <div class="md:hidden w-full pl-12">
            <div class="bg-gray-100 p-4 rounded-lg">
              <h3 class="text-xl font-semibold">Graduação em Ciência de Dados e IA</h3>
              <p class="text-gray-600">UNISO - Universidade de Sorocaba</p>
              <p class="text-sm text-gray-500">2022 - Atual</p>
            </div>
          </div>
        </div>

        <!-- Item 2 -->
        <div class="relative flex flex-col md:flex-row items-center">
          <!-- Left content -->
          <div class="hidden md:flex md:flex-1 pr-12"></div>

          <!-- Circle -->
          <div class="flex justify-center md:justify-start w-full md:w-auto">
            <div class="w-6 h-6 rounded-full bg-purple-600 border-4 border-white z-10 relative"></div>
          </div>

          <!-- Right content -->
          <div class="hidden md:flex md:flex-1 pl-12">
            <div>
              <h3 class="text-xl font-semibold">Especialização Full Stack</h3>
              <p class="text-gray-600">Cursos Complementares</p>
              <p class="text-sm text-gray-500">2023 - Atual</p>
            </div>
          </div>

          <!-- Mobile View -->
          <div class="md:hidden w-full pl-12">
            <div class="bg-gray-100 p-4 rounded-lg">
              <h3 class="text-xl font-semibold">Especialização Full Stack</h3>
              <p class="text-gray-600">Cursos Complementares</p>
              <p class="text-sm text-gray-500">2023 - Atual</p>
            </div>
          </div>
        </div>

        <!-- Item 3 -->
        <div class="relative flex flex-col md:flex-row items-center">
          <!-- Left content -->
          <div class="hidden md:flex md:flex-1 justify-end pr-12">
            <div class="text-right">
              <h3 class="text-xl font-semibold">Técnico de Logística</h3>
              <p class="text-gray-600">Curso integrado ao Ensino Médio</p>
              <p class="text-sm text-gray-500">2021 - 2022</p>
            </div>
          </div>

          <!-- Circle -->
          <div class="flex justify-center md:justify-start w-full md:w-auto">
            <div class="w-6 h-6 rounded-full bg-indigo-600 border-4 border-white z-10 relative"></div>
          </div>

          <!-- Right content -->
          <div class="hidden md:flex md:flex-1 pl-12"></div>

          <!-- Mobile View -->
          <div class="md:hidden w-full pl-12">
            <div class="bg-gray-100 p-4 rounded-lg">
              <h3 class="text-xl font-semibold">Técnico de Logística</h3>
              <p class="text-gray-600">Curso integrado ao Ensino Médio</p>
              <p class="text-sm text-gray-500">2021 - 2022</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>


          <div class="md:flex-1 md:pl-12">
            <h3 class="text-2xl font-semibold mb-6">Entre em contato</h3>
            <form id="contact-form" class="space-y-6">
              <div>
                <label for="name" class="block text-gray-700 mb-2"
                  >Seu Nome</label
                >
                <input
                  type="text"
                  id="name"
                  class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
              </div>
              <div>
                <label for="email" class="block text-gray-700 mb-2"
                  >Seu Email</label
                >
                <input
                  type="email"
                  id="email"
                  class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
              </div>
              <div>
                <label for="message" class="block text-gray-700 mb-2"
                  >Sua Mensagem</label
                >
                <textarea
                  id="message"
                  rows="4"
                  class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
                ></textarea>
              </div>
              <button
                type="submit"
                class="bg-gradient-to-r from-indigo-600 to-purple-600 text-white px-4 sm:px-6 lg:px-8 py-3 rounded-lg font-medium hover:opacity-90 transition shadow-lg w-full"
              >
                Enviar Mensagem
              </button>
            </form>

            <div class="mt-10">
              <h4 class="text-lg font-semibold mb-4">
                Outras formas de contato:
              </h4>
              <div class="flex flex-wrap gap-4">
                <div class="flex flex-col space-y-3">  <!-- Contêiner em coluna com espaçamento vertical -->
  <a
    href="#"
    class="flex items-center text-gray-700 hover:text-indigo-600"
  >
    <svg
      xmlns="http://www.w3.org/2000/svg"
      class="h-5 w-5 mr-2"
      fill="none"
      viewBox="0 0 24 24"
      stroke="currentColor"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        stroke-width="2"
        d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
      />
    </svg>
    pamela.dawane1@gmail.com
  </a>
  <a
    href="#"
    class="flex items-center text-gray-700 hover:text-indigo-600"
  >
    <svg
      xmlns="http://www.w3.org/2000/svg"
      class="h-5 w-5 mr-2"
      fill="none"
      viewBox="0 0 24 24"
      stroke="currentColor"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        stroke-width="2"
        d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"
      />
    </svg>
    (11) 94493-1448
  </a>

  <a
    href="#"
    class="flex items-center text-gray-700 hover:text-indigo-600"
  >
    <svg
      xmlns="http://www.w3.org/2000/svg"
      class="h-5 w-5 mr-2"
      fill="none"
      viewBox="0 0 24 24"
      stroke="currentColor"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        stroke-width="2"
        d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"
      />
    </svg>
    linkedin.com/in/pamela-dawane/
  </a>
</div>

            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-8">
      <div class="container mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row justify-between items-center">
          <div class="mb-4 md:mb-0">
            <div class="text-2xl font-bold gradient-text">Pâmela Dawane</div>
            <p class="text-gray-400">
              Ciência de Dados e Inteligência Artificial & Desenvolvimento Full
              Stack
            </p>
          </div>
          <div class="flex space-x-6">
            
            <a href="#" class="text-gray-400 hover:text-white">
              <svg
                xmlns="https://www.instagram.com/dsr.pam?igsh=eGQ5ajI1ZXhveGI0&utm_source=qr"
                class="h-6 w-6"
                fill="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"
                />
              </svg>
            </a>
            <a href="#" class="text-gray-400 hover:text-white">
              <svg
                xmlns="https://www.linkedln.com/in/pamela-dawane/"
                class="h-6 w-6"
                fill="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"
                />
              </svg>
            </a>
           
          </div>
        </div>
        <div
          class="border-t border-gray-800 mt-6 pt-6 text-center text-gray-400 text-sm"
        >
          © 2025 Pâmela Dawane. Todos os direitos reservados.
        </div>
      </div>
    </footer>

    <script>
      // Mobile Menu Toggle
      document
        .getElementById("menu-toggle")
        .addEventListener("click", function () {
          const menu = document.getElementById("mobile-menu");
          menu.classList.toggle("hidden");
        });

      // Smooth Scrolling for Anchor Links
      document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
        anchor.addEventListener("click", function (e) {
          e.preventDefault();

          const targetId = this.getAttribute("href");
          if (targetId === "#") return;

          const targetElement = document.querySelector(targetId);
          if (targetElement) {
            window.scrollTo({
              top: targetElement.offsetTop - 80,
              behavior: "smooth",
            });

            // Close mobile menu if open
            const mobileMenu = document.getElementById("mobile-menu");
            if (!mobileMenu.classList.contains("hidden")) {
              mobileMenu.classList.add("hidden");
            }
          }
        });
      });

      // Form Submission
      document
        .getElementById("contact-form")
        .addEventListener("submit", function (e) {
          e.preventDefault();

          const name = document.getElementById("name").value;
          const email = document.getElementById("email").value;
          const message = document.getElementById("message").value;

          // Here you would typically send this data to a server
          console.log("Form submitted:", { name, email, message });

          alert("Obrigada pela sua mensagem! Entrarei em contato em breve.");
          this.reset();
        });
    </script>
  </body>
</html>
