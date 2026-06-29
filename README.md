<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <!-- Le user-scalable=no empêche l'iPhone de zoomer n'importe comment quand elle va spammer le bouton -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Une journée bien spéciale...</title>
    <!-- Bibliothèque pour les confettis -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <style>
        body {
            font-family: '-apple-system', BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background: linear-gradient(135deg, #ffe5ec, #ffc2d1);
            height: 100vh;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            text-align: center;
            /* Empêche le rebond élastique de Safari au scroll */
            position: fixed;
            width: 100%;
        }

        .card-container {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            max-width: 420px;
            width: 90%;
            position: relative;
            min-height: 280px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            box-sizing: border-box;
        }

        h1 {
            color: #ff477e;
            font-size: 24px;
            margin-top: 0;
            margin-bottom: 10px;
        }

        p {
            color: #6c757d;
            font-size: 16px;
            margin-bottom: 25px;
        }

        .btn-container {
            display: flex;
            flex-direction: column;
            gap: 12px;
            position: relative;
        }

        /* Zone de fuite stabilisée pour iOS */
        .zone-fuyarde {
            position: relative;
            height: 160px;
            width: 100%;
            margin-top: 20px;
        }

        .btn {
            background-color: #ff7096;
            color: white;
            border: none;
            padding: 14px;
            border-radius: 12px;
            font-size: 15px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            box-sizing: border-box;
            /* Optimisation iOS pour éviter le délai de clic et la sélection de texte */
            touch-action: manipulation;
            -webkit-tap-highlight-color: transparent;
            -webkit-user-select: none;
            user-select: none;
        }

        .btn:active {
            transform: scale(0.98);
        }

        .btn-secondary {
            background-color: #6c757d;
        }

        /* Classes d'affichage des étapes */
        .etape {
            display: none;
            animation: fadeIn 0.4s ease-out forwards;
        }

        .active {
            display: block;
        }

        /* Style initial strict du bouton fuyard */
        #btn-anniv-fuyard {
            position: absolute;
            left: 0;
            top: 70px;
            z-index: 100;
            /* Animation fluide sur iPhone quand il bouge */
            transition: all 0.15s ease-out; 
        }

        .texte-perso {
            font-size: 17px;
            color: #4a4a4a;
            line-height: 1.6;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }
    </style>
</head>
<body>

    <div class="card-container" id="main-box">

        <!-- ================= ÉTAPE 1 : QUIZ MIKE TYSON ================= -->
        <div id="etape1" class="etape active">
            <h1>Petite question rapide... 🤔</h1>
            <p>On est le <b>30 juin</b>. Quelle célébrité est née aujourd'hui ?</p>
            <div class="btn-container">
                <button class="btn" onclick="alert('Et non ! Indice : C\'est un mec qui sait mettre des KO... 🥊')">L'acteur Michael Phelps 🏊‍♂️</button>
                <button class="btn" onclick="changerEtape('etape1', 'etape2')">Le célèbre boxeur Mike Tyson 🥊</button>
                <button class="btn" onclick="alert('Raté ! Allez, un effort...')">Un chanteur de K-Pop mystère 🎤</button>
            </div>
        </div>

        <!-- ================= ÉTAPE 2 : TRANSITION 1 ================= -->
        <div id="etape2" class="etape">
            <h1>Bravo ! 🎉</h1>
            <p>C'est bien le King du KO, Mike Tyson ! Mais attends, ce n'est pas tout...</p>
            <div class="btn-container">
                <button class="btn btn-secondary" onclick="changerEtape('etape2', 'etape3')">Passer à la question suivante ➡️</button>
            </div>
        </div>

        <!-- ================= ÉTAPE 3 : QUIZ MANGA PLUS ================= -->
        <div id="etape3" class="etape">
            <h1>Question 2 / 2 📝</h1>
            <p>Le 30 juin est aussi une date historique pour le monde des mangas. Pourquoi ?</p>
            <div class="btn-container">
                <button class="btn" onclick="alert('Non, ça c\'était en juillet ! Réessaie ! 📜')">La sortie du tout premier chapitre d'One Piece</button>
                <button class="btn" onclick="changerEtape('etape3', 'etape4')">Le lancement officiel de l'application Manga Plus par la Shueisha 📲</button>
                <button class="btn" onclick="alert('Une rumeur ! Ce n\'est pas ça. ❌')">L'annonce de la saison finale de Demon Slayer</button>
            </div>
        </div>

        <!-- ================= ÉTAPE 4 : FAUX MESSAGE DE FIN ================= -->
        <div id="etape4" class="etape">
            <h1>2 sur 2 ! Impressionnant ! 🧠</h1>
            <p>Tu as une culture générale et geek absolument parfaite.</p>
            <p>Merci d'avoir pris le temps de faire ce petit test !</p>
            <div class="btn-container">
                <button class="btn btn-secondary" onclick="passerAuGrandFinal()">Quitter et fermer la page</button>
            </div>
        </div>

        <!-- ================= ÉTAPE 5 : LE RETOUR DE FLAMME (Bouton fuyard) ================= -->
        <div id="etape5" class="etape">
            <h1>Attends... Tu croyais VRAIMENT que c'était fini ? 👀</h1>
            <p>Tu as pensé que j'allais coder tout ça juste pour Mike Tyson et des mangas ?</p>
            <p><b>Quel événement BEAUCOUP plus important fête-t-on ce 30 juin ?</b></p>
            
            <div class="zone-fuyarde" id="zone-fuyarde">
                <!-- Fausse réponse -->
                <button class="btn" style="position: absolute; top: 0; left: 0;" onclick="alert('Mais non enfin ! 😂 Recommence !')">Mon anniversaire à moi 🎁</button>
                
                <!-- Vraie réponse fuyarde -->
                <button class="btn" id="btn-anniv-fuyard">Ton anniversaire ✨</button>
            </div>
        </div>

        <!-- ================= ÉTAPE 6 : LE MESSAGE DE VŒUX ================= -->
        <div id="etape6" class="etape">
            <h1>🎉 Joyeux Anniversaire ! 🎉</h1>
            <p class="texte-perso">
                Bon, j'avoue, j'ai été un peu taquin sur ce coup-là ! 😂 <br><br>
                Je ne pouvais pas laisser passer ce 30 juin sans te faire un petit clin d'œil informatique à ma façon. <br><br>
                Passe une journée magnifique, profite à fond de tout le monde, et prépare-toi bien... parce que j'ai une surprise un peu plus sérieuse qui t'attend sagement pour l'après-anniversaire ! 😉🎁✨
            </p>
        </div>

    </div>

    <script>
        const zoneFuyarde = document.getElementById('zone-fuyarde');
        const btnAnniv = document.getElementById('btn-anniv-fuyard');
        let esquives = 0;

        function changerEtape(ancienne, nouvelle) {
            document.getElementById(ancienne).classList.remove('active');
            document.getElementById(nouvelle).classList.add('active');
        }

        function passerAuGrandFinal() {
            changerEtape('etape4', 'etape5');
            activerFuiteBouton();
        }

        function activerFuiteBouton() {
            function fuir(e) {
                if (esquives < 5) {
                    if (e) {
                        e.preventDefault();
                        e.stopPropagation();
                    }

                    const zoneRect = zoneFuyarde.getBoundingClientRect();
                    const btnRect = btnAnniv.getBoundingClientRect();

                    const xMax = zoneRect.width - btnRect.width;
                    const yMax = zoneRect.height - btnRect.height;

                    // Sécurité pour éviter le hors-cadre
                    const randomX = Math.max(0, Math.floor(Math.random() * xMax));
                    const randomY = Math.max(0, Math.floor(Math.random() * yMax));

                    btnAnniv.style.left = randomX + 'px';
                    btnAnniv.style.top = randomY + 'px';

                    esquives++;

                    if (esquives === 2) btnAnniv.innerText = "Attrape-moi ! 😜";
                    if (esquives === 4) btnAnniv.innerText = "Presque ! 😂";
                } else {
                    // On stabilise le bouton pour le clic final
                    btnAnniv.innerText = "Bon d'accord, clique ici ! ❤️";
                    btnAnniv.style.position = 'static';
                    btnAnniv.style.marginTop = '20px';
                    btnAnniv.style.backgroundColor = '#2a9d8f';
                    
                    // Nettoyage complet des events d'esquive pour iOS
                    btnAnniv.removeEventListener('mouseover', fuir);
                    btnAnniv.removeEventListener('touchstart', fuir);
                }
            }

            // Gestion propre PC et Mobile
            btnAnniv.addEventListener('mouseover', fuir);
            btnAnniv.addEventListener('touchstart', fuir, { passive: false });
            
            // Événement unique pour le clic de validation
            btnAnniv.addEventListener('click', function() {
                if (esquives >= 5) {
                    changerEtape('etape5', 'etape6');
                    lancerConfettis();
                }
            });
        }

        function lancerConfettis() {
            var duration = 5 * 1000;
            var end = Date.now() + duration;

            (function frame() {
                confetti({ particleCount: 6, angle: 60, spread: 60, origin: { x: 0, y: 0.8 } });
                confetti({ particleCount: 6, angle: 120, spread: 60, origin: { x: 1, y: 0.8 } });
                if (Date.now() < end) requestAnimationFrame(frame);
            }());
        }
    </script>
</body>
</html>
