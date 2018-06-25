## Pré-requisitos
- python3
- pip
- Linux 64 bits
- Mozilla Firefox

## Clonar o repositório
Acesse [a página do github](https://github.com/unb-cic-esw/Observatorio-google) e clone o repositório para um repositório local.

Utilizando o terminal navegue até a pasta clonada em que o repositório foi clonado antes de realizar os passos a seguir.

## Ferramentas

- Selenium com GeckoDriver
  - Download do GeckoDriver (Linux64)
      ```bash
        wget https://github.com/mozilla/geckodriver/releases/download/v0.20.1/geckodriver-v0.20.1-linux64.tar.gz
        tar -xvzf geckodriver-v0.20.1-linux64.tar.gz
        rm geckodriver-v0.20.1-linux64.tar.gz
      ```
O GeckoDriver será utilizado para que o Selenium possa ser executado com o Mozilla Firefox.

## Instalação

Crie um ambiente virtual em python3 e instale as dependências do projeto executando os comandos abaixo:

```bash
sudo apt-get install virtualenv
virtualenv -p python3 venv
source venv/bin/activate
pip install -r requirements.txt
```

## Execução

- Caso queira armazenar os dados coletados em um banco local, crie um banco de dados seguindo [este tutorial](https://github.com/unb-cic-esw/Observatorio-google/wiki/Como-fazer-o-build-do-ambiente-de-desenvolvimento-local) e execute:

```bash
node app.js
```

- Execute os comandos a seguir para coletar os resultados das pesquisas no google dos termos contidos no arquivo _actors/actors.json_ com os perfis do arquivo _profiles.json_, um profile com _"login" : ""_ pode ser utilizado para realizar uma pesquisa sem login.
- Substitua "<CAMINHO_GECKODRIVER>" pelo caminho absoluto até a pasta do geckodriver (incluindo no caminho a própria pasta).
- Substitua "<LINK>" pela url que receberá os dados. Para armazenar localmente, essa url será _http://localhost:5000/api/pesquisas_. Mas se o objetivo for armazenar no servidor do heroku, essa URL será um link para a API REST do servidor. 
```bash
export PATH=$PATH:<CAMINHO_GECKODRIVER>
export POST_URL=<LINK>(_http://localhost:5000/api/pesquisas_ para armazenar localmente)
python roda_pesquisas.py
```

Após executar os comandos acima é possível acessar os dados coletados seguindo as instruções contidas aqui.
