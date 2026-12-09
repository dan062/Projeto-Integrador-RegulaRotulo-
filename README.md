# Projeto-Integrador-RegulaRotulo-

RegulaRotulo

Sistema de apoio à análise de rótulos de produtos de origem animal.

O RegulaRotulo é um projeto acadêmico desenvolvido durante o primeiro semestre do curso de Inteligência Artificial do SENAI Fatesg.

A ideia surgiu a partir da necessidade de facilitar o acesso às informações sobre rotulagem de alimentos, principalmente para pequenos produtores que precisam compreender melhor quais informações devem estar presentes nos rótulos de seus produtos.

Desenvolvido em Python, o sistema permite cadastrar informações de produtos, enviar imagens de rótulos e realizar análises preliminares com base em critérios e normas relacionados à rotulagem de alimentos.

Nosso objetivo é reunir essas informações em um único ambiente, tornando o processo de consulta e identificação de possíveis irregularidades mais organizado e acessível.

Equipe de desenvolvimento

- Daniel Carlos Rodrigues de Souza
- Isabela Cristina Pereira de Morais
- Lucas Pereira de Carvalho
- Salatiel Simões de Lima
- Silvestre Vieira Lima

Objetivos do projeto

- Facilitar a consulta de informações relacionadas à rotulagem de alimentos.
- Auxiliar pequenos produtores na identificação de possíveis problemas nos rótulos.
- Organizar informações de produtos e empresas.
- Permitir o envio e a análise de imagens.
- Aplicar conhecimentos de programação na resolução de uma necessidade real.

Funcionalidades

O RegulaRotulo reúne funcionalidades desenvolvidas para auxiliar o usuário durante o processo de análise:

- Cadastro e identificação de produtos alimentícios.
- Organização das informações dos produtos e das empresas.
- Envio de imagens dos rótulos.
- Integração com dispositivos móveis por meio de QR Code.
- Leitura e processamento de documentos e imagens.
- Identificação de informações que podem estar ausentes ou em desacordo com os critérios utilizados.
- Apresentação dos resultados por meio de indicadores visuais.

O sistema foi planejado para trabalhar com diferentes categorias de alimentos, como leite, queijo, iogurte, manteiga, ovos, carnes, pescados, mel e outros produtos.

Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem principal do projeto |
| Tkinter | Desenvolvimento da interface gráfica |
| FastAPI | Desenvolvimento da API |
| Uvicorn | Execução do servidor |
| Docling | Processamento de documentos |
| Tesseract OCR | Reconhecimento de textos em imagens |
| Pillow | Manipulação de imagens |
| QR Code | Integração com dispositivos móveis |
| JSON | Organização e armazenamento de dados |
| Requests | Comunicação entre aplicações |

Organização do sistema

O projeto possui diferentes componentes que trabalham em conjunto:

Interface gráfica: desenvolvida com Tkinter, permite que o usuário acesse as funcionalidades do programa.

Processamento: responsável por receber informações, organizar os dados e executar as verificações programadas.

API: desenvolvida com FastAPI, permite a comunicação entre os componentes do sistema.

Leitura de documentos: utiliza ferramentas como Docling e Tesseract OCR para auxiliar na identificação de informações presentes em documentos e imagens.

Armazenamento: utiliza arquivos JSON para guardar informações necessárias ao funcionamento do sistema.

Integração móvel: permite o envio de imagens por meio de QR Code, facilitando a inclusão dos rótulos.

Referências normativas

Durante o desenvolvimento dos critérios de análise, foram consideradas normas e regulamentações relacionadas à rotulagem de alimentos:

- RDC nº 429/2020.
- IN nº 75/2020.
- RDC nº 26/2015.
- RDC nº 727/2022.
- Lei nº 10.674/2003.

Essas referências orientam as verificações realizadas pelo sistema, considerando as características e a categoria de cada alimento.

Instalação

Para executar o projeto, é necessário ter o Python instalado no computador.

1. Clonar o repositório

bash
git clone URL_DO_REPOSITORIO

2. Acessar a pasta

bash
cd RegulaRotulo

3. Instalar as dependências

bash
pip install fastapi uvicorn python-multipart requests docling pytesseract Pillow qrcode


O Tesseract OCR precisa ser instalado separadamente e configurado no sistema operacional.

4. Executar o sistema

bash
python main.py

O nome do arquivo principal deverá ser ajustado conforme a estrutura da versão publicada no repositório.

API

O projeto também conta com uma API desenvolvida utilizando FastAPI.

Entre as rotas implementadas estão:

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/health` | Verifica se a API está funcionando |
| POST | `/analisar` | Recebe uma solicitação de análise |

A documentação interativa da API pode ser acessada pelo endereço `/docs` enquanto o servidor estiver em execução.

Desenvolvimento acadêmico

O desenvolvimento do RegulaRotulo faz parte das atividades práticas do curso de Inteligência Artificial do SENAI Fatesg.

Ao longo do projeto, estamos aplicando conhecimentos de programação Python, lógica de programação, estruturas de dados, desenvolvimento de interfaces gráficas, processamento de informações e integração entre ferramentas.

Além da parte técnica, o trabalho envolve pesquisas sobre regulamentações de alimentos e a compreensão de dificuldades enfrentadas por pequenos produtores.

A proposta é transformar os conhecimentos adquiridos em sala de aula em uma aplicação prática, que possa contribuir para a organização e a análise inicial das informações presentes nos rótulos.

Limitações

O RegulaRotulo é uma ferramenta de apoio à análise preliminar de rótulos. Seus resultados dependem da qualidade das imagens, das informações fornecidas e dos critérios implementados no sistema.

A ferramenta não substitui a avaliação de um Responsável Técnico (RT), a fiscalização sanitária ou a aprovação dos órgãos competentes.

Equipe

Projeto desenvolvido por estudantes do curso de Inteligência Artificial do SENAI Fatesg.

RegulaRotulo — Tecnologia e informação aplicadas à rotulagem de alimentos.

