# DIO - Análise de Sentimentos com Language Studio no Azure AI

## 🧠 Descrição do Desafio
Este laboratório tem como objetivo praticar e aprofundar o uso das ferramentas Azure Speech Studio e Language Studio, focando na análise de fala e linguagem natural. O objetivo é desenvolver habilidades práticas na criação de soluções baseadas em inteligência artificial voltadas para voz e linguagem. O entregável é um repositório organizado contendo anotações e insights adquiridos durante a prática, servindo como material de apoio para estudos e futuras implementações.

## 🎯 Objetivo do Laboratório
Explorar e compreender os recursos de Análise de Fala e Linguagem Natural da plataforma Microsoft Azure, utilizando o Speech Studio e o Language Studio.
O foco foi o aprendizado prático sobre criação, configuração e uso dos serviços cognitivos de IA do Azure voltados para voz e linguagem.


### ⚙️ 1. Recursos Utilizados
- Conta Azure for Students
- Serviços Cognitivos: Speech e Language (IA do Azure)
- Ferramentas Web:
    - Speech Studio
    - Language Studio
- Ambiente de documentação: GitHub (repositório com anotações e prints)


### 🧭 2. Preparação do Ambiente
Para poder usar o Azure Speech & Language Studio, é preciso que você possua um recurso para a plataforma associada à sua conta Azure. 
Isso pode ser feito por meio dos seguintes passos:
- Entre no portal do Azure: https://portal.azure.com
- Crie um recurso de "Serviço de Linguagem" através da opção "Criar Recurso".
    <img width="1390" height="868" alt="Captura de Tela (161)" src="https://github.com/user-attachments/assets/34362644-3856-4920-9998-b82cc8bcd4ea" />
    <img width="1395" height="867" alt="Captura de Tela (162)" src="https://github.com/user-attachments/assets/444af25b-5a62-4e98-92be-a4f702f35d9e" />
    <img width="1393" height="863" alt="Captura de Tela (169)" src="https://github.com/user-attachments/assets/51fba8a8-01b4-47f6-ba3a-e3df5a790070" />

- Crie também um novo recurso de "Fala".
    <img width="1406" height="858" alt="Captura de Tela (171)" src="https://github.com/user-attachments/assets/67733f3b-a69f-417f-86d1-68f6b85fce79" />
    <img width="1392" height="872" alt="Captura de Tela (172)" src="https://github.com/user-attachments/assets/2793383f-bfa1-4bf6-a06f-eb73c273d9b9" />
    <img width="1391" height="861" alt="Captura de Tela (173)" src="https://github.com/user-attachments/assets/90394746-b1ce-49b4-a36e-9f1b6354b8e5" />


### 🧩 3. Explorar o Azure Speech Studio
Para explorar os recursos do Estúdio de Fala, acesse: https://speech.microsoft.com/portal.

#### 🎙️ - Speech to Text
Escolha a opção "Conversão de fala em texto", depois grave ou envie um áudio.
<img width="1920" height="874" alt="Captura de Tela (175)" src="https://github.com/user-attachments/assets/a07b4f45-15fc-4c3c-a0af-47e7d94a6997" />
<img width="1920" height="873" alt="Captura de Tela (176)" src="https://github.com/user-attachments/assets/e67ba09c-0c08-4dbc-84ee-6a15aaa262f2" />

💬 Observações -> Sem utilizar as opções avançadas, o sistema transceveu o áudio em um único bloco com boa precisão e no idioma correto, mas houve um erro de pontuação.
Quando usado a diarização, o sistema identificou a quantidade de locutores corretamente, mas teve dificuldade de determinar onde começava e terminava a fala de cada um.
Um erro comum nos dois casos foi a inabilidade do sitema em identificar quando um dos locutores fez uma pergunta.

#### 🗣️ - Text to Speech
Escolha a opção "Conversão de texto em fala".
Escolha os detalhes da voz que você vai usar e depois escreva um texto.
<img width="1920" height="847" alt="Captura de Tela (179)" src="https://github.com/user-attachments/assets/13f66557-10eb-4d84-b3c7-f827ba03df9d" />
<img width="1920" height="868" alt="Captura de Tela (180)" src="https://github.com/user-attachments/assets/c17433da-05d9-48f7-99b2-41c3a502a391" />
<img width="1920" height="868" alt="Captura de Tela (181)" src="https://github.com/user-attachments/assets/b7d059c4-ef9b-4c20-92ec-49e8a895c57f" />

💬 Observações -> O sistema fez uma ótima conversão do texto para fala. Os diferentes tipos de filtros que você pode escolher para caracterizer a voz ajuda a dar um tom menos robótico e mais contextualizado com o que se quer. No entanto, ainda há espaço para melhora nesse sentido, pois falta muito da sutileza humana.

#### 🌍 - Speech Translation
Escolha a opção "Conversão de fala em texto", e depois "Tradução de fala". 
Grave ou envie um áudio e veja o resultado traduzido em tempo real.
<img width="1920" height="869" alt="Captura de Tela (178)" src="https://github.com/user-attachments/assets/8c60191a-d2ba-476a-85bc-4dcef5f80470" />

💬 Observações -> A tradução fornecida pelo sistema é relativamente boa, você consegue entender o conteúdo da conversa, mas ele não conseguiu identificar o gênero a que se referir a um dos locutores e continuou com erro de pontuação. Em contrapartida ele conseguiu identificar a pergunta, coisa que teve dificuldade no recurso de "Fala para texto". 

💬 Conclusão: Olhando o resultado dos textes nos três recursos o que pude concluir é que quando existem vários locutores, o sitema tem dificuldade de identificar o que cada um fala, o que pode gerar erros na hora de colocar a pontuação. O que pode levar a erros na hora de interpretar, seja o texto transcrito quanto a tradução fornecida. No geral o serviço de fala consegue dar uma base para entender o que está sendo dito.


### 🧩 4. Explorando o Azure Language Studio
Com o recurso de "Serviço de Linguagem" criado, é preciso conectá-lo ao Language Studio. Para isso, siga os seguintes passos: 
- Acesse https://language.cognitive.azure.com.
- Na página inicial, acesse os recursos criados através do botão "Selecionar um recurso".
<img width="1625" height="870" alt="Captura de Tela (183)" src="https://github.com/user-attachments/assets/71362b06-ab41-4ac4-beee-8726df31fb5a" />

- Preencha as informações e selecione o recurso recém-criado.

  
  
  
  
  Funcionalidades observadas:
    - Extração de frases-chave
    - Análise de sentimento
    - Reconhecimento de entidades nomeadas (NER)
    - Detecção de idioma











