```bash
curl -s https://laravel.build/proje-adi | bash
./vendor/bin/sail up -d
./vendor/bin/sail down

```

- add phpmyadmin

```bash
phpmyadmin:
        image: phpmyadmin/phpmyadmin
        ports:
            - "8080:80"
        environment:
            PMA_HOST: mysql
            PMA_PORT: 3306
            PMA_USER: sail
            PMA_PASSWORD: password
        depends_on:
            - mysql
        networks:
            - sail
```
- http://localhost:8080 sail:password



```bash
./vendor/bin/sail artisan migrate

./vendor/bin/sail artisan config:clear
./vendor/bin/sail artisan route:clear
./vendor/bin/sail artisan view:clear
./vendor/bin/sail artisan cache:clear

./vendor/bin/sail artisan optimize:clear
```

```bash
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

```bash
echo "# proje-adi" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/USERNAME/proje-adi.git
git push -u origin main
```