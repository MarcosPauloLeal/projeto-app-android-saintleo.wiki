# Tutorial - Bancos de Dados no Desenvolvimento Android

Esta página é um tutorial que preparei para ajudar os colegas a entender como os bancos de dados entram no desenvolvimento de aplicativos Android. Uso o meu projeto, o AeroLog, um diário de bordo digital para pilotos, como exemplo prático ao longo de todo o texto.

## Por que os dados importam

Toda tela bonita de um aplicativo esconde uma pergunta simples, ou seja, onde as informações ficam guardadas quando o app é fechado. Sem um lugar para persistir os dados, um aplicativo esquece tudo a cada vez que o usuário sai dele. É por isso que compreender bancos de dados é parte do design de um app, e não um detalhe técnico deixado para o fim.

## Onde os dados ficam no Android

O Android oferece o SQLite, um banco de dados leve e embutido no próprio sistema, ideal para guardar dados estruturados dentro do aparelho. No AeroLog, é o SQLite que guarda cada voo registrado pelo piloto. Esse banco fica em uma área privada do aplicativo, acessível apenas por ele, o que é bom para a privacidade, mas também exige cuidado com a segurança, como veremos no fim.

## A organização em camadas

Um bom aplicativo separa as responsabilidades em camadas, conforme recomenda o guia de arquitetura do Android. A ideia é simples e está resumida no esquema abaixo:

<img width="1000" height="760" alt="esquema_dados_aerolog" src="https://github.com/user-attachments/assets/706ac3be-d8ad-4f6c-bcfe-34178c0c7934" />

- **Camada de interface** cuida apenas de mostrar as telas e receber os toques do usuário.
- **Camada de dados** cuida de guardar e fornecer as informações. Nela, uma classe de repositório, que no AeroLog é o `VooDbHelper`, concentra o acesso ao banco e esconde os detalhes do restante do app.
- **Banco de dados** é onde as informações realmente ficam, no SQLite.

A vantagem dessa separação é que a interface não precisa saber como os dados são salvos. Se um dia eu trocar a forma de guardar os voos, mudo apenas a camada de dados, e as telas continuam funcionando.

## Boas práticas de design de banco

Projetar um banco não é só criar tabelas, é organizar os dados de forma que o app seja rápido e confiável mesmo quando cresce. As práticas mais importantes são:

- **Normalização**, que organiza os dados para evitar duplicação e manter a integridade, de modo que a mesma informação não fique repetida em vários lugares.
- **Indexação**, que cria atalhos para acelerar as buscas nas colunas mais consultadas, tomando cuidado para não criar índices em excesso, o que atrasaria as gravações.
- **Tipos de dados adequados**, escolhendo, por exemplo, um número inteiro para a duração em minutos e texto para a data, o que economiza espaço e melhora o desempenho.
- **Nomes claros e consistentes** para tabelas e colunas, o que facilita a leitura do código por qualquer pessoa da equipe.

## O exemplo do AeroLog

No AeroLog, apliquei essas ideias em uma tabela chamada `voos`, mostrada no esquema acima. Cada linha representa um voo e guarda a data, a aeronave, o aeroporto de origem, o aeroporto de destino e a duração em minutos, além de um identificador único que serve de chave primária. A classe `VooDbHelper`, que estende `SQLiteOpenHelper`, é quem cria essa tabela e oferece os métodos para inserir um voo, listar o histórico e somar as horas voadas. Assim, o resto do aplicativo pede os dados a essa classe sem escrever nenhum comando de banco diretamente.

## Segurança e forense digital

Um ponto que costuma ser esquecido é que esses bancos guardam dados sensíveis do usuário. A ciência forense digital estuda justamente como extrair e analisar as informações de um aparelho, e os bancos SQLite dos aplicativos são uma das suas principais fontes de evidência. Isso ensina uma lição de segurança, pois se um perito consegue ler esses dados, alguém mal-intencionado também poderia, caso o aparelho fosse perdido. Por isso, ao projetar um banco, vale pensar desde cedo em proteção, com medidas como criptografia dos dados sensíveis e controle de acesso.

## Em resumo

Guardar dados bem é tão importante quanto desenhar telas bonitas. Um bom aplicativo Android combina um banco SQLite bem modelado, uma arquitetura em camadas que separa a interface dos dados e cuidados de segurança que protegem as informações do usuário. Foi assim que estruturei o AeroLog, e esse é o caminho que recomendo aos colegas para os seus próprios projetos.