FROM jenkins/ssh-agent:jdk21

RUN apt-get update && apt-get install -y \
    git unzip npm php-cli php-common php-xml php-curl \
    php-mbstring php-zip php-bcmath php-gd php-mysql php-tokenizer \
    && apt-get clean

COPY --from=composer:latest /usr/bin/composer /usr/local/bin/composer

EXPOSE 22
