## Repository & Reference
code: https://bitbucket.org/mountain_workshops/mws-django

wiki: https://github.com/mountainworkshops/website

(replace with your own bitbucket account... in this wiki, we assume you've cloned into ~/code/mws-django)

    git clone https://shameel@bitbucket.org/mountain_workshops/mws-django.git

## Back-End Tools

### Install Docker
https://docs.docker.com/docker-for-mac/

### Get the Docker app up and running (multi-container)
    cd ~/code/mws-django
    docker-compose -f configs/docker-compose.local.yml up

This will install ubuntu, MySQL, nginx, Python, Django... The entire environment. Go get a coffee.

## Front-end tools

### Install homebrew
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

### Install gpg
`brew install gpg`

### Install rvm
`\curl -sSL https://get.rvm.io | bash -s stable`

### Install Compass
    gem install compass
    cd ~/code/mws-django
    compass compile
    compass watch
