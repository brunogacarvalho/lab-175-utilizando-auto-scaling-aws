# Lab 12 - Lab 175 - Utilizando Auto Scaling na AWS (Linux)

## Visão geral

Neste laboratório, foi criada uma infraestrutura web na AWS utilizando Amazon EC2, uma AMI personalizada, Application Load Balancer e Auto Scaling.

O objetivo foi configurar um ambiente capaz de distribuir o tráfego entre instâncias EC2 e aumentar automaticamente a capacidade conforme a utilização de CPU.

## Arquitetura

A infraestrutura final utiliza um Application Load Balancer em sub-redes públicas, distribuindo as requisições para instâncias EC2 em sub-redes privadas, distribuídas em duas Availability Zones.

## Etapas realizadas

- Criação de uma instância EC2 utilizando AWS CLI.
- Criação de uma AMI personalizada para utilização no Auto Scaling.
- Configuração de um Application Load Balancer e Target Group.
- Criação de um Launch Template utilizando a AMI personalizada.
- Configuração de um Auto Scaling Group com instâncias em duas Availability Zones.
- Definição de capacidade mínima de 2, desejada de 2 e máxima de 4 instâncias.
- Configuração de política Target Tracking com utilização média de CPU de 50%.
- Teste de carga para verificar a criação automática de novas instâncias.

## Evidências

### 1. Instância EC2 e AMI personalizada

Registro da instância WebServer e da AMI WebServerAMI criada para servir como base às novas instâncias.

![Instância EC2 e AMI](images/01_webserver_ami.png)

### 2. Application Load Balancer

Configuração do balanceador de carga responsável por distribuir as requisições entre as instâncias EC2.

![Application Load Balancer](images/02_load_balancer.png)

### 3. Auto Scaling Group

Configuração do grupo de Auto Scaling, com capacidade mínima de 2, desejada de 2 e máxima de 4 instâncias.

![Auto Scaling Group](images/03_auto_scaling_group.png)

### 4. Teste de escalabilidade

Verificação do comportamento do Auto Scaling durante o teste de carga, com criação automática de uma nova instância.

![Teste de Auto Scaling](images/04_auto_scaling_test.png)

## Serviços e tecnologias utilizados

- Amazon EC2
- Amazon Machine Image (AMI)
- Amazon VPC
- Elastic Load Balancing (Application Load Balancer)
- EC2 Auto Scaling
- AWS CLI
- Linux

## Conteúdos interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-175-utilizando-auto-scaling-aws/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.
