# Persistência de dados no AeroLog

No Módulo 5 o AeroLog deixou de ser apenas um desenho de telas e passou a guardar informação de verdade no aparelho. Meu objetivo foi garantir que os voos registrados e as preferências do piloto sobrevivam ao fechamento do aplicativo.

## Banco de dados SQLite

Escolhi o SQLite como base do histórico. A classe `VooDbHelper` estende `SQLiteOpenHelper`, cria a tabela de voos e concentra as inserções e as consultas, o que mantém o restante do aplicativo livre de comandos SQL. É dela que saem a lista do histórico, o total de horas, a contagem de voos e a aeronave mais usada.

## Preferências compartilhadas

Para os dados simples usei `SharedPreferences`, acessadas por `getSharedPreferences` na classe `PreferenciasUsuario`. Como a tela de registro e a tela de resumo apontam para o mesmo arquivo de preferências, o nome do piloto e a última aeronave são compartilhados entre elas sem que eu precise passar informação por Intent.

## Arquivos

Os arquivos cobrem três situações diferentes.

- No **armazenamento interno** gravo uma anotação com `FileOutputStream` e a leio de volta com `FileInputStream` e `InputStreamReader`, mantendo o dado privado ao aplicativo.
- No **armazenamento externo**, obtido com `getExternalStorageDirectory`, exporto o histórico completo em CSV, para que o piloto possa fazer backup ou levar o diário para outro lugar.
- Em **res/raw** deixei embutida a lista de aeroportos com código ICAO, lida com `openRawResource`, que alimenta as sugestões de origem e destino e funciona mesmo sem conexão.

## Código

O código completo está no [repositório do projeto](https://github.com/MarcosPauloLeal/projeto-app-android-saintleo).