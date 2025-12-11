# zk-boutique
ZK Boutique - Générateur de Tickets WiFi MikroTik".
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ZK Boutique - Générateur de Tickets WiFi MikroTik</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    <style>
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .fade-in { animation: fadeIn 0.6s ease-out; }
        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
    </style>
</head>
<body class="bg-gray-50">

    <!-- Promo Banner -->
    <div class="bg-red-600 text-white text-center py-3 font-bold text-sm md:text-base">
        🎁 -20% sur la licence annuelle jusqu'au 31 janvier 2026 ! Code : ZK2026
    </div>

    <!-- Header -->
    <header class="gradient-bg text-white shadow-lg sticky top-0 z-40">
        <div class="container mx-auto px-4 py-6">
            <div class="flex items-center justify-between">
                <div class="flex items-center space-x-3">
                    <div class="bg-white p-2 rounded-lg">
                        <svg class="w-10 h-10 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.111 16.404a5.5 5.5 0 017.778 0M12 20h.01m-7.08-7.071c3.904-3.905 10.236-3.905 14.141 0M1.394 9.393c5.857-5.857 15.355-5.857 21.213 0"></path>
                        </svg>
                    </div>
                    <div>
                        <h1 class="text-3xl font-bold">ZK Boutique</h1>
                        <p class="text-sm opacity-90">Solutions WiFi Professionnelles - Cameroun</p>
                    </div>
                </div>
                <nav class="hidden md:flex space-x-8 text-lg">
                    <a href="#accueil" class="hover:text-purple-200 transition">Accueil</a>
                    <a href="#fonctionnalites" class="hover:text-purple-200 transition">Fonctionnalités</a>
                    <a href="#offres" class="hover:text-purple-200 transition">Offres</a>
                    <a href="#contact" class="hover:text-purple-200 transition">Contact</a>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero -->
    <section id="accueil" class="gradient-bg text-white py-24">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-5xl md:text-6xl font-bold mb-6 fade-in">Générateur de Tickets WiFi MikroTik</h2>
            <p class="text-xl md:text-2xl mb-10 opacity-90 fade-in">La solution préférée des hôtels, restaurants, cybercafés et écoles au Cameroun</p>
            <a href="#offres" class="bg-white text-purple-600 px-10 py-5 rounded-lg font-bold text-xl hover:bg-purple-100 transition shadow-xl inline-block fade-in">
                Voir les offres →
            </a>
        </div>
    </section>

    <!-- Fonctionnalités -->
    <section id="fonctionnalites" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-16 text-gray-800">Pourquoi choisir ZK Boutique ?</h2>
            <div class="grid md:grid-cols-3 gap-10">
                <div class="text-center p-8 rounded-xl bg-purple-50 hover:shadow-2xl transition fade-in">
                    <div class="bg-purple-600 w-20 h-20 rounded-full flex items-center justify-center mx-auto mb-6">
                        <i class="fas fa-bolt text-3xl text-white"></i>
                    </div>
                    <h3 class="text-2xl font-bold mb-4">Ultra rapide</h3>
                    <p class="text-gray-600">Créez 100 tickets en moins de 10 secondes</p>
                </div>
                <div class="text-center p-8 rounded-xl bg-purple-50 hover:shadow-2xl transition fade-in">
                    <div class="bg-purple-600 w-20 h-20 rounded-full flex items-center justify-center mx-auto mb-6">
                        <i class="fas fa-print text-3xl text-white"></i>
                    </div>
                    <h3 class="text-2xl font-bold mb-4">Impression parfaite</h3>
                    <p class="text-gray-600">Tickets personnalisés avec logo, QR code, durée, débit</p>
                </div>
                <div class="text-center p-8 rounded-xl bg-purple-50 hover:shadow-2xl transition fade-in">
                    <div class="bg-purple-600 w-20 h-20 rounded-full flex items-center justify-center mx-auto mb-6">
                        <i class="fas fa-shield-alt text-3xl text-white"></i>
                    </div>
                    <h3 class="text-2xl font-bold mb-4">100% sécurisé</h3>
                    <p class="text-gray-600">Connexion directe chiffrée à votre routeur MikroTik</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Offres -->
    <section id="offres" class="py-20 bg-gray-100">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-16 text-gray-800">Choisissez votre licence</h2>
            <div class="grid md:grid-cols-3 gap-10 max-w-7xl mx-auto">

                <!-- Mensuelle -->
                <div class="bg-white rounded-2xl shadow-xl overflow-hidden hover:shadow-2xl transition transform hover:-translate-y-3">
                    <div class="bg-purple-600 text-white text-center py-6">
                        <h3 class="text-2xl font-bold">Licence Mensuelle</h3>
                    </div>
                    <div class="p-8 text-center">
                        <div class="text-6xl font-bold text-gray-800">5 000<span class="text-2xl">FCFA</span></div>
                        <p class="text-gray-600 mb-8">/ mois</p>
                        <ul class="text-left space-y-4 mb-10">
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Tickets illimités</li>
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> 1 routeur MikroTik</li>
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Support par WhatsApp</li>
                        </ul>
                        <button onclick="showPayment('Licence Mensuelle', 5000)" class="w-full gradient-bg text-white py-4 rounded-lg font-bold text-lg hover:opacity-90 transition">
                            Commander maintenant
                        </button>
                    </div>
                </div>

                <!-- Annuelle (Populaire) -->
                <div class="bg-white rounded-2xl shadow-xl overflow-hidden border-4 border-purple-600 relative transform scale-105">
                    <div class="absolute top-0 right-0 bg-red-500 text-white px-6 py-2 rounded-bl-lg font-bold">LE PLUS POPULAIRE</div>
                    <div class="bg-purple-600 text-white text-center py-6">
                        <h3 class="text-2xl font-bold">Licence Annuelle</h3>
                    </div>
                    <div class="p-8 text-center">
                        <div class="text-6xl font-bold text-gray-800">50 000<span class="text-2xl">FCFA</span></div>
                        <p class="text-green-600 font-bold text-xl mb-2">Économisez 10 000 FCFA !</p>
                        <p class="text-gray-600 mb-8">/ an</p>
                        <ul class="text-left space-y-4 mb-10">
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Tickets illimités</li>
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Jusqu'à 5 routeurs</li>
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Support prioritaire 24/7</li>
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Personnalisation logo & QR code</li>
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Formation offerte</li>
                        </ul>
                        <button onclick="showPayment('Licence Annuelle', 50000)" class="w-full gradient-bg text-white py-4 rounded-lg font-bold text-lg hover:opacity-90 transition">
                            Commander maintenant
                        </button>
                    </div>
                </div>

                <!-- À vie -->
                <div class="bg-white rounded-2xl shadow-xl overflow-hidden hover:shadow-2xl transition transform hover:-translate-y-3">
                    <div class="bg-gradient-to-r from-purple-600 to-pink-600 text-white text-center py-6">
                        <h3 class="text-2xl font-bold">Licence À VIE</h3>
                    </div>
                    <div class="p-8 text-center">
                        <div class="text-6xl font-bold text-gray-800">150 000<span class="text-2xl">FCFA</span></div>
                        <p class="text-gray-600 mb-8">Une seule fois</p>
                        <ul class="text-left space-y-4 mb-10">
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Routeurs illimités</li>
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Code source inclus</li>
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Support dédié à vie</li>
                            <li class="flex items-center"><i class="fas fa-check text-green-500 mr-3"></i> Installation sur site</li>
                        </ul>
                        <button onclick="showPayment('Licence À VIE', 150000)" class="w-full gradient-bg text-white py-4 rounded-lg font-bold text-lg hover:opacity-90 transition">
                            Commander maintenant
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Modal Paiement -->
    <div id="paymentModal" class="fixed inset-0 bg-black bg-opacity-60 hidden items-center justify-center z-50" onclick="closePayment()">
        <div class="bg-white rounded-2xl shadow-2xl max-w-lg w-full mx-4 p-8" onclick="event.stopPropagation()">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-3xl font-bold text-gray-800">Finaliser votre commande</h3>
                <button onclick="closePayment()" class="text-gray-500 hover:text-gray-800">
                    <i class="fas fa-times text-2xl"></i>
                </button>
            </div>

            <div class="bg-purple-50 p-6 rounded-xl mb-8">
                <p class="text-lg">Vous avez choisi :</p>
                <p id="selectedProduct" class="text-2xl font-bold text-purple-600"></p>
                <p id="selectedPrice" class="text-4xl font-bold text-gray-800 mt-2"></p>
            </div>

            <div class="space-y-5">
                <input type="text" id="customerName" placeholder="Nom complet" class="w-full px-4 py-3 border rounded-lg focus:ring-4 focus:ring-purple-300">
                <input type="email" id="customerEmail" placeholder="Email" class="w-full px-4 py-3 border rounded-lg focus:ring-4 focus:ring-purple-300">
                <input type="tel" id="customerPhone" placeholder="Téléphone (ex: 689512641)" class="w-full px-4 py-3 border rounded-lg focus:ring-4 focus:ring-purple-300">
            </div>

            <div class="mt-8 grid grid-cols-2 gap-6">
                <button onclick="payWith('Orange Money')" class="flex flex-col items-center p-6 border-2 border-orange-500 rounded-xl hover:bg-orange-50 transition">
                    <div class="w-20 h-20 bg-orange-500 rounded-full flex items-center justify-center mb-3">
                        <span class="text-white font-bold text-2xl">OM</span>
                    </div>
                    <span class="font-bold">Orange Money</span>
                </button>
                <button onclick="payWith('MTN MoMo')" class="flex flex-col items-center p-6 border-2 border-yellow-500 rounded-xl hover:bg-yellow-50 transition">
                    <div class="w-20 h-20 bg-yellow-500 rounded-full flex items-center justify-center mb-3">
                        <span class="text-white font-bold text-2xl">MTN</span>
                    </div>
                    <span class="font-bold">MTN MoMo</span>
                </button>
            </div>

            <p class="text-center text-sm text-gray-600 mt-8">
                🔒 Paiement 100% sécurisé • Licence envoyée sous 24h maximum<br>
                <strong class="text-green-600">+250 clients satisfaits au Cameroun</strong>
            </p>
        </div>
    </div>

    <!-- Contact -->
    <section id="contact" class="py-20 bg-white">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-4xl font-bold mb-12">Une question ? Contactez-nous !</h2>
            <div class="grid md:grid-cols-3 gap-10 max-w-4xl mx-auto">
                <div class="p-8 bg-purple-50 rounded-xl">
                    <i class="fas fa-phone text-4xl text-purple-600 mb-4"></i>
                    <h3 class="text-xl font-bold">Téléphone & WhatsApp</h3>
                    <a href="https://wa.me/237689512641" class="text-2xl font-bold text-green-600 hover:underline">+237 689 512 641</a>
                </div>
                <div class="p-8 bg-purple-50 rounded-xl">
                    <i class="fas fa-envelope text-4xl text-purple-600 mb-4"></i>
                    <h3 class="text-xl font-bold">Email</h3>
                    <a href="mailto:eliseezouomka@gmail.com" class="text-lg font-bold text-purple-600 hover:underline">eliseezouomka@gmail.com</a>
                </div>
                <div class="p-8 bg-purple-50 rounded-xl">
                    <i class="fas fa-map-marker-alt text-4xl text-purple-600 mb-4"></i>
                    <h3 class="text-xl font-bold">Localisation</h3>
                    <p class="text-lg">Douala - Yaoundé - Tout le Cameroun</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-10">
        <div class="container mx-auto px-4 text-center">
            <p class="text-xl font-bold mb-2">ZK Boutique © 2025 - Tous droits réservés</p>
            <p>Solution 100% développée au Cameroun 🇨🇲</p>
            <p class="text-sm mt-4">N° Contribuable : En cours | RCCM : En cours</p>
        </div>
    </footer>

    <!-- Scripts -->
    <script>
        function showPayment(product, price) {
            document.getElementById('paymentModal').classList.remove('hidden');
            document.getElementById('paymentModal').classList.add('flex');
            document.getElementById('selectedProduct').textContent = product;
            document.getElementById('selectedPrice').textContent = price.toLocaleString() + ' FCFA';
        }

        function closePayment() {
            document.getElementById('paymentModal').classList.add('hidden');
            document.getElementById('paymentModal').classList.remove('flex');
        }

        function payWith(method) {
            const name = document.getElementById('customerName').value.trim();
            const email = document.getElementById('customerEmail').value.trim();
            const phone = document.getElementById('customerPhone').value.trim();
            const product = document.getElementById('selectedProduct').textContent;
            const price = document.getElementById('selectedPrice').textContent;

            if (!name || !email || !phone) {
                alert("Veuillez remplir tous les champs svp !");
                return;
            }

            const message = `Nouvelle commande ZK Boutique%0A%0AProduit : \( {product}%0APrix : \){price}%0ANom : \( {name}%0AEmail : \){email}%0ATéléphone : \( {phone}%0AMéthode : \){method}`;
            window.open(`https://wa.me/237689512641?text=${message}`, '_blank');
            closePayment();
        }
    </script>
</body>
</html>
