# PROJETO-ONIBUS-ADS

O usuário informa **origem e destino por nome ou endereço**. O notebook geocodifica os locais, consulta o cadastro de linhas e paradas da SPTrans e recomenda uma **viagem direta, sem baldeação**.

O sistema apresenta a linha e o sentido, pontos de embarque e desembarque, paradas intermediárias, previsão de chegada quando disponível, distâncias e mapa interativo.

**Como executar**
1. Configure `OLHOVIVO_TOKEN` em variável de ambiente ou arquivo `.env`.
2. Instale as dependências: `pip install requests pandas folium python-dotenv`.
3. Execute as células em ordem e informe os locais quando solicitado.

> Nunca coloque o token no notebook nem envie o arquivo `.env` ao GitHub. A geocodificação usa o serviço Nominatim/OpenStreetMap e exige identificação da aplicação e respeito ao limite de uso.

Projeto composto pelos componentes: Ana Ruas, Beatriz Paulino, Raianny Christine, Tito Souza.
