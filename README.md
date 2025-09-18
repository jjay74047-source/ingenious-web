<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title> ingenious </title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f0f2f5;
    }
    .gradient-bg {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    }
    .card {
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1), 0 1px 3px rgba(0, 0, 0, 0.08);
    }
    html {
      scroll-behavior: smooth;
    }
    .pulsing-button {
      animation: pulse 2s infinite cubic-bezier(0.4, 0, 0.6, 1);
    }
    @keyframes pulse {
      0%, 100% {
        transform: scale(1);
        box-shadow: 0 0 0 0 rgba(102, 126, 234, 0.7);
      }
      70% {
        transform: scale(1.05);
        box-shadow: 0 0 0 10px rgba(102, 126, 234, 0);
      }
    }
    /* Animations */
    @keyframes fade-in-up {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in-up { animation: fade-in-up 1s ease-out; }
  </style>
</head>
<body class="bg-gray-100 text-gray-800">

  <!-- Header -->
  <header class="bg-white shadow-md py-4 px-6 md:px-12 flex justify-between items-center rounded-b-xl sticky top-0 z-50">
    <div class="text-3xl font-extrabold text-indigo-700">ingenious <span class="text-purple-600">Learn</span></div>
    <nav class="hidden md:flex space-x-8">
      <a href="#introduction" class="text-gray-600 hover:text-indigo-700">Introduction</a>
      <a href="#why-games" class="text-gray-600 hover:text-indigo-700">Why Games?</a>
      <a href="#app-difference" class="text-gray-600 hover:text-indigo-700">Different?</a>
      <a href="#features" class="text-gray-600 hover:text-indigo-700">Features</a>
      <a href="#contact" class="text-gray-600 hover:text-indigo-700">Contact</a>
    </nav>
    <!-- Mobile Menu Button -->
    <button onclick="document.getElementById('mobile-menu').classList.toggle('hidden')" class="md:hidden text-gray-600 hover:text-indigo-700 focus:outline-none">
      <i class="fas fa-bars text-2xl"></i>
    </button>
  </header>

  <!-- Mobile Menu -->
  <div id="mobile-menu" class="hidden bg-white shadow-md rounded-xl m-4 p-4 flex flex-col space-y-4 md:hidden">
    <a href="#introduction" class="text-gray-600 hover:text-indigo-700">Introduction</a>
    <a href="#why-games" class="text-gray-600 hover:text-indigo-700">Why Games?</a>
    <a href="#app-difference" class="text-gray-600 hover:text-indigo-700">Different?</a>
    <a href="#features" class="text-gray-600 hover:text-indigo-700">Features</a>
    <a href="#contact" class="text-gray-600 hover:text-indigo-700">Contact</a>
  </div>

  <!-- Hero -->
  <section class="gradient-bg text-white py-20 px-6 md:px-12 flex flex-col md:flex-row items-center justify-center rounded-xl m-4">
    <div class="md:w-1/2 text-center md:text-left mb-10 md:mb-0 animate-fade-in-up">
      <h1 class="text-5xl md:text-6xl font-extrabold leading-tight mb-6">
        Ignite Your Learning Journey with <span class="text-yellow-300">ingenious</span>
      </h1>
      <p class="text-xl md:text-2xl mb-8 opacity-90">
        An active, fun e-learning platform where you can interact, play, and learn all at once!
      </p>
      <a href="#features">
        <button class="bg-white text-indigo-700 font-bold py-4 px-8 rounded-full shadow-lg hover:bg-indigo-100 transition pulsing-button">
          Start Learning Today!
        </button>
      </a>
    </div>
    <div class="md:w-1/2 flex justify-center">
      <img loading="lazy" src="https://placehold.co/600x400/667eea/ffffff?text=E-Learning+Illustration" alt="E-Learning Illustration" class="rounded-xl shadow-2xl max-w-full h-auto">
    </div>
  </section>

  <!-- Introduction -->
  <section id="introduction" class="py-16 px-6 md:px-12 bg-white rounded-xl m-4 card">
    <h2 class="text-4xl font-bold text-center text-indigo-800 mb-10">Welcome to ingenious!</h2>
    <div class="max-w-4xl mx-auto text-lg leading-relaxed text-gray-700 text-center">
      <p class="mb-6">
        At ingenious, education is at the core of our application. We believe that learning should be an exhilarating adventure, not a chore.
      </p>
      <p class="mb-6">
        We harness the power of visualized learning, cutting-edge 3D advancements, and engaging game-like quizzes to make complex topics easy to understand and remember.
      </p>
      <p>
        Join us to discover a world where learning is active, interactive, and incredibly rewarding!
      </p>
    </div>
  </section>

  <!-- Why Games -->
  <section id="why-games" class="py-16 px-6 md:px-12 bg-gray-50 rounded-xl m-4 card">
    <h2 class="text-4xl font-bold text-center text-indigo-800 mb-10">Why Learn Through Games? 🎮</h2>
    <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12 items-center">
      <div class="text-lg leading-relaxed text-gray-700">
        <p class="mb-6">
          Attention spans are shrinking. Our app tackles this with captivating gaming visuals that keep learners hooked.
        </p>
        <p class="mb-6">
          When education is combined with gaming, it transforms learning into an immersive and enjoyable experience that fosters deeper understanding and retention.
        </p>
        <p>
          Experience the future of learning where engagement leads to mastery!
        </p>
      </div>
      <div class="flex justify-center">
        <img loading="lazy" src="https://placehold.co/600x400/764ba2/ffffff?text=Gamification+Concept" alt="Gamification Concept" class="rounded-xl shadow-2xl max-w-full h-auto">
      </div>
    </div>
  </section>

  <!-- What Makes Us Different -->
  <section id="app-difference" class="py-16 px-6 md:px-12 bg-white rounded-xl m-4 card">
    <h2 class="text-4xl font-bold text-center text-indigo-800 mb-10">What Makes ingenious Different? ✨</h2>
    <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12 items-center">
      <div class="flex justify-center order-2 md:order-1">
        <img loading="lazy" src="https://placehold.co/600x400/667eea/ffffff?text=Interactive+Learning" alt="Interactive Learning" class="rounded-xl shadow-2xl max-w-full h-auto">
      </div>
      <div class="text-lg leading-relaxed text-gray-700 order-1 md:order-2">
        <p class="mb-6">
          Traditional lectures can be boring. ingenious ensures learners stay entertained and relaxed while gaining knowledge.
        </p>
        <p class="mb-6">
          We help crack that lack of attention and make learning genuinely fun, preventing burnout and exhaustion.
        </p>
        <p>
          It’s time for education to be as accessible and exciting as the digital world we live in.
        </p>
      </div>
    </div>
  </section>

  <!-- Features -->
  <section id="features" class="py-16 px-6 md:px-12 bg-gray-50 rounded-xl m-4 card">
    <h2 class="text-4xl font-bold text-center text-indigo-800 mb-10">Key Features & Benefits 🌟</h2>
    <div class="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-8">
      <!-- Feature -->
      <div class="bg-white p-8 rounded-xl shadow-lg text-center hover:scale-105 transition">
        <div class="text-5xl text-indigo-600 mb-6"><i class="fas fa-gamepad"></i></div>
        <h3 class="text-2xl font-semibold mb-4">Gamified Learning</h3>
        <p class="text-gray-600">Engaging design keeps motivation high and retention longer.</p>
      </div>
      <div class="bg-white p-8 rounded-xl shadow-lg text-center hover:scale-105 transition">
        <div class="text-5xl text-purple-600 mb-6"><i class="fas fa-users"></i></div>
        <h3 class="text-2xl font-semibold mb-4">Multi-Player Interactions</h3>
        <p class="text-gray-600">Learn and socialize with peers and tutors in a fun environment.</p>
      </div>
      <div class="bg-white p-8 rounded-xl shadow-lg text-center hover:scale-105 transition">
        <div class="text-5xl text-blue-600 mb-6"><i class="fas fa-laptop-code"></i></div>
        <h3 class="text-2xl font-semibold mb-4">Visualized & 3D Learning</h3>
        <p class="text-gray-600">Understand concepts deeply with interactive 3D visuals.</p>
      </div>
      <div class="bg-white p-8 rounded-xl shadow-lg text-center hover:scale-105 transition">
        <div class="text-5xl text-pink-600 mb-6"><i class="fas fa-chart-line"></i></div>
        <h3 class="text-2xl font-semibold mb-4">Growing Market</h3>
        <p class="text-gray-600">Be part of the booming e-learning industry.</p>
      </div>
      <div class="bg-white p-8 rounded-xl shadow-lg text-center hover:scale-105 transition">
        <div class="text-5xl text-green-600 mb-6"><i class="fas fa-hand-holding-usd"></i></div>
        <h3 class="text-2xl font-semibold mb-4">Accessible & Affordable</h3>
        <p class="text-gray-600">Far more affordable than traditional education.</p>
      </div>
      <div class="bg-white p-8 rounded-xl shadow-lg text-center hover:scale-105 transition">
        <div class="text-5xl text-orange-600 mb-6"><i class="fas fa-lightbulb"></i></div>
        <h3 class="text-2xl font-semibold mb-4">Skill Development</h3>
        <p class="text-gray-600">Build decision-making & problem-solving skills.</p>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="py-16 px-6 md:px-12 bg-white rounded-xl m-4 card">
    <h2 class="text-4xl font-bold text-center text-indigo-800 mb-10">Get in Touch 📩</h2>
    <form class="max-w-3xl mx-auto grid grid-cols-1 gap-6">
      <input type="text" placeholder="Your Name" class="p-4 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500">
      <input type="email" placeholder="Your Email" class="p-4 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500">
      <textarea rows="4" placeholder="Your Message" class="p-4 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
      <button class="bg-indigo-600 text-white py-3 px-6 rounded-lg hover:bg-indigo-700 transition">Send Message</button>
    </form>
  </section>

  <!-- Footer -->
  <footer class="gradient-bg text-white py-10 px-6 md:px-12 text-center rounded-xl m-4">
    <div class="text-lg mb-4">&copy; 2025 ingenious . All rights reserved.</div>
    <div class="flex justify-center space-x-6">
      <a href="#" class="hover:text-yellow-300"><i class="fab fa-facebook-f text-2xl"></i></a>
      <a href="#" class="hover:text-yellow-300"><i class="fab fa-twitter text-2xl"></i></a>
      <a href="#" class="hover:text-yellow-300"><i class="fab fa-linkedin-in text-2xl"></i></a>
      <a href="#" class="hover:text-yellow-300"><i class="fab fa-instagram text-2xl"></i></a>
    </div>
  </footer>

</body>
</html>
<img src="https://cdn.pixabay.com/photo/2021/01/14/3d-learning.jpg" 
     alt="3D E-Learning" 
     class="rounded-xl shadow-2xl max-w-full h-auto">

<img src="https://cdn.pixabay.com/photo/2020/08/27/3d-gamification.jpg" 
     alt="3D Gamification" 
     class="rounded-xl shadow-2xl max-w-full h-auto">

<img src="https://cdn.pixabay.com/photo/2021/06/05/3d-interactive.jpg" 
     alt="3D Interactive Learning" 
  <img src="./ingenious jay.._files/ffffff" alt="E-Learning Illustration">
<img src="./ingenious jay.._files/ffffff(1)" alt="Gamification Concept">
<img src="./ingenious jay.._files/ffffff(2)" alt="Interactive Learning">
<img src="./ingenious jay.._files/3d-learning.jpg" alt="3D E-Learning">
<img src="./ingenious jay.._files/3d-gamification.jpg" alt="3D Gamification">
<img src="./ingenious jay.._files/3d-interactive.jpg" alt="3D Interactive Learning">
   class="rounded-xl shadow-2xl max-w-full h-auto">

