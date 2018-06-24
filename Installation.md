# Pré-requis
- PHP >= 7.0.0
- OpenSSL PHP Extension
- PDO PHP Extension
- Mbstring PHP Extension
- Tokenizer PHP Extension
- XML PHP Extension
- Base de données MySQL
- Git connecté à GitHub

# Installation de Laravel
- Clonez le projet depuis GitHub.
- Installez Composer [https://getcomposer.org/download/](https://getcomposer.org/download/) sur le projet ou en global.
- Vérifiez que votre Composer fonctionne.
- Lancez `composer install` pour récupérer tous les paquets nécessaires au fonctionnement du projet.
- Configurez la base de données dans votre `.env` ainsi que votre `APP_URL`.
- Tapez la commande `php artisan migrate:refresh --seed` pour lancez les [Migrations](https://laravel.com/docs/5.5/migrations) et les [Seeds](https://laravel.com/docs/5.5/seeding) du projet.
- En cas de problème, pensez à la [documentation d'installation de Laravel 5.5](https://laravel.com/docs/5.5/installation)


# Compiler le JS et le CSS
On utilise [Laravel Mix](https://laravel.com/docs/5.5/mix) pour les assets (JS et CSS).
- Installez NodeJS [https://nodejs.org/en/download/](https://nodejs.org/en/download/)
- Vérifiez que l'installation a fonctionné en tapant `node -v`
- Vérifiez que l'installation de NPM a fonctionné en tapant `npm -v`
- Tapez `npm install` pour récupérer les paquets JS nécessaires au fonctionnement
- Tapez `npm run dev` pour compiler le JS et le CSS.
