Welcome to the Observatorio-google wiki!

# Apresentação

https://docs.google.com/presentation/d/1GgoAo2O48grHZRPKYanTiVUq1TTZwIcrSrj-ZexSI1M/edit?usp=sharing

# Organização

O projeto é dividido em 4 módulos: pesquisa automática, extração de dados, análise estatística, e servidor.

O módulo de pesquisa automatica se encontra no root e seu arquivo principal é roda_pesquisas.py. Esse módulo coleta resultados de pesquisas no google e dispõe isso para o módulo de extração, e depois encaminha os dados para o servidor.

O módulo de extração se encontra na pasta html_scanner e seu arquivo principal é html_scanner.py. Esse módulo recebe um arquivo html e separa dele informações do tipo: resultados da busca, principais noticias, resultados patrocinados, etc. Essas informações são retornadas ao módulo chamador ou dispostas na tela. Mais informações sobre esse módulo estão dispostas no README.md localizado na pasta html_scanner.