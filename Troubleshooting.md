# WSL Troubleshooting

## Installing PHP
`sudo apt update && sudo apt upgrade -y
sudo apt install -y software-properties-common apt-transport-https lsb-release ca-certificates wget
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install -y software-properties-common
sudo apt install -y php8.3
php -v
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
sudo mv composer.phar /usr/local/bin/composer
sudo apt install -y php8.3-pdo php8.3-mbstring php8.3-xml php8.3-curl php8.3-zip php8.3-bcmath php8.3-tokenizer php8.3-mysql
`

## No permissions for Port 80
`net stop http`

## Activity log error
`sail root-shell` then `composer install`
