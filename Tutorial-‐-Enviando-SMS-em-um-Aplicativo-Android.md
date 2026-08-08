Esta página é um tutorial que preparei para mostrar aos colegas como um aplicativo Android pode enviar mensagens de texto. Uso o meu projeto, o AeroLog, como exemplo, imaginando um recurso em que o piloto compartilha o resumo das suas horas de voo com o instrutor por SMS.

## Por que usar SMS em um aplicativo

O SMS tem uma vantagem que nenhuma notificação por internet oferece, ou seja, ele funciona pela rede da operadora de telefonia e chega mesmo quando não há conexão de dados. Isso o torna útil em situações de baixa cobertura, como aeródromos afastados, onde o piloto pode ter sinal de celular, mas não de internet.

## Como o envio funciona

O caminho de uma mensagem, do toque do usuário até o destinatário, está resumido no esquema abaixo.

<img width="1000" height="430" alt="234" src="https://github.com/user-attachments/assets/338603e5-ce00-47bc-b97b-074802a9601e" />

O aplicativo pede ao sistema para enviar a mensagem, o sistema a entrega à rede da operadora e a operadora a leva até o celular de destino. Todo esse trabalho é feito por uma classe do próprio Android, chamada `SmsManager`.

## Passo a passo do código

Enviar um SMS em Java envolve poucos passos, mas cada um é importante.

1. **Declarar a permissão** no arquivo `AndroidManifest.xml`, para avisar o sistema de que o app pretende enviar mensagens:

```xml
<uses-permission android:name="android.permission.SEND_SMS" />
```

2. **Pedir a permissão ao usuário em tempo de execução**, obrigatório a partir do Android 6, já que declarar no manifesto não basta:

```java
if (checkSelfPermission(Manifest.permission.SEND_SMS) != PackageManager.PERMISSION_GRANTED) {
    requestPermissions(new String[]{Manifest.permission.SEND_SMS}, 1);
}
```

3. **Enviar a mensagem** com o `SmsManager`, informando o número de destino e o texto:

```java
SmsManager smsManager = SmsManager.getDefault();
smsManager.sendTextMessage(numeroInstrutor, null, resumoDeHoras, null, null);
```

Para mensagens longas, o método `divideMessage` quebra o texto em partes, que são enviadas com `sendMultipartTextMessage`.

## Boas práticas de experiência do usuário

O poder de enviar mensagens exige responsabilidade com quem usa o app. Vale seguir alguns cuidados:

- **Avisar antes de enviar**, deixando claro que uma mensagem será mandada e que as tarifas da operadora se aplicam.
- **Pedir a permissão no momento certo**, explicando por que o aplicativo precisa dela, e não logo na abertura sem contexto.
- **Confirmar o resultado**, informando ao usuário se a mensagem foi enviada com sucesso, o que é possível com os avisos de retorno do envio.
- **Respeitar a privacidade**, já que o acesso ao SMS é sensível e foi bastante restringido pelo Google, então o app só deve pedi-lo quando o recurso realmente faz parte da sua proposta.

## Em resumo

Enviar um SMS no Android é tecnicamente simples, pois se resume a uma permissão e a uma chamada ao `SmsManager`, mas a parte que faz diferença é o cuidado com o usuário. No AeroLog, esse recurso transforma o aplicativo de um caderno digital fechado em uma ferramenta que conversa com o mundo, permitindo ao piloto compartilhar as suas horas mesmo longe de qualquer conexão de internet.