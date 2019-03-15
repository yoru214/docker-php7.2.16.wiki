
## Docker Compose

Docker Compose allows us to run our Development or Production Server. 

### Development

Build with all the necessary applications like Composer

<b>Build</b>

>docker-compose build

<b>Run</b>

>docker-compose up -d

<b>Disable</b>

>docker-compose down


### Production

Build with minimal applications. Excludes the installation of composer and other components necessary for development only



<b>Build</b>

>docker-compose -f docker-compose.yml -f production.yml build

<b>Run</b>

>docker-compose -f docker-compose.yml -f production.yml up -d

<b>Disable</b>
>docker-compose -f docker-compose.yml -f production.yml down