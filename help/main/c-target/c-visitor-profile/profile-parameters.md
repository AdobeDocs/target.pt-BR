---
keywords: Script de perfil;atributos do script de perfil;práticas recomendadas do script de perfil;depurar;depuração;scripts;scripts de perfil;atributos;atributo;parâmetro
description: Saiba mais sobre os atributos específicos do visitante armazenados no perfil do visitante para fornecer informações sobre o que pode ser usado em atividades do Adobe [!DNL Target].
title: O que são atributos de perfil?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: 6c689629-bbd3-461e-9a68-5b16d4eb4250
TQID: https://experienceleague.adobe.com/jW4BCxf12N2GRN4ZsxNR1xBd0upkEc-FjuTEQ4KvKis
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '2439'
ht-degree: 53%
---
# Atributos do perfil {#profile-attributes}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre os atributos de perfil específicos do visitante no [!DNL Adobe Target], como criar e depurar scripts de perfil e as práticas recomendadas e a referência do JavaScript para scripts.

>[!ENDSHADEBOX]

Os atributos do perfil no [!DNL Adobe Target] são parâmetros específicos de um visitante. Esses atributos são armazenados no perfil do visitante para fornecer informações sobre ele que podem ser usadas em atividades.

Um perfil de usuário contém informações demográficas e comportamentais de um visitante da página da Web. Essas informações podem incluir idade, gênero, produtos comprados, última visita e assim por diante. [!DNL Target] usa essas informações para personalizar o conteúdo exibido para esse visitante. Conforme um visitante navega no site, ou quando ele retorna para uma outra sessão, os atributos do perfil salvos podem ser usados para segmentar o conteúdo ou registrar informações para a filtragem de segmentos.

## Tipos de atributo de perfil {#attribute-types}

Os tipos a seguir de atributos de perfil estão disponíveis:

| Tipo do parâmetro | Descrição |
|--- |--- |
| mbox | Passado diretamente pelo código de página ao criar a mbox. Consulte [Passar parâmetros para uma mbox global](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=pt-BR){target=_blank}.<P>**Observação**: o [!DNL Target] tem um limite de 50 atributos de perfil exclusivos por chamada de mbox. Se mais de 50 atributos de perfil precisarem ser passados para [!DNL Target], passe-os usando o método **[!UICONTROL API de Atualização de Perfil]**. Para obter mais informações, consulte [Atualizar perfis](https://experienceleague.adobe.com/docs/target-dev/developer/api/profile-apis/profile-api-overview.html?lang=pt-BR){target=_blank}. |
| Perfil | Definido diretamente com um trecho de código JavaScript. Esses snippets podem armazenar totais em execução, como o dinheiro total gasto pelo consumidor, e são executados em cada solicitação mbox. Consulte [Scripts de perfil](#profile-scripts). |

## Scripts de perfil {#profile-scripts}

Defina um atributo de perfil de script com o snippet do código JavaScript associado. Os scripts de perfil capturam os atributos do visitante em várias visitas. São trechos de código definidos em [!DNL Target] usando um formulário de JavaScript do lado do servidor. Por exemplo, um script de perfil pode capturar com que frequência um visitante visita o site e quando ele visitou pela última vez.

Os scripts de perfil não são os mesmos que os parâmetros de perfil. Os parâmetros de perfil capturam as informações sobre visitantes que usam a implementação do código de mbox do [!DNL Target].

### Criar um script de perfil {#create}

Crie um script de perfil para capturar um atributo de visitante com um trecho de código JavaScript. Os scripts de perfil estão disponíveis na guia **[!UICONTROL Públicos-alvo]** da interface [!DNL Target].

1. Clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Scripts de Perfil]**.

   ![Guia Scripts de perfil](/help/main/c-target/c-visitor-profile/assets/create-script.png)

1. Escolha uma das seguintes opções:

   * **Criar um novo script de perfil:** Clique em **[!UICONTROL Criar Script]** e grave o script.

     ![Caixa de diálogo Criar scripts de perfil](/help/main/c-target/c-visitor-profile/assets/profile-script.png)

   * **Copie um script de perfil existente:** na lista **[!UICONTROL Scripts de Perfil]**, clique no menu avançado do script desejado e clique em **[!UICONTROL Duplicar]**. A cópia pode ser editada para criar um script de perfil semelhante.

     ![Caixa de diálogo Criar scripts de perfil](/help/main/c-target/c-visitor-profile/assets/profile-script-2.png)

### Como os scripts de perfil são executados {#how-scripts-run}

Scripts de perfil executam os &quot;coletores&quot; de atributo de perfil em cada solicitação de localização. Quando uma solicitação de local é recebida, o [!DNL Target] determina qual atividade deve ser executada e exibe o conteúdo apropriado para essa atividade e para essa experiência. O [!DNL Target] também rastreia o sucesso da atividade e executa qualquer script de perfil relevante. Esse processo permite rastrear as informações sobre a visita, como o local do visitante, a hora do dia, o número de vezes que o visitante acessou o site, se o visitante comprou antes e assim por diante. Essas informações são então adicionadas ao perfil do visitante para melhor rastrear a atividade dele no site.

Os atributos de script de perfil têm a tag de `user.` inserida antes dos nomes dos atributos. Por exemplo:

```
if (mbox.name == 'Track_Interest') { 
    if (profile.get('model') == "A5" &&; profile.get('subcat') == "KS6") { 
        return (user.get('A5KS6') || 0) + 1; 
    } 
}
```

Lembre-se da seguinte informação:

* Consulte os atributos de script do perfil (incluindo ele mesmo) no código com `user.get('parameterName')`.
* Salve variáveis que podem ser acessadas na próxima vez que o script for executado (na própria solicitação da mbox) com o `user.setLocal('variable_name', 'value')`. Faça referência à variável com `user.getLocal('variable_name')`. Esse processo é útil para situações que precisam da data e hora da última solicitação.

  Esses valores persistem como um script de perfil, mas podem ser acessados somente no script em que foram definidos.

* Os parâmetros e valores diferenciam maiúsculas de minúsculas. Verifique as letras maiúsculas e minúsculas e os valores recebidos durante a atividade ou o teste.
* Consulte a [referência do JavaScript para os parâmetros do perfil de script](#javascript-reference) para obter mais sintaxe do JavaScript.
* O parâmetro permanece no perfil após desabilitar o script. Os usuários cujos perfis já contêm um parâmetro que é usado no público-alvo de uma atividade são qualificados nessa atividade.
* Os scripts de perfil não podem ser excluídos enquanto estiverem sendo usados em uma atividade.
* Não é recomendado criar scripts de perfil dependentes que usem o resultado de um script de perfil em outro script de perfil. A ordem de execução do script de perfil não é garantida.

### Cartões de informações do script de perfil {#info-cards}

Os cartões pop-up com as informações do script de perfil, semelhantes aos cartões com as informações da oferta, mostram as atividades que fazem referência ao script de perfil selecionado, juntamente com outros metadados. Para abrir um cartão, clique no ícone **[!UICONTROL Informações]** do script de perfil desejado na lista (**[!UICONTROL Públicos-alvo]** > **[!UICONTROL Scripts de Perfil]**).

A guia **[!UICONTROL Informações do script]** contém o nome, a descrição e o código do script do script de perfil.

![Cartão de informações do script de perfil](assets/profile_script_info_card.png)

A guia **[!UICONTROL Uso do script]** mostra os públicos-alvo e as atividades que fazem referência ao script de perfil selecionado. Clique em **[!UICONTROL Exibir detalhes completos]** para abri-lo.

![Cartão de informações do script de perfil > guia Uso do script](assets/profile_script_info_card_usage_tab.png)

>[!NOTE]
>
>A guia **[!UICONTROL Uso do script]** não exibe atividades que referenciam o script de perfil selecionado nas seguintes situações:
>
> * A atividade está no estado **[!UICONTROL Rascunho]**.
> * O conteúdo ou a oferta usada na atividade utiliza variáveis de script (seja uma oferta na linha dentro da atividade ou dentro da biblioteca Oferta).

### Scripts de perfil desativados pelo Target {#disabled}

O [!DNL Target] desativa automaticamente os scripts de perfil em determinadas situações, como em caso de demora para execução ou de excesso de instruções.

Quando um script de perfil é desativado, um ícone de alerta amarelo ![imagem profile_script_invalid](assets/profile_script_invalid.png) é exibido ao lado do script de perfil na interface do usuário do Target, conforme ilustrado abaixo:

Ao passar o cursor do mouse, os detalhes do erro são exibidos, conforme ilustrado abaixo:

![imagem profile_script_hover](assets/profile_script_hover.png)

Os motivos típicos para o sistema desativar os scripts de perfil incluem o seguinte:

* Uma variável indefinida é referenciada.
* Um valor inválido é referenciado. Esse erro geralmente é causado pela referência a valores de URL e outros dados inseridos pelo usuário sem a validação adequada.
* Muitas instruções de JavaScript usadas. [!DNL Target] tem um limite de 2.000 instruções de JavaScript por script, mas esse limite não pode ser calculado pela leitura manual do JavaScript. Por exemplo, o Rhino trata todas as chamadas de função e as &quot;novas&quot; chamadas como 100 instruções. Qualquer chamada para qualquer função consome 100 instruções. Além disso, o tamanho dos dados de entrada, como os valores de URL, pode afetar a contagem das instruções.
* Os itens destacados na seção [práticas recomendadas](#best) não são seguidos.

## Práticas recomendadas {#best}

As diretrizes a seguir ajudam a criar scripts de perfil simplificados que falham normalmente, para que os scripts sejam processados sem forçar uma interrupção de script do sistema. Estas diretrizes resultam de práticas recomendadas que comprovadamente funcionam de forma eficiente e devem ser aplicadas juntamente com os princípios e recomendações da comunidade de desenvolvimento do Reno.

### Gravar scripts simples {#write-simple}

* Defina o valor do script atual para uma variável local no script do usuário e defina um failover para uma string em branco.
* Valide a variável local, certificando-se de que ela não seja uma sequência de caracteres em branco.
* Use funções de manipulação com base em sequências de caracteres, em vez de expressões regulares.
* Use limitado para loops em vez de abertos para ou enquanto loops.
* Mantenha os scripts de perfil pequenos e o mais simples possível.
* Evite expressões regulares ou use somente expressões regulares simples. Até mesmo expressões simples podem fazer com que muitas instruções sejam avaliadas.
* Em um regex, ter ponto-estrela no início (por exemplo: `/.*match/`, `/a|.*b/`) quase nunca é necessário. A pesquisa de regex começa em todas as posições em uma string (a menos que vinculada a `^`), portanto, o ponto-estrela já foi considerado. A execução do script pode ser interrompida se esse regex corresponder a dados de entrada longos o suficiente (que podem ter centenas de caracteres).
* Evite a recursão.
* Se os scripts de perfil se tornarem muito complexos, considere usar [tokens de resposta](/help/main/administrating-target/response-tokens.md).

### Fique dentro dos limites {#limits}

Os scripts de perfil podem executar um número limitado de instruções. Contar o número de instruções não é óbvio, mas scripts com mais de 2.000 instruções são automaticamente desativados.

| Limite | Valor |
| --- | --- |
| Caracteres em um script | Não exceder 1.300 |
| Iterações em loop em um script | Não exceder 50 |
| Instruções do JavaScript por script | Não exceder 2.000. Consulte [Scripts de perfil desabilitados pelo Target](#disabled) para saber como as instruções são contadas. |
| Total de instruções do JavaScript | [!DNL Adobe] recomenda menos de 5.000 |
| Scripts de perfil ativos | Não deve exceder 300 |

Considere não apenas o desempenho de um script, mas o desempenho combinado de todos os scripts. Cada script é executado com cada chamada de mbox, portanto, execute somente quantos scripts forem necessários.

### Testar e tratar falhas {#test-failures}

* Scripts de perfil de teste de desempenho antes de adicioná-los a [!DNL Target]. Todos os scripts de perfil são executados em cada solicitação de mbox. Se os scripts de perfil não forem executados corretamente, as solicitações da mbox levarão mais tempo para serem executadas, o que pode afetar o tráfego e a conversão.
* Se tudo falhar, envolva o script em um try/catch.

Para obter mais informações, consulte a documentação do mecanismo JS Rhino.

## Depurar scripts de perfil {#debug}

>[!NOTE]
>
>Usar o [!DNL console.log] em um script de perfil não resultará no valor do perfil, pois os scripts de perfil são executados no lado do servidor.

Os métodos a seguir podem ser usados para depurar scripts de perfil:

* **Adicionar scripts de perfil como tokens de resposta:** Em [!DNL Target], clique em **[!UICONTROL Administração]**, clique em **[!UICONTROL Tokens de Resposta]** e habilite o script de perfil para depuração.

  Sempre que uma página do site com [!DNL Target] for carregada, parte da resposta de [!DNL Target] conterá o valor para o script de perfil especificado, como mostrado abaixo:

  ![imagem debug_profile_script_1](assets/debug_profile_script_1.png)

* **Usar a ferramenta de depuração mboxTrace:** Este método requer um token de autorização que pode ser gerado clicando em **[!UICONTROL Destino]** > **[!UICONTROL Administração]** > **[!UICONTROL Implementação]** > **[!UICONTROL Gerar Token de Autorização]** na seção **[!UICONTROL Ferramentas de depuração]**.

  Em seguida, adicione esses dois parâmetros ao URL da página após o &quot;?&quot;: `mboxTrace=window&authorization=YOURTOKEN`.

  Adicionar esses parâmetros é um pouco mais informativo do que o token de resposta, pois mostra um instantâneo do perfil executado antes e um depois. Ela também mostra todos os perfis disponíveis.

  ![imagem debug_profile_script_2](assets/debug_profile_script_2.png)

## Capturar dados de uma camada de dados {#data-layer}

Os scripts de perfil não conseguem ler uma página diretamente, incluindo uma página que reside em uma camada de dados, pois são executados no lado do servidor. Os dados devem ser passados por uma solicitação de mbox ou por outros [métodos de envio de dados para o Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=pt-BR){target=_blank}. Depois que os dados estiverem no [!DNL Target], os scripts de perfil poderão ler os dados como um parâmetro mbox ou parâmetro de perfil.

## Referência de JavaScript para os parâmetros do perfil de script {#javascript-reference}

O conhecimento básico do JavaScript é necessário para usar parâmetros de perfil de script de maneira eficaz. Esta seção serve como uma referência rápida para essa funcionalidade.

Os parâmetros do perfil de script são encontrados na guia mboxes/perfis. Programas JavaScript podem ser escritos que retornam qualquer tipo de JavaScript (sequência, número inteiro, matriz, etc.).

### Exemplos de parâmetro do perfil de script {#examples}

**Nome:** *user.recency*

```
var dayInMillis = 3600 * 24 * 1000;
if (mbox.name == 'orderThankyouPage') {
    user.setLocal('lastPurchaseTime', new Date().getTime());
}
var lastPurchaseTime = user.getLocal('lastPurchaseTime');
if (lastPurchaseTime) {
    return ((new Date()).getTime() - lastPurchaseTime) / dayInMillis;
}
```

Cria uma variável para o dia, conforme medido em milissegundos. Se o nome da mbox for `orderThankyouPage`, defina um atributo do perfil de usuário local (invisível) chamado `lastPurchaseTime` para receber o valor da data e hora atuais. O valor do último horário de compra é lido e, se estiver definido, o [!DNL Target] retorna o tempo desde a última compra, divido pelo número de milissegundos em um dia (o que resulta no número de dias desde a última compra).

**Nome:** *user.frequency*

```
var frequency = user.get('frequency') || 0;
if (mbox.name == 'orderThankyouPage') {
    return frequency + 1;
}
```

Cria uma variável chamada `frequency`, inicializando-a para o valor anterior ou 0, se não houver um valor anterior. Se o nome da mbox for `orderThankyouPage`, o valor incrementado será retornado.

**Nome:** *user.monetaryValue*

```
var monetaryValue = user.get('monetaryValue') || 0;
if (mbox.name == 'orderThankyouPage') {
    return monetaryValue + parseInt(mbox.param('orderTotal'));
}
```

Cria uma variável chamada `monetaryValue`, que pesquisa o valor atual de um determinado visitante (ou define como 0 se não houver um valor anterior). Se o nome da mbox for `orderThankyouPage`, o novo valor monetário será retornado adicionando o anterior e o valor do parâmetro `orderTotal` passado para a mbox.

**Nome:** adobeQA

```
if (page.param("adobeQA"))
     return page.param("adobeQA");
else if (page.param("adobeqa"))
     return page.param("adobeqa");
else if (mbox.param("adobeQA"))
     return mbox.param("adobeQA");
```

Cria uma variável chamada `adobeQA` para rastrear um usuário para [Controle de qualidade da atividade](/help/main/c-activities/c-activity-qa/activity-qa.md).

### Objetos e métodos {#objects}

Os seguintes objetos e métodos podem ser referenciados por parâmetros de perfil de script:

| Objeto ou método | Detalhes |
| --- | --- |
| `page.url` | O URL atual. |
| `page.protocol` | O protocolo usado pela página (http ou https). |
| `page.domain` | O domínio do URL atual (tudo antes da primeira barra). Por exemplo, `www.acme.com` em `http://www.acme.com/categories/men_jeans?color=blue&size=small`. |
| `page.query` | A sequência de consulta da página atual. Tudo depois de “?”. Por exemplo, `blue&size=small` em `http://www.acme.com/categories/mens_jeans?color=blue&size=small`. |
| `page.param('<par_name>')` | O valor do parâmetro indicado por `<par_name>`. Por exemplo, para a URL `http://www.google.com/search?hl=en& q=what+is+asdf&btnG=Google+Search`, `page.param('hl')` retorna &quot;en&quot;. |
| `page.referrer` | O mesmo conjunto de operações acima se aplica ao referenciador e à landing page (por exemplo, referrer.url é o endereço URL do referenciador). |
| `landing.url`, `landing.protocol`, `landing.query`, e `landing.param` | Semelhante ao da página, mas para a página de destino.<P>Para que o URL da página de destino funcione conforme o esperado, defina `context` > `browser` > `host`. |
| `mbox.name` | O nome da mbox ativa. |
| `mbox.param('<par_name>')` | Um parâmetro de mbox pelo nome fornecido na mbox ativa. |
| `profile.get('<par_name>')` | O parâmetro do perfil de usuário criado pelo cliente pelo nome `<par_name>`. Por exemplo, se o usuário definir um parâmetro de perfil chamado de “gênero”, o valor poderá ser extraído usando “profile.gender”. Retorna o valor do “`profile.<par_name>`” definido para o visitante atual; retorna nulo se nenhum valor for definido. Observe que `profile.get(<par_name>)` é qualificada como uma chamada de função. |
| `user.get('<par_name>')` | Retorna o valor do “`user.<par_name>`” definido para o visitante atual; retorna nulo se nenhum valor for definido. |
| `user.categoryAffinity` | Retorna o nome da melhor categoria. |
| `user.categoryAffinities` | Retorna uma matriz com as melhores categorias. |
| `user.isFirstSession` | Retorna verdadeiro se for a primeira sessão do visitante. |
| `user.browser` | Retorna o agente do usuário no cabeçalho HTTP. Por exemplo, um destino de expressão pode direcionar somente usuários do Safari: `if (user.browser != null && user.browser.indexOf('Safari') != -1) { return true; }` |

### Operadores comuns {#operators}

Todos os operadores JavaScript padrão estão presentes e utilizáveis. Os operadores JavaScript podem ser usados em sequências e números (bem como em outros tipos de dados). Uma breve informação:

| Operador | Descrição |
| --- | --- |
| `==` | Indica a igualdade. Permanece verdadeiro quando os operandos em ambos os lados são iguais. |
| `!=` | Indica a desigualdade. Permanece verdadeiro quando os operandos em ambos os lados não são iguais. |
| `<` | Indica que a variável à esquerda é inferior à da direita. Será avaliado como falso se as variáveis forem iguais. |
| `>` | Indica que a variável à esquerda é superior à da direita. Será avaliado como falso se as variáveis forem iguais. |
| `<=` | Igual a `<`, exceto se as variáveis forem iguais, então, será avaliado como verdadeiro. |
| `>=` | Igual a `>`, exceto se as variáveis forem iguais, então, será avaliado como verdadeiro. |
| `&&` | Na lógica, o operador “AND” só é verdadeiro quando ambas as expressões adjacentes, à esquerda e à direita, são verdadeiras (caso contrário, ele é falso). |
| `\|\|` | Na lógica, o operador “OR” só é verdadeiro quando uma das expressões adjacentes, à esquerda ou à direita, é verdadeira (caso contrário, ele é falso). |
| `//` | Verifica se a origem contém todos os elementos do booleano de destino contém (origem da matriz, destino da matriz).<br>`//` extrai a subsequência do destino (correspondente ao regexp) e decodifica-a `Array/*String*/ decode(String encoding, String regexp, String target)`.<br>O recurso também oferece suporte ao uso de valores de sequência constantes, agrupamento (`condition1 \|\| condition2) && condition3`) e expressões regulares (`/[^a-z]$/.test(landing.referring.url)`). |

## Vídeo de treinamento {#training-video}

+++ Scripts de perfil

Este vídeo inclui informações sobre o uso e a criação de scripts de perfil:

* Explique o que é um script de perfil
* Explique como um script de perfil é diferente de um parâmetro de perfil
* Crie um script de perfil simples
* Use o menu Token disponível para acessar as opções disponíveis
* Ative e desative os scripts de perfil

>[!VIDEO](https://video.tv.adobe.com/v/3507911?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-profile-parameters.md}}
